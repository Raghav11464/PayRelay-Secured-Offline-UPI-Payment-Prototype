# PayRelay — Secure Offline UPI Payment Prototype

**Java 17 · Spring Boot 3.3.5 · Spring Data JPA · H2 Database · Hybrid Cryptography (RSA-2048 OAEP + AES-256-GCM) · JUnit 5**

**PayRelay** is a Spring Boot backend and interactive relay simulator demonstrating **mesh-routed deferred UPI payment settlement** for zero-connectivity environments. An offline sender phone encrypts a payment instruction with the server's public key and broadcasts it across nearby devices via peer-to-peer gossip. When any intermediary device (a *Bridge Node*) regains internet connectivity, it relays the opaque packet to the Spring Boot settlement server, which deduplicates concurrent deliveries, decrypts and verifies integrity, enforces replay protection, and executes an atomic ledger settlement.

---

## Table of Contents

1. [Overview & Key Engineering Guarantees](#overview--key-engineering-guarantees)
2. [System Architecture](#system-architecture)
3. [Sequential Backend Pipeline (`BridgeIngestionService`)](#sequential-backend-pipeline-bridgeingestionservice)
4. [Deep Dive: Core Backend Concepts](#deep-dive-core-backend-concepts)
   - [Hybrid Encryption (`HybridCryptoService` & `ServerKeyHolder`)](#hybrid-encryption-hybridcryptoservice--serverkeyholder)
   - [Idempotency, Atomicity & `ConcurrentHashMap` (`IdempotencyService`)](#idempotency-atomicity--concurrenthashmap-idempotencyservice)
   - [Replay Protection: `signedAt` Freshness vs. `nonce` & `createdAt`](#replay-protection-signedat-freshness-vs-nonce--createdat)
   - [Atomic Financial Settlement, Ledger & Optimistic Locking (`SettlementService`)](#atomic-financial-settlement-ledger--optimistic-locking-settlementservice)
   - [Persistence Strategy (H2 Relational Database)](#persistence-strategy-h2-relational-database)
5. [REST API & Dashboard Button Mapping](#rest-api--dashboard-button-mapping)
6. [Dashboard Screenshots (Live Demo Flow)](#dashboard-screenshots-live-demo-flow)
7. [How to Run & Test Locally](#how-to-run--test-locally)
8. [Concurrency & Security Tests (`IdempotencyConcurrencyTest`)](#concurrency--security-tests-idempotencyconcurrencytest)
9. [Project Structure](#project-structure)
10. [Production Hardening & Conceptual Limitations](#production-hardening--conceptual-limitations)

---

## Overview & Key Engineering Guarantees

PayRelay models an end-to-end offline payment relay workflow built around three core backend guarantees:

1. **Confidentiality & Tamper Resistance Across Untrusted Hops:** Payment payloads are encrypted with **AES-256-GCM** and a per-packet ephemeral key wrapped with **RSA-2048 (OAEP-SHA256)**. Intermediary mesh devices can route outer envelope metadata without reading or altering the payment instruction.
2. **Exactly-Once Idempotent Settlement Under Race Conditions:** Multiple bridge nodes holding the same packet can upload it simultaneously upon regaining connectivity. Pre-decryption **SHA-256 ciphertext fingerprinting** paired with an atomic `ConcurrentHashMap.putIfAbsent` gate ensures only the first thread proceeds; duplicates are dropped before RSA decryption.
3. **Atomic ACID Ledger Updates & Replay Defense:** Verified instructions pass freshness (`signedAt`) validation and settle inside a Spring `@Transactional` boundary with JPA `@Version` optimistic locking and a database unique index on `packet_hash`.

---

## System Architecture

```
┌───────────────────────────────────────────────────────────────────────────┐
│                          SENDER PHONE (Offline)                           │
│  PaymentInstruction { senderVpa, receiverVpa, amount, pinHash,            │
│                       nonce, signedAt }                                   │
│               │                                                           │
│               ▼  Hybrid Encrypt (AES-256-GCM + RSA-2048 OAEP)             │
│  MeshPacket { packetId, ttl, createdAt, ciphertext }                      │
└───────────────────────────────────────┬───────────────────────────────────┘
                                        │  Peer-to-peer BLE-style gossip
                                        ▼
         ┌──────────────┐   hop   ┌──────────────┐   hop   ┌──────────────┐
         │ stranger-1   │ ──────▶ │ stranger-2   │ ──────▶ │ phone-bridge │ ◀── regains 4G
         └──────────────┘         └──────────────┘         └──────┬───────┘
                                                                  │
                                                                  ▼  POST /api/bridge/ingest
┌───────────────────────────────────────────────────────────────────────────┐
│                     SPRING BOOT SETTLEMENT SERVER                         │
│                                                                           │
│  ApiController ──▶ BridgeIngestionService                                 │
│                       │                                                   │
│                       ├── [1] SHA-256(ciphertext) fingerprint             │
│                       ├── [2] IdempotencyService.claim(hash)              │
│                       │       └── Atomic putIfAbsent (drops duplicates)   │
│                       ├── [3] HybridCryptoService.decrypt(ciphertext)     │
│                       │       └── RSA-OAEP unwrap + AES-GCM tag verify    │
│                       ├── [4] Freshness window check (signedAt <= 24h)    │
│                       └── [5] SettlementService.settle(...)               │
│                               └── @Transactional + @Version + Ledger      │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## Sequential Backend Pipeline (`BridgeIngestionService`)

When a Bridge Node regains internet access and calls `POST /api/bridge/ingest` with a `MeshPacket`, the server executes these steps in order:

1. **Structural & Envelope Deserialization (`ApiController`):** Deserializes the incoming `MeshPacket` (`packetId`, `ttl`, `createdAt`, `ciphertext`) along with bridge headers (`X-Bridge-Node-Id`, `X-Hop-Count`) and delegates to `BridgeIngestionService.ingest(...)`.
2. **Deterministic Fingerprinting (Pre-Decryption):** Computes `SHA-256(packet.getCiphertext())` via `HybridCryptoService.hashCiphertext(...)`. Hashing the ciphertext—rather than `packetId`—ensures that even if multiple bridge nodes re-wrap or forward the packet with altered routing IDs, identical payloads always yield the exact same 64-character hex digest.
3. **Network-Level Idempotency Gate (`IdempotencyService`):** Before spending CPU cycles on RSA decryption, the thread attempts to atomically claim the SHA-256 hash. Competing threads that arrive with the same hash are immediately short-circuited with `DUPLICATE_DROPPED`.
4. **Hybrid Decryption & Integrity Verification (`HybridCryptoService` + `ServerKeyHolder`):**
   - Uses the server's **RSA-2048 private key** (`RSA/ECB/OAEPWithSHA-256AndMGF1Padding`) to unwrap the ephemeral 256-bit AES key.
   - Uses that AES key with **AES-256-GCM** (`AES/GCM/NoPadding`) to decrypt the payload into a `PaymentInstruction`.
   - If even a single bit of the ciphertext was corrupted or tampered with by an intermediate device, GCM authentication tag verification throws an exception and ingestion aborts with `INVALID` (`decryption_failed`).
5. **Freshness & Clock-Skew Validation:** Verifies that `signedAt` inside the decrypted `PaymentInstruction` is within the configured validity window (`upi.mesh.packet-max-age-seconds`, default 24 hours) and not more than 300 seconds in the future. Stale or future-dated packets are rejected as `INVALID` (`stale_packet` / `future_dated`).
6. **Account & Business Rule Validation (`SettlementService`):** Rejects self-transfers (`senderVpa == receiverVpa`), fetches sender and receiver `Account` entities from H2 via `AccountRepository`, ensures both VPAs exist, verifies the transfer amount is strictly positive, and checks `sender.balance >= amount` (otherwise recording a `REJECTED` ledger row).
7. **Atomic Financial Settlement (`SettlementService`):** Executes the sender debit, receiver credit, and immutable `Transaction` ledger insert inside a single database transaction, returning an `IngestResult` (`SETTLED`, `DUPLICATE_DROPPED`, or `INVALID`).

---

## Deep Dive: Core Backend Concepts

### Hybrid Encryption (`HybridCryptoService` & `ServerKeyHolder`)

RSA-2048 can only encrypt small payloads (~214 bytes with OAEP-SHA256), whereas a serialized `PaymentInstruction` JSON can exceed that limit. PayRelay uses the standard hybrid pattern:

1. Generate a fresh one-time **AES-256** key per packet.
2. Encrypt the JSON payload with **AES-256-GCM** using a 12-byte random IV and 128-bit authentication tag.
3. Encrypt only the AES key with the server's **RSA-2048** public key using **RSA-OAEP (SHA-256 / MGF1)**.
4. Pack into a single Base64-encoded wire payload:
   `[ 256 bytes RSA-encrypted AES key ][ 12 bytes GCM IV ][ AES ciphertext + 16-byte GCM auth tag ]`

Because AES-GCM provides **authenticated encryption**, intermediaries cannot read the transaction details or forge/modify fields without invalidating the authentication tag. `ServerKeyHolder` generates the RSA-2048 keypair on startup and exposes the public key via `GET /api/server-key`.

---

### Idempotency, Atomicity & `ConcurrentHashMap` (`IdempotencyService`)

In a gossip mesh, a single packet spreads across multiple paths. When two or more Bridge Nodes regain connectivity at the same millisecond, multiple Tomcat worker threads enter `BridgeIngestionService` concurrently.

- **Why a standard `HashMap` or `containsKey` + `put` fails:** Checking `if (!map.containsKey(hash)) { map.put(hash, ...); }` introduces a **Time-of-Check to Time-of-Use (TOCTOU)** race condition. Two threads can evaluate `containsKey` simultaneously, both observe `false`, and both proceed to decrypt and debit the sender. Non-synchronized `HashMap` writes can also corrupt internal state under concurrency.
- **How `ConcurrentHashMap.putIfAbsent` solves it:** `ConcurrentHashMap` uses CAS (Compare-And-Swap) and fine-grained per-bucket synchronization so check-and-insert executes as one indivisible operation:

```java
// IdempotencyService.java
Instant now = Instant.now();
Instant prev = seen.putIfAbsent(packetHash, now);
return prev == null; // true = first claimer, false = duplicate
```

Only **one** thread receives `null` and wins the right to process the payment; every competing thread receives the existing timestamp and exits immediately as `DUPLICATE_DROPPED`. Expired entries are periodically evicted via `@Scheduled(fixedDelay = 60_000)` based on `upi.mesh.idempotency-ttl-seconds`.

- **Single-JVM vs. Distributed Scaling:** `ConcurrentHashMap` guarantees atomic deduplication within a single JVM instance. To scale horizontally across multiple Spring Boot replicas behind a load balancer, this layer maps directly to **`Redis SET <hash> PROCESSING NX EX 86400`**, backed by the database unique index (`transactions.packet_hash`) as defense in depth.

---

### Replay Protection: `signedAt` Freshness vs. `nonce` & `createdAt`

PayRelay enforces replay defense using two distinct timestamps and a per-payment `nonce`:

| Field | Lives On | Created By | Plaintext or Encrypted? | Role in System |
|---|---|---|---|---|
| `signedAt` | `PaymentInstruction` | Sender's device at payment creation | **Encrypted** inside AES-GCM ciphertext | **Security / Replay Defense:** Cannot be altered by intermediate hops without breaking the AES-GCM tag. Verified against the 24-hour freshness window (`upi.mesh.packet-max-age-seconds`). |
| `createdAt` | `MeshPacket` | Mesh wrapper / sender envelope | **Plaintext** routing metadata | **Network / Routing Lifecycle:** Tracks when the mesh packet was packaged for mesh diagnostics, hop inspection, and simulator observability. |

- **Why `nonce` is required alongside `signedAt`:** A 24-hour freshness window blocks old captured packets, but an attacker could still replay a valid captured packet *within* that 24-hour window. Every `PaymentInstruction` carries a unique UUID `nonce`. Two legitimate payments of the same amount between the same accounts generate distinct nonces, producing different ciphertexts and hashes (so both settle), whereas replaying the exact same signed packet produces an identical ciphertext hash and is blocked by `IdempotencyService` and the unique `packet_hash` database constraint.

---

### Atomic Financial Settlement, Ledger & Optimistic Locking (`SettlementService`)

Once decryption and freshness checks pass, `SettlementService.settle(...)` performs the financial state transition:

#### 1. `@Transactional` Atomicity
Debiting the sender, crediting the receiver, and writing the `Transaction` record execute inside a single Spring `@Transactional` boundary:

```java
@Transactional
public Transaction settle(PaymentInstruction instruction, String packetHash,
                          String bridgeNodeId, int hopCount)
```

If debiting the sender succeeds and a database error occurs before crediting the receiver or inserting the ledger record, Spring rolls back the entire transaction—preventing partial debits or inconsistent balances. If the sender has insufficient funds, `SettlementService` records a `REJECTED` entry without altering balances.

#### 2. Immutable Transaction Ledger (`Transaction`)
Rather than mutating account balances alone, every settled or rejected attempt appends an immutable `Transaction` row capturing `packetHash` (unique index `idx_packet_hash`), `senderVpa`, `receiverVpa`, `amount`, `signedAt`, `settledAt`, `bridgeNodeId`, `hopCount`, and `status` (`SETTLED` / `REJECTED`) for auditing, reconciliation, and debugging.

#### 3. JPA Optimistic Locking (`@Version` on `Account`)
`Account` defines `@Version private Long version;` to prevent lost updates if two *distinct* valid payments hit the same account concurrently:

1. Request A (`-₹1000`) and Request B (`-₹2000`) both read Alice's account (`balance = ₹5000`, `version = 1`).
2. Request A commits first: `balance = ₹4000`, `version` increments to `2`.
3. Request B attempts to commit with `version = 1`; Hibernate detects the version mismatch and throws an optimistic locking failure rather than overwriting Request A's debit.

---

### Persistence Strategy (H2 Relational Database)

PayRelay uses an embedded **H2** database (`jdbc:h2:mem:upimesh`) with Spring Data JPA (`AccountRepository`, `TransactionRepository`) so anyone can clone and run the project with zero external database setup. Even in-memory, H2 enforces real relational SQL schemas, the `UNIQUE` index on `transactions.packet_hash`, JPA `@Version` checks, and ACID `@Transactional` boundaries—and can be swapped to PostgreSQL or MySQL purely via `application.properties`.

---

## REST API & Dashboard Button Mapping

The web console at `http://localhost:8080` drives both the simulated mesh and the settlement server. Each dashboard action maps directly to a Spring Boot REST endpoint in `ApiController`:

| Dashboard Action / UI Control | HTTP Method & Endpoint | Backend Flow & Role |
|---|---|---|
| **Inject into Mesh** | `POST /api/demo/send` | Simulates the offline sender phone via `DemoService.createPacket(...)` (builds `PaymentInstruction` with `nonce`, `signedAt`, `pinHash`, hybrid-encrypts with server public key, wraps in `MeshPacket` with `ttl=5`) and injects it into `phone-alice` via `MeshSimulatorService.inject(...)`. |
| **Run Gossip Round** | `POST /api/mesh/gossip` | Calls `MeshSimulatorService.gossipOnce()`. Every virtual device shares its held `MeshPacket`s with peer devices, decrementing `ttl` per hop without ever decrypting `ciphertext`. |
| **Bridges Upload to Backend** | `POST /api/mesh/flush` → `POST /api/bridge/ingest` | Collects packets from both seeded bridge devices (`phone-bridge` and `phone-bridge2`, where `hasInternet == true`) and submits them via `parallelStream()` into `BridgeIngestionService.ingest(...)`—demonstrating live concurrent idempotency (`1 SETTLED` + `1 DUPLICATE_DROPPED`), decryption, freshness checks, and `@Transactional` settlement. |
| **Reset Mesh + Cache** | `POST /api/mesh/reset` | Calls `MeshSimulatorService.resetMesh()` and `IdempotencyService.clear()` to clear in-memory device queues and the deduplication cache for a fresh simulation run. |
| **Production Bridge Endpoint** *(Direct API)* | `POST /api/bridge/ingest` | **Core ingestion endpoint** for real bridge clients. Accepts a `MeshPacket` JSON body plus `X-Bridge-Node-Id` and `X-Hop-Count` headers; returns `{ outcome, packetHash, reason, transactionId }`. |
| **Mesh State Poll** *(Auto-refresh)* | `GET /api/mesh/state` | Returns each virtual device's `deviceId`, `hasInternet` flag, held `packetIds`, and current `idempotencyCacheSize`. |
| **Account Balances Poll** *(Auto-refresh)* | `GET /api/accounts` | Queries `AccountRepository.findAll()` to render live VPA balances (`alice@demo`, `bob@demo`, `carol@demo`, `dave@demo`). |
| **Transaction Ledger Poll** *(Auto-refresh)* | `GET /api/transactions` | Queries `TransactionRepository.findTop20ByOrderByIdDesc()` to display the latest settled and rejected ledger entries. |
| **Server Public Key** *(Direct API)* | `GET /api/server-key` | Returns the Base64-encoded RSA-2048 public key and hybrid algorithm metadata for offline clients. |
| **Dashboard UI** | `GET /` | Serves the Thymeleaf console (`dashboard.html`) via `DashboardController`. |
| **Database Console** | `GET /h2-console` | Embedded H2 web UI (`JDBC URL: jdbc:h2:mem:upimesh`, user `sa`, empty password). |

### Example `POST /api/bridge/ingest` Payload & Response

```http
POST /api/bridge/ingest
Content-Type: application/json
X-Bridge-Node-Id: phone-bridge-42
X-Hop-Count: 3

{
  "packetId": "550e8400-e29b-41d4-a716-446655440000",
  "ttl": 2,
  "createdAt": 1730000000000,
  "ciphertext": "<base64-encoded-RSA-OAEP-key-plus-AES-GCM-blob>"
}
```

```json
{
  "outcome": "SETTLED",
  "packetHash": "a3f8c9...",
  "reason": null,
  "transactionId": 1
}
```

Possible `outcome` values: `SETTLED`, `DUPLICATE_DROPPED`, or `INVALID` (`decryption_failed`, `stale_packet`, `future_dated`, etc.).

---

## Dashboard Screenshots (Live Demo Flow)

### 1. Backend API Trigger Console & Initial Mesh State
Controls mapped directly to Spring Boot REST endpoints (`POST /api/demo/send`, `POST /api/mesh/gossip`, `POST /api/mesh/flush → /api/bridge/ingest`, `POST /api/mesh/reset`), alongside live mesh device queues and initial H2 account balances.

![PayRelay Backend API Trigger Console](docs/images/dashboard-console.jpg)

### 2. Mesh Topology, Transaction Ledger & Server Output Console
All 6 virtual devices (`4` offline nodes + `2` internet-connected bridge nodes `phone-bridge` and `phone-bridge2`), the H2 transaction ledger, and the server stdout console polling `/api/mesh/state`, `/api/accounts`, and `/api/transactions`.

![Mesh Devices, Ledger, and Server Output Console](docs/images/mesh-and-logs-initial.jpg)

### 3. Concurrent Bridge Upload & Idempotent Settlement in Action
After injecting an encrypted ₹2000.00 payment (`alice@demo → bob@demo`), running 1 gossip round (`5` transfers across the mesh), and triggering **Bridges Upload to Backend**, both bridge nodes upload the identical packet concurrently: `phone-bridge2` settles (`SETTLED [txId=1]`) while `phone-bridge` is atomically short-circuited (`DUPLICATE_DROPPED`).

![Settled Transaction Ledger and Concurrent Deduplication Log](docs/images/settled-and-idempotency-log.jpg)

---

## How to Run & Test Locally

### 1. Prerequisites
- **JDK 17 or newer** installed (`java -version`).
- No external database, Redis, or global Maven installation is required—the project embeds **H2** and includes the Maven Wrapper (`mvnw` / `mvnw.cmd`).

### 2. Clone & Build

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 3. Run the Spring Boot Server

```bash
# macOS / Linux
./mvnw spring-boot:run

# Windows (CMD / PowerShell)
mvnw.cmd spring-boot:run
```

Wait for `Started UpiMeshApplication in X.XXX seconds` on port `8080`, then open:
- **Backend Server Console:** `http://localhost:8080` — Click **Inject into Mesh** → **Run Gossip Round** → **Bridges Upload to Backend** → **Reset Mesh + Cache** to watch live packet propagation, concurrent deduplication, and ledger settlement.
- **H2 Database Console (optional):** `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:upimesh`, Username: `sa`, Password: *(empty)*).

Press `Ctrl+C` in the terminal to stop the server.

### 4. Run the JUnit Concurrency & Idempotency Tests

```bash
# Run the full test suite (macOS / Linux)
./mvnw test

# Run the full test suite (Windows)
mvnw.cmd test

# Run only the multithreaded 3-bridge race-condition test
./mvnw test -Dtest=IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce
```

### 5. Build a Standalone JAR (Optional)

```bash
./mvnw clean package
java -jar target/payrelay-0.0.1-SNAPSHOT.jar
```

---

## Concurrency & Security Tests (`IdempotencyConcurrencyTest`)

The JUnit 5 suite in `IdempotencyConcurrencyTest` validates encryption, business rules, and race-condition safety.

### How Race-Condition Testing Works
Simply spawning threads in a loop does not guarantee thread collision—Thread 1 may finish before Thread 2 begins. `IdempotencyConcurrencyTest` uses a fixed `ExecutorService` thread pool (`3` threads) synchronized by a **`CountDownLatch(1)`** barrier: all worker threads block at `start.await()` and release at the exact same instant via `start.countDown()` to submit the identical encrypted `MeshPacket` concurrently.

Included tests:
- **`singlePacketDeliveredByThreeBridgesSettlesExactlyOnce`** — Fires 3 simultaneous bridge deliveries of one packet; asserts `1` `SETTLED`, `2` `DUPLICATE_DROPPED`, and that sender/receiver H2 balances change strictly once.
- **`tamperedCiphertextIsRejected`** — Flips a byte in the Base64 ciphertext and asserts `BridgeIngestionService` returns `INVALID` without settling.
- **`selfTransferIsRejected`** — Submits a packet where `senderVpa == receiverVpa` and asserts `INVALID` with unchanged account balance.
- **`encryptDecryptRoundTrip`** — Verifies RSA-OAEP + AES-256-GCM encryption/decryption symmetry across all `PaymentInstruction` fields.

---

## Project Structure

```
UPI_Without_Internet/
├── pom.xml                                        Spring Boot 3.3.5, Java 17, JPA, H2, Thymeleaf
├── mvnw, mvnw.cmd                                 Maven Wrapper
├── docs/images/                                   Dashboard screenshots for README
└── src/
    ├── main/
    │   ├── resources/
    │   │   ├── application.properties             H2 config, port 8080, idempotency & freshness TTLs
    │   │   └── templates/dashboard.html           Dark backend console & mesh simulator UI
    │   └── java/com/demo/upimesh/
    │       ├── UpiMeshApplication.java            Application entry point
    │       ├── config/AppConfig.java              @EnableScheduling for cache TTL eviction
    │       ├── controller/
    │       │   ├── ApiController.java             REST endpoints (/api/bridge/ingest, /api/mesh/*, /api/demo/*)
    │       │   └── DashboardController.java       Serves dashboard at /
    │       ├── crypto/
    │       │   ├── ServerKeyHolder.java           Startup RSA-2048 keypair holder
    │       │   └── HybridCryptoService.java       RSA-OAEP + AES-256-GCM & SHA-256 ciphertext hashing
    │       ├── model/
    │       │   ├── Account.java                   JPA entity with @Version optimistic locking
    │       │   ├── AccountRepository.java         Spring Data JPA repository
    │       │   ├── Transaction.java               Immutable ledger entity (unique index on packetHash)
    │       │   ├── TransactionRepository.java     Spring Data JPA repository
    │       │   ├── MeshPacket.java                Wire envelope (packetId, ttl, createdAt, ciphertext)
    │       │   └── PaymentInstruction.java        Decrypted payload (VPAs, amount, pinHash, nonce, signedAt)
    │       └── service/
    │           ├── BridgeIngestionService.java    Core pipeline: hash -> claim -> decrypt -> freshness -> settle
    │           ├── IdempotencyService.java        Thread-safe ConcurrentHashMap.putIfAbsent deduplication
    │           ├── SettlementService.java         @Transactional debit/credit & ledger persistence
    │           ├── MeshSimulatorService.java      Virtual devices & peer-to-peer gossip simulation
    │           ├── VirtualDevice.java             Simulated mesh node state
    │           └── DemoService.java               Seeds demo accounts & simulates sender encryption
    └── test/java/com/demo/upimesh/
        └── IdempotencyConcurrencyTest.java        Multithreaded race-condition & tamper test suite
```

---

## Production Hardening & Conceptual Limitations

| Prototype Component | Production Equivalent |
|---|---|
| H2 in-memory database | PostgreSQL / MySQL with read replicas & persistent storage |
| `ConcurrentHashMap` idempotency cache | Distributed Redis (`SET <hash> NX EX 86400`) + DB unique constraints |
| Startup-generated RSA keypair | Private key stored in HSM / KMS (AWS KMS, HashiCorp Vault); public key pinned on clients |
| Server-side `DemoService` + `MeshSimulatorService` | Native Android/iOS client running BLE GATT / Wi-Fi Direct gossip |
| Local `SettlementService` ledger | Integration with NPCI / core banking rails & UPI PIN verification |
| Open `/api/bridge/ingest` & `/h2-console` | Mutual TLS (mTLS), signed bridge attestation, rate limiting, H2 console disabled |

**Conceptual Note on Pure Offline Settlement:** Because devices have zero internet connectivity during the transaction, a receiver cannot cryptographically verify the sender's live bank balance offline, and a malicious sender could attempt an offline double-spend across separate locations (the first packet to reach the backend settles; subsequent ones are `REJECTED` for insufficient funds). Production systems such as UPI Lite mitigate this using hardware-backed pre-funded offline wallets.

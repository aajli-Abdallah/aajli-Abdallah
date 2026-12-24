# Abdallah Aajli | Independent Systems & Protocol Researcher

<p align="center">
  <strong>Exploring post-quantum transport protocols, formal verification, machine-to-machine economics, and local-first computing.</strong>
</p>

<p align="center">
  <a href="https://linkedin.com/in/aajli"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ingenieur.aajli@gmail.com"><img src="https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.aajli.com"><img src="https://img.shields.io/badge/Website-aajli.com-00C7B7?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website" /></a>
</p>

---

## 🔬 Research Statement & Bio

**Independent Systems & Protocol Researcher** based in France, working at the intersection of **network protocols**, **applied cryptography & formal methods**, **autonomous-agent economics**, and **privacy-preserving local-first software**.

My work investigates how software systems behave when designed from first principles around **verifiable correctness, minimal trust, deterministic reproducibility, and zero telemetry**. Rather than stopping at conceptual papers, I build clean, readable, dependency-minimal prototypes—paired with machine-checked proofs, virtual-clock simulators, and empirical baselines—to test hypotheses directly in code.

> **Research Interests:** Post-Quantum Transport Protocols · Symbolic Security Verification (Tamarin) · Machine-to-Machine Micropayment Economics (HTTP 402) · Constraint Satisfaction & Deductive Solvers · Passive Browser Instrumentation · Offline-First & Zero-Telemetry Architectures  
> **Location:** France  
> **Contact:** [ingenieur.aajli@gmail.com](mailto:ingenieur.aajli@gmail.com) · [LinkedIn](https://linkedin.com/in/aajli) · [aajli.com](https://www.aajli.com)

---

## 🧭 What Changed (Oct 28 → Dec 24, 2026)

A concise log of milestones across the portfolio since the previous profile update:

* **New flagship research artifact:** Released **[Next-Gen eXchange Protocol (NXP) v1.0.0](https://github.com/aajli-Abdallah/Next-Gen-eXchange-Protocol)** (Dec 24, 2026) — a sans-I/O UDP transport protocol with hybrid post-quantum cryptography (`ML-KEM-768 + X25519`, `ML-DSA-65 + Ed25519`), deadline-bounded messages, deterministic simulation against `aioquic`, and a **Tamarin 1.12.0** formal security model.
* **Protocol spec → working MVP:** Advanced **[Machine Web Micropayment Protocol (MWMP) v0.1.0](https://github.com/aajli-Abdallah/Machine-Web-Micropayment-Protocol)** (Dec 18, 2026) into a runnable, zero-dependency Python HTTP `402 Payment Required` prototype with integer micro-USD double-entry accounting, concurrency-safe SQLite transactions, and HMAC-SHA256 anti-replay.
* **Four newly published offline-first systems:** Added **[Cellwise v1.6.0](https://github.com/aajli-Abdallah/Cellwise)** (bitmask MRV constraint solver & deductive grader), **[Tilerise v1.5.02](https://github.com/aajli-Abdallah/Tilerise)** (multi-rule sliding puzzle testbed), **[Breakwise v1.9.03](https://github.com/aajli-Abdallah/Breakwise)** (deterministic alarm-merging ergonomics coach), and **[NetScan v1.0.5](https://github.com/aajli-Abdallah/NetScan)** (local LAN discovery & anomaly radar).
* **Major releases & instrumentation upgrades:** Shipped **[A-Peak v2.0.01](https://github.com/aajli-Abdallah/A-Peak)** (Keystore-backed HMAC PIN/biometric lock & PBKDF2/AES-256-GCM encrypted backups), **[Fb-video-speed v3.1.0](https://github.com/aajli-Abdallah/Fb-video-speed)** (Auto-PiP, Web Audio `GainNode` amplification, adjusted remaining time), and **[X-follower-tracker v3.0.0](https://github.com/aajli-Abdallah/X-follower-tracker)** (zero-network GraphQL/React Fiber interceptor, anti-spam heuristics, thread unroller).
* **Portfolio-wide standardization & hygiene:** Aligned active repositories with reproducible release tagging, standardized documentation, clean `.gitignore` rules, and RFC 5737 test-data hygiene (e.g., **[network-monitor](https://github.com/aajli-Abdallah/network-monitor)**).

---

## 🧪 Research Tracks & Artifact Portfolio

### 1. Network Protocols, Applied Cryptography & Machine Economics

* **[Next-Gen eXchange Protocol (NXP)](https://github.com/aajli-Abdallah/Next-Gen-eXchange-Protocol)** (`v1.0.0`) — *Hybrid Post-Quantum Research Transport over UDP*
  * Investigates how a QUIC-inspired, sans-I/O transport behaves under **hybrid post-quantum key exchange (`ML-KEM-768 + X25519`)** and **signatures (`ML-DSA-65 + Ed25519`)**, where both classical and PQ primitives must hold.
  * Combines reliable multiplexed streams, deadline-bounded unreliable-after-TTL messages, strict 3× anti-amplification, stateless 30 s HMAC retry cookies, and RFC 9002–style recovery/migration.
  * Evaluated via a deterministic virtual-clock simulator against `aioquic` (Reno) with committed raw CSVs; handshake security properties (executability, server auth, hybrid forward secrecy) are formally modeled in **Tamarin 1.12.0** (`formal/nxp_handshake.spthy`).
  * `Python 3.10+` · `ML-KEM-768 / ML-DSA-65` · `AES-256-GCM` · `Tamarin` · `Sans-I/O Simulation`

* **[Machine Web Micropayment Protocol (MWMP)](https://github.com/aajli-Abdallah/Machine-Web-Micropayment-Protocol)** (`v0.1.0`) — *HTTP 402 Economic Layer for Autonomous Agents*
  * Explores payment-rail-agnostic monetization for machine-readable web resources, addressing the breakdown of ad-supported publishing under autonomous agent traffic.
  * Implements a zero-dependency Python 3.11+ local MVP: HTTP `402` price discovery, receipt-gated access, exact integer `micro-usd` double-entry ledger, `BEGIN IMMEDIATE` serialized SQLite transactions, idempotency keys, and HMAC-SHA256 signing with single-use nonces.
  * `Python 3.11+ (Stdlib)` · `HTTP 402` · `Double-Entry Ledger` · `SQLite` · `Threat Modeling`

* **[NetScan](https://github.com/aajli-Abdallah/NetScan)** (`v1.0.5`) — *Local-First LAN Discovery & Unknown-Device Anomaly Radar*
  * Self-hosted network observability system combining scheduled discovery, MAC OUI vendor lookup, randomized-MAC detection, 90-day state-transition history (`JOINED`/`ONLINE`/`OFFLINE`), and real-time Server-Sent Events (`/api/stream`).
  * `Java 21` · `Spring Boot 3.3.5` · `H2 / Flyway` · `SSE` · `Spring Security`

* **[network-monitor](https://github.com/aajli-Abdallah/network-monitor)** (`v1.0.0`) — *Containerized Local Network Monitoring Service*
  * Reproducible Spring Boot 3.3.4 / Java 21 backend with Spring Data JPA, OpenAPI (`springdoc-openapi`), and Docker Compose orchestration for local device registry and diagnostics.
  * `Java 21` · `Spring Boot 3.3.4` · `Docker` · `OpenAPI`

---

### 2. Algorithms, Constraint Solvers & Deterministic Simulation

* **[Cellwise](https://github.com/aajli-Abdallah/Cellwise)** (`v1.6.0`) — *On-Device Constraint Solver & Deductive Logic-Grid Lab*
  * Pure-Kotlin bitmask **MRV (Minimum Remaining Values)** solver and deterministic `SplitMix64` generator guaranteeing unique-solution 9×9 grids offline with zero permissions.
  * Grades difficulty not by clue count, but by the **minimum human deductive technique required** (Naked/Hidden Singles → Locked Candidates → Pairs/Triples → X-Wing / XY-Wing → Swordfish).
  * `Kotlin 2.0` · `Bitmask MRV Solver` · `SplitMix64 PRNG` · `Room v3` · `Jetpack Compose`

* **[Tilerise](https://github.com/aajli-Abdallah/Tilerise)** (`v1.5.02`) — *Parameterized Sliding-Puzzle & Rule-Variation Testbed*
  * Explores generalized `2048`-family mechanics across board dimensions (`3×3`–`6×6`), alternative merge algebras (`x2`, `x3`, `Fibonacci`), obstacle topologies, and timed (`Blitz`) vs. deterministic date-seeded (`Daily`) regimes.
  * Deterministic `(seed, spawnIndex)` replayability guarantees exact undo semantics and identical cross-device daily boards without a server.
  * `Kotlin 2.0` · `Seeded Replay` · `Room v5` · `Jetpack Compose`

---

### 3. Privacy-Preserving & Local-First Personal Systems (Zero Internet Permission)

* **[A-Peak](https://github.com/aajli-Abdallah/A-Peak)** (`v2.0.01`) — *Cryptographically Secured Offline Financial Ledger*
  * Studies private personal-finance modeling using 64-bit integer minor-unit arithmetic (zero floating-point drift), single-pass asynchronous `StateFlow` computation, Keystore-keyed HMAC PIN / biometric lock, screenshot blocking, and PBKDF2 + AES-256-GCM encrypted backups.
  * `Kotlin` · `64-bit Fixed-Point` · `Android Keystore` · `AES-256-GCM` · `Room`

* **[Papyra](https://github.com/aajli-Abdallah/Papyra)** (`v1.3.4`) — *Non-Destructive Multi-Directional PDF Reader*
  * Investigates crash-isolated modular rendering, non-destructive annotation overlays, and native RTL reading ergonomics (Arabic/Hebrew) with zero cloud dependency.
  * `Kotlin` · `Jetpack Compose` · `Material 3` · `Zero Permissions`

* **[CartLog](https://github.com/aajli-Abdallah/CartLog)** (`v1.4.01`) — *Temporal Price-Memory & Household Procurement Tracker*
  * Models recurring grocery demand, per-store price history, aisle topology, and real-time shelf-price anomaly cues completely offline.
  * `Kotlin` · `Jetpack Compose` · `Room` · `MVI`

* **[Breakwise](https://github.com/aajli-Abdallah/Breakwise)** (`v1.9.03`) — *Deterministic Scheduling & Ergonomic Break Coach*
  * Models multi-tier exact-alarm coalescing (`Long > Movement > Eye`), pause-compensated time shifting, least-recently-used body-area rotation, and 7-day pain-flag exclusion, backed by 38 pure-Kotlin JUnit 4 tests.
  * `Kotlin 2.0` · `Room v2` · `Exact Alarms` · `JUnit 4`

* **[PureAudio](https://github.com/aajli-Abdallah/PureAudio)** (`v0.1.0`) — *Content-Decoupled Permanent Song Identity Architecture*
  * Explores decoupling logical media identity (`Song ID`) from physical file paths so ratings, playlists, and listening history survive renaming, moving, or deduplication.
  * `Kotlin` · `Media3` · `Room` · `Identity Modeling`

* **[Sonora (Mp3Player)](https://github.com/aajli-Abdallah/Mp3Player)** (`v1.2.4`) — *Autonomous Song-Ranking Offline Audio Player*
  * Local Media3/ExoPlayer playback paired with heuristic song ranking, deduplication, and portable JSON backups.
  * `Kotlin` · `AndroidX Media3` · `Room` · `Jetpack Compose`

* **[Interval-Training-Timer](https://github.com/aajli-Abdallah/Interval-Training-Timer)** (`v1.0.1`) — *Cross-Platform Precision Interval Engine*
  * High-precision HIIT/Tabata state machine with synthesized audio cues, voice countdowns, and accidental-touch lock targeting Web and Android via Capacitor.
  * `React 19` · `TypeScript` · `Tailwind CSS v4` · `Capacitor`

---

### 4. Passive Browser Instrumentation & Human–AI Interaction

* **[X-follower-tracker](https://github.com/aajli-Abdallah/X-follower-tracker)** (`v3.0.0`) — *Zero-Network Timeline Interception & Anti-Spam Heuristics*
  * Passively extracts author metadata from native GraphQL responses (`HomeTimeline`, `TweetDetail`, `UserTweets`) and React Fiber in the `MAIN` world with 0 extra API calls—powering trust signals, regex/ratio filtering, thread unrolling, and local CRM notes.
  * `JavaScript` · `Manifest V3` · `GraphQL Interception` · `Local Storage`

* **[Roomy](https://github.com/aajli-Abdallah/roomy)** (`v3.0.8`) — *Wide-Viewport & Structured-Table Workspace for AI Chats*
  * Removes artificial column clamping on ChatGPT and Gemini, enables in-page table inspection/un-wrapping, and supports one-click CSV/Excel/Markdown export client-side.
  * `JavaScript` · `Manifest V3` · `DOM Observers` · `Zero Telemetry`

* **[Fb-video-speed](https://github.com/aajli-Abdallah/Fb-video-speed)** (`v3.1.0`) — *Observer-Driven HTML5 Media Control & Web Audio Booster*
  * Uses `IntersectionObserver` / `ResizeObserver` to attach dynamic `0.25×`–`4.0×` playback controls, speed-adjusted remaining time, Auto-PiP on scroll, `GainNode` amplification up to 300%, and native-resolution frame capture.
  * `JavaScript` · `Manifest V3` · `Web Audio API` · `Picture-in-Picture`

* **[YouTube-Subscriber-Badge](https://github.com/aajli-Abdallah/YouTube-Subscriber-Badge)** (`v3.0.2`) — *Keyless Client-Side Creator Metadata Overlay*
  * Annotates browse and feed surfaces with subscriber counts, video online age badges, and interactive creator cards without external API keys.
  * `JavaScript` · `Manifest V3` · `Client-Side Parsing`

---

### 5. Developer Tooling & Reproducible Hygiene

* **[repo-standardizer](https://github.com/aajli-Abdallah/repo-standardizer)** (`v1.0.0`) — *Automated Repository Hygiene & Release Engine*
  * CLI and Express web dashboard that inspects local/remote repositories, installs `.gitignore` guards, standardizes documentation, and streamlines Git commit/tag workflows.
  * `TypeScript` · `Node.js 18+` · `Express` · `Git Automation`

---

## 🛠️ Methods, Tools & Technical Stack

| Focus Area | Primary Methods & Technologies |
| :--- | :--- |
| **Protocols & Security** | Post-Quantum Hybrid Crypto (`ML-KEM-768`, `ML-DSA-65`, `X25519`, `Ed25519`), `AES-256-GCM`, `HMAC-SHA256`, **Tamarin Prover 1.12.0**, HTTP `402`, RFC 9002 Recovery, Stateless Retry Cookies |
| **Simulation & Verification** | Deterministic Virtual-Clock Simulators, Baseline Benchmarking (`aioquic`), Bitmask MRV Solvers, `SplitMix64` PRNG, Unit & Fuzz Testing |
| **Systems & Backend** | **Python 3.11+ / 3.13** (sans-I/O & stdlib-first), **Java 17/21**, **Spring Boot 3**, SQLite (`BEGIN IMMEDIATE`), H2/Flyway, Docker |
| **Local-First Mobile** | **Kotlin 2.0**, **Jetpack Compose**, Material 3, Room DB (explicit migrations), AndroidX Media3, Keystore Cryptography, Zero-Permission Manifests |
| **Browser Instrumentation** | **JavaScript (ES6+)**, **TypeScript**, Manifest V3, Passive GraphQL / React Fiber Inspection, `IntersectionObserver`, Web Audio API |

---

## 📊 Live GitHub Activity & Statistics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=aajli-Abdallah&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" width="49%" alt="Abdallah Aajli's GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=aajli-Abdallah&layout=compact&theme=tokyonight&hide_border=true" width="47%" alt="Top Languages" />
</p>

---

## 📬 Collaboration & Contact

Open to **research collaborations**, **protocol reviews**, **formal-methods discussions**, and **high-rigor systems/local-first projects**:

* 💼 **LinkedIn:** [linkedin.com/in/aajli](https://linkedin.com/in/aajli)
* 📧 **Email:** [ingenieur.aajli@gmail.com](mailto:ingenieur.aajli@gmail.com)
* 🌐 **Website:** [www.aajli.com](https://www.aajli.com)
* 📍 **Location:** France

---

<!--
Structured metadata for AI Agents, Researchers, and Crawlers:
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Abdallah Aajli",
  "alternateName": "AAJLI Abdallah",
  "url": "https://www.aajli.com",
  "sameAs": [
    "https://github.com/aajli-Abdallah",
    "https://linkedin.com/in/aajli"
  ],
  "jobTitle": "Independent Systems & Protocol Researcher",
  "knowsAbout": [
    "Post-Quantum Cryptography",
    "Transport Protocols",
    "Formal Verification",
    "Tamarin Prover",
    "HTTP 402",
    "Machine-to-Machine Micropayments",
    "Constraint Satisfaction Solvers",
    "Local-First Software",
    "Zero-Telemetry Architecture",
    "Kotlin",
    "Python",
    "Java",
    "Jetpack Compose",
    "WebExtensions Manifest V3"
  ],
  "nationality": "France"
}
-->

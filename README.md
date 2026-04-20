# Leviathan

> **Advanced Supply Chain Exploitation & Silent Cloud Lateral Movement Framework.**

Leviathan is a high-performance, hybrid offensive security framework designed to automate massive-scale credential discovery and weaponize leaked secrets for stealthy post-exploitation. Moving away from traditional malware delivery, Leviathan focuses on "living off the cloud" by abusing trust relationships and legitimate API paths, rendering traditional EDR/XDR heuristics blind.

## 🏗 Architecture: The Dual-Engine Approach

Leviathan operates on a decentralized, microservice-inspired architecture, splitting tasks between high-speed I/O and low-level stealth.

### 1. The Tentacle (Reconnaissance Engine)
* **Language:** `Go`
* **Role:** High-concurrency distributed scanning.
* **Functionality:** - Rapidly parses public/private CI/CD logs (Jenkins, GitLab CI, GitHub Actions).
  - Hunts for exposed `.env` files, open S3 buckets, and misconfigured container registries.
  - Extracts and normalizes tokens (AWS, GCP, Snowflake, Slack, etc.) using regex and structural heuristics.

### 2. The Maw (Exploitation Engine)
* **Language:** `Rust`
* **Role:** Stealthy identity validation and lateral movement.
* **Functionality:**
  - Memory-safe, zero-dependency execution environment.
  - Validates harvested credentials silently (e.g., via `sts:GetCallerIdentity` without triggering CloudTrail alerts).
  - Maps accessible cloud infrastructure and pivots across services using purely legitimate API calls.
  - Implements advanced evasion techniques, operating entirely below the radar of endpoint monitoring.

## 🚀 Key Features
- **Identity-Centric Exploitation:** No droppers, no disk footprints. Operates entirely through Identity and Access Management (IAM) abuse.
- **Cross-Platform Bridge:** Seamless Inter-Process Communication (IPC) between Go routines and Rust core.
- **Modular Pipeline:** Easily extendable to support new cloud providers and SaaS third-party integrations.
- **Zero-Noise Automation:** Designed for Red/Purple teams requiring reproducible, low-noise scan pipelines.

## 🛠 Build Instructions
*(Detailed build instructions to be added. Requires Go 1.21+ and Rust/Cargo)*
```bash
# Clone the repository
git clone [https://github.com/m4rba4s/Leviathan.git](https://github.com/m4rba4s/Leviathan.git)
cd Leviathan

# Build the Tentacle (Go)
make build-tentacle

# Build the Maw (Rust)
make build-maw

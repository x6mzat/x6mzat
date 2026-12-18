<div align="center">

<img src="https://img.shields.io/badge/-x6mzat-000000?style=for-the-badge&logo=github&logoColor=FF6600&labelColor=000000" alt="x6mzat" />

# Hamzat Hudulov

<img src="https://img.shields.io/badge/Information%20Security-AzTU-FF6600?style=for-the-badge&labelColor=000000" alt="Information Security, AzTU" />
<img src="https://img.shields.io/badge/Focus-Offensive%20%26%20Defensive%20Security-FF6600?style=for-the-badge&labelColor=000000" alt="Offensive and defensive security" />
<img src="https://img.shields.io/badge/Based%20in-Baku%2C%20Azerbaijan-FF6600?style=for-the-badge&labelColor=000000" alt="Baku, Azerbaijan" />

</div>

---

### 🧠 About

Information Security student at AzTU. I started as a Python developer and moved into security engineering, building tools I would actually use myself: scanners, passive analyzers, detectors, and hardened launchers.

- **Offensive side:** network reconnaissance and fingerprinting (`rmap`, `quietprint`).
- **Defensive side:** wireless intrusion detection, supply-chain scanning, and browser isolation (`notEvilWifianymore`, `RCheck`, `privacyFox`).
- **How I work:** every project ships with tests, CI, a documented threat model or limitations section, and an authorized-use notice. All testing happens on my own lab systems or on targets that explicitly allow it.

---

### 🚀 Featured Projects

#### Offensive & recon

| Project | What it does | Stack |
|---|---|---|
| **[rmap](https://github.com/x6mzat/rmap)** | Fast async TCP/UDP port scanner with CIDR and IPv4/IPv6 targets, host discovery, service detection from TOML + regex signatures, adaptive concurrency and JSON output. Published on crates.io as `rmap-scanner`; reproducible benchmarks against nmap, fuzz targets and CI included. | `Rust` `tokio` |
| **[quietprint](https://github.com/x6mzat/quietprint)** | Purely passive TCP/IP OS fingerprinting. Reads SYN and SYN+ACK packets from pcap/pcapng files or live capture, matches them against versioned TOML signatures and ranks OS candidates with per-field evidence. Never sends a packet. | `Rust` `libpcap` |

#### Defensive & privacy

| Project | What it does | Stack |
|---|---|---|
| **[notEvilWifianymore](https://github.com/x6mzat/notEvilWifianymore)** | Strictly passive 802.11 wireless intrusion detection. Learns a baseline of your own access points, then detects evil twins, KARMA/MANA, beacon floods and deauth abuse with 13 rules. Includes trust scoring, SQLite alert history, an HTML dashboard, SIEM-style export and an optional seccomp sandbox. | `C++17` `libpcap` `nl80211` |
| **[RCheck](https://github.com/x6mzat/rcheck)** | Static dependency and vulnerability scanner for Python and npm. Builds the dependency graph from lockfiles, checks exact versions against OSV.dev, and reports in terminal, JSON, HTML and SARIF. Never executes scanned code; incomplete scans are never reported as clean. | `Rust` |
| **[privacyFox](https://github.com/x6mzat/privacyfox)** | Privacy-focused Firefox launcher for Linux. Runs Firefox in an isolated network namespace with a default-drop nftables kill switch, DNS and IPv6 leak protection, an ephemeral tmpfs profile and fail-closed exit-IP verification. | `Python` `PyQt6` `nftables` |

---

### 🛠️ Tech Stack

<div align="center">

<img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=FF6600" alt="Rust" />
<img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=FF6600" alt="Python" />
<img src="https://img.shields.io/badge/C++-000000?style=for-the-badge&logo=cplusplus&logoColor=FF6600" alt="C++" />
<img src="https://img.shields.io/badge/Bash-000000?style=for-the-badge&logo=gnubash&logoColor=FF6600" alt="Bash" />
<img src="https://img.shields.io/badge/Linux-000000?style=for-the-badge&logo=linux&logoColor=FF6600" alt="Linux" />
<img src="https://img.shields.io/badge/Arch%20Linux-000000?style=for-the-badge&logo=archlinux&logoColor=FF6600" alt="Arch Linux" />
<img src="https://img.shields.io/badge/Kali%20Linux-000000?style=for-the-badge&logo=kalilinux&logoColor=FF6600" alt="Kali Linux" />
<img src="https://img.shields.io/badge/GitHub%20Actions-000000?style=for-the-badge&logo=githubactions&logoColor=FF6600" alt="GitHub Actions" />

</div>

**Areas:** network scanning and passive fingerprinting · 802.11 monitoring · packet capture (libpcap) · Linux networking (netns, nftables, nl80211) · seccomp sandboxing · supply-chain and dependency security · fuzzing, property tests and CI

---

### 🎯 Currently

- Polishing the READMEs, tests and CI of every featured repo.
- Building more original defensive tooling in C++ and Rust.
- Researching AI-agent security in an isolated lab.

---

### 📫 Contact

<!-- Add your links here, for example:
[LinkedIn](https://www.linkedin.com/in/your-handle) · [Email](mailto:you@example.com)
-->

<div align="center">

<a href="https://discord.gg/994">
  <img src="https://img.shields.io/badge/Discord-Join-FF6600?style=for-the-badge&logo=discord&logoColor=000000&labelColor=000000" alt="Discord" />
</a>

</div>

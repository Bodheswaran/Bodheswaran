<div align="center">

# Hi, I'm Bodheswaran S 👋

### Cybersecurity Engineer · SOC/NOC Operations · Go & Python Security Tooling

Building practical security tools with a focus on **fail-closed design**, **offline workflows**, and **clear, auditable results**.

[![Email](https://img.shields.io/badge/Email-bodheswarans%40gmail.com-1769aa?style=flat-square&logo=gmail&logoColor=white)](mailto:bodheswarans@gmail.com)
[![Location](https://img.shields.io/badge/Location-Tamil%20Nadu%2C%20India-16836b?style=flat-square)](#about-me)

</div>

## About me

I studied Cyber Security at Mahendra Engineering College (2022–2026). I work across security automation, L1 SOC/NOC monitoring, Content Disarm & Reconstruction (CDR), vulnerability assessment, and Go & Python tooling. I enjoy taking a security idea from design through implementation, testing, and documentation.

- 🎓 **B.E. Cyber Security** · CGPA **8.65/10**
- 🏅 **ISC2 Certified in Cybersecurity (CC)**
- 📄 **Patent holder (2025)** · cross-domain software and scholarly artifact verification
- 📍 Vridhachalam, Tamil Nadu, India
- 📫 [bodheswarans@gmail.com](mailto:bodheswarans@gmail.com) · [bodheswarans@outlook.com](mailto:bodheswarans@outlook.com)

## Featured projects

### 🛰️ [ShiftWatch SOC/NOC](https://github.com/Bodheswaran/shiftwatch-soc-noc)
**Zero-dependency Python 3 L1 SOC/NOC triage, port-drift, and shift-handover console** for Windows 11 and Kali Linux.

- Combines Ping/DNS/TCP port-state probes (`OPEN`, `CLOSED / TCP RST`, `FILTERED / Timed Out`) with Windows Security Event ID `4625` and Linux `journalctl` SSH brute-force checks.
- Tracks unauthorized port drift against approved UTC maintenance windows with SHA-256 config tamper detection and deterministic UTC incident correlation (separating observed evidence from unknowns and never reporting failed log collection as "all clear").
- Generates 8-hour shift handover digests and SHA-256-verified compliance evidence mapped to MITRE ATT&CK (`T1110`, `T1046`), ISO 27001:2022, and SOC 2.
- **Built with:** Python 3 (stdlib only) · Windows Event Logs · Linux `journalctl` · SHA-256 · `unittest`
- **Project:** [Source code, architecture, and live lab screenshots](https://github.com/Bodheswaran/shiftwatch-soc-noc)

### 🔑 [KeyLine6](https://github.com/Bodheswaran/keyline6)
**Pure-Go (`CGO_ENABLED=0`), zero-TUN userspace `200::/7` IPv6 terminal messenger** with hybrid post-quantum encryption for Windows and Linux.

- Runs an embedded `yggdrasil-go` userspace `net.PacketConn` overlay with Ed25519 key-derived `200::/7` addresses—verified live between Windows 11 and Kali Linux with zero OS TUN/TAP drivers or host routing table edits.
- Secures traffic with `Noise_IK + ML-KEM-768` (FIPS 203) hybrid post-quantum handshakes, coarse bucket padding (`256 B / 1 KB / 4 KB`), TAI64N replay checks, RAM-only chat history, and an HKDF-AEAD encrypted offline outbox.
- Ships a clickable `tcell/v2` CMD terminal UI alongside a build-locked enterprise binary (`-tags orgonly`) and offline `keyline6-admin` enforcing 4 role-scoped topologies (`direct`, `broadcast`, `report`, `team`) via signed policies.
- **Built with:** Go (`CGO_ENABLED=0`) · `yggdrasil-go` · `Noise_IK` · `ML-KEM-768` · `tcell/v2`
- **Project:** [Source code, LAN/relay architecture diagrams, audit report, and live verification](https://github.com/Bodheswaran/keyline6)

### 🛡️ [TrustLens](https://github.com/Bodheswaran/trustlens)
**Offline, read-only endpoint security inspection and investigation workstation** for Windows 10/11, with explicit unsupported-platform reporting.

- Inspects files, documents, folders, and local endpoint signals with deterministic rules; results distinguish findings from checks that were not performed.
- Adds cases, timelines, bounded relationship graphs, SBOM analysis, offline signed CVE packs, and technical compliance evidence mapping.
- Keeps parsing in isolated worker processes and presents findings in a plain-language interface with optional technical details.
- **Built with:** Python · FastAPI · YARA-X · SQLite · vanilla HTML/CSS/JavaScript
- **Project:** [Source code, screenshots, architecture, and setup guide](https://github.com/Bodheswaran/trustlens)

### 🔐 [Air-Gap Gate](https://github.com/Bodheswaran/Air-Gap-Gate)
**Offline fail-closed CDR and signing gateway** for Windows and Linux.

- Uses signed administrator policies, YARA and file-signature checks, and time-bounded subprocess isolation.
- Sanitizes supported files and produces Ed25519 detached signatures with JSON audit receipts.
- Designed to send failures and timeouts to a controlled quarantine path.
- **Built with:** Python · YARA · Ed25519 · CDR · pytest

### ⚙️ Cryptorix · Cyber Script Engine
**Modular Python engine** for security and automation scripts, with a focus on parsing and running specialized tasks.

- **Recognition:** CCICS 2025 Best Paper Award; published in *IJIRCCE*, Vol. 13, Issue 4 (April 2025).
- **Built with:** Python · scripting engines

### 🧹 Automated Malicious Code Remover
Python-based source analysis project for identifying suspicious code patterns in third-party files and automating removal workflows.

- **Built with:** Python · static analysis · signature detection

### 🕸️ System Core and Mesh Analyser
System and network analysis project for examining mesh topology, communication paths, and infrastructure health.

- **Built with:** Python · network metrics · system architecture

## Skills

| Security | Engineering | Methods |
| --- | --- | --- |
| L1 SOC/NOC triage & log analysis (Event 4625, SSH, tshark) | Go (`CGO_ENABLED=0` static binaries) & Python tooling | MITRE ATT&CK, ISO 27001:2022 & SOC 2 evidence mapping |
| Post-quantum & Noise protocol messaging | Automation and scripting | Secure software lifecycle |
| Content Disarm & Reconstruction (CDR) | pytest | DPDPA awareness |
| Threat detection and vulnerability assessment | UiPath RPA | Technical analysis and documentation |
| Network defense, digital forensics & fail-closed design | Cross-platform terminal & security tooling | Deterministic auditing & reproducible builds |

## Certifications and learning

- **ISC2:** Certified in Cybersecurity (CC)
- **Cisco:** Ethical Hacker
- **EC-Council:** Ethical Hacking Essentials (EHE), Network Defense Essentials (NDE), Digital Forensics Essentials (DFE)
- **Microsoft:** Azure AI Fundamentals
- **UiPath:** Automation Skills (RPA Engineering)
- **Open University:** Cyber Security Major Activity Practices and Network Security
- **Additional study:** Digital Personal Data Protection Act (DPDPA)

## Experience

- **Redyonx** — Cybersecurity Engineering Intern
- **Clifford Chance** — Global Cybersecurity Internship
- **Salesforce** — Virtual Internship

## Education

**Mahendra Engineering College** · Namakkal, Tamil Nadu  \
B.E. in Cyber Security · 2022–2026 · CGPA 8.65/10

## Recognition and intellectual property

**Cross-Domain Software & Scholarly Artifact Verification Architecture** · Patent (2025)  
Co-authored a cryptographic verification architecture for software builds and scholarly documents. Related work was presented at CCICS 2025 and received the Best Paper Award.

---

<div align="center">

*Open to opportunities in cybersecurity engineering, L1 SOC/NOC analysis, vulnerability assessment, penetration testing, and security automation.*

</div>

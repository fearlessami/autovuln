# AutoVuln — AI-Assisted Vulnerability Scanner

**Final-Year Project (S26-020-D)** · Cyber Security · NUCES Islamabad
**Team:** Abdul Sami (22i-2358), Abdullah Najif (22i-1583), Zeeshan Qaisar (22i-1773)
**Supervisor:** Dr. Subhan Ullah

AutoVuln is an integrated vulnerability-assessment pipeline for small and medium networks. It scans a network, maps discovered services to known CVEs, uses machine learning to prioritise the risks that matter, raises alerts, audits findings against security policy frameworks, and explains mitigations through a chatbot grounded in its own reports.

> Not just a scanner — an end-to-end assessment pipeline: **scan → CVE mapping → AI risk ranking → alerts + GRC → dashboard, PDF reports and mitigation chat.**

## Architecture

Two cooperating systems joined by a bridge:

- **Type1 (Module 1 Scanner)** — React UI + Flask API: Nmap host/port/service discovery with version banners, optional evasion probes (ACK/FIN/XMAS/NULL/fragment/decoy/timing) and SSH/WinRM host agents.
- **AutoVuln Core (Modules 2–6 + GRC)** — React dashboard + FastAPI backend: vulnerability analysis, ML ranking, alerting, policy auditing, reporting and chat.
- **Module 1 Bridge** — converts scanner output into the core schema and syncs findings into the pipeline.

## Modules

| Module | What it does |
|---|---|
| 1 · Network Scanning | Nmap discovery, service/version banners, evasion options, host-agent inventory |
| 2 · Vulnerability Analysis | Banner → CPE inference → CVE mapping via offline feed or NVD API, persisted to SQLite |
| 3 · AI Risk Ranking | Random Forest contextual severity + Isolation Forest anomaly detection → explainable 0–100 risk score |
| 4 · Dashboard & Reports | React dashboard, JSON/TXT/PDF reports |
| 5 · Alerting | HIGH/CRITICAL alerts to console, file log and optional SMTP email |
| Policy / GRC | ISO 27001, NIST SP 800-53 and PCI-DSS rule packs mapped to findings |
| 6 · Mitigation Chatbot | RAG over the latest analysis/GRC reports (Gemini when configured, local fallback otherwise) |

## Verified results (lab evaluation)

- Lab subnet scan: **3 hosts, 39 services, 38 vulnerability mappings, 20 unique CVEs** (11 critical, 17 high, 10 medium)
- Random Forest severity model: **~94.8% accuracy / weighted F1 ≈ 0.948** on lab data
- Formal FYP test suite: **6/6 PASS**, including a DVWA/Metasploitable-style benchmark
- Built-in verification audit: 8 consistency checks (host/service parity, CPE coverage, ground-truth CVEs, policy packs) with real PASS/FAIL reporting

## Design principles

- **Honest findings:** no CVE claim without version evidence; version-less services are not over-claimed
- **Reproducible evaluation:** offline CVE feed for demos, live NVD when needed
- **Prioritisation over noise:** ML ranks what an admin should fix first, reducing alert fatigue
- **Decision support, not theatre:** GRC output maps findings to controls for remediation framing

## Tech stack

Python · FastAPI · Flask · React + Vite + Tailwind · SQLite · scikit-learn · Nmap · ReportLab · WebSockets

## Status

Modules 1–6 plus Policy/GRC are integrated and runnable end to end. Source code lives in the team's private development repository during evaluation; this page documents the system, architecture and verified results.

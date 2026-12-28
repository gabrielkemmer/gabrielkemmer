# Gabriel Kemmer

**Principal Systems Performance & Kernel Security Architect · Founder & CTO at [You Secure](https://yousecure.io)**

- Extreme Linux performance optimization, low-latency bare-metal KVM/NVMe clusters & IX.br networking (`~6.6ms` SP)
- Deterministic kernel-level cybersecurity (`eBPF/XDP` nanosecond exploit mitigation — [You Secure Shield](https://yousecure.io/you-secure-shield))
- Passwordless cryptographic research (Springer Nature / UNICAMP) · Former Brazilian Marine Corps (Electronic Warfare) · École 42 (Porto & Rio)

Website: [gabrielkemmer.com](https://gabrielkemmer.com) · Author & Benchmarks: [yousecure.io/autor/gabriel-kemmer](https://yousecure.io/autor/gabriel-kemmer) · 📍 Porto, Portugal · 𝕏 [@Gabriel_kemmer9](https://x.com/Gabriel_kemmer9) · 💼 [LinkedIn](https://www.linkedin.com/in/gabriel-kemmer-6b818696/)

### Featured Research & Scientific Publications (ORCID: [0009-0005-1701-2985](https://orcid.org/0009-0005-1701-2985))
- **You Secure Shield (2026, 18-Page Springer LNCS Technical Paper):** *You Secure Shield: A Deterministic eBPF and XDP Kernel-Level Architecture for Zero-Restart Exploit Containment and Credential Protection in Multi-Tenant Linux Clouds* (34 ns/pkt XDP, +41.2 ns `openat()`, 1.174 ms HTTP vs. 2.602 ms L7 WAF proxy, 8.20 MB fixed BPF RAM, Ed25519 Zero-Restart, Zero-Code-Change Phantom Token Broker). [DOI: 10.5281/zenodo.25700825](https://doi.org/10.5281/zenodo.25700825) | [Download PDF](https://yousecure.io/static/papers/YouSecure_Shield_Deterministic_eBPF_XDP_2026.pdf) | [Technical Overview](https://yousecure.io/blog/you-secure-shield-defesa-deterministica-kernel-linux-ebpf-xdp)
- **Springer Nature / FEEC-UNICAMP (BTSym'24, 2024):** *You Secure: Passwordless Authentication* (Iano, Y., Lima, L., Kemmer, G.). [Download PDF](https://lcv.fee.unicamp.br/wp-content/images/BTSym24_Brasil/papers/BTSym2024_053.pdf)

---

### Engineering Philosophy

I design, harden, and operate mission-critical systems from bare-metal hypervisors to autonomous AI workflows. My background combines **Marine Corps operational discipline**, systems programming at **42 Porto**, executive business strategy at **BBI (Chicago)**, and published academic research (**Unicamp / Springer Nature**) on biometric and facial authentication.

- **Infrastructure over abstraction:** Eliminating cloud egress taxes and unpredictable latency by running custom KVM/Libvirt hypervisor clusters, NVMe storage pools, and automated Bind9/WireGuard mesh networks.
- **Security by design:** Hardware-backed passwordless authentication (FIDO2/WebAuthn), non-custodial ERC-4337 account abstraction, step-up cryptographic authorization, and deterministic static analysis.
- **Production AI without the wrapper tax:** Replacing fragile prompt-only wrappers with deterministic tool guards, persistent learned memory, hybrid retrieval, and native Model Context Protocol (MCP) / Generative Engine Optimization (`llms.txt` + JSON-LD `@graph`) architectures.

---

### Core Production Systems & Architectures

| System Domain | Architectural Scope | Key Stack & Protocols |
| :--- | :--- | :--- |
| **Bare-Metal Cloud & VPN Infrastructure** ([YouSecure](https://yousecure.io)) | Multi-node KVM/Libvirt hypervisor orchestration, browser-native WebSocket root shells (`xterm.js`), automated OS re-imaging (Ubuntu 20.04/22.04/24.04), automated Bind9 DNS provisioning, and zero-log multi-region WireGuard VPN. | `Python` `C` `KVM/Libvirt` `WireGuard` `Bind9` `WebSockets` `Flutter` |
| **Non-Custodial Web3 Corporate Banking** ([New Money](https://newmoneybank.com)) | Corporate treasury combining ERC-4337 smart accounts, FIDO2/WebAuthn Passkey step-up authentication, automated instant PIX/USDT settlement, tokenized real-world assets (`PAXG`/`USDY`), programmable escrow, and collateralized credit. | `Python` `ERC-4337` `FIDO2/WebAuthn` `Passkeys` `Smart Contracts` `Nginx` |
| **Autonomous Multi-Agent Operations & GEO** (**Khron X**) | Autonomous AI COO with persistent learned memory, pre-flight tool verification loops, multi-channel WhatsApp/Telegram execution, and Generative Engine Optimization (`llms.txt`, `Schema.org @graph`) for LLM citation dominance. | `Vertex AI` `Gemini 2.5 Pro` `MCP` `ADK` `MongoDB` `SQLite` |
| **Vertical SaaS, POS Hardware & Multi-Portal ERPs** | High-throughput multi-tenant ERPs featuring native **Stone Smart POS** deep-link payment/printing SDKs, Bluetooth BLE thermal label printing (`NIIMBOT` / `ZPL` / `ESC-POS`), and real-time OAuth2/OIDC syndication across major marketplaces (`iFood`, `99Food`, `OLX`, `Webmotors`, `Mercado Livre`). | `Python` `Flutter` `Dart` `Cloud Run` `OAuth2/OIDC` `BLE` `MongoDB` |

---

### Open-Source & Reference Architectures

- 🔍 **[`yousecure-scan`](https://github.com/gabrielkemmer/yousecure-scan)** — Fast, deterministic pattern-based security scanner for codebases and live endpoints with optional LLM-assisted vulnerability triage.
- 🔐 **[`fido2-erc4337-corporate-treasury-reference`](https://github.com/gabrielkemmer/fido2-erc4337-corporate-treasury-reference)** — Architectural blueprint & reference implementation for non-custodial corporate banking with FIDO2/WebAuthn Passkeys, step-up authorization, and instant fiat-to-stablecoin settlement.
- 🤖 **[`autonomous-multi-agent-coo-architecture`](https://github.com/gabrielkemmer/autonomous-multi-agent-coo-architecture)** — Production patterns for deterministic AI agents: persistent learned memory, pre-flight tool verification guards, and Generative Engine Optimization (`llms.txt`).
- 🛡️ **[`tailscale-wireguard-vps-setup`](https://github.com/gabrielkemmer/tailscale-wireguard-vps-setup)** — Zero-trust WireGuard & Tailscale mesh networking for multi-node Linux hypervisors and private database pools.
- 📊 **[`prometheus-grafana-vps-monitoring`](https://github.com/gabrielkemmer/prometheus-grafana-vps-monitoring)** — Production observability stack for bare-metal KVM hosts and high-density VPS clusters.
- 🧠 **[`self-hosted-llm-langchain-vps`](https://github.com/gabrielkemmer/self-hosted-llm-langchain-vps)** — Self-hosted LLM inference and low-latency agent routing on dedicated Linux infrastructure.

---

### Credentials & Highlights

- 🎖️ **Marine Corps Veteran** — 10+ years leading high-reliability operations under pressure.
- 🧬 **Published Researcher (Unicamp & Springer Nature)** — Co-authored research on biometric and facial ID authentication.
- 🏆 **Top-10 International Security Competitor** — Placed 9th in an international hacking championship.
- 🎓 **42 Porto** (Systems Programming in C & Unix) · **BBI Chicago** (MBA) · **Google Cloud Certified** (*Build Collaborative Multi-Agent Systems with ADK & MCP*).

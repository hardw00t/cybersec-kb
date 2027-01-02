# cybersec-kb

A curated knowledge base of cybersecurity, offensive security, defense, and AI security repositories.

> **CVEs:** see [cves.md](cves.md) for a running table of high-signal CVEs (actively exploited / CISA KEV, public PoCs, and standout exploit write-ups).

## Contents

- [AI Security & Agentic Tooling](#ai-security--agentic-tooling)
- [Offensive Security & Exploitation](#offensive-security--exploitation)
- [Detection, Defense & Hardening](#detection-defense--hardening)
- [Reverse Engineering & Hardware / RF](#reverse-engineering--hardware--rf)
- [Threat Intel & IOCs](#threat-intel--iocs)
- [Workshops & Learning](#workshops--learning)
- [CVEs](cves.md)

## AI Security & Agentic Tooling

- [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) — Autonomous hacking agent for red-team engagements, built on LangChain/LangGraph with runtime scope controls. _(Added 2026-12-17)_
- [Exploit-Garbage/Plumb](https://github.com/Exploit-Garbage/Plumb) — Autonomous multi-agent 0-day vulnerability research system for closed-source, self-hosted software, with live RCE verification and full reasoning traces. _(Added 2026-12-17)_
- [R3DRUN3/loop](https://github.com/R3DRUN3/loop) — Kubernetes-native agentic offensive security framework. _(Added 2026-12-17)_
- [nullthrix/AgentsAllTheThings](https://github.com/nullthrix/AgentsAllTheThings) — AI-assisted bug bounty agent kit for OpenCode with a persistent knowledge system, prompts, MCP configuration and skills. _(Added 2026-12-18)_
- [harpelabs/triage-skill](https://github.com/harpelabs/triage-skill) — Proof-first triage skill for red team, pentest and bug bounty reports: every claim is marked PROVEN, DISPROVEN or UNPROVEN and backed by an artifact. _(Added 2026-12-18)_
- [JoasASantos/artex-arsenal-kit](https://github.com/JoasASantos/artex-arsenal-kit) — Upgrade kit for the ARTEX offensive agent framework: skills, custom tools, MCP presets, hardening rules and stealth profiles. _(Added 2026-12-19)_
- [Limbo0x01/osm](https://github.com/Limbo0x01/osm) — Terminal AI agent for bug bounty, pentesting and CTF work, written in Go: sandboxed commands, any local or API model, and findings checked against real command output. _(Added 2026-12-22)_
- [Gabson0x/offsec-browser](https://github.com/Gabson0x/offsec-browser) — Chrome/Chromium MCP server that lets an AI agent drive a real browser for runtime proof-of-concept testing: request tampering, cookie control, request replay and XSS reflection probes. _(Added 2026-12-22)_
- [Tbench-AI/redbox](https://github.com/Tbench-AI/redbox) — MCP security firewall and tool-definition lockfile (redbox.lock) for coding agents, with a SARIF scanner and an 8-vector sandbox red-team benchmark. _(Added 2026-12-22)_
- [specular-org/Specular](https://github.com/specular-org/Specular) — Agentic bug-finding tool that scales TLA+ formal specifications to uncover deep bugs in systems code (arXiv:2607.25333), with recent IronTLA support. _(Added 2026-12-23)_
- [AgentFlick/agentflick](https://github.com/AgentFlick/agentflick) — Network shield (Relay, Gate, Sensor) for AI agents that limits prompt-injection data exfiltration at the TLS-header/traffic layer without decrypting TLS by default. _(Added 2026-12-24)_
- [abdelrahmanwesamgad/agentaudit](https://github.com/abdelrahmanwesamgad/agentaudit) — Read-only, zero-dependency Rust scanner that audits cloned repositories for hidden auto-run tasks, hooks, risky MCP servers, agent permissions, and exposed keys before opening them in an IDE or coding agent. _(Added 2026-12-25)_
- [pydantic/monty](https://github.com/pydantic/monty) — Rust-based secure Python sandbox for AI-generated code with no filesystem, environment, or network access and sub-millisecond pool startup. _(Added 2026-12-26)_
- [skillshield-hq/skillshield](https://github.com/skillshield-hq/skillshield) — Local-first security scanner for AI agent skills and MCP tool listings that flags prompt-injection, data-exfiltration, and malicious-payload patterns before installation. _(Added 2026-12-26)_
- [S3096/tricut](https://github.com/S3096/tricut) — Single-binary Go auditor and runtime firewall that detects secret leaks and hijacked tool calls in AI coding agents and MCP servers. _(Added 2026-12-27)_
- [0xkernveil/BloodTriage](https://github.com/0xkernveil/BloodTriage) — Preflight scanner that inspects AI model packages (Hugging Face, Ollama, GGUF, Safetensors) and release binaries before you pull or run them. _(Added 2026-12-27)_
- [ahmtbrt07/chrome-uaf-hunter](https://github.com/ahmtbrt07/chrome-uaf-hunter) — AI-driven five-layer pipeline (CVE pattern analysis, static scanning, fuzzing, ASan validation) for hunting use-after-free bugs in Chromium. _(Added 2026-12-27)_
- [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) — Cisco AI Defense scanner for AI agent skills that checks for hidden instructions, prompt injection, data exfiltration and malicious code patterns before install. _(Added 2026-12-28)_
- [NVIDIA/garak](https://github.com/NVIDIA/garak) — LLM vulnerability scanner with probes for prompt injection, jailbreaks, data leakage and more. _(Added 2026-12-29)_
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) — Cloudflare's coding-agent skill for multi-phase security audits (threat model, attack paths, sandboxed double verification) with machine-readable findings. _(Added 2026-12-30)_
- [ProjectDMX/BigRabbit](https://github.com/ProjectDMX/BigRabbit) — Local multi-agent inference engine for consumer GPUs with built-in white-box safety monitoring that pauses flagged tool calls (e.g., prompt-injected actions) for approval. _(Added 2026-12-31)_

## Offensive Security & Exploitation

- [DiabeloDev/BypassFuzzer-Burp](https://github.com/DiabeloDev/BypassFuzzer-Burp) — Burp Suite extension and CLI that fuzzes 401/403 bypasses, IDOR/BOLA and URL validation issues. _(Added 2026-12-17)_
- [mzguardit/Reqon](https://github.com/mzguardit/Reqon) — HTTP/HTTPS intercepting proxy, vulnerability scanner and local agentic security suite for Windows and Linux, in the style of Burp Suite. _(Added 2026-12-18)_
- [jonrazta89/1Root-S26](https://github.com/jonrazta89/1Root-S26) — Samsung Galaxy rooting app bundling two exploit paths, CVE-2026-98260 and CVE-2026-99491, with per-firmware profiles. _(Added 2026-12-19)_
- [x86byte/HostFall](https://github.com/x86byte/HostFall) — Public guest-to-host VM escape PoC against stock QEMU 10.2.1 on Ubuntu 26.04.1, chaining CVE-2026-18204, CVE-2026-144214 and a virtio-gpu reset use-after-free. _(Added 2026-12-20)_
- [MaherAzzouzi/apple-altitude-0](https://github.com/MaherAzzouzi/apple-altitude-0) — macOS local privilege escalation exploit for CVE-2026-112445, a permissions issue fixed in macOS Golden Gate 27.2, Sequoia 15.8.4 and Tahoe 26.7.4. _(Added 2026-12-21)_
- [openhackai/OpenHack](https://github.com/openhackai/OpenHack) — Local AI pentest harness that reviews source code and pentests authorized web apps in a Docker sandbox, with a second agent verifying each finding. _(Added 2026-12-22)_
- [AlexLinov/RCG-Relay](https://github.com/AlexLinov/RCG-Relay) — Standalone Beacon Object File (BOF) that relays NTLMv2 authentication from Remote Credential Guard sessions through TSSSP/RDPEAR to an HTTP relay listener. _(Added 2026-12-24)_
- [acheong08/CVE-2026-114015](https://github.com/acheong08/CVE-2026-114015) — Go MITM PoC for Apple's BoringSSL leaf-certificate validation bypass (CVE-2026-114015). _(Added 2026-12-24)_
- [acheong08/vllm-rce](https://github.com/acheong08/vllm-rce) — Zero-day RCE PoC targeting vLLM v0.35.0 (`vllm-openai-cpu`) via a silently patched upstream FFmpeg 9.0.2 vulnerability still shipped in the OpenCV wheel. _(Added 2026-12-26)_
- [Andrew-dll/galberik-userland-2.0](https://github.com/Andrew-dll/galberik-userland-2.0) — PS5 firmware 13.60–14.42 WebKit userland exploit (UAF to clean-return ROP PoC). _(Added 2026-12-26)_
- [3j27/sl0pra1n](https://github.com/3j27/sl0pra1n) — iOS 27.0 Safari exploit chain PoC (WebKit UAF to fakeobj/addrof, arbitrary read/write and native calls) with a detailed research write-up. _(Added 2026-12-27)_
- [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) — AI web app/API pentester that reads source, attacks the running app and reports only findings proven with a working exploit. _(Added 2026-12-29)_
- [Keller-EC/HyperVHound](https://github.com/Keller-EC/HyperVHound) — Read-only BloodHound collector for Hyper-V that maps who controls the hosts running domain controllers, exposing DC-takeover paths that standard AD collection misses. _(Added 2026-12-30)_
- [oz9un/CVE-2026-136270](https://github.com/oz9un/CVE-2026-136270) — Local root exploit kit for the glibc OUTPUT_CHARSET / UTF-7 gettext bug (GLIBC-SA-2026-0033), tested across 16 x86_64 distro profiles. _(Added 2026-12-31)_
- [mikedesu/berserker](https://github.com/mikedesu/berserker) — Rust, provider-agnostic autonomous agent harness for authorized bug-bounty hunting and security testing with local or cloud LLMs, built for long unattended runs with redaction and safety gates. _(Added 2027-01-02)_

## Detection, Defense & Hardening

- [Nextron-Labs/LASR](https://github.com/Nextron-Labs/LASR) — Layered Attack Surface Reduction, an application of "defensive minimalism" for reducing attack surface. _(Added 2026-12-18)_
- [Opsek/osk-device-hardening](https://github.com/Opsek/osk-device-hardening) — Open-source app that scans and hardens security settings on macOS, Linux and Windows devices. _(Added 2026-12-18)_
- [kamalyes/ransom-guard](https://github.com/kamalyes/ransom-guard) — Lightweight ransomware detection and response (EDR) for Windows and macOS, written in Rust: process, network and file monitoring, honeypot bait files and MalwareBazaar hash checks. _(Added 2026-12-20)_
- [ferlosec/haveibeenartexed](https://github.com/ferlosec/haveibeenartexed) — Read-only triage tool that checks indicators, web server logs and IIS hosts for ARTEX agentic-intrusion traces, merging attributed public IOC feeds into one scored verdict. _(Added 2026-12-21)_
- [skyhook-io/redact](https://github.com/skyhook-io/redact) — Go library and CLI that redacts passwords, API keys and tokens from logs, JSON and Kubernetes YAML before they reach an AI agent or a ticket. _(Added 2026-12-22)_
- [peakoss/tenken](https://github.com/peakoss/tenken) — Security and architecture linter for Go, aimed at Laravel Go apps, that runs as a test and flags missing authorization, mass assignment, exposed secrets and weak cryptography. _(Added 2026-12-22)_
- [Revengesuzuki/rsGuard](https://github.com/Revengesuzuki/rsGuard) — Finds and hides malware posted as fake "fixes" in GitHub issues, PRs and discussions (fake PowerShell commands, password-protected archives, phishing and prompt injection) via GitHub Action, browser extension or CLI without external AI keys. _(Added 2026-12-23)_
- [Alameen1433/canary-lite](https://github.com/Alameen1433/canary-lite) — Minimal self-hosted canary token server written in Rust. _(Added 2026-12-24)_
- [divergentlabsxyz/alderson](https://github.com/divergentlabsxyz/alderson) — Self-hosted Rust + ONNX streaming security sidecar for Envoy, CloudTrail, host, and AI-agent telemetry. _(Added 2026-12-25)_
- [iCrazeiOS/BoringSSLCertFix](https://github.com/iCrazeiOS/BoringSSLCertFix) — Backport of the CVE-2026-114015 BoringSSL leaf-certificate validation fix for older iOS/iPadOS versions (12.0–27.3). _(Added 2026-12-25)_
- [vzdr/cantic-maze](https://github.com/vzdr/cantic-maze) — Active-defense deception middleware (Next.js, Express, Cloudflare Workers, PHP, and container proxy) that silently strips sessions from probing attackers and diverts them into a synthetic decoy environment. _(Added 2026-12-26)_
- [ul0gic/glibc-cve-2026-136270](https://github.com/ul0gic/glibc-cve-2026-136270) — Read-only checker for the glibc OUTPUT_CHARSET local-root bug (CVE-2026-136270), locally or across hosts over SSH, with YARA rules and a safe PoC. _(Added 2026-12-30)_
- [kkmookhey/outpace](https://github.com/kkmookhey/outpace) — Indicator feed, offline log scanner and agent skills for finding and investigating AI-orchestrated, machine-speed intrusions. _(Added 2027-01-01)_
- [JoasASantos/Stop-Artex-Against](https://github.com/JoasASantos/Stop-Artex-Against) — Open defences against agentic offensive frameworks (ARTEX, PentAGI, HexStrike and similar): detections, edge configs, decoys, containment and response guides. _(Added 2027-01-01)_

## Reverse Engineering & Hardware / RF

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) — Software-defined LTE on a $5 ESP32-S3 using its Wi-Fi radio, with a SoftSIM, IP sockets and a receive-only cell scanner. _(Added 2026-12-19)_
- [bl4ckr0ss3/emu-mcp](https://github.com/bl4ckr0ss3/emu-mcp) — MCP server for dynamic CPU emulation and tracing with Unicorn, Capstone, LIEF and an IDA Pro bridge, aimed at malware unpacking and reverse engineering. _(Added 2026-12-20)_
- [ESP-DECT/esp-dect](https://github.com/ESP-DECT/esp-dect) — DECT base station implemented on a $5 ESP32-S3 by driving its Wi-Fi radio as an SDR; a cordless handset can register and place calls. Experimental and not type-approved. _(Added 2026-12-21)_
- [zhiyi7/bluekey](https://github.com/zhiyi7/bluekey) — Open-source hardware security key compatible with YubiKey 5C, built on an ESP32-S3 or RP2350, supporting passkeys, U2F, TOTP, PIV/OpenPGP and USB OTP. _(Added 2026-12-22)_
- [kaboom748/ESP8266-ZigBee](https://github.com/kaboom748/ESP8266-ZigBee) — Bidirectional IEEE 802.15.4 ZigBee device and scanner on an ESP8266 using direct I/Q injection and software O-QPSK/DSSS demodulation with no extra RF hardware. _(Added 2026-12-24)_
- [sai2fast/zword](https://github.com/sai2fast/zword) — Rust-based reverse engineering engine built for AI agents with native MCP, instruction-backed pseudocode, and execution-based validation of decompiled functions. _(Added 2026-12-25)_
- [morluto/rea](https://github.com/morluto/rea) — Reverse Engineer Anything: AI-assisted reverse engineering toolkit for analyzing app behavior down to native binaries, with plugins for coding agents. _(Added 2026-12-25)_
- [EynaExp/reva](https://github.com/EynaExp/reva) — Self-hosted reverse engineering workbench combining an AI analyst, per-file Docker sandboxes, and the REA MCP toolchain. _(Added 2026-12-26)_
- [Ping-2o/lara-f2](https://github.com/Ping-2o/lara-f2) — iOS customization toolbox ported to an ANE kernel read/write exploit (iOS 27.0 RC), with data-only post-exploitation sandbox and VFS techniques. _(Added 2026-12-27)_
- [0x90sh/pretend](https://github.com/0x90sh/pretend) — Record-and-rewind emulator for Windows/Linux programs, kernel drivers and firmware, built for agent-driven reverse engineering. _(Added 2027-01-01)_
- [Foadsf/binspec](https://github.com/Foadsf/binspec) — Deterministic RE CLI that turns a binary into a specification (SysML v2, PlantUML, Mermaid, SARIF, JSON or pseudocode). _(Added 2027-01-01)_
- [Bruce-Ming/tesla-infoz-usb-lvm-root](https://github.com/Bruce-Ming/tesla-infoz-usb-lvm-root) — Tesla INFOZ (AMD Ryzen) infotainment root research via USB LVM2 physical-volume privilege escalation, with image-building tooling and on-vehicle evidence. _(Added 2027-01-02)_

## Threat Intel & IOCs

- [pseudosu/nemesiis-iocs](https://github.com/pseudosu/nemesiis-iocs) — Auto-updated indicators of compromise for NemesIIS (CVE-2026-142748), collected from a low-interaction IIS honeypot. _(Added 2026-12-19)_
- [0x6rss/ios-threats-in-the-wild](https://github.com/0x6rss/ios-threats-in-the-wild) — Research archive of iOS exploit-kit artifacts and field reports on Coruna, DarkSword and GhostWave, grouped by targeted iOS version, including iOS 26 claims. _(Added 2026-12-21)_

## Workshops & Learning

- [tyeurada/edrEvasionWorkshop](https://github.com/tyeurada/edrEvasionWorkshop) — Workshop materials for "Step-by-Step Malware Development: Evading EDR from Loaders to the Kernel" (DEF CON 34 and BSidesLV 2026). _(Added 2026-12-17)_
- [darrylmacleod/ai-security-fundamentals](https://github.com/darrylmacleod/ai-security-fundamentals) — Offline study and reference app for AI security, governance, risk and audit certifications, covering the OWASP Top 10 lists for LLMs and agentic applications. _(Added 2026-12-21)_
- [muellerberndt/awesome-ai-security](https://github.com/muellerberndt/awesome-ai-security) — Curated, annotated list of AI security resources covering prompt injection, adversarial ML, model privacy, AI red teaming and AI-assisted offensive/defensive work. _(Added 2026-12-23)_
- [haccer/hacking-lab](https://github.com/haccer/hacking-lab) — Build a hacking lab on Ubuntu/Debian/WSL instead of Kali, with 90+ curated bug bounty, pentest and red-team tools. _(Added 2027-01-01)_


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

## Offensive Security & Exploitation

- [DiabeloDev/BypassFuzzer-Burp](https://github.com/DiabeloDev/BypassFuzzer-Burp) — Burp Suite extension and CLI that fuzzes 401/403 bypasses, IDOR/BOLA and URL validation issues. _(Added 2026-12-17)_
- [mzguardit/Reqon](https://github.com/mzguardit/Reqon) — HTTP/HTTPS intercepting proxy, vulnerability scanner and local agentic security suite for Windows and Linux, in the style of Burp Suite. _(Added 2026-12-18)_
- [jonrazta89/1Root-S26](https://github.com/jonrazta89/1Root-S26) — Samsung Galaxy rooting app bundling two exploit paths, CVE-2026-98260 and CVE-2026-99491, with per-firmware profiles. _(Added 2026-12-19)_
- [x86byte/HostFall](https://github.com/x86byte/HostFall) — Public guest-to-host VM escape PoC against stock QEMU 10.2.1 on Ubuntu 26.04.1, chaining CVE-2026-18204, CVE-2026-144214 and a virtio-gpu reset use-after-free. _(Added 2026-12-20)_
- [MaherAzzouzi/apple-altitude-0](https://github.com/MaherAzzouzi/apple-altitude-0) — macOS local privilege escalation exploit for CVE-2026-112445, a permissions issue fixed in macOS Golden Gate 27.2, Sequoia 15.8.4 and Tahoe 26.7.4. _(Added 2026-12-21)_

## Detection, Defense & Hardening

- [Nextron-Labs/LASR](https://github.com/Nextron-Labs/LASR) — Layered Attack Surface Reduction, an application of "defensive minimalism" for reducing attack surface. _(Added 2026-12-18)_
- [Opsek/osk-device-hardening](https://github.com/Opsek/osk-device-hardening) — Open-source app that scans and hardens security settings on macOS, Linux and Windows devices. _(Added 2026-12-18)_
- [kamalyes/ransom-guard](https://github.com/kamalyes/ransom-guard) — Lightweight ransomware detection and response (EDR) for Windows and macOS, written in Rust: process, network and file monitoring, honeypot bait files and MalwareBazaar hash checks. _(Added 2026-12-20)_
- [ferlosec/haveibeenartexed](https://github.com/ferlosec/haveibeenartexed) — Read-only triage tool that checks indicators, web server logs and IIS hosts for ARTEX agentic-intrusion traces, merging attributed public IOC feeds into one scored verdict. _(Added 2026-12-21)_

## Reverse Engineering & Hardware / RF

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) — Software-defined LTE on a $5 ESP32-S3 using its Wi-Fi radio, with a SoftSIM, IP sockets and a receive-only cell scanner. _(Added 2026-12-19)_
- [bl4ckr0ss3/emu-mcp](https://github.com/bl4ckr0ss3/emu-mcp) — MCP server for dynamic CPU emulation and tracing with Unicorn, Capstone, LIEF and an IDA Pro bridge, aimed at malware unpacking and reverse engineering. _(Added 2026-12-20)_
- [ESP-DECT/esp-dect](https://github.com/ESP-DECT/esp-dect) — DECT base station implemented on a $5 ESP32-S3 by driving its Wi-Fi radio as an SDR; a cordless handset can register and place calls. Experimental and not type-approved. _(Added 2026-12-21)_

## Threat Intel & IOCs

- [pseudosu/nemesiis-iocs](https://github.com/pseudosu/nemesiis-iocs) — Auto-updated indicators of compromise for NemesIIS (CVE-2026-142748), collected from a low-interaction IIS honeypot. _(Added 2026-12-19)_
- [0x6rss/ios-threats-in-the-wild](https://github.com/0x6rss/ios-threats-in-the-wild) — Research archive of iOS exploit-kit artifacts and field reports on Coruna, DarkSword and GhostWave, grouped by targeted iOS version, including iOS 26 claims. _(Added 2026-12-21)_

## Workshops & Learning

- [tyeurada/edrEvasionWorkshop](https://github.com/tyeurada/edrEvasionWorkshop) — Workshop materials for "Step-by-Step Malware Development: Evading EDR from Loaders to the Kernel" (DEF CON 34 and BSidesLV 2026). _(Added 2026-12-17)_
- [darrylmacleod/ai-security-fundamentals](https://github.com/darrylmacleod/ai-security-fundamentals) — Offline study and reference app for AI security, governance, risk and audit certifications, covering the OWASP Top 10 lists for LLMs and agentic applications. _(Added 2026-12-21)_

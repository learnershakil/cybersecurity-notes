---
title: Cybersecurity — Master Syllabus
tags:
  - moc
  - syllabus
  - cybersecurity
  - master-curriculum
created: 2026-12-13
updated: 2026-12-14
type: moc
---
# Cybersecurity — Master Syllabus (MOC)

> [!danger] Authorization & Law — read this before Module 1, every time
> Everything in this curriculum is for **authorized security testing, your own lab, CTF/range environments, and coordinated research — nothing else.** Before any technique touches a system that is not yours: get **written authorization**, a **defined scope**, and **stay inside it**. See Part I §5 for the authorization gate and jurisdiction notes (Indian context distinguished from US/UK/EU).

> [!important] The Iron Rules
> 1. **Intuition → Metal → Range.** Plain-language analogy, then raw mechanics, then hands-on work in a lab you own.
> 2. **Lab-first, always.** Build the vulnerable target before attacking it.
> 3. **Attacker and defender are one skill.** Every offensive topic is paired with telemetry, detection and defence.
> 4. **Document like it's evidence.** Repro, impact, fix — a hack you can't write up didn't happen.
> 5. **Depth over quantity. Understanding over memorization. Engineering over tool dependency. Evidence over assumptions. Ethics over everything.**

> [!tip] How to read this map
>
> - **Work the Core Spine in order first** (marked in every module header), then branch into specialization tracks. Every module assumes its stated prerequisites.
> - **Intuition → Metal → Range:** plain-language model, then raw mechanics (packets, memory, kernel structures, radio), then a lab you own.
> - Every module title is a graph link to its index note (`[[M01 Index]]`), and every part is a graph link to its own note — the Obsidian graph shows MOC → module → part, plus cross-module relationships.
> - Callouts are signal flares: `[!info]` = module specification · `[!abstract]` = phase goal · `[!warning]` = footgun / legality line · `[!danger]` = authorization boundary.

## Master Table of Contents (TOC)

- [[#🗓️ The Campaign — Core Spine First, Then Specialization|The Campaign]]
- [[#🗺️ The Roadmap at a Glance|The Roadmap at a Glance (M01–M132)]]
- [[#Curriculum Overview|Curriculum Overview]]
- [[#Master Roadmap & Dependency Graph|Master Roadmap & Dependency Graph]]
- **Curriculum Phases (12 Phases · A–L):**
  - [[#PHASE A — Foundations of the Machine (M01, M02, M03, M04, M05, M06, M07, M08, M09, M10, M11, M12, M101, M102, M103, M104, M132)|Phase A · Foundations of the Machine (M01–M12 + 5 additions)]]
  - [[#PHASE B — Security Building Blocks (M13, M14, M15, M16, M17, M18, M19, M20, M110, M111, M122, M124, M127, M131)|Phase B · Security Building Blocks (M13–M20 + 6 additions)]]
  - [[#PHASE C — Reconnaissance & Access (M21, M22, M23, M24, M25, M26, M27, M130)|Phase C · Reconnaissance & Access (M21–M27 + 1 additions)]]
  - [[#PHASE D — Web & API Exploitation (M28, M29, M30, M31, M32, M33, M34, M35, M129)|Phase D · Web & API Exploitation (M28–M35 + 1 additions)]]
  - [[#PHASE E — System & Privilege Exploitation (M36, M37, M38, M39, M40, M41, M42, M107, M126)|Phase E · System & Privilege Exploitation (M36–M42 + 2 additions)]]
  - [[#PHASE F — Binary Exploitation & Reverse Engineering (M43, M44, M45, M46, M47, M48, M49, M50, M51, M52, M106)|Phase F · Binary Exploitation & Reverse Engineering (M43–M52 + 1 additions)]]
  - [[#PHASE G — Malware, C2 & Advanced Offense (M53, M54, M55, M56, M57, M58, M59, M60, M125)|Phase G · Malware, C2 & Advanced Offense (M53–M60 + 1 additions)]]
  - [[#PHASE H — Wireless, RF & Hardware Hacking (M61, M62, M63, M64, M65, M66, M67, M68, M69, M70, M71, M72, M116, M117)|Phase H · Wireless, RF & Hardware Hacking (M61–M72 + 2 additions)]]
  - [[#PHASE I — Modern Infrastructure Security (M73, M74, M75, M76, M77, M78, M79, M80, M81, M82, M105, M108, M109, M112, M113, M118)|Phase I · Modern Infrastructure Security (M73–M82 + 6 additions)]]
  - [[#PHASE J — Defensive Security & DFIR (M83, M84, M85, M86, M87, M88, M89, M90, M91, M92, M114, M115, M123)|Phase J · Defensive Security & DFIR (M83–M92 + 3 additions)]]
  - [[#PHASE K — Research, Specialization & Career (M93, M94, M95, M96, M97, M119, M120, M121, M128)|Phase K · Research, Specialization & Career (M93–M97 + 4 additions)]]
  - [[#PHASE L — The Three Capstones (M98, M99, M100)|Phase L · The Three Capstones (M98–M100)]]
- [[#Specialization Pathways & Capstones|Specialization Pathways & Capstones]]
- [[#🧭 Master Navigation & Graph Links|Master Navigation & Graph Links]]

---

## The Campaign — Core Spine First, Then Specialization

Pace: **Core Spine  ≈2 years only at a sustained ~25 focused hours/week, plus ~10% review/gate overhead** → **full curriculum ≈2.8 years at 35 h/week, ≈4.9 years at 20 h/week**. Certifications are milestones, not the goal — the goal is the capability behind them.

| Phase                                             | Modules         | Theme                                                    | Exit milestone                                  |
| ------------------------------------------------- | --------------- | -------------------------------------------------------- | ----------------------------------------------- |
| **A · Foundations of the Machine**                | `M01`–`M12`     | Networks, OS internals, assembly, programming, the lab   | Build/detect lab per module, blinded stage gate |
| **B · Security Building Blocks**                  | `M13`–`M20`     | Crypto, identity, web, architecture, threat modelling    | Build/detect lab per module, blinded stage gate |
| **C · Reconnaissance & Access**                   | `M21`–`M27`     | OSINT, enumeration, authorized access methodology        | Build/detect lab per module, blinded stage gate |
| **D · Web & API Exploitation**                    | `M28`–`M35`     | Web & API exploitation and defence                       | Build/detect lab per module, blinded stage gate |
| **E · System & Privilege Exploitation**           | `M36`–`M42`     | Linux/Windows privilege, Active Directory                | Build/detect lab per module, blinded stage gate |
| **F · Binary Exploitation & Reverse Engineering** | `M43`–`M52`     | Binary exploitation, reverse engineering, fuzzing        | Build/detect lab per module, blinded stage gate |
| **G · Malware, C2 & Advanced Offense**            | `M53`–`M60`     | Malware, C2, red team — detection-paired                 | Build/detect lab per module, blinded stage gate |
| **H · Wireless, RF & Hardware Hacking**           | `M61`–`M72`     | Wireless, RF, hardware, embedded research                | Build/detect lab per module, blinded stage gate |
| **I · Modern Infrastructure Security**            | `M73`–`M82`     | Cloud, containers, Kubernetes, mobile, OT                | Build/detect lab per module, blinded stage gate |
| **J · Defensive Security & DFIR**                 | `M83`–`M92`     | SOC, SIEM, detection engineering, DFIR                   | Build/detect lab per module, blinded stage gate |
| **K · Research, Specialization & Career**         | `M93`–`M97`     | AI security, blockchain, research, professional practice | Build/detect lab per module, blinded stage gate |
| **L · The Three Capstones**                       | `M98`–`M100`    | Hardware implant · Zero-day chain · APT defence          | Build/detect lab per module, blinded stage gate |
| **Total**                                         | **132 Modules** | **12 Phases (A–L)**                                      | **1,618 parts**                                 |

---

## The Roadmap at a Glance

**132 modules · 12 phases · 1,618 parts · 3 capstones.** 

| #         | Module                                                                                         | Phase               |    Parts |
| --------- | ---------------------------------------------------------------------------------------------- | ------------------- | -------: |
| **M01**   | [[M01 Index\|The Hacker Mindset & Rules of Engagement]]                                        | A                   |       10 |
| **M02**   | [[M02 Index\|How the Internet Really Works]]                                                   | A                   |       12 |
| **M03**   | [[M03 Index\|Networking Deep — Protocols & Routing]]                                           | A                   |       12 |
| **M04**   | [[M04 Index\|Packet-Level Analysis & Traffic Craft]]                                           | A                   |       10 |
| **M05**   | [[M05 Index\|Linux Internals for Hackers]]                                                     | A                   |       12 |
| **M06**   | [[M06 Index\|Windows Internals for Hackers]]                                                   | A                   |       20 |
| **M07**   | [[M07 Index\|Command Line & System Control]]                                                   | A                   |       10 |
| **M08**   | [[M08 Index\|Computer Architecture & Assembly]]                                                | A                   |       18 |
| **M09**   | [[M09 Index\|Data Structures for Security — Memory, Stacks & Heaps]]                           | A                   |       10 |
| **M10**   | [[M10 Index\|Python for Security]]                                                             | A                   |       12 |
| **M11**   | [[M11 Index\|C & Systems Programming for Security]]                                            | A                   |       12 |
| **M12**   | [[M12 Index\|Virtualization & the Attack Lab]]                                                 | A                   |       16 |
| **M13**   | [[M13 Index\|Cryptography Deep]]                                                               | B                   |       12 |
| **M14**   | [[M14 Index\|Applied Cryptography — TLS, PKI & Real-World Crypto]]                             | B                   |       18 |
| **M15**   | [[M15 Index\|Authentication & Identity Systems]]                                               | B                   |       16 |
| **M16**   | [[M16 Index\|Web Fundamentals & Browser Internals]]                                            | B                   |       18 |
| **M17**   | [[M17 Index\|Databases & Storage Security]]                                                    | B                   |       16 |
| **M18**   | [[M18 Index\|Secure Coding Principles]]                                                        | B                   |       16 |
| **M19**   | [[M19 Index\|Security Architecture & Threat Modeling]]                                         | B                   |       10 |
| **M20**   | [[M20 Index\|Vulnerability Management & the CVE Lifecycle]]                                    | B                   |       10 |
| **M21**   | [[M21 Index\|Ethical Hacking Methodology]]                                                     | C                   |       10 |
| **M22**   | [[M22 Index\|Passive Recon & OSINT]]                                                           | C                   |       12 |
| **M23**   | [[M23 Index\|Active Recon, Scanning & Enumeration]]                                            | C                   |       13 |
| **M24**   | [[M24 Index\|Threat Intelligence & MITRE ATT&CK]]                                              | C                   |       22 |
| **M25**   | [[M25 Index\|Social Engineering & Phishing (Authorized)]]                                      | C                   |       10 |
| **M26**   | [[M26 Index\|Password & Authentication Attacks]]                                               | C                   |       12 |
| **M27**   | [[M27 Index\|Initial-Access Tradecraft]]                                                       | C                   |       10 |
| **M28**   | [[M28 Index\|Web Attacks Core — XSS, SQLi, CSRF & IDOR]]                                       | D                   |       13 |
| **M29**   | [[M29 Index\|Advanced Web — SSRF, XXE & SSTI]]                                                 | D                   |       12 |
| **M30**   | [[M30 Index\|Insecure Deserialization & Logic Bugs]]                                           | D                   |       10 |
| **M31**   | [[M31 Index\|Race Conditions & Business-Logic Abuse]]                                          | D                   |       10 |
| **M32**   | [[M32 Index\|API Hacking — REST & GraphQL]]                                                    | D                   |       18 |
| **M33**   | [[M33 Index\|Client-Side & Browser Exploitation]]                                              | D                   |       10 |
| **M34**   | [[M34 Index\|Authentication Bypass & Session Attacks]]                                         | D                   |       10 |
| **M35**   | [[M35 Index\|OSWE-Grade Whitebox Web Exploitation]]                                            | D                   |       13 |
| **M36**   | [[M36 Index\|Linux Privilege Escalation]]                                                      | E                   |       13 |
| **M37**   | [[M37 Index\|Linux Kernel Exploitation]]                                                       | E                   |       18 |
| **M38**   | [[M38 Index\|Windows Privilege Escalation]]                                                    | E                   |       13 |
| **M39**   | [[M39 Index\|Active Directory Attacks I — Enumeration & Lateral Movement]]                     | E                   |       19 |
| **M40**   | [[M40 Index\|Active Directory Attacks II — Kerberos, DCSync & Delegation]]                     | E                   |       13 |
| **M41**   | [[M41 Index\|Pivoting, Tunneling & Network Lateral Movement]]                                  | E                   |       10 |
| **M42**   | [[M42 Index\|Post-Exploitation & Credential Harvesting]]                                       | E                   |       10 |
| **M43**   | [[M43 Index\|Assembly & the Memory Model for Exploitation]]                                    | F                   |       12 |
| **M44**   | [[M44 Index\|Stack Buffer Overflows — Linux]]                                                  | F                   |       12 |
| **M45**   | [[M45 Index\|Stack Buffer Overflows — Windows (OSED)]]                                         | F                   |       12 |
| **M46**   | [[M46 Index\|Shellcoding from Scratch]]                                                        | F                   |       12 |
| **M47**   | [[M47 Index\|Bypassing Mitigations — ASLR, DEP-NX & Canaries]]                                 | F                   |       24 |
| **M48**   | [[M48 Index\|Return-Oriented Programming (ROP)]]                                               | F                   |       12 |
| **M49**   | [[M49 Index\|Heap Exploitation — glibc & tcache Poisoning]]                                    | F                   |       19 |
| **M50**   | [[M50 Index\|Format-String & Integer Bugs]]                                                    | F                   |       10 |
| **M51**   | [[M51 Index\|Reverse Engineering — Static & Dynamic]]                                          | F                   |       19 |
| **M52**   | [[M52 Index\|Fuzzing & Vulnerability Discovery]]                                               | F                   |       12 |
| **M53**   | [[M53 Index\|Malware Development I — Loaders & Droppers]]                                      | G                   |       18 |
| **M54**   | [[M54 Index\|Malware Development II — Injection & In-Memory Execution]]                        | G                   |       12 |
| **M55**   | [[M55 Index\|AV & EDR Evasion]]                                                                | G                   |       13 |
| **M56**   | [[M56 Index\|Command & Control Frameworks]]                                                    | G                   |       12 |
| **M57**   | [[M57 Index\|Advanced Persistence & Rootkits]]                                                 | G                   |       12 |
| **M58**   | [[M58 Index\|OSEP-Grade Evasion & Advanced Pentest]]                                           | G                   |       13 |
| **M59**   | [[M59 Index\|Red Team Operations & Adversary Simulation]]                                      | G                   |       12 |
| **M60**   | [[M60 Index\|Exploit Development & the Zero-Day Mindset]]                                      | G                   |       12 |
| **M61**   | [[M61 Index\|Wireless Security — 802.11 Deep (WPA2-WPA3)]]                                     | H                   |       12 |
| **M62**   | [[M62 Index\|Wi-Fi Attacks — Deauth, Evil Twin & Rogue AP]]                                    | H                   |       12 |
| **M63**   | [[M63 Index\|Software-Defined Radio (SDR) Fundamentals]]                                       | H                   |       22 |
| **M64**   | [[M64 Index\|RF Signal Interception & Analysis]]                                               | H                   |       10 |
| **M65**   | [[M65 Index\|RFID & NFC Security]]                                                             | H                   |       10 |
| **M66**   | [[M66 Index\|Bluetooth & BLE Attacks]]                                                         | H                   |       10 |
| **M67**   | [[M67 Index\|Hardware Hacking Foundations — Electronics & Soldering]]                          | H                   |       12 |
| **M68**   | [[M68 Index\|Microcontroller HID Weaponization — Arduino & Digispark]]                         | H                   |       12 |
| **M69**   | [[M69 Index\|ESP32 & ESP8266 Wireless Research Platforms]]                                     | H                   |       12 |
| **M70**   | [[M70 Index\|Firmware Extraction & Analysis]]                                                  | H                   |       24 |
| **M71**   | [[M71 Index\|Hardware Interfaces — UART, JTAG, SPI & Glitching]]                               | H                   |       18 |
| **M72**   | [[M72 Index\|Custom PCB Implants & Covert Devices]]                                            | H                   |       12 |
| **M73**   | [[M73 Index\|Cloud Security I — AWS]]                                                          | I                   |       30 |
| **M74**   | [[M74 Index\|Cloud Security II — Azure & GCP]]                                                 | I                   |       12 |
| **M75**   | [[M75 Index\|Container Security & Docker Escapes]]                                             | I                   |       12 |
| **M76**   | [[M76 Index\|Kubernetes Attack & Defense]]                                                     | I                   |       18 |
| **M77**   | [[M77 Index\|DevSecOps & CI-CD Security]]                                                      | I                   |       16 |
| **M78**   | [[M78 Index\|API Security at Production Scale]]                                                | I                   |       10 |
| **M79**   | [[M79 Index\|Zero Trust & Enterprise IAM]]                                                     | I                   |       22 |
| **M80**   | [[M80 Index\|Mobile Security — Android]]                                                       | I                   |       18 |
| **M81**   | [[M81 Index\|Mobile Security — iOS]]                                                           | I                   |       12 |
| **M82**   | [[M82 Index\|Industrial & OT-ICS Security]]                                                    | I                   |       12 |
| **M83**   | [[M83 Index\|Blue Team Fundamentals & Defense Mindset]]                                        | J                   |       16 |
| **M84**   | [[M84 Index\|SOC Operations]]                                                                  | J                   |       16 |
| **M85**   | [[M85 Index\|SIEM Engineering — Splunk & ELK]]                                                 | J                   |       12 |
| **M86**   | [[M86 Index\|Detection Engineering — Sigma & Log Analysis]]                                    | J                   |       30 |
| **M87**   | [[M87 Index\|Endpoint Security — EDR-XDR Internals]]                                           | J                   |       12 |
| **M88**   | [[M88 Index\|Threat Hunting]]                                                                  | J                   |       12 |
| **M89**   | [[M89 Index\|Incident Response & DFIR]]                                                        | J                   |       31 |
| **M90**   | [[M90 Index\|Malware Analysis — Static & Dynamic]]                                             | J                   |       13 |
| **M91**   | [[M91 Index\|Memory Forensics — Volatility]]                                                   | J                   |       12 |
| **M92**   | [[M92 Index\|Security Automation & SOAR]]                                                      | J                   |       10 |
| **M93**   | [[M93 Index\|AI in Cybersecurity — Offense & Defense]]                                         | K                   |       12 |
| **M94**   | [[M94 Index\|Blockchain & Smart-Contract Security]]                                            | K                   |       24 |
| **M95**   | [[M95 Index\|Security Research Methodology & Tool Building]]                                   | K                   |       24 |
| **M96**   | [[M96 Index\|Bug Bounty Mastery]]                                                              | K                   |       12 |
| **M97**   | [[M97 Index\|The Professional Operator — Reporting, Consulting & Career]]                      | K                   |       12 |
| **M98**   | [[M98 Index\|CAPSTONE — The Hardware Implant]]                                                 | L                   |       20 |
| **M99**   | [[M99 Index\|CAPSTONE — The Zero-Day Exploit Chain]]                                           | L                   |       15 |
| **M100**  | [[M100 Index\|CAPSTONE — The Unstoppable APT Defense]]                                         | L                   |       15 |
| **M101**  | [[M101 Index\|Mathematics for Security]]                                                       | A                   |        6 |
| **M102**  | [[M102 Index\|Algorithms & Data Structures for Security]]                                      | A                   |        6 |
| **M103**  | [[M103 Index\|Compilers, Linkers & Loaders]]                                                   | A                   |        6 |
| **M104**  | [[M104 Index\|OS Design & Concurrency]]                                                        | A                   |        6 |
| **M105**  | [[M105 Index\|Distributed Systems for Security]]                                               | I                   |        6 |
| **M106**  | [[M106 Index\|Program Analysis: Dataflow, Taint & Patch Diffing]]                              | F                   |        6 |
| **M107**  | [[M107 Index\|AD Architecture & Defense]]                                                      | E                   |        6 |
| **M108**  | [[M108 Index\|Entra ID & Hybrid Identity Deep]]                                                | I                   |        6 |
| **M109**  | [[M109 Index\|Network Defense Engineering]]                                                    | I                   |        6 |
| **M110**  | [[M110 Index\|DNS, BGP & Email Security Engineering]]                                          | B                   |        6 |
| **M111**  | [[M111 Index\|Secure SDLC & AppSec Tooling: SAST/DAST/SCA/SBOM/Provenance]]                    | B                   |        6 |
| **M112**  | [[M112 Index\|Cloud Architecture & Landing Zones (AWS/Azure/GCP)]]                             | I                   |        6 |
| **M113**  | [[M113 Index\|Cloud Detection, IR & Forensics]]                                                | I                   |        6 |
| **M114**  | [[M114 Index\|Telemetry & Detection Data Engineering]]                                         | J                   |        6 |
| **M115**  | [[M115 Index\|Network Detection & Forensics: Zeek, Suricata, NetFlow, PCAP at Scale]]          | J                   |        6 |
| **M116**  | [[M116 Index\|Hardware Trust Architecture: Secure Boot, TPM/TEE, Attestation]]                 | H                   |        6 |
| **M117**  | [[M117 Index\|Physical Security Engineering & Converged Red Teaming]]                          | H                   |        6 |
| **M118**  | [[M118 Index\|OT/ICS Deep: IEC 62443, OPC UA, Protocols, Safety Lifecycle]]                    | I                   |        6 |
| **M119**  | [[M119 Index\|ML & LLM Foundations for Security]]                                              | K                   |        6 |
| **M120**  | [[M120 Index\|AI Application Security: Prompt Injection, RAG, Agents & MCP]]                   | K                   |        6 |
| **M121**  | [[M121 Index\|Adversarial ML & AI Red Teaming: Poisoning, Extraction, Evaluation]]             | K                   |        6 |
| **M122**  | [[M122 Index\|GRC, Risk & Regulatory Engineering]]                                             | B                   |        6 |
| **M123**  | [[M123 Index\|Resilience: BCP/DR, Backup Architecture & Recovery Testing]]                     | J                   |        6 |
| **M124**  | [[M124 Index\|Exposure Management & Attack-Surface Management]]                                | B                   |        6 |
| **M125**  | [[M125 Index\|Adversary Emulation & Purple-Team Engineering]]                                  | G                   |        6 |
| **M126**  | [[M126 Index\|macOS Security, Management & Forensics]]                                         | E                   |        6 |
| **M127**  | [[M127 Index\|Privacy Engineering & PETs]]                                                     | B                   |        6 |
| **M128**  | [[M128 Index\|Independent Research Craft & Primary-Source Reading]]                            | K                   |        6 |
| **M129**  | [[M129 Index\|Specification Ambiguity & Parser Differentials]]                                 | D                   |        7 |
| **M130**  | [[M130 Index\|Modern Initial Access: Identity Phishing, Device-Code & Infostealer Ecosystems]] | C                   |        6 |
| **M131**  | [[M131 Index\|Defensive Web Engineering & Paved Roads]]                                        | B                   |        6 |
| **M132**  | [[M132 Index\|Builder Gate: Full-Stack Web & SQL Building]]                                    | A                   |        6 |
| **Total** | **132 Modules**                                                                                | **12 Phases (A–L)** | **1618** |

---
## Curriculum Overview

> [!danger] Authorization is the first topic, not a disclaimer
> Every offensive technique in this curriculum is for **authorized, scoped, laboratory, or CTF use only**: systems you own, ranges you built, targets a written scope explicitly permits, and competitions whose rules explicitly invite the activity. Nothing here authorizes testing, accessing, intercepting, jamming, impersonating, or disrupting any third party. If authorization is ambiguous, the activity does not happen. See [[#5. Ethics, authorization, and law]] before any lab work.

### 1. Purpose

This curriculum exists to take a learner from absolute zero — no assumed programming, networking, or systems background — to a security engineer who can do three things independently, at a standard that will still be credible in 2028:

1. **Understand an unfamiliar system** well enough to say where it can fail: its architecture, trust boundaries, data flows, identity model, and failure modes.
2. **Research its weaknesses independently**: form a hypothesis, build or obtain a lawful test environment, reproduce or refute the weakness, and judge exploitability and impact from primary evidence rather than from a tool's verdict.
3. **Engineer the defence**: design, implement, and verify controls, detections, and recovery paths — and prove, with telemetry and retest, that the weakness is actually closed.

It is deliberately not a certification syllabus, a tool tour, or a list of technologies. Certifications appear later in this front matter only as optional external milestones pinned to specific exam versions. The objective is capability that survives vendor churn: when a console is renamed, a framework renumbered, or a technique patched, the learner who understood the mechanism underneath can re-derive the new surface. The learner who memorized the surface cannot.

### 2. Capabilities the graduate holds

On completing the Core Spine, the learner can demonstrably:

- **Build before breaking.** Write, debug, and ship small systems — a web service with a database, a networked client/server, a containerized deployment, an identity-backed application — and explain how each layer actually works, because they have operated it.
- **Reason from mechanism.** Trace a request, a credential, a packet, a syscall, or a token through the stack and name the exact point where trust is granted, checked, or lost.
- **Attack in scope, defend in the same breath.** For every offensive technique in the core, state the telemetry it emits, write or tune the detection, and design the preventive control — then retest to prove closure.
- **Investigate, not just triage.** Scope an incident, preserve evidence, reconstruct a timeline across endpoint, identity, network, cloud, and SaaS sources, and write a report another engineer can act on without asking follow-up questions.
- **Read primary sources.** Follow a vendor advisory, an RFC, a patch diff, a standards document, or a research paper; reproduce a known vulnerability in a pinned lab version (N-day reproduction); and run variant analysis to find siblings of a patched bug.
- **Operate lawfully and ethically.** Produce a scope, rules of engagement, and authorization record before touching a target; recognize when a request must be refused; and handle data, disclosure, and reporting responsibly.
- **Keep learning on a clock.** Maintain a personal version-review habit so skills are refreshed against current standards rather than frozen at the year they were learned.

Specialization tracks then deepen one or more domains — for example offensive research, detection/DFIR, cloud/AppSec, hardware/OT, AI security, or governance/architecture — to the point where the learner can lead work in that domain, mentor others, and contribute original research, tooling, detections, or designs.

### 3. Philosophy: Intuition → Metal → Range

Every module follows the same three-beat rhythm, inherited from the original MOC's Iron Rules and preserved for every addition:

1. **Intuition.** Start with a correct mental model: an analogy, a diagram, a worked small example, the reason the system exists and the invariant it tries to maintain. The learner should be able to predict behaviour before seeing internals.
2. **Metal.** Descend to mechanism: protocols on the wire, memory layout, token claims, scheduler and paging behaviour, compiler and loader output, control-plane APIs, log schemas. "Metal" means the lowest layer that explains the behaviour — sometimes silicon and firmware, sometimes a database transaction or an identity-provider policy engine. Assertions are replaced with derivation: if a control works, the learner can say *why*, and therefore when it will not.
3. **Range.** Prove it in a laboratory the learner controls: build the target, attack it within scope, detect the attack, fix it, and retest. The range is not a demonstration with a known answer; assessment design (see [[#7. Assessment gates: blinded and objective]]) deliberately includes blinded targets and datasets so the learner practises judgement under uncertainty, not recall of a walkthrough.

Four supporting rules hold across the whole curriculum:

- **Build-the-target-first.** Wherever feasible, the learner writes or deploys the vulnerable or defended system before exploiting or hardening it. You cannot defend an architecture you have never operated, and you cannot judge a finding's severity in a system whose normal behaviour you do not know.
- **Attack and defence are one skill.** Offensive modules carry embedded detection/defence parts; defensive modules map back to techniques the learner has personally performed in the lab. Neither side is taught as folklore about the other.
- **Evidence-based documentation.** Reports, timelines, detection logic, and design decisions are graded artefacts throughout, not an afterthought in a final "professional practice" module. Reporting is threaded early and escalates in depth.
- **Depth and evidence over quantity.** A smaller number of mechanisms understood to the metal, practised blind, and documented well beats a longer list of product names. Where the market teaches a topic shallowly everywhere, this curriculum builds the depth itself rather than copying the shallowness.

### 4. Learning progression

The progression is a spiral, not a cliff. Concepts are introduced as labelled previews, revisited at mechanism depth, then applied under assessment conditions. Previews are explicitly marked with forward references so the learner always knows whether they are seeing the whole picture or a deliberate first pass — for example, credential-attack previews before Active Directory exists, or post-quantum awareness before the migration module.

In outline, the learner moves through five movements:

| Movement                 | What changes in the learner                                                                                             | Representative ground                                                                                                 |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Operate**              | Can use a computer as an engineer: shell, programming, networking, operating systems, version control, lab construction | Phase A foundations; lab bootstrap immediately after the opening module, not after labs that already need it          |
| **Build**                | Can construct real systems and state their trust boundaries                                                             | Web/database applications, APIs, identity, cloud landing zones, the Builder Gate                                      |
| **Break (in scope)**     | Can find and prove weaknesses methodically, paired with detection                                                       | Phases C–H offensive depth: recon/access, web/API, system/identity, binary/RE, malware/C2 concepts, wireless/hardware |
| **Defend & investigate** | Can engineer controls and detections, hunt, and run an incident to ground                                               | Network/identity/cloud defence threading, Phase J DFIR, telemetry and detection-as-code                               |
| **Research & lead**      | Can work a novel problem from primary sources and communicate risk to engineers and executives                          | Phase K research/specialization, capstones (Phase L), portfolio and disclosure practice                               |

Defence is threaded progressively rather than deferred to Phase J. In the original linear order, systematic defence arrived after Phases C–I — roughly two years in at the stated pace. The 2028 structure keeps Phase J as advanced DFIR/hunting/incident response, but moves first contact earlier: network and email/DNS/BGP defence alongside the access phases, identity defence alongside the identity-attack phases, telemetry foundations before evasion depth is assessed, and cloud detection inside the cloud phase. A learner should never spend a year learning to break systems they have not yet been taught to defend.

Sequencing defects in the original are fixed openly rather than papered over: kernel-exploitation depth moves after the reverse-engineering prerequisites it actually needs (concepts remain as a labelled preview in place); lab bootstrap moves to the front; and every module's stated prerequisites are audited against the knowledge it silently assumes (see [[#6. Prerequisite methodology]]).

### 5. Ethics, authorization, and law

> [!warning] This section is orientation, not legal advice
> Laws differ by country, state, sector, and contract, and they change. This curriculum teaches the learner to obtain written authorization, stay inside scope, and seek qualified legal advice for real engagements. It does not certify that any particular activity is lawful.

#### 5.1 The authorization gate

Before any offensive lab beyond the learner's own machines, and before any real-world engagement, five artefacts exist in writing:

1. **Authorization** — who owns the target, who may permit testing, and the signed permission itself.
2. **Scope** — exact systems, accounts, networks, applications, time windows, and techniques in and out of bounds.
3. **Rules of engagement** — prohibited actions (for example denial of service, data exfiltration beyond proof, social engineering of named individuals, RF transmission), escalation contacts, and stop conditions.
4. **Data handling** — what may be accessed, copied, retained, and for how long; how findings and evidence are stored and destroyed.
5. **Disclosure and reporting path** — who receives findings, in what form, and what happens if a critical issue or an unrelated compromise is discovered mid-test.

Bug-bounty and vulnerability-disclosure programs are authorization only within their published scope and rules; a program's existence is not a general licence. CTF and range activity is authorized only inside the competition environment. Radio work defaults to **receive-only**; transmission, jamming, and interception of others' communications are separately regulated and are never assumed permitted. Physical and social-engineering exercises require explicit, senior, written authorization and are fenced accordingly throughout. OT/ICS material is laboratory-only: safety systems are never a practice target.

#### 5.2 Indian context (the learner's home jurisdiction)

I'm based in India, so Indian law is the default frame, taught first and revisited in the governance material:

- **Information Technology Act, 2000** (as amended) is the principal computer-misuse statute. Section 43 creates civil liability for unauthorized access, downloading/copying data, introducing malware, and disrupting systems; section 66 criminalizes dishonest or fraudulent acts of the kind described in section 43. Related offences include identity theft (66C), cheating by personation using computer resources (66D), cyber terrorism (66F), and breach of confidentiality/privacy by a person with authorized access (72). The practical lesson is the same as everywhere: *authorization and scope are what separate security testing from an offence*, and exceeding authorized access is legally dangerous even when initial access was permitted.
- **Digital Personal Data Protection Act, 2023 (DPDP Act)** governs processing of personal data: lawful purpose and consent (with specified legitimate uses), data-principal rights, obligations of data fiduciaries, breach notification to the Data Protection Board and affected individuals, and significant penalties. DPDP is a **data-protection** regime, not a hacking statute: it regulates what organizations may do with personal data and what they must do when it is breached. A penetration tester who accesses personal data beyond scope can create DPDP exposure for the client and themselves even if no IT Act offence was intended.
- **CERT-In directions** (under section 70B of the IT Act) impose incident-reporting timelines and log-retention duties on specified entities; defenders in India must know these clocks cold.
- General criminal law (now the Bharatiya Nyaya Sanhita, 2023), contract, employment, and sector regulators (for example RBI, SEBI, IRDAI, MeitY) layer further obligations on top. Sector rules frequently decide real engagement constraints.

#### 5.3 Other jurisdictions, distinguished — not merged

Learners will work with foreign clients, cloud regions, and research targets, so the major regimes are taught as distinct instruments with distinct triggers:

| Regime | What it primarily regulates | Key distinction to retain |
|---|---|---|
| India — IT Act 2000 | Computer misuse, unauthorized access/disruption, intermediary and CERT-In framework | Civil liability (s.43) and criminal liability (s.66) are separate tracks |
| India — DPDP Act 2023 | Personal-data processing, consent, breach notification | Data protection, not computer misuse; applies even without any "hack" |
| United States — Computer Fraud and Abuse Act (CFAA) | Accessing a protected computer without or exceeding authorization; damage, fraud, extortion | "Exceeds authorized access" has been narrowed by case law (e.g. *Van Buren v. United States*) but remains fact-specific; state laws and wiretap/stored-communications statutes also apply |
| United Kingdom — Computer Misuse Act 1990 | Unauthorized access (s.1), access with intent (s.2), unauthorized acts impairing operation (s.3), making/supplying articles (s.3A) | No general "security research" defence; authorization is the protection |
| European Union — GDPR | Personal-data protection, breach notification (72 hours to the supervisory authority where required), accountability | Like DPDP, a data regime; fines scale with global turnover |
| European Union — NIS2, DORA, Cyber Resilience Act (CRA) | Essential/important-entity security and incident reporting (NIS2); financial-sector digital operational resilience (DORA); security requirements for products with digital elements (CRA) | Sector/product regulation with reporting clocks and conformity duties, distinct from both misuse and privacy law |

The transferable skill is jurisdictional triage: identify whose system it is, where the data and the tester sit, which misuse statute and which data/sector regime apply, and get authorization that satisfies all of them — before any packet is sent.

#### 5.4 Professional ethics beyond law

Legality is the floor. The curriculum also requires: no testing of systems whose owners cannot be identified; minimal access to real personal data (prove impact with the least data possible); secure handling and timely destruction of evidence; coordinated disclosure that gives owners a fair chance to remediate; honest reporting of uncertainty and false positives; and refusal of work whose purpose is harm, deception of the public, or evasion of lawful oversight. Dual-use knowledge is taught with its defensive counterpart and its authorization fence in the same module, every time.

### 6. Prerequisite methodology

Prerequisites in this curriculum are engineered, not decorative. The method:

1. **Audit the silent assumptions.** Each module is checked for knowledge it uses but never teaches — the classic failure mode in commercial catalogues, where kernel exploitation precedes assembly, cloud modules assume distributed systems, or AI security assumes machine learning that was never taught. Every such assumption either becomes a taught prerequisite or is explicitly labelled a preview.
2. **State prerequisites as capabilities, not module numbers alone.** "Can write and debug a multi-file program; can explain TCP connection state; can read a packet capture" survives renumbering and lets experienced learners test out honestly via the assessment gates.
3. **Label spirals.** Previews carry forward references and are never assessed at depth. Depth passes carry backward references to the preview they complete.
4. **Gate, don't chain.** The original single linear chain is brittle: one stalled module blocks everything, and a specialist must traverse dozens of modules to reach their domain. The Core Spine plus specialization overlay keeps order *within* a track while giving defined entry points, exit points, and test-out gates between tracks.
5. **Bootstrap the range first.** The turnkey lab (virtualization, isolated networking, snapshots, a minimal-hardware profile, cost caps for cloud ranges) is built immediately after the opening module, because nearly every later module's lab depends on it.

Hidden-prerequisite bridges are taught explicitly where research showed learners stall: full-stack web and SQL before web exploitation (the Builder Gate), a C++ bridge before advanced reverse engineering, building a domain before attacking one, a mathematics primer before cryptography, detection statistics, and SDR, and "how companies actually ship software" (source control, CI/CD, identity, change management) before DevSecOps and supply-chain security.

### 7. Assessment gates: blinded and objective

Completion is not evidence. Watching, reading, and following a walkthrough to a known answer prove exposure, not capability. Assessment therefore follows four rules:

1. **Blinded targets.** Gate assessments use targets, datasets, binaries, and incidents the learner has not seen, with answers withheld: pinned-version vulnerable applications for N-day reproduction (not self-built "zero-days" graded by their author), third-party or independently generated incident datasets for the APT-defence capstone, and unseen detection datasets with known ground truth held by the assessor. Where a solo learner has no assessor, the curriculum specifies self-blinding mechanics: sealed solutions, delayed answer keys, randomized range seeds, and objective checkers that verify outcomes without revealing paths.
2. **Objective verification.** Wherever possible, success is checked by machine or by rubric with observable criteria: a detection fires on the malicious sample and not on the benign corpus; the hardened domain resists the re-run attack path; the recovered timeline matches ground-truth events; the report contains the required evidence chain. "It felt right" is not a pass.
3. **Four-gate proof loop.** Each major stage closes with the same loop: **build** the system, **break or defend** it under scope, **detect/verify** with telemetry, and **document** to report standard. A stage is complete only when all four artefacts exist and pass their rubrics.
4. **Reports are graded.** Every gate produces a written artefact — findings with evidence, detection logic with false-positive analysis, an incident record, a design with threat model — marked against a published rubric for accuracy, evidence quality, risk reasoning, and clarity.

#### The Builder Gate

The single most predictive early gate is the **Builder Gate**: before web/API exploitation depth is assessed, the learner must independently build and deploy a small full-stack application — front end, back end, database with parameterized queries, authentication and session handling, logging, and a containerized or cloud deployment — then threat-model it and find and fix a seeded set of weaknesses in *their own* build. Learners who cannot build the system cannot judge findings in it; commercial curricula that skip this produce scanner operators. The same pattern recurs at higher levels: build the domain before attacking it, build the pipeline before securing it, build the detection dataset before tuning rules on it.

Gate failure is diagnostic, not punitive: each gate maps failures back to the prerequisite capabilities in [[#6. Prerequisite methodology]], and the learner repairs the specific gap and re-sits a *different* blinded variant.

---
# PHASE A — Foundations of the Machine (M01, M02, M03, M04, M05, M06, M07, M08, M09, M10, M11, M12, M101, M102, M103, M104, M132)

> [!abstract] Phase goal
> Understand the machine: networks, OS internals, assembly, lab. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M01 — [[M01 Index|The Hacker Mindset & Rules of Engagement]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 30 · Original module preserved · Core Spine: yes

### 1. Module Overview

you think like an attacker AND operate strictly inside the law and a signed scope

### 2. Why This Module Matters

Every later technique is lawful only inside authorization; this module makes scope, consent and stop conditions reflexive before any tool is touched.

### 3. Prerequisites

none — the absolute zero start

### 4. Learning Outcomes

- you think like an attacker AND operate strictly inside the law and a signed scope
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M01 P01 — What Security Actually Is|What Security Actually Is]] — the CIA triad in plain language, with everyday analogies
- **P02** · [[M01 P02 — The Attacker Mindset|The Attacker Mindset]] — thinking in terms of trust, assumptions, and what breaks them
- **P03** · [[M01 P03 — The Threat Landscape|The Threat Landscape]] — script kiddies to organized crime to nation-state APTs, and who targets what
- **P04** · [[M01 P04 — Security Domains Map|Security Domains Map]] — offense, defense, GRC, research — the whole field on one page
- **P05** · [[M01 P05 — The Law You Must Know|The Law You Must Know]] — CFAA, Computer Misuse Act, and their global equivalents, explained simply
- **P06** · [[M01 P06 — Authorization & Scope|Authorization & Scope]] — why "written permission and a boundary" is the only thing between a job and a crime
- **P07** · [[M01 P07 — Rules of Engagement Documents|Rules of Engagement Documents]] — what a real RoE contains and why every engagement starts with one
- **P08** · [[M01 P08 — Responsible & Coordinated Disclosure|Responsible & Coordinated Disclosure]] — the ethics of finding and reporting vulnerabilities
- **P09** · [[M01 P09 — Building an Ethical Compass|Building an Ethical Compass]] — the lines a professional never crosses, and the reputation that depends on it
- **P10** · [[M01 P10 — Your Personal RoE|Your Personal RoE]] — write the charter that governs everything you do in this vault (lab)

### 6. Internal Technical Understanding

- Authorization vs mere technical access
- Scope, rules of engagement and exclusions
- Threat actors, motives and attacker decision cycles
- Legal/ethical boundaries and disclosure duties
- Evidence handling and contemporaneous notes

### 7. Offensive Research Perspective

In lab scenarios, reason how an attacker chooses targets and paths only within a signed scope, treating out-of-scope systems as hard stops.

### 8. Defensive Perspective

Defenders use the same charter to define logging, escalation contacts, emergency stop and data-handling before testing begins.

### 9. Tools and Technologies

- Obsidian — RoE charter and decision log
- Git — versioned scope/checklist history
- Excalidraw — attack-surface sketches
- KeePassXC — lab credential vault

### 10. Laboratory Requirements

Paper/tabletop lab only: a fictional company scope with in/out assets, contacts and stop triggers; no live probing. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: draft a one-page personal RoE and authorization checklist.
- Intermediate: adjudicate ten grey-area scenarios against scope and law.
- Advanced: write a full engagement RoE with escalation, data handling and disclosure clauses.

### 12. Assessment

Blinded scenario set scored against a rubric for scope, legality and stop-condition decisions.

### 13. Expected Deliverables

- Personal RoE charter
- Authorization checklist
- Grey-area scenario adjudications

### 14. Relevant Certifications

foundational for all

### 15. Cross-Module Relationships

- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-115 Technical Guide to Information Security Testing
- PTES Penetration Testing Execution Standard
- OffSec PEN-200 (OSCP) course

---

## M02 — [[M02 Index|How the Internet Really Works]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you can trace a request from keypress to server and back, byte by byte

### 2. Why This Module Matters

You cannot attack or defend what you cannot trace; a single page load exercises DNS, routing, TCP, TLS and HTTP in sequence.

### 3. Prerequisites

M01

### 4. Learning Outcomes

- you can trace a request from keypress to server and back, byte by byte
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M02 P01 — What a Network Actually Is|What a Network Actually Is]] — wires, waves, and agreements, explained for a 10th-grader
- **P02** · [[M02 P02 — Packets|Packets]] — why everything is chopped into envelopes, and what's written on each one
- **P03** · [[M02 P03 — The Layered Model|The Layered Model]] — OSI and TCP-IP; what each layer promises the one above it
- **P04** · [[M02 P04 — IP Addressing & Subnets|IP Addressing & Subnets]] — how machines are named and found on a network
- **P05** · [[M02 P05 — Routing|Routing]] — how a packet crosses the planet through routers it never met
- **P06** · [[M02 P06 — DNS|DNS]] — the phone book of the internet, and why attackers love it
- **P07** · [[M02 P07 — TCP|TCP]] — the reliable-delivery handshake behind every web request
- **P08** · [[M02 P08 — UDP & ICMP|UDP & ICMP]] — speed over reliability, and the protocol behind ping and traceroute
- **P09** · [[M02 P09 — The HTTP Lifecycle|The HTTP Lifecycle]] — what happens between typing a URL and pixels on screen
- **P10** · [[M02 P10 — HTTPS & the Encrypted Web|HTTPS & the Encrypted Web]] — how the padlock works, conceptually, before the deep crypto
- **P11** · [[M02 P11 — NAT, Firewalls & Proxies|NAT, Firewalls & Proxies]] — the boxes between you and the server that reshape traffic
- **P12** · [[M02 P12 — The Full Trace Lab|The Full Trace Lab]] — capture one page load and explain every packet (lab)

### 6. Internal Technical Understanding

- DNS resolution and caching
- IP routing and NAT
- TCP handshake, retransmission and congestion
- TLS handshake placement in the stack
- HTTP request/response and browser rendering

### 7. Offensive Research Perspective

In a capture of your own traffic, identify where an on-path observer could see metadata versus encrypted payload.

### 8. Defensive Perspective

Use the trace to place controls correctly: resolver policy, TLS configuration, HSTS and egress filtering.

### 9. Tools and Technologies

- Wireshark — packet capture and stream following
- dig — DNS queries
- curl — controlled HTTP requests
- traceroute — path discovery
- ss — socket state

### 10. Laboratory Requirements

Isolated VM browsing a local test site; capture only your own traffic and annotate each protocol transition. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: annotate DNS→TCP→TLS→HTTP for one page load.
- Intermediate: explain retransmits, TTLs and NAT translation in the capture.
- Advanced: predict and verify the trace when DNS, MTU or TLS version changes.

### 12. Assessment

Given an unseen PCAP, reconstruct the request timeline and answer protocol questions objectively.

### 13. Expected Deliverables

- Annotated page-load PCAP
- Byte-level request trace diagram
- Protocol Q&A sheet

### 14. Relevant Certifications

Network+ foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M01]]
- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- RFC 9110 HTTP Semantics
- RFC 8446 TLS 1.3
- CompTIA Network+ objectives

---

## M03 — [[M03 Index|Networking Deep — Protocols & Routing]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you reason about protocols and routing well enough to attack and defend them

### 2. Why This Module Matters

Segmentation, routing and name services decide which systems can even reach each other, so they underpin lateral movement and containment alike.

### 3. Prerequisites

M02

### 4. Learning Outcomes

- you reason about protocols and routing well enough to attack and defend them
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M03 P01 — Ethernet & the Link Layer|Ethernet & the Link Layer]] — MAC addresses, switches, and ARP
- **P02** · [[M03 P02 — ARP & Its Abuse|ARP & Its Abuse]] — how machines find each other locally, and how that trust is poisoned
- **P03** · [[M03 P03 — IP In Depth|IP In Depth]] — headers, fragmentation, TTL, and what each field reveals
- **P04** · [[M03 P04 — TCP In Depth|TCP In Depth]] — sequence numbers, flags, window scaling, and the state machine
- **P05** · [[M03 P05 — Routing Protocols|Routing Protocols]] — how routers learn paths: static, OSPF, and the internet's backbone
- **P06** · [[M03 P06 — BGP & the Internet's Trust Model|BGP & the Internet's Trust Model]] — how autonomous systems agree on routes, and why hijacking is possible
- **P07** · [[M03 P07 — DNS Deep|DNS Deep]] — record types, resolution chains, zone transfers, and DNS as an attack surface
- **P08** · [[M03 P08 — DHCP & Network Autoconfiguration|DHCP & Network Autoconfiguration]] — how devices get addresses, and rogue-server risk
- **P09** · [[M03 P09 — VLANs & Network Segmentation|VLANs & Network Segmentation]] — dividing networks, and hopping between the divisions
- **P10** · [[M03 P10 — VPNs & Tunneling Concepts|VPNs & Tunneling Concepts]] — encapsulating one network inside another
- **P11** · [[M03 P11 — IPv6 Reality|IPv6 Reality]] — the address space that's already here and its overlooked attack surface
- **P12** · [[M03 P12 — The Virtual Network Lab|The Virtual Network Lab]] — build and route a segmented topology (lab)

### 6. Internal Technical Understanding

- IPv4/IPv6 addressing and subnetting
- Routing tables, gateways and dynamic routing concepts
- ARP/NDP neighbour resolution
- DHCP and DNS service roles
- VLANs, trunking and inter-VLAN routing
- ICMP and diagnostic traffic

### 7. Offensive Research Perspective

In your virtual network, show how flat routing or a misplaced gateway widens reachability between segments.

### 8. Defensive Perspective

Design segmented routing with default-deny inter-zone policy and validate it with reachability tests.

### 9. Tools and Technologies

- iproute2 — interfaces, routes and neighbours
- tcpdump — segment traffic checks
- GNS3 or EVE-NG — virtual topology
- nmap — authorized reachability verification

### 10. Laboratory Requirements

Multi-subnet virtual network (attacker, server, workstation zones) with no route to the home LAN except controlled management. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: subnet a /24 into four zones and address hosts.
- Intermediate: route between segments and prove isolation with tests.
- Advanced: break and repair ARP/DHCP/DNS faults from captures alone.

### 12. Assessment

Blinded topology exercise: compute subnets/routes and diagnose three injected faults.

### 13. Expected Deliverables

- Segmented topology diagram
- Routing/addressing plan
- Isolation test results

### 14. Relevant Certifications

Network+

### 15. Cross-Module Relationships

- Prerequisites/related: [[M02]]
- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- RFC 8200 IPv6 Specification
- Cisco CCNA / Networking Academy curriculum
- SANS SEC503 Intrusion Detection In-Depth

---

## M04 — [[M04 Index|Packet-Level Analysis & Traffic Craft]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 30 · Original module preserved · Core Spine: yes

### 1. Module Overview

you read raw traffic like a language and craft packets by hand

### 2. Why This Module Matters

Packets are ground truth when logs lie or are absent; reading and crafting them exposes spoofing, scanning and covert channels at mechanism level.

### 3. Prerequisites

M03

### 4. Learning Outcomes

- you read raw traffic like a language and craft packets by hand
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M04 P01 — Wireshark Mastery|Wireshark Mastery]] — filters, follow-stream, and reading a capture like a story
- **P02** · [[M04 P02 — tcpdump on the Wire|tcpdump on the Wire]] — capturing traffic where there's no GUI
- **P03** · [[M04 P03 — Reading Protocols in Hex|Reading Protocols in Hex]] — decoding a packet without the tool holding your hand
- **P04** · [[M04 P04 — Scapy — Crafting Packets by Hand|Scapy — Crafting Packets by Hand]] — building any packet, byte by byte
- **P05** · [[M04 P05 — Traffic Analysis for Detection|Traffic Analysis for Detection]] — spotting scans, beacons, and exfil in a capture
- **P06** · [[M04 P06 — Man-in-the-Middle Positioning|Man-in-the-Middle Positioning]] — how traffic is intercepted on a network you're authorized to test
- **P07** · [[M04 P07 — TLS Traffic Analysis|TLS Traffic Analysis]] — what you can and can't see inside encryption
- **P08** · [[M04 P08 — Beaconing & C2 Traffic Patterns|Beaconing & C2 Traffic Patterns]] — the rhythm that betrays implants
- **P09** · [[M04 P09 — Network Forensics Fundamentals|Network Forensics Fundamentals]] — reconstructing an incident from packets alone
- **P10** · [[M04 P10 — The PCAP Dissection Lab|The PCAP Dissection Lab]] — analyze a real malware capture end to end (lab)

### 6. Internal Technical Understanding

- Ethernet/IP/TCP/UDP header fields and checksums
- TCP flags, sequence numbers and state anomalies
- Fragmentation and reassembly
- DNS/ICMP tunnelling indicators
- PCAP filtering and stream reconstruction

### 7. Offensive Research Perspective

With Scapy on an isolated segment, craft benign probe packets to learn how header fields drive host responses.

### 8. Defensive Perspective

Build Wireshark/tcpdump filters and IDS signatures that flag malformed, spoofed or tunnelling-like traffic.

### 9. Tools and Technologies

- Wireshark — dissection and display filters
- Scapy — packet crafting in lab
- tcpdump — capture filters
- Suricata — signature testing
- tshark — scriptable analysis

### 10. Laboratory Requirements

Host-only virtual segment; craft packets only between your VMs and dissect a provided malware PCAP offline. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: filter a PCAP to one conversation and explain flags.
- Intermediate: craft ICMP/TCP probes and predict replies.
- Advanced: detect spoofing/fragmentation anomalies in a blinded capture.

### 12. Assessment

Timed blinded PCAP analysis with objectively scored findings.

### 13. Expected Deliverables

- Malware PCAP dissection report
- Scapy probe scripts
- Detection filter set

### 14. Relevant Certifications

GCIA foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M03]]
- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SANS SEC503 Intrusion Detection In-Depth
- Wireshark User's Guide
- RFC 9293 Transmission Control Protocol

---

## M05 — [[M05 Index|Linux Internals for Hackers]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you understand Linux deeply enough to escalate on it and detect escalation

### 2. Why This Module Matters

Linux privilege, persistence and detection all reduce to processes, permissions, syscalls and kernel mediation.

### 3. Prerequisites

M02

### 4. Learning Outcomes

- you understand Linux deeply enough to escalate on it and detect escalation
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M05 P01 — The Kernel & User Space Divide|The Kernel & User Space Divide]] — the wall that separates programs from the machine
- **P02** · [[M05 P02 — Processes & the Process Tree|Processes & the Process Tree]] — how programs run, fork, and relate
- **P03** · [[M05 P03 — Virtual Memory in Linux|Virtual Memory in Linux]] — how every process thinks it owns all the RAM
- **P04** · [[M05 P04 — The Filesystem & Everything-Is-a-File|The Filesystem & Everything-Is-a-File]] — the abstraction that runs Unix
- **P05** · [[M05 P05 — Users, Groups & Permissions|Users, Groups & Permissions]] — the classic access model, and where it leaks
- **P06** · [[M05 P06 — SUID, Capabilities & the Privilege Surface|SUID, Capabilities & the Privilege Surface]] — the mechanisms privesc abuses
- **P07** · [[M05 P07 — Syscalls|Syscalls]] — how a program asks the kernel to do anything real
- **P08** · [[M05 P08 — systemd, Services & Cron|systemd, Services & Cron]] — how things start, run, and schedule — and get persisted
- **P09** · [[M05 P09 — Namespaces & cgroups|Namespaces & cgroups]] — the primitives behind containers (and container escapes)
- **P10** · [[M05 P10 — Linux Logging & Auditd|Linux Logging & Auditd]] — what the system records about you
- **P11** · [[M05 P11 — The proc and sys Goldmines|The proc and sys Goldmines]] — the live windows into the kernel attackers and defenders both mine
- **P12** · [[M05 P12 — The Syscall Trace Lab|The Syscall Trace Lab]] — strace and ltrace a binary, map its behavior (lab)

### 6. Internal Technical Understanding

- Processes, threads, signals and namespaces
- Users, groups, capabilities and file permissions
- System calls and the user/kernel boundary
- systemd units and boot sequence
- Filesystem hierarchy, mounts and procfs/sysfs
- Logging: journald and auditd

### 7. Offensive Research Perspective

In a lab VM, trace how a setuid or capability-bearing binary crosses privilege boundaries at syscall level.

### 8. Defensive Perspective

Harden with least-privilege permissions, capability reduction, audit rules and journal review.

### 9. Tools and Technologies

- strace — syscall tracing
- ltrace — library-call tracing
- auditd — syscall/file auditing
- systemctl/journalctl — service and log inspection
- getcap — capability inspection

### 10. Laboratory Requirements

Disposable Linux VM snapshot; trace only your own binaries and revert after permission experiments. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map a process tree, owners and open files.
- Intermediate: strace a utility and explain each syscall class.
- Advanced: audit a service's capabilities and propose a hardened unit.

### 12. Assessment

Unseen strace/audit output interpreted under time with scored answers.

### 13. Expected Deliverables

- Syscall trace map
- Linux hardening checklist
- Hardened systemd unit

### 14. Relevant Certifications

KLCP foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M02]]
- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Linux man-pages (syscalls, capabilities)
- SANS SEC506 Securing Linux/Unix
- OST2 Architecture and OS courses

---

## M06 — [[M06 Index|Windows Internals for Hackers]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 48 · Original module preserved · Core Spine: yes

### 1. Module Overview

you understand Windows deeply enough to attack and defend it, the OS most enterprises run on

### 2. Why This Module Matters

Enterprise Windows security is token, ACL and service architecture; misunderstanding it makes both AD attacks and EDR telemetry opaque.

### 3. Prerequisites

M05

### 4. Learning Outcomes

- you understand Windows deeply enough to attack and defend it, the OS most enterprises run on
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M06 P01 — The Windows Architecture|The Windows Architecture]] — user mode, kernel mode, and the executive
- **P02** · [[M06 P02 — Processes, Threads & Handles|Processes, Threads & Handles]] — the objects everything in Windows is built from
- **P03** · [[M06 P03 — The Registry|The Registry]] — the giant configuration database attackers persist in
- **P04** · [[M06 P04 — Access Tokens & SIDs|Access Tokens & SIDs]] — how Windows decides who you are and what you can do
- **P05** · [[M06 P05 — Windows Authentication|Windows Authentication]] — NTLM, Kerberos, and the secrets in memory
- **P06** · [[M06 P06 — Services & Scheduled Tasks|Services & Scheduled Tasks]] — the auto-start surface for privesc and persistence
- **P07** · [[M06 P07 — DLLs & the Loading Process|DLLs & the Loading Process]] — how code gets into a process, legitimately and not
- **P08** · [[M06 P08 — The Win32 & Native API|The Win32 & Native API]] — the layers a payload can call
- **P09** · [[M06 P09 — UAC & Integrity Levels|UAC & Integrity Levels]] — the elevation model and its bypasses
- **P10** · [[M06 P10 — Windows Event Logging|Windows Event Logging]] — what the OS records, and what defenders watch
- **P11** · [[M06 P11 — WMI & PowerShell as Attack Surface|WMI & PowerShell as Attack Surface]] — the built-in tools that double as weapons
- **P12** · [[M06 P12 — The Process Inspection Lab|The Process Inspection Lab]] — map tokens, handles, and DLLs on a live host (lab)
- **P13** · [[M06 P13 — Windows kernel objects, callbacks, minifilters, ELAM|Windows kernel objects, callbacks, minifilters, ELAM]] — *(2028 addition: Windows Internals & EDR Telemetry Deep)* Windows kernel objects, callbacks, minifilters, ELAM
- **P14** · [[M06 P14 — ETW/ETW-TI providers, Sysmon schema design|ETW/ETW-TI providers, Sysmon schema design]] — *(2028 addition: Windows Internals & EDR Telemetry Deep)* ETW/ETW-TI providers, Sysmon schema design
- **P15** · [[M06 P15 — User/kernel hooking, call-stack enrichment, memory scanning|User/kernel hooking, call-stack enrichment, memory scanning]] — *(2028 addition: Windows Internals & EDR Telemetry Deep)* User/kernel hooking, call-stack enrichment, memory scanning
- **P16** · [[M06 P16 — EDR agent architecture, anti-tampering, blind spots|EDR agent architecture, anti-tampering, blind spots]] — *(2028 addition: Windows Internals & EDR Telemetry Deep)* EDR agent architecture, anti-tampering, blind spots
- **P17** · [[M06 P17 — Linux eBPF detection counterpart|Linux eBPF detection counterpart]] — *(2028 addition: Windows Internals & EDR Telemetry Deep)* Linux eBPF detection counterpart
- **P18** · [[M06 P18 — Lab|Lab]] — *(2028 addition: Windows Internals & EDR Telemetry Deep)* Lab: build mini-EDR telemetry in lab; measure blind spots
- **P19** · [[M06 P19 — (Gemini N3) Windows COM/RPC/ALPC internals|(Gemini N3) Windows COM/RPC/ALPC internals]] — *(2028 addition: Windows Internals & EDR Telemetry Deep)* [Gemini N3] Windows COM/RPC/ALPC internals: activation, marshaling, OXID resolution, ALPC ports, RPC endpoint mapping — mechanism and telemetry in lab systems
- **P20** · [[M06 P20 — (Gemini N3) COM/RPC attack surface analysis and defensive monitoring (eventing, firewallin|(Gemini N3) COM/RPC attack surface analysis and defensive monitoring (eventing, firewallin]] — *(2028 addition: Windows Internals & EDR Telemetry Deep)* [Gemini N3] COM/RPC attack surface analysis and defensive monitoring (eventing, firewalling, least-privilege activation)

### 6. Internal Technical Understanding

- Processes, threads, handles and tokens
- Security descriptors, ACLs and integrity levels
- Registry hives and autostart locations
- Services, drivers and the boot chain
- LSASS and credential material concepts (defensive)
- Event logs and Sysmon telemetry

### 7. Offensive Research Perspective

In a lab host, inspect how token privileges and service ACLs determine what a process may do, using benign test accounts.

### 8. Defensive Perspective

Apply least-privilege service accounts, ACL review, credential guard concepts and Sysmon logging.

### 9. Tools and Technologies

- Process Explorer/Hacker — process/token inspection
- Sysinternals Suite — Autoruns, ProcMon, PsTools
- Sysmon — endpoint telemetry
- Event Viewer — log review
- AccessChk — ACL auditing

### 10. Laboratory Requirements

Isolated Windows VM with test users only; snapshot before ACL/service changes, no real credentials. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map processes, parents, tokens and integrity levels.
- Intermediate: trace a service start with ProcMon and explain registry/file access.
- Advanced: audit ACLs/autostarts and produce a hardening plan.

### 12. Assessment

Blinded host-inspection exercise scored on token/ACL/autostart findings.

### 13. Expected Deliverables

- Windows host map
- ACL/autostart audit
- Sysmon config starter

### 14. Relevant Certifications

OSCP/OSEP foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M05]]
- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Microsoft Windows Internals (Russinovich et al.)
- SANS SEC504 Hacker Tools, Techniques and Incident Handling
- Microsoft Learn Windows security documentation

---

## M07 — [[M07 Index|Command Line & System Control]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 30 · Original module preserved · Core Spine: yes

### 1. Module Overview

the terminal is an extension of your hands on both Linux and Windows

### 2. Why This Module Matters

Fluency at the shell multiplies every later module: enumeration, parsing, automation and recovery all happen here first.

### 3. Prerequisites

M05, M06

### 4. Learning Outcomes

- the terminal is an extension of your hands on both Linux and Windows
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M07 P01 — The Shell Explained|The Shell Explained]] — what actually happens when you press enter
- **P02** · [[M07 P02 — Navigation & File Mastery|Navigation & File Mastery]] — moving and manipulating files at speed
- **P03** · [[M07 P03 — Pipes, Redirection & Composition|Pipes, Redirection & Composition]] — chaining small tools into powerful ones
- **P04** · [[M07 P04 — grep, sed, awk|grep, sed, awk]] — the text-processing trio that parses any output
- **P05** · [[M07 P05 — Bash Scripting for Automation|Bash Scripting for Automation]] — turning repeated commands into tools
- **P06** · [[M07 P06 — PowerShell for Offense & Defense|PowerShell for Offense & Defense]] — Windows' powerful, double-edged shell
- **P07** · [[M07 P07 — Process & Job Control|Process & Job Control]] — foreground, background, and managing long tasks
- **P08** · [[M07 P08 — SSH & Remote Control|SSH & Remote Control]] — keys, tunnels, and operating on remote hosts
- **P09** · [[M07 P09 — System Inspection One-Liners|System Inspection One-Liners]] — the commands that reveal a box's secrets fast
- **P10** · [[M07 P10 — The Recon Automation Lab|The Recon Automation Lab]] — script an enumeration workflow end to end (lab)

### 6. Internal Technical Understanding

- Bash and PowerShell pipelines/objects
- Redirection, quoting and exit codes
- Text processing: grep/sed/awk/jq
- Remote administration: SSH and WinRM concepts
- Script safety: dry-run, logging, idempotence

### 7. Offensive Research Perspective

Automate authorized lab enumeration so output is structured, repeatable and scope-checked before any connection.

### 8. Defensive Perspective

Use the same scripting to collect baselines, diff configurations and automate hardening checks.

### 9. Tools and Technologies

- Bash — Linux automation
- PowerShell — Windows administration
- jq — JSON parsing
- ripgrep — fast search
- tmux — session management

### 10. Laboratory Requirements

Lab VMs only; scripts take an explicit target list, log actions and refuse out-of-scope addresses. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: one-liners to inventory users, ports and services.
- Intermediate: a recon script emitting structured JSON.
- Advanced: cross-platform baseline-diff tool with tests and dry-run mode.

### 12. Assessment

Timed scripting tasks on unseen lab hosts with output checked automatically.

### 13. Expected Deliverables

- Recon automation script
- Baseline collection script
- Shell cheat-sheet (personal)

### 14. Relevant Certifications

KLCP

### 15. Cross-Module Relationships

- Prerequisites/related: [[M05]], [[M06]]
- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- The Linux Command Line (Shotts)
- Microsoft PowerShell documentation
- OffSec PEN-200 (OSCP) course

---

## M08 — [[M08 Index|Computer Architecture & Assembly]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 48 · Original module preserved · Core Spine: yes

### 1. Module Overview

you read x86-64 assembly and reason about registers, the stack, and calling conventions

### 2. Why This Module Matters

Exploitation is applied computer architecture: registers, stack frames and calling conventions explain where control flow can be redirected.

### 3. Prerequisites

M07

### 4. Learning Outcomes

- you read x86-64 assembly and reason about registers, the stack, and calling conventions
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M08 P01 — How a CPU Executes|How a CPU Executes]] — fetch, decode, execute, in the simplest possible terms
- **P02** · [[M08 P02 — Binary, Hex & Endianness|Binary, Hex & Endianness]] — how numbers and bytes actually live in memory
- **P03** · [[M08 P03 — Registers|Registers]] — the CPU's hands: general-purpose, RIP, RSP, RBP, and flags
- **P04** · [[M08 P04 — Memory Layout of a Process|Memory Layout of a Process]] — text, data, heap, stack — the map you'll attack
- **P05** · [[M08 P05 — The Stack|The Stack]] — how functions store locals and return addresses (the exploit target)
- **P06** · [[M08 P06 — x86-64 Assembly Basics|x86-64 Assembly Basics]] — mov, add, jmp, call, ret — reading the machine's language
- **P07** · [[M08 P07 — Calling Conventions|Calling Conventions]] — how arguments and return values move; System V and Windows x64
- **P08** · [[M08 P08 — The Instruction Pointer|The Instruction Pointer]] — why controlling RIP is the whole game
- **P09** · [[M08 P09 — Assembly Control Flow|Assembly Control Flow]] — conditionals and loops at the metal
- **P10** · [[M08 P10 — Reading Compiler Output|Reading Compiler Output]] — mapping C to the assembly it generates
- **P11** · [[M08 P11 — Debuggers as X-Ray Vision|Debuggers as X-Ray Vision]] — GDB and the discipline of watching memory change
- **P12** · [[M08 P12 — The Stack-Frame Trace Lab|The Stack-Frame Trace Lab]] — step through a function and diagram its frame (lab)
- **P13** · [[M08 P13 — ARM64 ISA, registers, calling convention, exception levels|ARM64 ISA, registers, calling convention, exception levels]] — *(2028 addition: ARM64 Architecture & Exploitation)* ARM64 ISA, registers, calling convention, exception levels
- **P14** · [[M08 P14 — ARM64 assembly reading and debugging|ARM64 assembly reading and debugging]] — *(2028 addition: ARM64 Architecture & Exploitation)* ARM64 assembly reading and debugging
- **P15** · [[M08 P15 — Memory model, PAC/BTI/MTE mitigations|Memory model, PAC/BTI/MTE mitigations]] — *(2028 addition: ARM64 Architecture & Exploitation)* Memory model, PAC/BTI/MTE mitigations
- **P16** · [[M08 P16 — Stack/heap exploitation differences vs x86-64|Stack/heap exploitation differences vs x86-64]] — *(2028 addition: ARM64 Architecture & Exploitation)* Stack/heap exploitation differences vs x86-64
- **P17** · [[M08 P17 — Cross-compilation and emulation (QEMU)|Cross-compilation and emulation (QEMU)]] — *(2028 addition: ARM64 Architecture & Exploitation)* Cross-compilation and emulation (QEMU)
- **P18** · [[M08 P18 — Lab|Lab]] — *(2028 addition: ARM64 Architecture & Exploitation)* Lab: exploit a deliberately vulnerable ARM64 lab binary; detect the attempt

### 6. Internal Technical Understanding

- x86-64 registers and instruction encoding basics
- Stack growth, frames and return addresses
- Calling conventions (System V and Windows x64)
- Virtual memory, paging and permissions
- CPU modes, interrupts and syscalls
- Endianness and data representation

### 7. Offensive Research Perspective

In a debugger on your own binary, observe how a function's frame and saved return address are laid out in memory.

### 8. Defensive Perspective

Relate NX, stack canaries and CET/shadow-stack concepts to the hardware mechanisms they enforce.

### 9. Tools and Technologies

- GDB — Linux debugging
- x64dbg — Windows debugging
- Compiler Explorer — C-to-assembly mapping
- objdump — disassembly
- NASM — small assembly programs

### 10. Laboratory Requirements

Local toy binaries compiled by you; debugger-only work, no third-party targets. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: hand-trace registers through a short function.
- Intermediate: diagram stack frames for nested calls.
- Advanced: write and explain a small assembly routine using the correct ABI.

### 12. Assessment

Unseen disassembly traced on paper, scored against actual register/stack state.

### 13. Expected Deliverables

- Stack-frame diagrams
- Assembly routine with commentary
- ABI comparison note

### 14. Relevant Certifications

OSED/OSEE foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M07]]
- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Intel 64 and IA-32 Architectures Software Developer's Manual
- OST2 Architecture 1001/2001
- pwn.college curriculum

---

## M09 — [[M09 Index|Data Structures for Security — Memory, Stacks & Heaps]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 30 · Original module preserved · Core Spine: yes

### 1. Module Overview

you understand memory structures well enough to corrupt and to harden them

### 2. Why This Module Matters

Corruption bugs are data-structure bugs: knowing heap metadata, bounds and lifetimes predicts both exploitability and safe design.

### 3. Prerequisites

M08

### 4. Learning Outcomes

- you understand memory structures well enough to corrupt and to harden them
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M09 P01 — Bytes, Words & Alignment|Bytes, Words & Alignment]] — how data is sized and packed in memory
- **P02** · [[M09 P02 — Arrays & Buffers|Arrays & Buffers]] — contiguous memory, and the overflow that starts everything
- **P03** · [[M09 P03 — The Stack Data Structure|The Stack Data Structure]] — LIFO in theory and in the process's memory
- **P04** · [[M09 P04 — The Heap|The Heap]] — dynamic allocation and why it's a minefield
- **P05** · [[M09 P05 — Pointers|Pointers]] — the concept behind every use-after-free and every corruption
- **P06** · [[M09 P06 — Strings in Memory|Strings in Memory]] — null terminators, lengths, and the bugs they cause
- **P07** · [[M09 P07 — Structs & Objects in Memory|Structs & Objects in Memory]] — layout, padding, and vtables
- **P08** · [[M09 P08 — Linked Structures|Linked Structures]] — the pointers attackers rewrite in heap exploits
- **P09** · [[M09 P09 — How Allocators Work|How Allocators Work]] — a first look at malloc, chunks, and free lists
- **P10** · [[M09 P10 — The Heap Visualization Lab|The Heap Visualization Lab]] — watch allocations and frees in a debugger (lab)

### 6. Internal Technical Understanding

- Arrays, structs, alignment and padding
- Stack vs heap allocation and lifetimes
- Linked lists, trees and hash tables
- glibc heap chunks, bins and metadata concepts
- Use-after-free and double-free mechanisms

### 7. Offensive Research Perspective

In a lab program, visualize allocations/frees to see how a dangling pointer aliases reused memory.

### 8. Defensive Perspective

Choose bounds-checked containers, ownership discipline and allocator hardening; test with sanitizers.

### 9. Tools and Technologies

- GDB with heap inspection — allocation layout
- AddressSanitizer — memory-error detection
- Valgrind — heap profiling/errors
- Python — structure prototypes

### 10. Laboratory Requirements

Self-written C programs in a VM; deliberate bugs stay in toy binaries with no network exposure. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: diagram array/struct layout with padding.
- Intermediate: watch heap chunks across alloc/free cycles.
- Advanced: diagnose a use-after-free with ASan and fix ownership.

### 12. Assessment

Blinded buggy snippets classified by bug class and lifetime error.

### 13. Expected Deliverables

- Memory-layout diagrams
- Heap visualization notes
- Fixed buggy program with tests

### 14. Relevant Certifications

OSED foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M08]]
- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Computer Systems: A Programmer's Perspective (Bryant & O'Hallaron)
- glibc malloc internals documentation
- CWE memory-error entries

---

## M10 — [[M10 Index|Python for Security]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you write your own security tools, exploits, and automation in Python

### 2. Why This Module Matters

Python is the operator's glue: parsers, scanners, protocol clients and report generators you can build instead of waiting for a tool.

### 3. Prerequisites

M07

### 4. Learning Outcomes

- you write your own security tools, exploits, and automation in Python
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M10 P01 — Python Fundamentals Fast|Python Fundamentals Fast]] — variables, types, control flow for people who need to build now
- **P02** · [[M10 P02 — Functions & Modules|Functions & Modules]] — structuring reusable tools
- **P03** · [[M10 P03 — Data Structures in Python|Data Structures in Python]] — lists, dicts, sets for parsing and organizing loot
- **P04** · [[M10 P04 — File & Data Handling|File & Data Handling]] — reading targets, writing results, parsing formats
- **P05** · [[M10 P05 — The requests Library|The requests Library]] — driving HTTP for web attacks and automation
- **P06** · [[M10 P06 — Sockets in Python|Sockets in Python]] — raw network programming for scanners and clients
- **P07** · [[M10 P07 — Regular Expressions|Regular Expressions]] — extracting signal from noisy output
- **P08** · [[M10 P08 — Concurrency for Speed|Concurrency for Speed]] — threads and async to scan and fuzz fast
- **P09** · [[M10 P09 — Interacting with Binaries — pwntools|Interacting with Binaries — pwntools]] — the exploit developer's Swiss army knife
- **P10** · [[M10 P10 — Parsing & Automation|Parsing & Automation]] — turning tool output into structured decisions
- **P11** · [[M10 P11 — Writing Clean Tooling|Writing Clean Tooling]] — argparse, logging, and code you'll reuse for years
- **P12** · [[M10 P12 — The Tooling Lab|The Tooling Lab]] — build a threaded port scanner + a directory/web fuzzer (lab)

### 6. Internal Technical Understanding

- Sockets and concurrency (threads/asyncio)
- HTTP clients and session handling
- Parsing: regex, JSON, binary structs
- CLI design, logging and error handling
- Testing and packaging your tools

### 7. Offensive Research Perspective

Build a threaded port scanner and web fuzzer that only accept lab target lists and rate-limit themselves.

### 8. Defensive Perspective

Reuse the same skills for log parsing, asset inventory and detection-content automation.

### 9. Tools and Technologies

- Python standard library — sockets, asyncio, argparse
- requests/httpx — HTTP clients
- Scapy — packet work
- pytest — tool tests
- pip/venv — isolated environments

### 10. Laboratory Requirements

Targets restricted to lab VMs/localhost by an allowlist in code; default rate limits on. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: TCP connect scanner for one lab host.
- Intermediate: threaded scanner plus banner grabber with JSON output.
- Advanced: modular fuzzer framework with plugins, tests and scope guard.

### 12. Assessment

Build-to-spec tool checked automatically against lab services.

### 13. Expected Deliverables

- Port scanner
- Web fuzzer
- Tool test suite

### 14. Relevant Certifications

OSCP/OSWE tooling

### 15. Cross-Module Relationships

- Prerequisites/related: [[M07]]
- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Python official documentation
- Black Hat Python (Seitz)
- OffSec PEN-200 tooling expectations

---

## M11 — [[M11 Index|C & Systems Programming for Security]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you read and write C, the language of vulnerabilities, kernels, and shellcode

### 2. Why This Module Matters

C is where memory safety is decided manually; reading it fluently is prerequisite to kernel, firmware and exploit work.

### 3. Prerequisites

M09

### 4. Learning Outcomes

- you read and write C, the language of vulnerabilities, kernels, and shellcode
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M11 P01 — Why C Matters to Hackers|Why C Matters to Hackers]] — the language most vulnerabilities and all kernels are written in
- **P02** · [[M11 P02 — C Fundamentals|C Fundamentals]] — types, control flow, and functions
- **P03** · [[M11 P03 — Pointers & Memory in C|Pointers & Memory in C]] — direct memory access, the source of the power and the danger
- **P04** · [[M11 P04 — Arrays, Strings & Buffers|Arrays, Strings & Buffers]] — where overflows are born
- **P05** · [[M11 P05 — Dynamic Memory — malloc & free|Dynamic Memory — malloc & free]] — the heap from the programmer's side
- **P06** · [[M11 P06 — The Dangerous Functions|The Dangerous Functions]] — strcpy, gets, sprintf, and the CVEs they authored
- **P07** · [[M11 P07 — Compilation & Linking|Compilation & Linking]] — from source to ELF/PE, and what the compiler adds
- **P08** · [[M11 P08 — The Standard Library Internals|The Standard Library Internals]] — what glibc does under your calls
- **P09** · [[M11 P09 — Writing Vulnerable Code on Purpose|Writing Vulnerable Code on Purpose]] — building the targets you'll exploit later
- **P10** · [[M11 P10 — Inline Assembly & Intrinsics|Inline Assembly & Intrinsics]] — dropping to the metal from inside C
- **P11** · [[M11 P11 — Reading Real-World C|Reading Real-World C]] — navigating a large codebase for bugs
- **P12** · [[M11 P12 — The Vulnerable-Program Lab|The Vulnerable-Program Lab]] — write, compile, and analyze a buggy binary (lab)

### 6. Internal Technical Understanding

- Pointers, arrays and pointer arithmetic
- Memory management and ownership in C
- Undefined behaviour and integer conversions
- Compilation, linking and ELF layout
- Safer C idioms and compiler warnings/sanitizers

### 7. Offensive Research Perspective

Write, compile and deliberately break your own vulnerable program to observe crash mechanics in a debugger.

### 8. Defensive Perspective

Apply bounds, lifetime and integer checks, then verify with ASan/UBSan and static analysis.

### 9. Tools and Technologies

- gcc/clang — compilation and sanitizers
- GDB — crash analysis
- cppcheck/clang-tidy — static analysis
- make/CMake — builds
- readelf — ELF inspection

### 10. Laboratory Requirements

Toy binaries in an isolated VM; vulnerable builds never exposed as network services beyond host-only lab. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: pointer/array exercises with diagrams.
- Intermediate: a small parser hardened against overflow.
- Advanced: find, explain and fix seeded bugs in a C codebase.

### 12. Assessment

Blinded C code review scored on bugs found and fixes verified by tests.

### 13. Expected Deliverables

- Vulnerable program + analysis
- Hardened parser
- Bug-fix report

### 14. Relevant Certifications

OSED/OSEE foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M09]]
- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- C Programming Language (Kernighan & Ritchie)
- SEI CERT C Coding Standard
- OST2 C/assembly courses

---

## M12 — [[M12 Index|Virtualization & the Attack Lab]]

> [!info] Phase A · Foundations of the Machine · Suggested hours: 42 · Original module preserved · Core Spine: yes

### 1. Module Overview

you have a safe, isolated, legal environment where every later technique runs without touching anything you don't own

### 2. Why This Module Matters

A segmented, snapshotted lab is the safety case for the whole curriculum: it contains malware, RF and exploit work by design.

### 3. Prerequisites

M01

### 4. Learning Outcomes

- you have a safe, isolated, legal environment where every later technique runs without touching anything you don't own
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M12 P01 — Why You Need a Lab|Why You Need a Lab]] — the one place these skills are legal to practice
- **P02** · [[M12 P02 — Virtualization Explained|Virtualization Explained]] — hypervisors, VMs, and how one machine becomes many
- **P03** · [[M12 P03 — Building the Attacker Box|Building the Attacker Box]] — Kali/Parrot setup and tooling
- **P04** · [[M12 P04 — Vulnerable Victim Machines|Vulnerable Victim Machines]] — Metasploitable, VulnHub, and building your own
- **P05** · [[M12 P05 — Network Segmentation for Safety|Network Segmentation for Safety]] — isolating the lab so nothing leaks out
- **P06** · [[M12 P06 — Snapshots & Reproducibility|Snapshots & Reproducibility]] — breaking things freely and resetting instantly
- **P07** · [[M12 P07 — Windows & Active Directory Labs|Windows & Active Directory Labs]] — standing up the enterprise you'll attack
- **P08** · [[M12 P08 — Cloud & Container Labs|Cloud & Container Labs]] — extending the range to modern infrastructure
- **P09** · [[M12 P09 — The Detection Lab|The Detection Lab]] — adding SIEM and EDR so you see your own attacks
- **P10** · [[M12 P10 — The Full-Range Build|The Full-Range Build]] — attacker + victims + AD + monitoring, one topology (lab)
- **P11** · [[M12 P11 — IaC-defined reproducible ranges, snapshot/version discipline|IaC-defined reproducible ranges, snapshot/version discipline]] — *(2028 addition: Lab, Range & Assessment Engineering)* IaC-defined reproducible ranges, snapshot/version discipline
- **P12** · [[M12 P12 — Telemetry baselines and detection-evidence standards|Telemetry baselines and detection-evidence standards]] — *(2028 addition: Lab, Range & Assessment Engineering)* Telemetry baselines and detection-evidence standards
- **P13** · [[M12 P13 — Safety/isolation checklists|Safety/isolation checklists]] — *(2028 addition: Lab, Range & Assessment Engineering)* Safety/isolation checklists: egress, RF containment, credential hygiene, cloud billing guardrails
- **P14** · [[M12 P14 — Assessment rubrics, evidence packs, viva/defence, tiered pass|Assessment rubrics, evidence packs, viva/defence, tiered pass]] — *(2028 addition: Lab, Range & Assessment Engineering)* Assessment rubrics, evidence packs, viva/defence, tiered pass
- **P15** · [[M12 P15 — Capstone target specs|Capstone target specs]] — *(2028 addition: Lab, Range & Assessment Engineering)* Capstone target specs: hardened range (M99), simulated APT (M100), BOM/safety gate (M98)
- **P16** · [[M12 P16 — Lab|Lab]] — *(2028 addition: Lab, Range & Assessment Engineering)* Lab: rebuild M12 range as code; peer-assess with rubric

### 6. Internal Technical Understanding

- Hypervisors and VM isolation boundaries
- Host-only, NAT and bridged networking risks
- Snapshots, clones and golden images
- Lab segmentation and jump-host design
- Backup, rebuild and contamination response

### 7. Offensive Research Perspective

Run attacker/victim/monitoring VMs so offensive exercises never touch the home LAN or internet unintentionally.

### 8. Defensive Perspective

Instrument the lab with logging/IDS so every attack exercise doubles as detection data.

### 9. Tools and Technologies

- VirtualBox/VMware or Proxmox — virtualization
- pfSense/OPNsense — lab firewalling
- Wazuh or Security Onion — monitoring
- Vagrant/Terraform — reproducible VMs
- Wireshark — segment verification

### 10. Laboratory Requirements

Attacker, victim and sensor segments separated by a virtual firewall; internet off by default, snapshots before risky work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: build attacker+victim VMs on host-only network.
- Intermediate: add firewall, monitoring and golden images.
- Advanced: automated rebuild with segmentation tests proving isolation.

### 12. Assessment

Isolation audit: attempt defined escape/reachability checks and verify all are blocked/logged.

### 13. Expected Deliverables

- Lab architecture diagram
- Golden-image build notes
- Isolation test results

### 14. Relevant Certifications

all

### 15. Cross-Module Relationships

- Prerequisites/related: [[M01]]
- Phase: [[Phase A — Foundations of the Machine]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-125 Guide to Security for Full Virtualization
- Security Onion documentation
- SANS SEC504 lab practices

---

## M101 — [[M101 Index|Mathematics for Security]]

> [!info] Phase A · Foundations of the Machine (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Crypto, detection statistics and ML all assume math the MOC never teaches; without it later modules assert rather than derive.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Crypto, detection statistics and ML all assume math the MOC never teaches; without it later modules assert rather than derive.

### 3. Prerequisites

M08

### 4. Learning Outcomes

- Close the verified gap: Crypto, detection statistics and ML all assume math the MOC never teaches; without it later modules assert rather than derive.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M101 P01 — Discrete math|Discrete math]] — Discrete math: logic, sets, combinatorics, graph basics
- **P02** · [[M101 P02 — Probability & statistics|Probability & statistics]] — Probability & statistics: distributions, Bayes, hypothesis testing, false-positive math
- **P03** · [[M101 P03 — Linear algebra|Linear algebra]] — Linear algebra: vectors, matrices, eigenvalues intuition for ML/crypto
- **P04** · [[M101 P04 — Number theory & groups/fields for RSA/DH/ECC|Number theory & groups/fields for RSA/DH/ECC]] — Number theory & groups/fields for RSA/DH/ECC
- **P05** · [[M101 P05 — Information theory & entropy|Information theory & entropy]] — Information theory & entropy
- **P06** · [[M101 P06 — Lab|Lab]] — Lab: implement and break toy RSA/DH; statistical detection threshold exercise

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M08]]
- Phase: [[Phase A — Foundations of the Machine (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Stanford CS255 assumes it; SANS SEC595 data science; OST2 path prerequisites; audit §6.1
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M102 — [[M102 Index|Algorithms & Data Structures for Security]]

> [!info] Phase A · Foundations of the Machine (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Detection, fuzzing, crypto and graph attack-path analysis are algorithmic; complexity intuition separates senior engineers from tool operators.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Detection, fuzzing, crypto and graph attack-path analysis are algorithmic; complexity intuition separates senior engineers from tool operators.

### 3. Prerequisites

M09, M10

### 4. Learning Outcomes

- Close the verified gap: Detection, fuzzing, crypto and graph attack-path analysis are algorithmic; complexity intuition separates senior engineers from tool operators.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M102 P01 — Complexity analysis & data-structure selection|Complexity analysis & data-structure selection]] — Complexity analysis & data-structure selection
- **P02** · [[M102 P02 — Hashing, hash tables, Bloom filters in detection/telemetry|Hashing, hash tables, Bloom filters in detection/telemetry]] — Hashing, hash tables, Bloom filters in detection/telemetry
- **P03** · [[M102 P03 — Trees, graphs, shortest path — applied to BloodHound-style attack path|Trees, graphs, shortest path — applied to BloodHound-style attack path]] — Trees, graphs, shortest path — applied to BloodHound-style attack paths
- **P04** · [[M102 P04 — String algorithms & pattern matching (YARA/Sigma internals)|String algorithms & pattern matching (YARA/Sigma internals)]] — String algorithms & pattern matching (YARA/Sigma internals)
- **P05** · [[M102 P05 — Sorting/searching at telemetry scale|Sorting/searching at telemetry scale]] — Sorting/searching at telemetry scale
- **P06** · [[M102 P06 — Lab|Lab]] — Lab: graph attack-path finder + Bloom-filter log triage

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M09]], [[M10]]
- Phase: [[Phase A — Foundations of the Machine (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SpecterOps BloodHound; Applied Network Defense regex/YARA; audit §6.1
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M103 — [[M103 Index|Compilers, Linkers & Loaders]]

> [!info] Phase A · Foundations of the Machine (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: RE, exploitation, sanitizers and supply-chain security all require knowing how source becomes a loaded process.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: RE, exploitation, sanitizers and supply-chain security all require knowing how source becomes a loaded process.

### 3. Prerequisites

M11

### 4. Learning Outcomes

- Close the verified gap: RE, exploitation, sanitizers and supply-chain security all require knowing how source becomes a loaded process.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M103 P01 — Compiler pipeline, IR, optimisation and undefined behaviour|Compiler pipeline, IR, optimisation and undefined behaviour]] — Compiler pipeline, IR, optimisation and undefined behaviour
- **P02** · [[M103 P02 — ABI, calling conventions, position-independent code|ABI, calling conventions, position-independent code]] — ABI, calling conventions, position-independent code
- **P03** · [[M103 P03 — Static/dynamic linking, GOT/PLT, IAT, loader internals (ELF/PE/Mach-O)|Static/dynamic linking, GOT/PLT, IAT, loader internals (ELF/PE/Mach-O)]] — Static/dynamic linking, GOT/PLT, IAT, loader internals (ELF/PE/Mach-O)
- **P04** · [[M103 P04 — Hardening flags and sanitizer instrumentation|Hardening flags and sanitizer instrumentation]] — Hardening flags and sanitizer instrumentation
- **P05** · [[M103 P05 — Build systems and reproducible builds|Build systems and reproducible builds]] — Build systems and reproducible builds
- **P06** · [[M103 P06 — Lab|Lab]] — Lab: trace a binary from source to loaded process; compare -O0/-O2 disassembly

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M11]]
- Phase: [[Phase A — Foundations of the Machine (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OST2 SecDev + RE trees; Hex-Rays decompiler training; pwn.college Computing 101
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M104 — [[M104 Index|OS Design & Concurrency]]

> [!info] Phase A · Foundations of the Machine (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Kernel exploitation, race conditions, EDR internals and detection all assume OS design and concurrency models.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Kernel exploitation, race conditions, EDR internals and detection all assume OS design and concurrency models.

### 3. Prerequisites

M05, M06

### 4. Learning Outcomes

- Close the verified gap: Kernel exploitation, race conditions, EDR internals and detection all assume OS design and concurrency models.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M104 P01 — Scheduling, processes/threads, IPC design|Scheduling, processes/threads, IPC design]] — Scheduling, processes/threads, IPC design
- **P02** · [[M104 P02 — Virtual memory, paging, TLB, page-table walks|Virtual memory, paging, TLB, page-table walks]] — Virtual memory, paging, TLB, page-table walks
- **P03** · [[M104 P03 — Filesystem design and journaling|Filesystem design and journaling]] — Filesystem design and journaling
- **P04** · [[M104 P04 — Synchronisation, locks, atomics, memory models|Synchronisation, locks, atomics, memory models]] — Synchronisation, locks, atomics, memory models
- **P05** · [[M104 P05 — Async/event-driven architectures and race surfaces|Async/event-driven architectures and race surfaces]] — Async/event-driven architectures and race surfaces
- **P06** · [[M104 P06 — Lab|Lab]] — Lab: build a tiny scheduler/filesystem simulation; reproduce and fix a race

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M05]], [[M06]]
- Phase: [[Phase A — Foundations of the Machine (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OST2 OS/kernel internals 1–2; TrainSec Windows Internals/kernel programming; pwn.college System Security
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M132 — [[M132 Index|Builder Gate: Full-Stack Web & SQL Building]]

> [!info] Phase A · Foundations of the Machine (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Learners cannot deeply attack or defend web systems they have never built. Gemini Round 3 hidden-prerequisite finding, corroborated by PentesterLab code-review and PortSwigger assumptions.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Learners cannot deeply attack or defend web systems they have never built. Gemini Round 3 hidden-prerequisite finding, corroborated by PentesterLab code-review and PortSwigger assumptions.

### 3. Prerequisites

M10, M16

### 4. Learning Outcomes

- Close the verified gap: Learners cannot deeply attack or defend web systems they have never built. Gemini Round 3 hidden-prerequisite finding, corroborated by PentesterLab code-review and PortSwigger assumptions.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M132 P01 — HTTP server/client building; routing, templating, forms, file upload|HTTP server/client building; routing, templating, forms, file upload]] — HTTP server/client building; routing, templating, forms, file upload
- **P02** · [[M132 P02 — SQL schema design, queries, transactions, migrations; ORM vs raw SQL|SQL schema design, queries, transactions, migrations; ORM vs raw SQL]] — SQL schema design, queries, transactions, migrations; ORM vs raw SQL
- **P03** · [[M132 P03 — Authentication, sessions, cookies, CSRF defence implemented by hand|Authentication, sessions, cookies, CSRF defence implemented by hand]] — Authentication, sessions, cookies, CSRF defence implemented by hand
- **P04** · [[M132 P04 — APIs|APIs]] — APIs: REST design, auth tokens, rate limiting, logging/telemetry
- **P05** · [[M132 P05 — Deployment|Deployment]] — Deployment: containers, reverse proxy, TLS, backups, observability
- **P06** · [[M132 P06 — Gate assessment|Gate assessment]] — Gate assessment: ship a small full-stack app, then attack and defend your own build in lab

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M10]], [[M16]]
- Phase: [[Phase A — Foundations of the Machine (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Gemini Builder Gate (Round 3); PentesterLab code-review badges; PortSwigger Academy prerequisites; Secure Code Warrior missions
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---


---

# PHASE B — Security Building Blocks (M13, M14, M15, M16, M17, M18, M19, M20, M110, M111, M122, M124, M127, M131)

> [!abstract] Phase goal
> Security building blocks: crypto, identity, web, architecture. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M13 — [[M13 Index|Cryptography Deep]]

> [!info] Phase B · Security Building Blocks · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you understand cryptographic primitives well enough to break weak implementations and choose strong ones

### 2. Why This Module Matters

Choosing or breaking crypto requires knowing what each primitive actually guarantees — confidentiality, integrity, authenticity — and what it does not.

### 3. Prerequisites

M08

### 4. Learning Outcomes

- you understand cryptographic primitives well enough to break weak implementations and choose strong ones
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M13 P01 — What Cryptography Actually Does|What Cryptography Actually Does]] — confidentiality, integrity, authenticity in plain terms
- **P02** · [[M13 P02 — Encoding vs Encryption vs Hashing|Encoding vs Encryption vs Hashing]] — the distinction beginners always confuse
- **P03** · [[M13 P03 — Symmetric Encryption|Symmetric Encryption]] — AES, block ciphers, and shared secrets
- **P04** · [[M13 P04 — Block Cipher Modes|Block Cipher Modes]] — ECB's fatal flaw, CBC, GCM, and why mode choice matters
- **P05** · [[M13 P05 — Asymmetric Encryption|Asymmetric Encryption]] — RSA, ECC, and the public/private key idea
- **P06** · [[M13 P06 — Hashing|Hashing]] — one-way functions, collisions, and where hashes are used
- **P07** · [[M13 P07 — Password Storage|Password Storage]] — salts, bcrypt, Argon2, and why you never store passwords
- **P08** · [[M13 P08 — Message Authentication & Signatures|Message Authentication & Signatures]] — HMAC and digital signatures
- **P09** · [[M13 P09 — Key Exchange|Key Exchange]] — Diffie-Hellman and agreeing on a secret over a wire
- **P10** · [[M13 P10 — Randomness & Entropy|Randomness & Entropy]] — why weak randomness breaks everything above it
- **P11** · [[M13 P11 — Common Crypto Failures|Common Crypto Failures]] — the implementation mistakes that create real vulnerabilities
- **P12** · [[M13 P12 — The Crypto-Break Lab|The Crypto-Break Lab]] — attack ECB, weak hashes, and predictable tokens (lab)

### 6. Internal Technical Understanding

- Symmetric ciphers, modes and IV/nonce misuse
- Hash functions, HMAC and password hashing
- Public-key crypto, RSA/ECC assumptions
- Randomness and key generation
- Padding oracles and ECB pattern leakage (mechanism)
- Side-channel concepts

### 7. Offensive Research Perspective

In toy implementations, show how ECB leakage or nonce reuse destroys confidentiality without touching real systems.

### 8. Defensive Perspective

Select AEAD, Argon2/bcrypt for passwords, and vetted libraries; never roll production crypto.

### 9. Tools and Technologies

- OpenSSL — primitive experiments
- Python cryptography library — safe APIs
- hashcat/John — lab hash-cracking of self-made hashes
- CyberChef — transform inspection

### 10. Laboratory Requirements

All keys/hashes generated by you for the exercise; toy ciphers clearly labelled non-production. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: implement and break a toy cipher.
- Intermediate: compare hash vs HMAC vs password-hash use cases.
- Advanced: audit a design for nonce, mode and key-management flaws.

### 12. Assessment

Blinded design-audit questions scored on primitive selection and misuse identification.

### 13. Expected Deliverables

- Toy cipher + break writeup
- Crypto selection matrix
- Design audit

### 14. Relevant Certifications

Security+

### 15. Cross-Module Relationships

- Prerequisites/related: [[M08]]
- Phase: [[Phase B — Security Building Blocks]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-38 series (block cipher modes)
- Serious Cryptography (Aumasson)
- Applied Cryptography (Schneier)

---

## M14 — [[M14 Index|Applied Cryptography — TLS, PKI & Real-World Crypto]]

> [!info] Phase B · Security Building Blocks · Suggested hours: 48 · Original module preserved · Core Spine: yes

### 1. Module Overview

you understand how crypto is deployed in the real world and where deployments fail

### 2. Why This Module Matters

Real breaches rarely break math; they break certificates, configuration and key custody — deployment is where crypto succeeds or fails.

### 3. Prerequisites

M13

### 4. Learning Outcomes

- you understand how crypto is deployed in the real world and where deployments fail
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M14 P01 — The TLS Handshake|The TLS Handshake]] — how two strangers agree on a secure channel
- **P02** · [[M14 P02 — Certificates & PKI|Certificates & PKI]] — the chain of trust that backs the padlock
- **P03** · [[M14 P03 — Certificate Authorities|Certificate Authorities]] — who vouches for whom, and what happens when a CA is compromised
- **P04** · [[M14 P04 — HTTPS End to End|HTTPS End to End]] — the full lifecycle of an encrypted request
- **P05** · [[M14 P05 — TLS Versions & Cipher Suites|TLS Versions & Cipher Suites]] — what's strong, what's deprecated, what's dangerous
- **P06** · [[M14 P06 — Certificate Pinning & Trust Stores|Certificate Pinning & Trust Stores]] — hardening and its bypasses
- **P07** · [[M14 P07 — Attacks on TLS|Attacks on TLS]] — downgrade, stripping, and historical breaks explained
- **P08** · [[M14 P08 — JWT & Token Cryptography|JWT & Token Cryptography]] — how modern web tokens are signed, and the alg-none class of bugs
- **P09** · [[M14 P09 — Secrets at Rest|Secrets at Rest]] — encrypting stored data, key management, and HSMs
- **P10** · [[M14 P10 — Crypto in Code Reviews|Crypto in Code Reviews]] — spotting misuse in a real codebase
- **P11** · [[M14 P11 — Post-Quantum Awareness|Post-Quantum Awareness]] — what's coming and why it matters
- **P12** · [[M14 P12 — The TLS Analysis Lab|The TLS Analysis Lab]] — dissect a handshake and grade a server config (lab)
- **P13** · [[M14 P13 — ML-KEM/ML-DSA/SLH-DSA (FIPS 203/204/205), parameter sets and sizes|ML-KEM/ML-DSA/SLH-DSA (FIPS 203/204/205), parameter sets and sizes]] — *(2028 addition: PQC & Crypto Engineering: Migration, Hybrids, Implementation)* ML-KEM/ML-DSA/SLH-DSA (FIPS 203/204/205), parameter sets and sizes
- **P14** · [[M14 P14 — Hybrid key exchange (e.g. X25519MLKEM768), TLS/PKI migration|Hybrid key exchange (e.g. X25519MLKEM768), TLS/PKI migration]] — *(2028 addition: PQC & Crypto Engineering: Migration, Hybrids, Implementation)* Hybrid key exchange (e.g. X25519MLKEM768), TLS/PKI migration
- **P15** · [[M14 P15 — Crypto inventory/CBOM, harvest-now-decrypt-later prioritization|Crypto inventory/CBOM, harvest-now-decrypt-later prioritization]] — *(2028 addition: PQC & Crypto Engineering: Migration, Hybrids, Implementation)* Crypto inventory/CBOM, harvest-now-decrypt-later prioritization
- **P16** · [[M14 P16 — Implementation attacks|Implementation attacks]] — *(2028 addition: PQC & Crypto Engineering: Migration, Hybrids, Implementation)* Implementation attacks: nonce reuse, padding oracles, timing/cache, RNG failure
- **P17** · [[M14 P17 — Key management|Key management]] — *(2028 addition: PQC & Crypto Engineering: Migration, Hybrids, Implementation)* Key management: KMS/HSM, rotation, FIPS 140-3 module constraints
- **P18** · [[M14 P18 — Lab|Lab]] — *(2028 addition: PQC & Crypto Engineering: Migration, Hybrids, Implementation)* Lab: hybrid-TLS lab deployment; measure size/performance breakage

### 6. Internal Technical Understanding

- TLS 1.3 handshake and key schedule
- X.509 certificates, chains and revocation
- PKI trust stores and pinning trade-offs
- Cipher-suite and protocol downgrade risks
- Key storage: HSM/KMS concepts
- ACME and certificate automation

### 7. Offensive Research Perspective

Against your own TLS server, test configuration weaknesses and observe what a client accepts or rejects.

### 8. Defensive Perspective

Harden TLS, automate renewal, monitor expiry/CT logs and protect private keys.

### 9. Tools and Technologies

- OpenSSL s_client — handshake inspection
- testssl.sh — server configuration audit
- Wireshark — TLS dissection
- mkcert — local lab CA
- certbot — ACME automation

### 10. Laboratory Requirements

Local CA and lab web server only; no interception of third-party traffic. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: annotate a TLS handshake capture.
- Intermediate: build a lab CA and issue/revoke certs.
- Advanced: audit and remediate a deliberately weak TLS config.

### 12. Assessment

Unseen TLS config/capture diagnosed with scored findings.

### 13. Expected Deliverables

- TLS handshake annotation
- Lab PKI build
- TLS remediation report

### 14. Relevant Certifications

Security+

### 15. Cross-Module Relationships

- Prerequisites/related: [[M13]]
- Phase: [[Phase B — Security Building Blocks]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- RFC 8446 TLS 1.3
- NIST SP 800-52 Rev. 2 TLS Guidelines
- Mozilla TLS configuration guidelines

---

## M15 — [[M15 Index|Authentication & Identity Systems]]

> [!info] Phase B · Security Building Blocks · Suggested hours: 42 · Original module preserved · Core Spine: yes

### 1. Module Overview

you understand every mainstream auth mechanism and how each is attacked

### 2. Why This Module Matters

Identity is the modern perimeter: sessions, tokens and MFA decide access long after the network lets you in.

### 3. Prerequisites

M14

### 4. Learning Outcomes

- you understand every mainstream auth mechanism and how each is attacked
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M15 P01 — Authentication vs Authorization|Authentication vs Authorization]] — who you are vs what you may do
- **P02** · [[M15 P02 — Password-Based Auth|Password-Based Auth]] — the model, its weaknesses, and secure implementation
- **P03** · [[M15 P03 — Session Management|Session Management]] — cookies, session IDs, and how sessions are stolen
- **P04** · [[M15 P04 — Multi-Factor Authentication|Multi-Factor Authentication]] — TOTP, push, WebAuthn, and MFA fatigue attacks
- **P05** · [[M15 P05 — OAuth2 Deep|OAuth2 Deep]] — delegated authorization and the flows that go wrong
- **P06** · [[M15 P06 — OpenID Connect & SSO|OpenID Connect & SSO]] — federated identity across services
- **P07** · [[M15 P07 — SAML|SAML]] — enterprise SSO and its notorious signature-wrapping bugs
- **P08** · [[M15 P08 — API Keys & Machine Identity|API Keys & Machine Identity]] — non-human auth and its sprawl
- **P09** · [[M15 P09 — Passwordless & Biometrics|Passwordless & Biometrics]] — the future of auth and its new failure modes
- **P10** · [[M15 P10 — The Auth-Bypass Lab|The Auth-Bypass Lab]] — build a login flow and break its assumptions (lab)
- **P11** · [[M15 P11 — WebAuthn/FIDO2 ceremony, attestation, credential management|WebAuthn/FIDO2 ceremony, attestation, credential management]] — *(2028 addition: Modern Authentication: FIDO2, Passkeys & Phishing-Resistant Design)* WebAuthn/FIDO2 ceremony, attestation, credential management
- **P12** · [[M15 P12 — Passkey sync, platform vs roaming authenticators, recovery design|Passkey sync, platform vs roaming authenticators, recovery design]] — *(2028 addition: Modern Authentication: FIDO2, Passkeys & Phishing-Resistant Design)* Passkey sync, platform vs roaming authenticators, recovery design
- **P13** · [[M15 P13 — Phishing-resistant MFA mandates and migration planning|Phishing-resistant MFA mandates and migration planning]] — *(2028 addition: Modern Authentication: FIDO2, Passkeys & Phishing-Resistant Design)* Phishing-resistant MFA mandates and migration planning
- **P14** · [[M15 P14 — Helpdesk/reset-process hardening against AI voice-clone fraud|Helpdesk/reset-process hardening against AI voice-clone fraud]] — *(2028 addition: Modern Authentication: FIDO2, Passkeys & Phishing-Resistant Design)* Helpdesk/reset-process hardening against AI voice-clone fraud
- **P15** · [[M15 P15 — Auth telemetry and anomaly detection|Auth telemetry and anomaly detection]] — *(2028 addition: Modern Authentication: FIDO2, Passkeys & Phishing-Resistant Design)* Auth telemetry and anomaly detection
- **P16** · [[M15 P16 — Lab|Lab]] — *(2028 addition: Modern Authentication: FIDO2, Passkeys & Phishing-Resistant Design)* Lab: deploy passkeys in a lab IdP; test fallback/recovery abuse cases

### 6. Internal Technical Understanding

- Passwords, MFA factors and WebAuthn/passkeys
- Session cookies and token lifetimes
- OAuth 2.0/OIDC flows and grant types
- SAML and federation concepts
- Kerberos/LDAP identity basics
- Account recovery as an attack surface

### 7. Offensive Research Perspective

In a lab login app, demonstrate how weak session handling or recovery flows undermine strong passwords.

### 8. Defensive Perspective

Deploy phishing-resistant MFA, short-lived tokens, secure cookie flags and hardened recovery.

### 9. Tools and Technologies

- Keycloak — lab IdP
- Burp Suite — auth flow inspection
- jwt.io-style local decoder — token inspection (offline)
- OWASP ZAP — session testing

### 10. Laboratory Requirements

Self-hosted IdP and test accounts only; no real user credentials or tokens. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map a login flow and cookie flags.
- Intermediate: configure OIDC + MFA in Keycloak.
- Advanced: threat-model recovery and token theft, then harden.

### 12. Assessment

Blinded auth-flow diagrams scored on flaw identification and fixes.

### 13. Expected Deliverables

- Auth flow maps
- Keycloak lab config
- Identity hardening plan

### 14. Relevant Certifications

OSWA foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M14]]
- Phase: [[Phase B — Security Building Blocks]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-63 Digital Identity Guidelines
- OAuth 2.0 / OpenID Connect specifications
- OWASP Authentication Cheat Sheet

---

## M16 — [[M16 Index|Web Fundamentals & Browser Internals]]

> [!info] Phase B · Security Building Blocks · Suggested hours: 48 · Original module preserved · Core Spine: yes

### 1. Module Overview

you understand the web platform deeply enough to attack every layer of it

### 2. Why This Module Matters

Web attacks exploit the gap between browser, server and user intent; the platform model explains every bug class in Phase D.

### 3. Prerequisites

M02

### 4. Learning Outcomes

- you understand the web platform deeply enough to attack every layer of it
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M16 P01 — The Request-Response Model|The Request-Response Model]] — the conversation every web app is built on
- **P02** · [[M16 P02 — HTTP Methods, Headers & Status Codes|HTTP Methods, Headers & Status Codes]] — the full vocabulary of the protocol
- **P03** · [[M16 P03 — Cookies & Session State|Cookies & Session State]] — how the stateless web remembers you
- **P04** · [[M16 P04 — The Browser Rendering Pipeline|The Browser Rendering Pipeline]] — from HTML to pixels, and where scripts run
- **P05** · [[M16 P05 — The DOM & JavaScript Execution|The DOM & JavaScript Execution]] — the model XSS abuses
- **P06** · [[M16 P06 — The Same-Origin Policy|The Same-Origin Policy]] — the browser's core security boundary
- **P07** · [[M16 P07 — CORS|CORS]] — how origins are allowed to talk, and how it's misconfigured
- **P08** · [[M16 P08 — Content Security Policy|Content Security Policy]] — the header that mitigates XSS, and its bypasses
- **P09** · [[M16 P09 — Web Storage & Client State|Web Storage & Client State]] — localStorage, IndexedDB, and client-side secrets
- **P10** · [[M16 P10 — Modern Web — SPAs & APIs|Modern Web — SPAs & APIs]] — how today's apps split front and back end
- **P11** · [[M16 P11 — WebSockets & Server-Sent Events|WebSockets & Server-Sent Events]] — real-time channels and their attack surface
- **P12** · [[M16 P12 — The Web-Platform Map Lab|The Web-Platform Map Lab]] — diagram the security model of a real app (lab)
- **P13** · [[M16 P13 — JVM bytecode, class loading, GC, deserialization surfaces|JVM bytecode, class loading, GC, deserialization surfaces]] — *(2028 addition: Language Internals II: JVM, .NET & JS Engines)* JVM bytecode, class loading, GC, deserialization surfaces
- **P14** · [[M16 P14 — NET CLR, IL, assemblies, reflection abuse surfaces|NET CLR, IL, assemblies, reflection abuse surfaces]] — *(2028 addition: Language Internals II: JVM, .NET & JS Engines)* .NET CLR, IL, assemblies, reflection abuse surfaces
- **P15** · [[M16 P15 — JS engines|JS engines]] — *(2028 addition: Language Internals II: JVM, .NET & JS Engines)* JS engines: JIT compilation, hidden classes, sandbox boundaries
- **P16** · [[M16 P16 — Managed-code reversing (dnSpy/ILSpy, jadx) and patch diffing|Managed-code reversing (dnSpy/ILSpy, jadx) and patch diffing]] — *(2028 addition: Language Internals II: JVM, .NET & JS Engines)* Managed-code reversing (dnSpy/ILSpy, jadx) and patch diffing
- **P17** · [[M16 P17 — GC/memory-safety failure modes|GC/memory-safety failure modes]] — *(2028 addition: Language Internals II: JVM, .NET & JS Engines)* GC/memory-safety failure modes
- **P18** · [[M16 P18 — Lab|Lab]] — *(2028 addition: Language Internals II: JVM, .NET & JS Engines)* Lab: audit a small Java and .NET service end-to-end

### 6. Internal Technical Understanding

- HTTP methods, headers, cookies and caching
- Same-origin policy and CORS
- DOM, rendering and JavaScript execution
- Content Security Policy and sandboxing
- Browser storage and service workers

### 7. Offensive Research Perspective

In a lab app, trace how origin boundaries and cookie scope decide what script may read or send.

### 8. Defensive Perspective

Set CSP, cookie flags, CORS allowlists and security headers, then verify in browser devtools.

### 9. Tools and Technologies

- Browser DevTools — network/DOM inspection
- Burp Suite — request interception
- OWASP ZAP — passive scanning
- curl — raw HTTP

### 10. Laboratory Requirements

Local vulnerable-app containers on host-only network with test accounts. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map one page's requests, origins and cookies.
- Intermediate: explain SOP/CORS outcomes for given scenarios.
- Advanced: design CSP/headers for an app and test breakage.

### 12. Assessment

Scenario quiz on origins/CORS/cookies plus a header-hardening check.

### 13. Expected Deliverables

- Request lifecycle map
- Browser security model note
- Hardened header set

### 14. Relevant Certifications

OSWA foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M02]]
- Phase: [[Phase B — Security Building Blocks]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP Web Security Testing Guide
- MDN Web Docs (HTTP, CORS, CSP)
- PortSwigger Web Security Academy

---

## M17 — [[M17 Index|Databases & Storage Security]]

> [!info] Phase B · Security Building Blocks · Suggested hours: 42 · Original module preserved · Core Spine: yes

### 1. Module Overview

you understand data stores well enough to exploit injection and prevent leaks

### 2. Why This Module Matters

Data stores concentrate value; injection, excessive privilege and unencrypted backups turn one bug into a full breach.

### 3. Prerequisites

M16

### 4. Learning Outcomes

- you understand data stores well enough to exploit injection and prevent leaks
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M17 P01 — Relational Databases|Relational Databases]] — tables, keys, and how SQL queries execute
- **P02** · [[M17 P02 — The SQL Injection Surface|The SQL Injection Surface]] — where user input meets a query, and what goes wrong
- **P03** · [[M17 P03 — NoSQL Databases|NoSQL Databases]] — document/key-value stores and their own injection class
- **P04** · [[M17 P04 — ORMs & Query Builders|ORMs & Query Builders]] — the abstractions that help and the ones that lull
- **P05** · [[M17 P05 — Database Authentication & Access Control|Database Authentication & Access Control]] — least privilege for data
- **P06** · [[M17 P06 — Data at Rest Encryption|Data at Rest Encryption]] — TDE, column encryption, and their limits
- **P07** · [[M17 P07 — Backups & Data Leaks|Backups & Data Leaks]] — the exposed dumps and buckets behind countless breaches
- **P08** · [[M17 P08 — Caching Layers — Redis & Memcached|Caching Layers — Redis & Memcached]] — fast stores and their exposure risks
- **P09** · [[M17 P09 — Database Hardening|Database Hardening]] — configuring a data store to resist attack
- **P10** · [[M17 P10 — The Injection & Fix Lab|The Injection & Fix Lab]] — exploit a vulnerable query, then parameterize it (lab)
- **P11** · [[M17 P11 — Data classification, labelling, handling standards|Data classification, labelling, handling standards]] — *(2028 addition: Data Security Engineering: Classification, DSPM & DLP)* Data classification, labelling, handling standards
- **P12** · [[M17 P12 — DSPM discovery across cloud/SaaS/endpoints|DSPM discovery across cloud/SaaS/endpoints]] — *(2028 addition: Data Security Engineering: Classification, DSPM & DLP)* DSPM discovery across cloud/SaaS/endpoints
- **P13** · [[M17 P13 — DLP design, false-positive economics, insider-risk signals|DLP design, false-positive economics, insider-risk signals]] — *(2028 addition: Data Security Engineering: Classification, DSPM & DLP)* DLP design, false-positive economics, insider-risk signals
- **P14** · [[M17 P14 — Tokenization, format-preserving encryption, key separation|Tokenization, format-preserving encryption, key separation]] — *(2028 addition: Data Security Engineering: Classification, DSPM & DLP)* Tokenization, format-preserving encryption, key separation
- **P15** · [[M17 P15 — Data exfiltration detection (staging, compression, egress)|Data exfiltration detection (staging, compression, egress)]] — *(2028 addition: Data Security Engineering: Classification, DSPM & DLP)* Data exfiltration detection (staging, compression, egress)
- **P16** · [[M17 P16 — Lab|Lab]] — *(2028 addition: Data Security Engineering: Classification, DSPM & DLP)* Lab: classify and protect lab data store; detect staged exfiltration

### 6. Internal Technical Understanding

- Relational model, queries and transactions
- Parameterized queries vs string building
- DB accounts, roles and least privilege
- Encryption at rest/in transit and backups
- NoSQL/document store injection shapes
- Audit logging of queries

### 7. Offensive Research Perspective

In a lab app, show how unsanitized input changes query logic, then prove parameterization neutralizes it.

### 8. Defensive Perspective

Apply least-privilege DB users, parameterized access, encrypted backups and query auditing.

### 9. Tools and Technologies

- PostgreSQL/MySQL — lab databases
- sqlmap — authorized lab verification only
- DBeaver — schema inspection
- OWASP ZAP — injection checks

### 10. Laboratory Requirements

Disposable database containers with synthetic data; injection tests only against your app. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: write safe parameterized CRUD.
- Intermediate: exploit then patch a vulnerable query layer.
- Advanced: design roles, encryption and backup-restore test.

### 12. Assessment

Blinded code snippets classified safe/unsafe with fix verification.

### 13. Expected Deliverables

- Patched query layer
- DB privilege design
- Backup/restore evidence

### 14. Relevant Certifications

OSWA foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M16]]
- Phase: [[Phase B — Security Building Blocks]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP SQL Injection Prevention Cheat Sheet
- CIS Database Benchmarks
- PostgreSQL security documentation

---

## M18 — [[M18 Index|Secure Coding Principles]]

> [!info] Phase B · Security Building Blocks · Suggested hours: 42 · Original module preserved · Core Spine: yes

### 1. Module Overview

you write code that resists the attacks you're learning, and spot insecure code in review

### 2. Why This Module Matters

Secure coding is cheaper than incident response: input handling, output encoding and error design prevent whole bug classes.

### 3. Prerequisites

M11, M16

### 4. Learning Outcomes

- you write code that resists the attacks you're learning, and spot insecure code in review
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M18 P01 — Why Software Is Insecure|Why Software Is Insecure]] — the systemic reasons bugs ship
- **P02** · [[M18 P02 — Input Validation|Input Validation]] — never trusting the client, allowlists over denylists
- **P03** · [[M18 P03 — Output Encoding|Output Encoding]] — the correct defense against injection in the right context
- **P04** · [[M18 P04 — Parameterization & Safe APIs|Parameterization & Safe APIs]] — designing away whole bug classes
- **P05** · [[M18 P05 — Authentication & Session Best Practices|Authentication & Session Best Practices]] — building auth that doesn't leak
- **P06** · [[M18 P06 — Access Control in Code|Access Control in Code]] — enforcing authorization on every path
- **P07** · [[M18 P07 — Error Handling & Information Disclosure|Error Handling & Information Disclosure]] — failing without leaking
- **P08** · [[M18 P08 — Secrets in Code|Secrets in Code]] — the credentials that end up in git history
- **P09** · [[M18 P09 — Dependency & Supply-Chain Hygiene|Dependency & Supply-Chain Hygiene]] — the code you didn't write but are responsible for
- **P10** · [[M18 P10 — The Secure-Code Review Lab|The Secure-Code Review Lab]] — audit an insecure app and remediate it (lab)
- **P11** · [[M18 P11 — ASVS 5.0 requirements and L1/L2/L3 scoping|ASVS 5.0 requirements and L1/L2/L3 scoping]] — *(2028 addition: Secure Coding by Language/Framework & ASVS Verification)* ASVS 5.0 requirements and L1/L2/L3 scoping
- **P12** · [[M18 P12 — WSTG test procedures and reporting|WSTG test procedures and reporting]] — *(2028 addition: Secure Coding by Language/Framework & ASVS Verification)* WSTG test procedures and reporting
- **P13** · [[M18 P13 — Secure patterns in learner stack (e.g. Java/Spring, Python/Django, Node, Go)|Secure patterns in learner stack (e.g. Java/Spring, Python/Django, Node, Go)]] — *(2028 addition: Secure Coding by Language/Framework & ASVS Verification)* Secure patterns in learner stack (e.g. Java/Spring, Python/Django, Node, Go)
- **P14** · [[M18 P14 — Code-review method and language sink catalogues|Code-review method and language sink catalogues]] — *(2028 addition: Secure Coding by Language/Framework & ASVS Verification)* Code-review method and language sink catalogues
- **P15** · [[M18 P15 — Threat modelling per feature (Cornucopia/Threat Dragon style)|Threat modelling per feature (Cornucopia/Threat Dragon style)]] — *(2028 addition: Secure Coding by Language/Framework & ASVS Verification)* Threat modelling per feature (Cornucopia/Threat Dragon style)
- **P16** · [[M18 P16 — Lab|Lab]] — *(2028 addition: Secure Coding by Language/Framework & ASVS Verification)* Lab: ASVS-audit a lab app; fix findings in-framework

### 6. Internal Technical Understanding

- Input validation and canonicalization
- Output encoding by context
- Authentication/authorization checks in code
- Error handling and information leakage
- Dependency and supply-chain hygiene
- Code review and SAST triage

### 7. Offensive Research Perspective

Review a deliberately insecure lab app and trace each flaw from source to sink before patching.

### 8. Defensive Perspective

Add validation, encoding, authz checks and tests; gate merges with SAST and dependency scanning.

### 9. Tools and Technologies

- Semgrep — static analysis rules
- CodeQL — semantic queries
- OWASP Dependency-Check — vulnerable deps
- git — fix history
- pytest — regression tests

### 10. Laboratory Requirements

Local insecure app (e.g. OWASP Juice Shop-style lab) with synthetic data. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: fix XSS/SQLi in sample code with tests.
- Intermediate: review an app and rank findings by exploitability.
- Advanced: write Semgrep rules for your team's bug patterns.

### 12. Assessment

Seeded-bug codebase: findings and verified fixes scored blind.

### 13. Expected Deliverables

- Code review report
- Patched app + tests
- Custom SAST rules

### 14. Relevant Certifications

OSWE foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M11]], [[M16]]
- Phase: [[Phase B — Security Building Blocks]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP Application Security Verification Standard (ASVS)
- SEI CERT Secure Coding Standards
- SANS SEC522 Defending Web Applications

---

## M19 — [[M19 Index|Security Architecture & Threat Modeling]]

> [!info] Phase B · Security Building Blocks · Suggested hours: 30 · Original module preserved · Core Spine: yes

### 1. Module Overview

you reason about systems as an architect — finding weaknesses in design before code exists

### 2. Why This Module Matters

Architecture flaws survive perfect code: trust boundaries, data flows and abuse cases must be designed, not patched.

### 3. Prerequisites

M18

### 4. Learning Outcomes

- you reason about systems as an architect — finding weaknesses in design before code exists
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M19 P01 — Thinking in Systems|Thinking in Systems]] — trust boundaries, data flows, and attack surface
- **P02** · [[M19 P02 — Threat Modeling with STRIDE|Threat Modeling with STRIDE]] — systematically enumerating what can go wrong
- **P03** · [[M19 P03 — Attack Trees & Kill Chains|Attack Trees & Kill Chains]] — modeling how an attacker actually reaches a goal
- **P04** · [[M19 P04 — Defense in Depth|Defense in Depth]] — layering controls so one failure isn't fatal
- **P05** · [[M19 P05 — Least Privilege & Segmentation|Least Privilege & Segmentation]] — limiting the blast radius by design
- **P06** · [[M19 P06 — Secure Design Patterns|Secure Design Patterns]] — the reusable architectures that resist attack
- **P07** · [[M19 P07 — Failure Modes & Fail-Safe Defaults|Failure Modes & Fail-Safe Defaults]] — deciding what happens when things break
- **P08** · [[M19 P08 — Risk Assessment|Risk Assessment]] — likelihood, impact, and where to spend defense budget
- **P09** · [[M19 P09 — Security Requirements & Reviews|Security Requirements & Reviews]] — baking security into the design process
- **P10** · [[M19 P10 — The Threat-Model Lab|The Threat-Model Lab]] — produce a full STRIDE model of an application (lab)

### 6. Internal Technical Understanding

- Trust boundaries and data-flow diagrams
- STRIDE and attack trees
- Zero-trust and defence-in-depth patterns
- Secrets management architecture
- Logging/audit design
- Risk acceptance and compensating controls

### 7. Offensive Research Perspective

Threat-model a lab system from an attacker's path perspective to find design-level entry points.

### 8. Defensive Perspective

Convert threats into controls, owners and verification tests in the architecture record.

### 9. Tools and Technologies

- OWASP Threat Dragon — threat modelling
- draw.io/Excalidraw — DFDs
- MITRE ATT&CK — adversary techniques
- NIST CSF — control mapping

### 10. Laboratory Requirements

Paper/design lab using a fictional or self-built app; no production data. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: DFD + STRIDE for a login system.
- Intermediate: attack tree with cost/impact ranking.
- Advanced: full architecture review with residual-risk register.

### 12. Assessment

Blinded architecture diagram scored on threats and controls identified.

### 13. Expected Deliverables

- Threat model
- Control mapping
- Residual-risk register

### 14. Relevant Certifications

CISSP concepts

### 15. Cross-Module Relationships

- Prerequisites/related: [[M18]]
- Phase: [[Phase B — Security Building Blocks]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-160 Systems Security Engineering
- Threat Modeling: Designing for Security (Shostack)
- OWASP Threat Modeling Cheat Sheet

---

## M20 — [[M20 Index|Vulnerability Management & the CVE Lifecycle]]

> [!info] Phase B · Security Building Blocks · Suggested hours: 30 · Original module preserved · Core Spine: yes

### 1. Module Overview

you understand how vulnerabilities are tracked, scored, and remediated across an organization

### 2. Why This Module Matters

Unpatched known flaws are the most exploited; vulnerability management turns scanner noise into risk-ordered remediation.

### 3. Prerequisites

M19

### 4. Learning Outcomes

- you understand how vulnerabilities are tracked, scored, and remediated across an organization
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M20 P01 — What a Vulnerability Is|What a Vulnerability Is]] — bug vs vulnerability vs exploit
- **P02** · [[M20 P02 — The CVE System|The CVE System]] — how the world names and catalogs vulnerabilities
- **P03** · [[M20 P03 — CVSS Scoring|CVSS Scoring]] — reading and computing severity, and its limits
- **P04** · [[M20 P04 — Vulnerability Scanning|Vulnerability Scanning]] — Nessus, OpenVAS, and reading their output critically
- **P05** · [[M20 P05 — Triage & Prioritization|Triage & Prioritization]] — separating the urgent from the noise
- **P06** · [[M20 P06 — Patch Management|Patch Management]] — the operational reality of fixing at scale
- **P07** · [[M20 P07 — Exploit Prediction & Threat Context|Exploit Prediction & Threat Context]] — EPSS, KEV, and what's actually being used
- **P08** · [[M20 P08 — Risk Acceptance & Compensating Controls|Risk Acceptance & Compensating Controls]] — when you can't patch
- **P09** · [[M20 P09 — Disclosure Programs|Disclosure Programs]] — how organizations receive and handle reports
- **P10** · [[M20 P10 — The Vuln-Management Lab|The Vuln-Management Lab]] — scan, triage, and plan remediation for the lab range (lab)

### 6. Internal Technical Understanding

- CVE, CWE, CVSS and EPSS concepts
- Asset inventory as prerequisite
- Scanner operation and false positives
- Patch prioritization and SLAs
- Compensating controls and exceptions
- Disclosure and coordinated timelines

### 7. Offensive Research Perspective

In a lab network, correlate scan findings with asset exposure to see which flaws an attacker reaches first.

### 8. Defensive Perspective

Build triage by exploitability and exposure, track SLA breaches and verify fixes by rescan.

### 9. Tools and Technologies

- Nessus/OpenVAS — vulnerability scanning
- Nmap NSE — service checks
- FIRST EPSS — exploitation probability
- DefectDojo — finding management

### 10. Laboratory Requirements

Scan only lab VMs you own; snapshots allow patch/rollback comparison. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: scan lab hosts and explain top findings.
- Intermediate: triage by CVSS+EPSS+exposure into a plan.
- Advanced: run a patch cycle with exception process and metrics.

### 12. Assessment

Given scan output, produce a prioritized plan scored against a rubric.

### 13. Expected Deliverables

- Triage report
- Remediation plan with SLAs
- Rescan verification

### 14. Relevant Certifications

Security+

### 15. Cross-Module Relationships

- Prerequisites/related: [[M19]]
- Phase: [[Phase B — Security Building Blocks]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-40 Patch Management
- FIRST CVSS specification
- CISA Known Exploited Vulnerabilities catalog

---

## M110 — [[M110 Index|DNS, BGP & Email Security Engineering]]

> [!info] Phase B · Security Building Blocks (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Phishing/BEC and domain hijack are modal incidents; M25/M27 attack email that no module teaches learners to defend.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Phishing/BEC and domain hijack are modal incidents; M25/M27 attack email that no module teaches learners to defend.

### 3. Prerequisites

M03, M25

### 4. Learning Outcomes

- Close the verified gap: Phishing/BEC and domain hijack are modal incidents; M25/M27 attack email that no module teaches learners to defend.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M110 P01 — DNSSEC, DoH/DoT, RPZ, tunnelling detection|DNSSEC, DoH/DoT, RPZ, tunnelling detection]] — DNSSEC, DoH/DoT, RPZ, tunnelling detection
- **P02** · [[M110 P02 — BGP security|BGP security]] — BGP security: RPKI/ROV, hijack detection, peering hygiene
- **P03** · [[M110 P03 — SPF/DKIM/DMARC design, alignment, reporting|SPF/DKIM/DMARC design, alignment, reporting]] — SPF/DKIM/DMARC design, alignment, reporting
- **P04** · [[M110 P04 — Email gateway, BEC defence, lookalike-domain monitoring|Email gateway, BEC defence, lookalike-domain monitoring]] — Email gateway, BEC defence, lookalike-domain monitoring
- **P05** · [[M110 P05 — Domain/registrar hardening and certificate-transparency monitoring|Domain/registrar hardening and certificate-transparency monitoring]] — Domain/registrar hardening and certificate-transparency monitoring
- **P06** · [[M110 P06 — Lab|Lab]] — Lab: secure a lab domain end-to-end; simulate BEC and detect it

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M03]], [[M25]]
- Phase: [[Phase B — Security Building Blocks (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- CyberDefenders CCDL phishing/email; BTL1 phishing analysis; SANS SEC401/511; Applied Network Defense DNS/C2 hunting
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M111 — [[M111 Index|Secure SDLC & AppSec Tooling: SAST/DAST/SCA/SBOM/Provenance]]

> [!info] Phase B · Security Building Blocks (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Exploitation without build-time prevention leaves the supply-chain attack surface — the flagship 2028 incident class — untaught.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Exploitation without build-time prevention leaves the supply-chain attack surface — the flagship 2028 incident class — untaught.

### 3. Prerequisites

M18

### 4. Learning Outcomes

- Close the verified gap: Exploitation without build-time prevention leaves the supply-chain attack surface — the flagship 2028 incident class — untaught.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M111 P01 — Secure SDLC models, SSDF, SAMM, release gates|Secure SDLC models, SSDF, SAMM, release gates]] — Secure SDLC models, SSDF, SAMM, release gates
- **P02** · [[M111 P02 — SAST/DAST/IAST selection, tuning, triage economics|SAST/DAST/IAST selection, tuning, triage economics]] — SAST/DAST/IAST selection, tuning, triage economics
- **P03** · [[M111 P03 — SCA reachability, licence and malicious-dependency defence|SCA reachability, licence and malicious-dependency defence]] — SCA reachability, licence and malicious-dependency defence
- **P04** · [[M111 P04 — SBOM generation/consumption, VEX, CycloneDX|SBOM generation/consumption, VEX, CycloneDX]] — SBOM generation/consumption, VEX, CycloneDX
- **P05** · [[M111 P05 — Provenance, signing, SLSA levels, build integrity|Provenance, signing, SLSA levels, build integrity]] — Provenance, signing, SLSA levels, build integrity
- **P06** · [[M111 P06 — Lab|Lab]] — Lab: instrument a lab repo with SAST/SCA/secrets/SBOM; break and fix the pipeline

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M18]]
- Phase: [[Phase B — Security Building Blocks (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP SAMM/ASVS/CycloneDX; GitHub GH-500; GitLab Security Essentials; Snyk/SCW; SANS SEC540
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M122 — [[M122 Index|GRC, Risk & Regulatory Engineering]]

> [!info] Phase B · Security Building Blocks (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Senior operators must produce audit-grade evidence and map regulations to controls with deadlines; GRC is near-absent.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Senior operators must produce audit-grade evidence and map regulations to controls with deadlines; GRC is near-absent.

### 3. Prerequisites

M19

### 4. Learning Outcomes

- Close the verified gap: Senior operators must produce audit-grade evidence and map regulations to controls with deadlines; GRC is near-absent.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M122 P01 — Frameworks|Frameworks]] — Frameworks: NIST CSF 2.0, 800-53, RMF, CIS Controls, ISO 27001
- **P02** · [[M122 P02 — Control design, evidence, testing, continuous monitoring|Control design, evidence, testing, continuous monitoring]] — Control design, evidence, testing, continuous monitoring
- **P03** · [[M122 P03 — Quantified risk (FAIR), risk registers, treatment decisions|Quantified risk (FAIR), risk registers, treatment decisions]] — Quantified risk (FAIR), risk registers, treatment decisions
- **P04** · [[M122 P04 — Regulatory mapping|Regulatory mapping]] — Regulatory mapping: EU AI Act, DORA, NIS2, CRA, sector rules
- **P05** · [[M122 P05 — Third-party/supply-chain risk with technical validation|Third-party/supply-chain risk with technical validation]] — Third-party/supply-chain risk with technical validation
- **P06** · [[M122 P06 — Lab|Lab]] — Lab: build a control-evidence pack for the M12 range; defend it in mock audit

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M19]]
- Phase: [[Phase B — Security Building Blocks (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- ISC2 CISSP/CGRC; ISACA CISM/CRISC/CISA; SANS SEC566/LDR514; CompTIA SecurityX; NIST frameworks
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M124 — [[M124 Index|Exposure Management & Attack-Surface Management]]

> [!info] Phase B · Security Building Blocks (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Exposure prioritization (assets × exploitability × identity × data) replaced scanner operation as the discipline.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Exposure prioritization (assets × exploitability × identity × data) replaced scanner operation as the discipline.

### 3. Prerequisites

M20

### 4. Learning Outcomes

- Close the verified gap: Exposure prioritization (assets × exploitability × identity × data) replaced scanner operation as the discipline.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M124 P01 — Asset inventory and external attack-surface discovery|Asset inventory and external attack-surface discovery]] — Asset inventory and external attack-surface discovery
- **P02** · [[M124 P02 — Exploitability prioritization|Exploitability prioritization]] — Exploitability prioritization: KEV/EPSS, reachability, identity context
- **P03** · [[M124 P03 — Attack-path/exposure graphs and remediation SLA economics|Attack-path/exposure graphs and remediation SLA economics]] — Attack-path/exposure graphs and remediation SLA economics
- **P04** · [[M124 P04 — Continuous validation and purple-team feedback|Continuous validation and purple-team feedback]] — Continuous validation and purple-team feedback
- **P05** · [[M124 P05 — Metrics that survive executive scrutiny|Metrics that survive executive scrutiny]] — Metrics that survive executive scrutiny
- **P06** · [[M124 P06 — Lab|Lab]] — Lab: build exposure register for lab estate; prioritize under fixed budget

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M20]]
- Phase: [[Phase B — Security Building Blocks (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Tenable One/TruRisk; Qualys VMDR/ETM/CSAM; Wiz attack paths; SANS LDR516; Immersive Detectify ASM
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M127 — [[M127 Index|Privacy Engineering & PETs]]

> [!info] Phase B · Security Building Blocks (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Privacy engineering (data mapping, DPIA quality, PETs, AI privacy) is distinct from GRC paperwork and legally mandated.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Privacy engineering (data mapping, DPIA quality, PETs, AI privacy) is distinct from GRC paperwork and legally mandated.

### 3. Prerequisites

M19, Addition 47

### 4. Learning Outcomes

- Close the verified gap: Privacy engineering (data mapping, DPIA quality, PETs, AI privacy) is distinct from GRC paperwork and legally mandated.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M127 P01 — Data mapping, minimisation, retention engineering|Data mapping, minimisation, retention engineering]] — Data mapping, minimisation, retention engineering
- **P02** · [[M127 P02 — GDPR/DPDP obligations mapped to controls|GDPR/DPDP obligations mapped to controls]] — GDPR/DPDP obligations mapped to controls
- **P03** · [[M127 P03 — DPIA method and quality criteria|DPIA method and quality criteria]] — DPIA method and quality criteria
- **P04** · [[M127 P04 — PETs|PETs]] — PETs: differential privacy, federated learning, MPC/FHE maturity labels
- **P05** · [[M127 P05 — SDK/tracker data-flow analysis (mobile/web)|SDK/tracker data-flow analysis (mobile/web)]] — SDK/tracker data-flow analysis (mobile/web)
- **P06** · [[M127 P06 — Lab|Lab]] — Lab: privacy-engineer a lab app; DPIA + tracker audit

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M19]]
- Phase: [[Phase B — Security Building Blocks (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- IAPP CIPP/CIPM/CIPT; ISACA CDPSE; NIST Privacy Framework; Microsoft SC-400 family; OWASP MASVS-PRIVACY
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M131 — [[M131 Index|Defensive Web Engineering & Paved Roads]]

> [!info] Phase B · Security Building Blocks (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Offence-heavy web phases need the engineering counterpart: secure-by-default frameworks, paved-road libraries and verification standards. Gemini N6 corroborated by OWASP ASVS and Secure Code Warrior fix-in-framework evidence.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Offence-heavy web phases need the engineering counterpart: secure-by-default frameworks, paved-road libraries and verification standards. Gemini N6 corroborated by OWASP ASVS and Secure Code Warrior fix-in-framework evidence.

### 3. Prerequisites

M16, M18, M28

### 4. Learning Outcomes

- Close the verified gap: Offence-heavy web phases need the engineering counterpart: secure-by-default frameworks, paved-road libraries and verification standards. Gemini N6 corroborated by OWASP ASVS and Secure Code Warrior fix-in-framework evidence.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M131 P01 — Paved roads|Paved roads]] — Paved roads: secure-by-default libraries, templates and platform guardrails
- **P02** · [[M131 P02 — Output encoding, Trusted Types, CSP engineering in real frameworks|Output encoding, Trusted Types, CSP engineering in real frameworks]] — Output encoding, Trusted Types, CSP engineering in real frameworks
- **P03** · [[M131 P03 — Authentication/session paved roads; passkey integration patterns|Authentication/session paved roads; passkey integration patterns]] — Authentication/session paved roads; passkey integration patterns
- **P04** · [[M131 P04 — ASVS-based verification|ASVS-based verification]] — ASVS-based verification: turning requirements into tests
- **P05** · [[M131 P05 — Secure design review and threat-model-to-code traceability|Secure design review and threat-model-to-code traceability]] — Secure design review and threat-model-to-code traceability
- **P06** · [[M131 P06 — Lab|Lab]] — Lab: rebuild a vulnerable lab app on paved-road components; verify against ASVS checks

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M16]], [[M18]], [[M28]]
- Phase: [[Phase B — Security Building Blocks (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Gemini N6; OWASP ASVS 5.0/WSTG; Secure Code Warrior framework missions; SANS SEC522/540
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---


---

# PHASE C — Reconnaissance & Access (M21, M22, M23, M24, M25, M26, M27, M130)

> [!abstract] Phase goal
> Reconnaissance and authorized access methodology. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M21 — [[M21 Index|Ethical Hacking Methodology]]

> [!info] Phase C · Reconnaissance & Access · Suggested hours: 30 · Original module preserved · Core Spine: yes

### 1. Module Overview

you run an engagement as a repeatable process, not a bag of tricks

### 2. Why This Module Matters

Methodology converts tricks into repeatable engagements: scope, recon, exploitation, post-exploitation and reporting in a defensible order.

### 3. Prerequisites

Phase A+B, M01

### 4. Learning Outcomes

- you run an engagement as a repeatable process, not a bag of tricks
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M21 P01 — The Engagement Lifecycle|The Engagement Lifecycle]] — from scoping to report, the phases every pentest follows
- **P02** · [[M21 P02 — Scoping & Authorization in Practice|Scoping & Authorization in Practice]] — turning M01's doctrine into a working boundary
- **P03** · [[M21 P03 — The Attack Kill Chain|The Attack Kill Chain]] — recon to actions-on-objective as a mental model
- **P04** · [[M21 P04 — Methodologies & Standards|Methodologies & Standards]] — PTES, OWASP, MITRE — the frameworks pros lean on
- **P05** · [[M21 P05 — Note-Taking & Evidence Discipline|Note-Taking & Evidence Discipline]] — the habit that separates pros from hobbyists
- **P06** · [[M21 P06 — Tooling Philosophy|Tooling Philosophy]] — knowing what the tool does so you can do it by hand
- **P07** · [[M21 P07 — Attack Planning|Attack Planning]] — hypotheses, priorities, and time management under exam pressure
- **P08** · [[M21 P08 — Staying in Scope|Staying in Scope]] — the discipline of not touching what you weren't hired to touch
- **P09** · [[M21 P09 — Reporting as You Go|Reporting as You Go]] — writing findings while they're fresh
- **P10** · [[M21 P10 — The Methodology Lab|The Methodology Lab]] — run the complete process against one target (lab)

### 6. Internal Technical Understanding

- Engagement phases and decision gates
- Scope verification and target lists
- Note-taking and evidence standards
- Time management under exam/engagement pressure
- Reporting during, not after, testing

### 7. Offensive Research Perspective

Run the full cycle against one lab box, documenting why each step was chosen and what was ruled out.

### 8. Defensive Perspective

Mirror the phases defensively: asset inventory, exposure review and detection checks per phase.

### 9. Tools and Technologies

- Obsidian — engagement notes
- Nmap — enumeration
- Metasploit — lab exploitation framework concepts
- CherryTree/Obsidian templates — reporting structure

### 10. Laboratory Requirements

Single authorized lab target with written scope; all actions logged with timestamps. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: follow a checklist end-to-end on one box.
- Intermediate: adapt when the expected path fails; document pivots.
- Advanced: time-boxed multi-host engagement with interim report.

### 12. Assessment

Observed lab engagement scored on process, evidence and scope discipline.

### 13. Expected Deliverables

- Engagement log
- Findings report
- Methodology checklist (personal)

### 14. Relevant Certifications

OSCP

### 15. Cross-Module Relationships

- Prerequisites/related: [[M01]]
- Phase: [[Phase C — Reconnaissance & Access]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- PTES Penetration Testing Execution Standard
- OffSec PEN-200 (OSCP)
- NIST SP 800-115

---

## M22 — [[M22 Index|Passive Recon & OSINT]]

> [!info] Phase C · Reconnaissance & Access · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you build a rich target picture without sending a single packet to it

### 2. Why This Module Matters

Attackers build target pictures from public data long before touching you; OSINT shows what your footprint already reveals.

### 3. Prerequisites

M21

### 4. Learning Outcomes

- you build a rich target picture without sending a single packet to it
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M22 P01 — What OSINT Is|What OSINT Is]] — intelligence from public sources, and why it's step one
- **P02** · [[M22 P02 — The Digital Footprint|The Digital Footprint]] — what an organization leaks without realizing
- **P03** · [[M22 P03 — Domain & DNS Intelligence|Domain & DNS Intelligence]] — WHOIS, records, and passive DNS
- **P04** · [[M22 P04 — Subdomain Enumeration|Subdomain Enumeration]] — finding the forgotten hosts that own the perimeter
- **P05** · [[M22 P05 — Certificate Transparency|Certificate Transparency]] — mining CT logs for hidden infrastructure
- **P06** · [[M22 P06 — Search Engine Dorking|Search Engine Dorking]] — Google/Shodan/Censys as reconnaissance tools
- **P07** · [[M22 P07 — People & Email OSINT|People & Email OSINT]] — building the human target list for authorized SE
- **P08** · [[M22 P08 — Code & Secret Leaks|Code & Secret Leaks]] — GitHub, pastebins, and exposed credentials
- **P09** · [[M22 P09 — Metadata & Document Intelligence|Metadata & Document Intelligence]] — the data hidden inside published files
- **P10** · [[M22 P10 — Cloud & Third-Party Footprint|Cloud & Third-Party Footprint]] — buckets, SaaS, and the supply chain
- **P11** · [[M22 P11 — Building an OSINT Workflow|Building an OSINT Workflow]] — turning scattered findings into a target map
- **P12** · [[M22 P12 — The OSINT Profile Lab|The OSINT Profile Lab]] — full passive workup of an authorized target (lab)

### 6. Internal Technical Understanding

- Search engines and dorking concepts
- DNS/cert-transparency/subdomain data
- Social/professional footprint analysis
- Metadata in documents and images
- Breach-data exposure awareness (defensive)
- OSINT ethics and privacy limits

### 7. Offensive Research Perspective

Profile an authorized fictional/lab target solely from public sources and infer likely attack surface without sending it packets.

### 8. Defensive Perspective

Reduce footprint: remove metadata, review public postings, monitor cert transparency and brand impersonation.

### 9. Tools and Technologies

- theHarvester — public-source aggregation (lab target)
- crt.sh-style CT search — certificate history
- ExifTool — metadata inspection
- Sherlock-style username checks — footprint review

### 10. Laboratory Requirements

Use a fictional company or your own domains/accounts only; no doxxing or private-person profiling. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: footprint your own domain from public data.
- Intermediate: build an attack-surface map for a fictional firm.
- Advanced: footprint-reduction plan with monitoring queries.

### 12. Assessment

Blinded fictional-target dossier scored on accuracy and ethics compliance.

### 13. Expected Deliverables

- OSINT dossier (fictional target)
- Attack-surface map
- Footprint-reduction plan

### 14. Relevant Certifications

OSCP recon

### 15. Cross-Module Relationships

- Prerequisites/related: [[M21]]
- Phase: [[Phase C — Reconnaissance & Access]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OSINT Framework
- SANS SEC487 Open-Source Intelligence Gathering
- TCM Security OSINT fundamentals

---

## M23 — [[M23 Index|Active Recon, Scanning & Enumeration]]

> [!info] Phase C · Reconnaissance & Access · Suggested hours: 39 · Original module preserved · Core Spine: yes

### 1. Module Overview

you enumerate a target exhaustively and turn open ports into a foothold plan

### 2. Why This Module Matters

Enumeration quality decides engagements: exhaustive service understanding turns open ports into a prioritized foothold plan.

### 3. Prerequisites

M22

### 4. Learning Outcomes

- you enumerate a target exhaustively and turn open ports into a foothold plan
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M23 P01 — Host Discovery|Host Discovery]] — finding what's alive on a network
- **P02** · [[M23 P02 — Nmap Deep|Nmap Deep]] — scan types, timing, and reading results like a pro
- **P03** · [[M23 P03 — Service & Version Fingerprinting|Service & Version Fingerprinting]] — knowing exactly what you're talking to
- **P04** · [[M23 P04 — Banner Grabbing & Probing|Banner Grabbing & Probing]] — pulling identity from services by hand
- **P05** · [[M23 P05 — Web Server Enumeration|Web Server Enumeration]] — directories, vhosts, and technology fingerprinting
- **P06** · [[M23 P06 — SMB & Windows Service Enumeration|SMB & Windows Service Enumeration]] — the richest enumeration surface on Windows
- **P07** · [[M23 P07 — SNMP, SMTP & Other Services|SNMP, SMTP & Other Services]] — the overlooked protocols that leak everything
- **P08** · [[M23 P08 — DNS Enumeration Active|DNS Enumeration Active]] — zone transfers and brute-forcing records
- **P09** · [[M23 P09 — Vulnerability Scanning in Context|Vulnerability Scanning in Context]] — using scanners without trusting them blindly
- **P10** · [[M23 P10 — Enumeration Automation|Enumeration Automation]] — orchestrating the workflow without losing rigor
- **P11** · [[M23 P11 — Turning Enumeration into Attack Plans|Turning Enumeration into Attack Plans]] — mapping findings to exploitation paths
- **P12** · [[M23 P12 — Avoiding Rabbit Holes|Avoiding Rabbit Holes]] — the time-management skill that passes exams
- **P13** · [[M23 P13 — The Full-Enumeration Lab|The Full-Enumeration Lab]] — enumerate a network end to end and plan footholds (lab)

### 6. Internal Technical Understanding

- Host discovery and port-scan types
- Service/version and banner analysis
- SMB, SNMP, LDAP, DNS enumeration concepts
- Web content discovery
- Scan detection and rate trade-offs
- Turning findings into hypotheses

### 7. Offensive Research Perspective

Enumerate a lab network service-by-service and justify which services merit deeper authorized testing.

### 8. Defensive Perspective

Reduce exposed services, banner leakage and unauthenticated enumeration; alert on scan patterns.

### 9. Tools and Technologies

- Nmap — scanning and NSE
- enum4linux-ng — SMB enumeration (lab)
- ffuf/gobuster — content discovery (lab)
- Wireshark — scan traffic analysis

### 10. Laboratory Requirements

Host-only lab network with several intentionally exposed services; scan rates logged. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: full TCP/UDP scan with service versions.
- Intermediate: per-service enumeration notes and hypotheses.
- Advanced: blinded network mapped within a time limit.

### 12. Assessment

Unseen lab network enumerated and scored on coverage/accuracy.

### 13. Expected Deliverables

- Enumeration report
- Service hypothesis list
- Exposure-reduction checklist

### 14. Relevant Certifications

OSCP

### 15. Cross-Module Relationships

- Prerequisites/related: [[M22]]
- Phase: [[Phase C — Reconnaissance & Access]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Nmap Network Scanning (Lyon)
- OffSec PEN-200 (OSCP)
- SANS SEC504

---

## M24 — [[M24 Index|Threat Intelligence & MITRE ATT&CK]]

> [!info] Phase C · Reconnaissance & Access · Suggested hours: 42 · Original module preserved · Core Spine: yes

### 1. Module Overview

you speak the shared language of adversary behavior used by red and blue teams alike

### 2. Why This Module Matters

ATT&CK gives red and blue a shared adversary language, turning breach stories into testable technique coverage.

### 3. Prerequisites

M21

### 4. Learning Outcomes

- you speak the shared language of adversary behavior used by red and blue teams alike
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M24 P01 — What Threat Intelligence Is|What Threat Intelligence Is]] — turning attacker data into defensive decisions
- **P02** · [[M24 P02 — The Pyramid of Pain|The Pyramid of Pain]] — why behaviors hurt attackers more than hashes
- **P03** · [[M24 P03 — MITRE ATT&CK Explained|MITRE ATT&CK Explained]] — the matrix that catalogs how adversaries operate
- **P04** · [[M24 P04 — Tactics, Techniques & Procedures|Tactics, Techniques & Procedures]] — the TTP model in depth
- **P05** · [[M24 P05 — Threat Actors & APT Groups|Threat Actors & APT Groups]] — who the named adversaries are and how they work
- **P06** · [[M24 P06 — Indicators of Compromise|Indicators of Compromise]] — the artifacts that reveal an intrusion
- **P07** · [[M24 P07 — The Diamond Model & Kill Chains|The Diamond Model & Kill Chains]] — frameworks for reasoning about intrusions
- **P08** · [[M24 P08 — Consuming & Producing Intel|Consuming & Producing Intel]] — feeds, STIX/TAXII, and sharing
- **P09** · [[M24 P09 — Intel-Driven Defense|Intel-Driven Defense]] — turning ATT&CK into detections and priorities
- **P10** · [[M24 P10 — The ATT&CK Mapping Lab|The ATT&CK Mapping Lab]] — decompose a public breach into techniques (lab)
- **P11** · [[M24 P11 — Intelligence cycle, PIRs, collection management|Intelligence cycle, PIRs, collection management]] — *(2028 addition: Threat Intelligence Tradecraft)* Intelligence cycle, PIRs, collection management
- **P12** · [[M24 P12 — Analytic tradecraft|Analytic tradecraft]] — *(2028 addition: Threat Intelligence Tradecraft)* Analytic tradecraft: ACH, confidence language, bias control
- **P13** · [[M24 P13 — Adversary infrastructure pivoting and clustering|Adversary infrastructure pivoting and clustering]] — *(2028 addition: Threat Intelligence Tradecraft)* Adversary infrastructure pivoting and clustering
- **P14** · [[M24 P14 — Dark-web/underground collection|Dark-web/underground collection]] — *(2028 addition: Threat Intelligence Tradecraft)* Dark-web/underground collection: OPSEC, source validation, legal bounds
- **P15** · [[M24 P15 — Dissemination that changes decisions|Dissemination that changes decisions]] — *(2028 addition: Threat Intelligence Tradecraft)* Dissemination that changes decisions; intel feedback to detection
- **P16** · [[M24 P16 — Lab|Lab]] — *(2028 addition: Threat Intelligence Tradecraft)* Lab: produce an intel report driving a hunt in the lab range
- **P17** · [[M24 P17 — (Merged Addition 61|(Merged Addition 61]] — *(2028 addition: Threat Intelligence Tradecraft)* [Merged Addition 61: CTI Engineering & Intel-as-Code] STIX/TAXII, MISP/OpenCTI data models and sharing
- **P18** · [[M24 P18 — (Merged Addition 61|(Merged Addition 61]] — *(2028 addition: Threat Intelligence Tradecraft)* [Merged Addition 61: CTI Engineering & Intel-as-Code] IOC/TTP extraction, clustering, confidence scoring
- **P19** · [[M24 P19 — (Merged Addition 61|(Merged Addition 61]] — *(2028 addition: Threat Intelligence Tradecraft)* [Merged Addition 61: CTI Engineering & Intel-as-Code] Intel-to-detection conversion (Sigma/YARA) with feedback
- **P20** · [[M24 P20 — (Merged Addition 61|(Merged Addition 61]] — *(2028 addition: Threat Intelligence Tradecraft)* [Merged Addition 61: CTI Engineering & Intel-as-Code] Hunt packages from intel; measurement of intel value
- **P21** · [[M24 P21 — (Merged Addition 61|(Merged Addition 61]] — *(2028 addition: Threat Intelligence Tradecraft)* [Merged Addition 61: CTI Engineering & Intel-as-Code] Source reliability and deception in intel feeds
- **P22** · [[M24 P22 — (Merged Addition 61|(Merged Addition 61]] — *(2028 addition: Threat Intelligence Tradecraft)* [Merged Addition 61: CTI Engineering & Intel-as-Code] Lab: convert lab intel report into deployed detections; measure hits

### 6. Internal Technical Understanding

- ATT&CK tactics, techniques and sub-techniques
- Threat-intel lifecycle and source reliability
- Indicators vs behaviours (pyramid of pain)
- Adversary emulation planning
- Coverage mapping and gap analysis

### 7. Offensive Research Perspective

Map a published breach report to techniques and design a lab emulation of two behaviours with benign markers.

### 8. Defensive Perspective

Prioritize detections by technique prevalence and your coverage gaps, not by indicator volume.

### 9. Tools and Technologies

- MITRE ATT&CK Navigator — coverage maps
- Atomic Red Team — benign technique tests
- MISP — intel sharing concepts
- Sigma — detection mapping

### 10. Laboratory Requirements

Tabletop plus isolated lab for atomic tests; use published reports, not live intel feeds of victims. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map a breach report to ATT&CK.
- Intermediate: build a Navigator coverage layer for your lab.
- Advanced: emulation plan with detection success criteria.

### 12. Assessment

Blinded report mapped to techniques, scored against reference mapping.

### 13. Expected Deliverables

- ATT&CK mapping
- Coverage heatmap
- Emulation plan

### 14. Relevant Certifications

OSDA foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M21]]
- Phase: [[Phase C — Reconnaissance & Access]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- MITRE ATT&CK framework
- SANS FOR578 Cyber Threat Intelligence
- MITRE ATT&CK Evaluations methodology

---

## M25 — [[M25 Index|Social Engineering & Phishing (Authorized)]]

> [!info] Phase C · Reconnaissance & Access · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand human attack surface well enough to test and defend it responsibly

### 2. Why This Module Matters

Humans remain the softest entry point; understanding persuasion mechanics is required to design training and technical controls that work.

### 3. Prerequisites

M22

### 4. Learning Outcomes

- you understand human attack surface well enough to test and defend it responsibly
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M25 P01 — The Human Attack Surface|The Human Attack Surface]] — why people are the most reliable way in
- **P02** · [[M25 P02 — Psychology of Influence|Psychology of Influence]] — authority, urgency, and the levers manipulators pull
- **P03** · [[M25 P03 — Pretexting|Pretexting]] — building the believable story behind an approach
- **P04** · [[M25 P04 — Phishing Anatomy|Phishing Anatomy]] — how a phishing email is constructed and why it works
- **P05** · [[M25 P05 — Spear Phishing & Whaling|Spear Phishing & Whaling]] — targeted campaigns against specific people
- **P06** · [[M25 P06 — Vishing & Smishing|Vishing & Smishing]] — voice and SMS as attack channels
- **P07** · [[M25 P07 — Physical Social Engineering|Physical Social Engineering]] — tailgating and pretext access, in authorized physical tests
- **P08** · [[M25 P08 — Running an Authorized SE Assessment|Running an Authorized SE Assessment]] — scope, consent, safety, and debrief
- **P09** · [[M25 P09 — Defending Against Social Engineering|Defending Against Social Engineering]] — training, culture, and technical controls
- **P10** · [[M25 P10 — The Awareness-Program Lab|The Awareness-Program Lab]] — design a phishing simulation and its defensive follow-up (lab)

### 6. Internal Technical Understanding

- Pretexting and persuasion principles
- Phishing anatomy: lure, infrastructure, payload stage concepts
- Spear-phishing research limits and ethics
- Reporting culture and no-blame design
- Email authentication: SPF/DKIM/DMARC

### 7. Offensive Research Perspective

Design (do not launch) an authorized simulation for a fictional org, including consent, scope and debrief, at mechanism level only.

### 8. Defensive Perspective

Deploy DMARC enforcement, external-sender warnings, reporting buttons and targeted coaching.

### 9. Tools and Technologies

- GoPhish — simulation platform concepts (lab design)
- DMARC/SPF/DKIM checkers — mail auth review
- Email header analysis — origin verification
- urlscan-style URL inspection — lure infrastructure review (defensive)

### 10. Laboratory Requirements

Design-only exercise with fictional personas; no real recipients, no credential collection pages. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: dissect sample phishing emails' indicators.
- Intermediate: design a simulation + debrief plan.
- Advanced: measure programme metrics and control gaps for a fictional org.

### 12. Assessment

Scenario designs scored on ethics, scope and defensive value.

### 13. Expected Deliverables

- Simulation design document
- Phishing indicator guide
- Awareness programme metrics plan

### 14. Relevant Certifications

red-team foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M22]]
- Phase: [[Phase C — Reconnaissance & Access]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-177 Email Security
- SANS Security Awareness resources
- MITRE ATT&CK Phishing technique documentation

---

## M26 — [[M26 Index|Password & Authentication Attacks]]

> [!info] Phase C · Reconnaissance & Access · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you attack credential systems and understand exactly how to harden them

### 2. Why This Module Matters

Credential attacks succeed where passwords are weak, reused or poorly hashed; hardening must be measured, not assumed.

### 3. Prerequisites

M13, M15

### 4. Learning Outcomes

- you attack credential systems and understand exactly how to harden them
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M26 P01 — How Passwords Are Stored & Broken|How Passwords Are Stored & Broken]] — from plaintext sins to salted hashes
- **P02** · [[M26 P02 — Wordlists & Rules|Wordlists & Rules]] — the raw material of cracking, and how to build good ones
- **P03** · [[M26 P03 — Hashcat & John|Hashcat & John]] — the cracking engines and how to drive them
- **P04** · [[M26 P04 — Attack Modes|Attack Modes]] — dictionary, mask, hybrid, and brute force
- **P05** · [[M26 P05 — Online vs Offline Attacks|Online vs Offline Attacks]] — cracking captured hashes vs hammering a login
- **P06** · [[M26 P06 — Credential Stuffing & Spraying|Credential Stuffing & Spraying]] — reusing breach data and low-and-slow guessing
- **P07** · [[M26 P07 — Capturing Credentials on a Network|Capturing Credentials on a Network]] — responder-style attacks in authorized tests
- **P08** · [[M26 P08 — Attacking MFA|Attacking MFA]] — fatigue, phishing proxies, and where second factors fail
- **P09** · [[M26 P09 — Token & Session Attacks|Token & Session Attacks]] — stealing and forging the tickets of a session
- **P10** · [[M26 P10 — Kerberos Credential Attacks Preview|Kerberos Credential Attacks Preview]] — Kerberoasting and AS-REP roasting, previewed for Phase E
- **P11** · [[M26 P11 — Defending Credentials|Defending Credentials]] — policy, monitoring, and phishing-resistant MFA
- **P12** · [[M26 P12 — The Cracking Lab|The Cracking Lab]] — crack a realistic hash set and write the remediation (lab)

### 6. Internal Technical Understanding

- Online guessing vs offline cracking economics
- Hash functions and salting for passwords
- Password spraying/lockout trade-off concepts
- MFA and passwordless as mitigations
- Breach-corpus screening (defensive)

### 7. Offensive Research Perspective

Against self-generated hash sets in a lab, measure how password choice and hash algorithm change cracking cost.

### 8. Defensive Perspective

Enforce length, breached-password screening, Argon2/bcrypt storage, MFA and sensible lockout/rate limits.

### 9. Tools and Technologies

- hashcat — lab cracking of own hashes
- John the Ripper — hash auditing
- zxcvbn — password strength estimation
- Have I Been Pwned concepts — breach screening design

### 10. Laboratory Requirements

Only hashes you generated from synthetic passwords; no real credential material. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: crack weak self-made hashes and time it.
- Intermediate: compare MD5 vs bcrypt/Argon2 cost curves.
- Advanced: design a credential policy with measured resistance.

### 12. Assessment

Policy/design exercise scored on measured cracking economics and controls.

### 13. Expected Deliverables

- Cracking-cost report
- Credential policy
- Hash-storage recommendation

### 14. Relevant Certifications

OSCP

### 15. Cross-Module Relationships

- Prerequisites/related: [[M13]], [[M15]]
- Phase: [[Phase C — Reconnaissance & Access]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-63B Authentication
- OWASP Password Storage Cheat Sheet
- SANS SEC504

---

## M27 — [[M27 Index|Initial-Access Tradecraft]]

> [!info] Phase C · Reconnaissance & Access · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand how adversaries turn recon into a foothold, and how to detect each delivery vector

### 2. Why This Module Matters

Initial access is a delivery problem: understanding vector mechanics (attachments, links, exposed services) is what makes detection possible.

### 3. Prerequisites

M25, M26

### 4. Learning Outcomes

- you understand how adversaries turn recon into a foothold, and how to detect each delivery vector
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M27 P01 — The Access Problem|The Access Problem]] — turning a target map into a first foothold
- **P02** · [[M27 P02 — Delivery Vectors|Delivery Vectors]] — email, web, removable media, and supply chain, at a conceptual level
- **P03** · [[M27 P03 — Malicious Document Concepts|Malicious Document Concepts]] — how office/PDF lures work, and how they're detected
- **P04** · [[M27 P04 — Payload Delivery Theory|Payload Delivery Theory]] — stagers, droppers, and the delivery-to-execution gap
- **P05** · [[M27 P05 — Exploiting Exposed Services|Exploiting Exposed Services]] — turning an enumerated service into access
- **P06** · [[M27 P06 — Default & Weak Credentials|Default & Weak Credentials]] — the unglamorous foothold that still works constantly
- **P07** · [[M27 P07 — Living-Off-the-Land at Entry|Living-Off-the-Land at Entry]] — using built-in tools to avoid dropping files
- **P08** · [[M27 P08 — Initial-Access Detection|Initial-Access Detection]] — the defender's view of every vector above
- **P09** · [[M27 P09 — Hardening the Front Door|Hardening the Front Door]] — email security, application allowlisting, user training
- **P10** · [[M27 P10 — The Delivery-Detection Lab|The Delivery-Detection Lab]] — instrument a lab to catch simulated access attempts (lab)

### 6. Internal Technical Understanding

- Delivery vectors and their preconditions
- Exploit vs credential vs social entry paths
- Edge-device and VPN exposure
- Detection points per vector
- User-reporting and detonation workflows

### 7. Offensive Research Perspective

In an isolated detection lab, simulate delivery stages with benign marker files to see which controls fire.

### 8. Defensive Perspective

Layer mail filtering, attachment detonation, browser isolation concepts and edge patching with telemetry.

### 9. Tools and Technologies

- Security Onion — network detection
- CAPE/Cuckoo concepts — detonation sandbox
- Sysmon — endpoint markers
- Suricata — traffic signatures

### 10. Laboratory Requirements

Benign markers only, isolated segment, no real malware or credential lures. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map vectors to detection points.
- Intermediate: run benign simulations and record alerts.
- Advanced: close detection gaps and retest.

### 12. Assessment

Blinded simulation set scored on detection coverage and triage notes.

### 13. Expected Deliverables

- Vector-to-detection matrix
- Simulation results
- Control gap plan

### 14. Relevant Certifications

OSEP foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M25]], [[M26]]
- Phase: [[Phase C — Reconnaissance & Access]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- MITRE ATT&CK Initial Access tactic
- SANS SEC504
- CISA initial-access guidance

---

## M130 — [[M130 Index|Modern Initial Access: Identity Phishing, Device-Code & Infostealer Ecosystems]]

> [!info] Phase C · Reconnaissance & Access (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Initial access in 2026-28 is identity-centric: adversary-in-the-middle phishing, OAuth consent/device-code abuse, ClickFix-style social engineering, infostealer log markets. M25/M27 predate this centre of gravity; Gemini N5 corroborated by identity-provider and detection research.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Initial access in 2026-28 is identity-centric: adversary-in-the-middle phishing, OAuth consent/device-code abuse, ClickFix-style social engineering, infostealer log markets. M25/M27 predate this centre of gravity; Gemini N5 corroborated by identity-provider and detection research.

### 3. Prerequisites

M15, M25, M27

### 4. Learning Outcomes

- Close the verified gap: Initial access in 2026-28 is identity-centric: adversary-in-the-middle phishing, OAuth consent/device-code abuse, ClickFix-style social engineering, infostealer log markets. M25/M27 predate this centre of gravity; Gemini N5 corroborated by identity-provider and detection research.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M130 P01 — AiTM phishing architecture and why MFA type matters (mechanism + defen|AiTM phishing architecture and why MFA type matters (mechanism + defen]] — AiTM phishing architecture and why MFA type matters (mechanism + defence)
- **P02** · [[M130 P02 — OAuth consent phishing and device-code flow abuse; detection signals|OAuth consent phishing and device-code flow abuse; detection signals]] — OAuth consent phishing and device-code flow abuse; detection signals
- **P03** · [[M130 P03 — ClickFix / fake-update social-engineering patterns and user-defence de|ClickFix / fake-update social-engineering patterns and user-defence de]] — ClickFix / fake-update social-engineering patterns and user-defence design
- **P04** · [[M130 P04 — Infostealer ecosystem|Infostealer ecosystem]] — Infostealer ecosystem: log markets, session-cookie value, takedown/disruption
- **P05** · [[M130 P05 — Token protection|Token protection]] — Token protection: binding, CAE, phishing-resistant MFA rollout
- **P06** · [[M130 P06 — Lab|Lab]] — Lab: simulate identity-phishing telemetry in a lab tenant; build detections and conditional-access policy

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M15]], [[M25]], [[M27]]
- Phase: [[Phase C — Reconnaissance & Access (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Gemini N5; Microsoft SC-300/identity protection; Okta phishing-resistant guidance; SpecterOps identity tradecraft; Altered Security Azure identity labs
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---


---

# PHASE D — Web & API Exploitation (M28, M29, M30, M31, M32, M33, M34, M35, M129)

> [!abstract] Phase goal
> Web/API exploitation and defence. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M28 — [[M28 Index|Web Attacks Core — XSS, SQLi, CSRF & IDOR]]

> [!info] Phase D · Web & API Exploitation · Suggested hours: 39 · Original module preserved · Core Spine: yes

### 1. Module Overview

you find and exploit the four bug classes behind most web breaches, and remediate each

### 2. Why This Module Matters

XSS, SQLi, CSRF and IDOR still cause most web breaches because they are failures of trust in input, origin and object ownership.

### 3. Prerequisites

M16, M17

### 4. Learning Outcomes

- you find and exploit the four bug classes behind most web breaches, and remediate each
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M28 P01 — The Web Attack Surface|The Web Attack Surface]] — where user input meets trusted execution
- **P02** · [[M28 P02 — SQL Injection Fundamentals|SQL Injection Fundamentals]] — breaking out of a query into the database
- **P03** · [[M28 P03 — Union & Error-Based SQLi|Union & Error-Based SQLi]] — extracting data through the query itself
- **P04** · [[M28 P04 — Blind & Time-Based SQLi|Blind & Time-Based SQLi]] — exfiltrating when the app tells you nothing
- **P05** · [[M28 P05 — Automating SQLi with sqlmap|Automating SQLi with sqlmap]] — the tool, used with understanding not blindly
- **P06** · [[M28 P06 — Reflected XSS|Reflected XSS]] — injecting script that runs in a victim's browser
- **P07** · [[M28 P07 — Stored & DOM XSS|Stored & DOM XSS]] — persistent and client-side script injection
- **P08** · [[M28 P08 — XSS Impact & Exploitation|XSS Impact & Exploitation]] — from alert box to full session takeover
- **P09** · [[M28 P09 — CSRF|CSRF]] — forcing a logged-in victim's browser to act
- **P10** · [[M28 P10 — IDOR & Broken Access Control|IDOR & Broken Access Control]] — the number-in-the-URL that leaks everyone's data
- **P11** · [[M28 P11 — File Upload & Path Traversal|File Upload & Path Traversal]] — turning a file field into code execution
- **P12** · [[M28 P12 — Command Injection|Command Injection]] — when input reaches a shell
- **P13** · [[M28 P13 — The Web-Core Lab|The Web-Core Lab]] — exploit all classes, then remediate each (lab)

### 6. Internal Technical Understanding

- Reflected/stored/DOM XSS contexts
- SQL injection mechanics and parameterization
- CSRF tokens and SameSite cookies
- IDOR/BOLA authorization checks
- Output encoding vs sanitization

### 7. Offensive Research Perspective

In a deliberately vulnerable lab app, demonstrate each class with harmless proof markers, then patch and retest.

### 8. Defensive Perspective

Apply encoding, parameterized queries, anti-CSRF tokens and per-object authorization with regression tests.

### 9. Tools and Technologies

- Burp Suite — interception and repeater
- OWASP ZAP — scanning
- sqlmap — lab verification
- Browser DevTools — DOM inspection

### 10. Laboratory Requirements

Local vulnerable containers (Juice Shop/WebGoat-style) with synthetic accounts/data. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: find and fix one instance of each class.
- Intermediate: chain IDOR with auth context in lab.
- Advanced: write regression tests and SAST rules for all four.

### 12. Assessment

Seeded lab app scored on findings, proof quality and verified patches.

### 13. Expected Deliverables

- Findings with proofs
- Patched app
- Regression test suite

### 14. Relevant Certifications

OSWA

### 15. Cross-Module Relationships

- Prerequisites/related: [[M16]], [[M17]]
- Phase: [[Phase D — Web & API Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP Web Security Testing Guide
- PortSwigger Web Security Academy
- OffSec WEB-200 (OSWA)

---

## M29 — [[M29 Index|Advanced Web — SSRF, XXE & SSTI]]

> [!info] Phase D · Web & API Exploitation · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you exploit the server-side bug classes that pivot into internal networks and RCE

### 2. Why This Module Matters

Server-side request and template flaws turn the application into the attacker's proxy into internal networks and code execution.

### 3. Prerequisites

M28

### 4. Learning Outcomes

- you exploit the server-side bug classes that pivot into internal networks and RCE
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M29 P01 — Server-Side Request Forgery|Server-Side Request Forgery]] — making the server fetch what you choose
- **P02** · [[M29 P02 — SSRF to Cloud Metadata|SSRF to Cloud Metadata]] — the class behind major cloud breaches
- **P03** · [[M29 P03 — SSRF Filter Bypasses|SSRF Filter Bypasses]] — defeating naive allowlists and blocklists
- **P04** · [[M29 P04 — XML External Entities|XML External Entities]] — abusing XML parsers to read files and reach services
- **P05** · [[M29 P05 — Blind XXE & Out-of-Band Exfil|Blind XXE & Out-of-Band Exfil]] — extracting data with no direct output
- **P06** · [[M29 P06 — Server-Side Template Injection|Server-Side Template Injection]] — from template syntax to remote code execution
- **P07** · [[M29 P07 — SSTI Across Engines|SSTI Across Engines]] — Jinja, Twig, Freemarker, and their exploitation
- **P08** · [[M29 P08 — Prototype Pollution|Prototype Pollution]] — corrupting JavaScript objects into impactful bugs
- **P09** · [[M29 P09 — HTTP Request Smuggling|HTTP Request Smuggling]] — desyncing front and back end proxies
- **P10** · [[M29 P10 — Web Cache Poisoning & Deception|Web Cache Poisoning & Deception]] — turning caches into weapons
- **P11** · [[M29 P11 — Defending the Server-Side Classes|Defending the Server-Side Classes]] — the correct mitigations for each
- **P12** · [[M29 P12 — The SSRF-Chain Lab|The SSRF-Chain Lab]] — pivot from SSRF to internal compromise (lab)

### 6. Internal Technical Understanding

- SSRF targets: metadata services, internal apps
- XXE parser features and entity expansion
- SSTI template-engine evaluation contexts
- URL parsing differentials
- Allowlist vs denylist design

### 7. Offensive Research Perspective

In a lab with a fake internal service, show how SSRF reaches non-public endpoints at mechanism level, then block it.

### 8. Defensive Perspective

Egress allowlists, metadata-service hardening (IMDSv2-style), parser feature disabling and template sandboxing.

### 9. Tools and Technologies

- Burp Suite — request manipulation
- Interactsh-style collaborator — out-of-band detection in lab
- Docker — fake internal services
- OWASP ZAP — server-side request checks in lab

### 10. Laboratory Requirements

Fake internal services on host-only network; no cloud metadata of real accounts. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: identify SSRF/XXE/SSTI sinks in sample code.
- Intermediate: demonstrate SSRF to fake internal service and patch.
- Advanced: bypass-resistant allowlist design with tests.

### 12. Assessment

Blinded lab app scored on server-side findings and fixes.

### 13. Expected Deliverables

- SSRF/XXE/SSTI report
- Hardened configuration
- Egress policy

### 14. Relevant Certifications

OSWA/OSWE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M28]]
- Phase: [[Phase D — Web & API Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP SSRF Prevention Cheat Sheet
- PortSwigger Web Security Academy
- OWASP XXE Prevention Cheat Sheet

---

## M30 — [[M30 Index|Insecure Deserialization & Logic Bugs]]

> [!info] Phase D · Web & API Exploitation · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you exploit deserialization and application-logic flaws, the bugs scanners miss

### 2. Why This Module Matters

Deserialization and logic flaws are invisible to scanners because the bug is in what the application trusts and intends.

### 3. Prerequisites

M29

### 4. Learning Outcomes

- you exploit deserialization and application-logic flaws, the bugs scanners miss
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M30 P01 — What Serialization Is|What Serialization Is]] — turning objects into bytes and back, and where it breaks
- **P02** · [[M30 P02 — Insecure Deserialization|Insecure Deserialization]] — untrusted data becoming live objects
- **P03** · [[M30 P03 — Gadget Chains|Gadget Chains]] — assembling existing code into an exploit
- **P04** · [[M30 P04 — Java Deserialization|Java Deserialization]] — ysoserial and the classic enterprise RCE
- **P05** · [[M30 P05 — .NET & PHP Deserialization|.NET & PHP Deserialization]] — the same class across ecosystems
- **P06** · [[M30 P06 — Python Pickle & Node|Python Pickle & Node]] — deserialization in scripting stacks
- **P07** · [[M30 P07 — Business-Logic Vulnerabilities|Business-Logic Vulnerabilities]] — bugs that break the rules of the app, not the code
- **P08** · [[M30 P08 — Workflow & State Manipulation|Workflow & State Manipulation]] — skipping steps and abusing sequence
- **P09** · [[M30 P09 — Finding Logic Bugs|Finding Logic Bugs]] — the mindset that finds what tools can't
- **P10** · [[M30 P10 — The Deserialization Lab|The Deserialization Lab]] — build and fire a gadget chain in a lab (lab)

### 6. Internal Technical Understanding

- Serialization formats and gadget-chain concepts
- Type confusion and object injection
- Workflow/state-machine logic flaws
- Price/quantity/role logic abuse
- Integrity signing of serialized data

### 7. Offensive Research Perspective

In a lab app, trace untrusted serialized input to dangerous sinks conceptually and prove impact with benign markers.

### 8. Defensive Perspective

Prefer data-only formats (JSON with schema), sign state, and enforce server-side workflow invariants.

### 9. Tools and Technologies

- Burp Suite — parameter tampering
- ysoserial concepts — gadget-chain study (lab only)
- Semgrep — sink detection
- CodeQL — deserialization sink queries

### 10. Laboratory Requirements

Self-built vulnerable app; benign markers instead of command execution payloads. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: spot unsafe deserialization in code samples.
- Intermediate: exploit logic flaw in lab checkout flow.
- Advanced: redesign state handling with signed tokens and tests.

### 12. Assessment

Seeded app scored on logic/deserialization findings and redesign quality.

### 13. Expected Deliverables

- Logic-flaw report
- Redesigned state handling
- Invariant test suite

### 14. Relevant Certifications

OSWE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M29]]
- Phase: [[Phase D — Web & API Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP Deserialization Cheat Sheet
- CWE-502 Deserialization of Untrusted Data
- OffSec WEB-300 (OSWE)

---

## M31 — [[M31 Index|Race Conditions & Business-Logic Abuse]]

> [!info] Phase D · Web & API Exploitation · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you exploit timing and concurrency flaws that duplicate value and bypass limits

### 2. Why This Module Matters

Concurrency breaks single-request thinking: race windows duplicate value, bypass limits and corrupt state in ways sequential tests miss.

### 3. Prerequisites

M30

### 4. Learning Outcomes

- you exploit timing and concurrency flaws that duplicate value and bypass limits
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M31 P01 — What a Race Condition Is|What a Race Condition Is]] — two operations colliding in time
- **P02** · [[M31 P02 — TOCTOU|TOCTOU]] — the gap between check and use that attackers wedge open
- **P03** · [[M31 P03 — Web Race Conditions|Web Race Conditions]] — parallel requests that duplicate actions
- **P04** · [[M31 P04 — The Single-Packet Attack|The Single-Packet Attack]] — modern techniques for near-simultaneous requests
- **P05** · [[M31 P05 — Limit & Balance Bypasses|Limit & Balance Bypasses]] — races against coupons, withdrawals, and quotas
- **P06** · [[M31 P06 — Concurrency Bugs in Code|Concurrency Bugs in Code]] — the root causes in the source
- **P07** · [[M31 P07 — Tooling for Race Conditions|Tooling for Race Conditions]] — Turbo Intruder and precision timing
- **P08** · [[M31 P08 — Detecting & Exploiting in the Wild|Detecting & Exploiting in the Wild]] — recognizing race-prone functionality
- **P09** · [[M31 P09 — Defending Against Races|Defending Against Races]] — locking, idempotency, and atomic operations
- **P10** · [[M31 P10 — The Race-Condition Lab|The Race-Condition Lab]] — exploit and then fix a TOCTOU flaw (lab)

### 6. Internal Technical Understanding

- TOCTOU and check-then-act patterns
- Database isolation levels and locking
- Idempotency keys and atomic updates
- Single-packet/parallel request concepts
- Rate-limit and quota enforcement points

### 7. Offensive Research Perspective

In a lab app with synthetic balance, demonstrate a limit bypass via parallel requests and measure the race window.

### 8. Defensive Perspective

Use transactions, unique constraints, idempotency and server-side atomic counters; test under concurrency.

### 9. Tools and Technologies

- Burp Suite Turbo Intruder concepts — parallel lab requests
- Python asyncio — race harness
- PostgreSQL — isolation/locking experiments
- k6 — concurrent load generation for race tests

### 10. Laboratory Requirements

Synthetic balances/coupons only; lab app on localhost. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: explain TOCTOU in a sample flow.
- Intermediate: reproduce a coupon/balance race in lab.
- Advanced: fix with transactions and prove under load.

### 12. Assessment

Race lab scored on reproduction reliability and verified fix.

### 13. Expected Deliverables

- Race reproduction harness
- Fix with concurrency tests
- Invariant checklist

### 14. Relevant Certifications

OSWE/bug bounty

### 15. Cross-Module Relationships

- Prerequisites/related: [[M30]]
- Phase: [[Phase D — Web & API Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP Business Logic Security Cheat Sheet
- PostgreSQL transaction isolation documentation
- PortSwigger race-conditions research

---

## M32 — [[M32 Index|API Hacking — REST & GraphQL]]

> [!info] Phase D · Web & API Exploitation · Suggested hours: 48 · Original module preserved · Core Spine: yes

### 1. Module Overview

you attack modern API surfaces, where most of today's real bugs live

### 2. Why This Module Matters

APIs expose object-level authorization and schema surface directly; REST and GraphQL each fail in characteristic ways.

### 3. Prerequisites

M28

### 4. Learning Outcomes

- you attack modern API surfaces, where most of today's real bugs live
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M32 P01 — The API-First World|The API-First World]] — why the real attack surface moved behind the SPA
- **P02** · [[M32 P02 — REST API Fundamentals|REST API Fundamentals]] — resources, methods, and how APIs are structured
- **P03** · [[M32 P03 — API Authentication Attacks|API Authentication Attacks]] — tokens, keys, and broken auth at the API layer
- **P04** · [[M32 P04 — Broken Object-Level Authorization|Broken Object-Level Authorization]] — API-scale IDOR, the number-one API bug
- **P05** · [[M32 P05 — Mass Assignment|Mass Assignment]] — setting fields the API never meant to expose
- **P06** · [[M32 P06 — Excessive Data Exposure|Excessive Data Exposure]] — the API that returns more than the UI shows
- **P07** · [[M32 P07 — GraphQL Fundamentals|GraphQL Fundamentals]] — schemas, queries, and mutations
- **P08** · [[M32 P08 — GraphQL Attacks|GraphQL Attacks]] — introspection, batching, and query-depth abuse
- **P09** · [[M32 P09 — Rate Limiting & Resource Abuse|Rate Limiting & Resource Abuse]] — DoS-class and cost-amplification bugs
- **P10** · [[M32 P10 — API Discovery & Documentation Mining|API Discovery & Documentation Mining]] — finding the endpoints nobody advertised
- **P11** · [[M32 P11 — Defending APIs|Defending APIs]] — the OWASP API Top 10 as a hardening checklist
- **P12** · [[M32 P12 — The API-Assessment Lab|The API-Assessment Lab]] — full test of a vulnerable REST + GraphQL target (lab)
- **P13** · [[M32 P13 — gRPC/protobuf schema security, reflection, streaming abuse surfaces|gRPC/protobuf schema security, reflection, streaming abuse surfaces]] — *(2028 addition: API & Service Security Deep: gRPC, WebSockets, Gateways, mTLS)* gRPC/protobuf schema security, reflection, streaming abuse surfaces
- **P14** · [[M32 P14 — WebSocket auth, origin, message-level authorization|WebSocket auth, origin, message-level authorization]] — *(2028 addition: API & Service Security Deep: gRPC, WebSockets, Gateways, mTLS)* WebSocket auth, origin, message-level authorization
- **P15** · [[M32 P15 — API gateway auth, quotas, schema validation, mTLS|API gateway auth, quotas, schema validation, mTLS]] — *(2028 addition: API & Service Security Deep: gRPC, WebSockets, Gateways, mTLS)* API gateway auth, quotas, schema validation, mTLS
- **P16** · [[M32 P16 — BOLA/BFLA and object-level authorization testing depth|BOLA/BFLA and object-level authorization testing depth]] — *(2028 addition: API & Service Security Deep: gRPC, WebSockets, Gateways, mTLS)* BOLA/BFLA and object-level authorization testing depth
- **P17** · [[M32 P17 — Service-mesh identity and policy|Service-mesh identity and policy]] — *(2028 addition: API & Service Security Deep: gRPC, WebSockets, Gateways, mTLS)* Service-mesh identity and policy
- **P18** · [[M32 P18 — Lab|Lab]] — *(2028 addition: API & Service Security Deep: gRPC, WebSockets, Gateways, mTLS)* Lab: assess a lab gRPC + WebSocket service; implement gateway controls

### 6. Internal Technical Understanding

- REST resource/verb design and BOLA
- Mass assignment and excessive data exposure
- GraphQL schema, introspection and batching
- API authentication: keys, JWT, OAuth scopes
- Rate limiting and pagination abuse

### 7. Offensive Research Perspective

Assess a vulnerable lab REST+GraphQL API for object-authz and schema-exposure flaws with test accounts.

### 8. Defensive Perspective

Enforce per-object authorization, schema allowlists, depth/complexity limits and scoped tokens.

### 9. Tools and Technologies

- Burp Suite — API interception
- Postman/Insomnia — request building
- graphql-cop/InQL concepts — GraphQL checks
- OWASP ZAP — API scanning

### 10. Laboratory Requirements

Local vulnerable API (crAPI/vAPI-style) with synthetic users. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map endpoints and auth requirements.
- Intermediate: find BOLA/mass-assignment in lab API.
- Advanced: GraphQL hardening with complexity limits and tests.

### 12. Assessment

Blinded API scored on findings coverage and proof quality.

### 13. Expected Deliverables

- API assessment report
- Hardened API config
- Authorization test matrix

### 14. Relevant Certifications

OSWA/bug bounty

### 15. Cross-Module Relationships

- Prerequisites/related: [[M28]]
- Phase: [[Phase D — Web & API Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP API Security Top 10
- GraphQL security documentation
- PortSwigger Web Security Academy

---

## M33 — [[M33 Index|Client-Side & Browser Exploitation]]

> [!info] Phase D · Web & API Exploitation · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you exploit the browser and client-side logic, the frontier between web and binary exploitation

### 2. Why This Module Matters

Client-side flaws execute in the victim's browser: DOM sinks, postMessage and prototype pollution bridge web bugs into account compromise.

### 3. Prerequisites

M16, M28

### 4. Learning Outcomes

- you exploit the browser and client-side logic, the frontier between web and binary exploitation
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M33 P01 — The Client-Side Attack Surface|The Client-Side Attack Surface]] — everything that runs in the victim's browser
- **P02** · [[M33 P02 — Advanced XSS Exploitation|Advanced XSS Exploitation]] — keyloggers, session theft, and BeEF-style hooking
- **P03** · [[M33 P03 — DOM Clobbering & Mutation XSS|DOM Clobbering & Mutation XSS]] — the tricky client-side variants
- **P04** · [[M33 P04 — CSP Bypasses|CSP Bypasses]] — defeating the header meant to stop you
- **P05** · [[M33 P05 — Clickjacking & UI Redressing|Clickjacking & UI Redressing]] — tricking users into invisible clicks
- **P06** · [[M33 P06 — PostMessage & Cross-Origin Bugs|PostMessage & Cross-Origin Bugs]] — the messaging channels that leak
- **P07** · [[M33 P07 — Client-Side Prototype Pollution|Client-Side Prototype Pollution]] — from pollution to DOM XSS
- **P08** · [[M33 P08 — Browser Security Model Deep|Browser Security Model Deep]] — sandboxing, site isolation, and what protects users
- **P09** · [[M33 P09 — JavaScript Analysis|JavaScript Analysis]] — reversing minified client code to find the bug
- **P10** · [[M33 P10 — The Client-Side Chain Lab|The Client-Side Chain Lab]] — assemble a full browser-based attack (lab)

### 6. Internal Technical Understanding

- DOM sources and sinks
- postMessage origin validation
- Prototype pollution mechanics
- Clickjacking and UI redress
- Browser extension attack surface concepts

### 7. Offensive Research Perspective

In lab pages, demonstrate DOM-based script injection and message-origin flaws with harmless markers.

### 8. Defensive Perspective

CSP, Trusted Types concepts, origin checks and frame protections; audit third-party scripts.

### 9. Tools and Technologies

- Browser DevTools — DOM breakpoints
- Burp Suite — response analysis
- DOM Invader (Burp) — sink tracing
- OWASP ZAP DOM XSS scanner — client-side checks

### 10. Laboratory Requirements

Self-hosted test pages; no third-party sites or users involved. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: trace source-to-sink in a sample page.
- Intermediate: exploit postMessage flaw in lab and patch.
- Advanced: Trusted Types/CSP rollout plan with breakage tests.

### 12. Assessment

Seeded pages scored on client-side findings and fixes.

### 13. Expected Deliverables

- Client-side findings report
- Patched pages
- CSP/Trusted Types plan

### 14. Relevant Certifications

OSWA

### 15. Cross-Module Relationships

- Prerequisites/related: [[M16]], [[M28]]
- Phase: [[Phase D — Web & API Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP DOM-based XSS Cheat Sheet
- PortSwigger Web Security Academy
- MDN postMessage/CSP documentation

---

## M34 — [[M34 Index|Authentication Bypass & Session Attacks]]

> [!info] Phase D · Web & API Exploitation · Suggested hours: 30 · Original module preserved · Core Spine: yes

### 1. Module Overview

you defeat authentication and session controls at the web/API layer

### 2. Why This Module Matters

Authentication and session flaws convert directly to account takeover; token lifecycle design is the control.

### 3. Prerequisites

M15, M32

### 4. Learning Outcomes

- you defeat authentication and session controls at the web/API layer
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M34 P01 — Authentication Logic Flaws|Authentication Logic Flaws]] — the bugs in how login is implemented
- **P02** · [[M34 P02 — JWT Attacks|JWT Attacks]] — alg confusion, weak secrets, and claim tampering
- **P03** · [[M34 P03 — OAuth & SSO Attacks|OAuth & SSO Attacks]] — redirect abuse, token leakage, and flow confusion
- **P04** · [[M34 P04 — SAML Attacks|SAML Attacks]] — signature wrapping and XML tricks
- **P05** · [[M34 P05 — Session Fixation & Hijacking|Session Fixation & Hijacking]] — stealing or planting a session
- **P06** · [[M34 P06 — Password Reset Attacks|Password Reset Attacks]] — the perennially broken "forgot password" flow
- **P07** · [[M34 P07 — Account Takeover Chains|Account Takeover Chains]] — combining small bugs into full compromise
- **P08** · [[M34 P08 — 2FA Bypasses|2FA Bypasses]] — response manipulation and flawed verification
- **P09** · [[M34 P09 — Defending Auth Flows|Defending Auth Flows]] — the correct patterns for each attack above
- **P10** · [[M34 P10 — The Account-Takeover Lab|The Account-Takeover Lab]] — chain a bypass to full ATO (lab)

### 6. Internal Technical Understanding

- Session fixation, rotation and invalidation
- JWT structure, alg confusion concepts
- Password-reset token design
- MFA bypass pattern classes (defensive)
- Remember-me and device trust

### 7. Offensive Research Perspective

In a lab app, chain session weaknesses to takeover of a synthetic account, then enforce rotation/expiry and retest.

### 8. Defensive Perspective

Short-lived access tokens, refresh rotation/reuse detection, secure reset tokens and step-up MFA.

### 9. Tools and Technologies

- Burp Suite — session analysis
- jwt_tool concepts — lab token inspection
- Keycloak — reference IdP behaviour
- OWASP ZAP — session/token analysis

### 10. Laboratory Requirements

Synthetic accounts in local app only; no real tokens or users. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: audit cookie flags and session timeout.
- Intermediate: demonstrate fixation/reset flaws in lab.
- Advanced: design token lifecycle with reuse detection.

### 12. Assessment

Blinded auth lab scored on chain completeness and remediation.

### 13. Expected Deliverables

- Auth/session findings
- Token lifecycle design
- Retest evidence

### 14. Relevant Certifications

OSWE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M15]], [[M32]]
- Phase: [[Phase D — Web & API Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP Session Management Cheat Sheet
- RFC 8725 JWT Best Current Practices
- NIST SP 800-63B

---

## M35 — [[M35 Index|OSWE-Grade Whitebox Web Exploitation]]

> [!info] Phase D · Web & API Exploitation · Suggested hours: 39 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you take an application's source and produce a full unauthenticated exploit chain

### 2. Why This Module Matters

Whitebox exploitation is source-to-sink reasoning under time pressure: reading code faster than the defender wrote it.

### 3. Prerequisites

M30, M34

### 4. Learning Outcomes

- you take an application's source and produce a full unauthenticated exploit chain
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M35 P01 — The Whitebox Mindset|The Whitebox Mindset]] — why source access changes everything
- **P02** · [[M35 P02 — Code Review for Vulnerabilities|Code Review for Vulnerabilities]] — reading a codebase for sinks and sources
- **P03** · [[M35 P03 — Source-to-Sink Tracing|Source-to-Sink Tracing]] — following tainted data to a dangerous operation
- **P04** · [[M35 P04 — Finding Auth Bypasses in Code|Finding Auth Bypasses in Code]] — the logic errors that let you skip login
- **P05** · [[M35 P05 — Finding Injection in Code|Finding Injection in Code]] — spotting the unparameterized query and unsafe eval
- **P06** · [[M35 P06 — Chaining Primitives to RCE|Chaining Primitives to RCE]] — assembling small bugs into full compromise
- **P07** · [[M35 P07 — Writing the Exploit Script|Writing the Exploit Script]] — automating the chain end to end with Python
- **P08** · [[M35 P08 — Debugging a Failing Chain|Debugging a Failing Chain]] — the persistence that finishes an exploit
- **P09** · [[M35 P09 — Language-Specific Sink Catalogs|Language-Specific Sink Catalogs]] — the dangerous functions per stack
- **P10** · [[M35 P10 — Blackbox-to-Whitebox Bridging|Blackbox-to-Whitebox Bridging]] — deriving internals without full source
- **P11** · [[M35 P11 — Reporting a Chain|Reporting a Chain]] — writing the whitebox finding clearly
- **P12** · [[M35 P12 — Remediation from the Code Side|Remediation from the Code Side]] — fixing at the root, not the symptom
- **P13** · [[M35 P13 — The Source-to-RCE Lab|The Source-to-RCE Lab]] — full unauthenticated exploit from source (lab)

### 6. Internal Technical Understanding

- Codebase triage and entry-point mapping
- Source-to-sink dataflow tracing
- Auth bypass + RCE chain construction concepts
- Debugging web apps locally
- Patch-diffing as research method

### 7. Offensive Research Perspective

Against a provided whitebox lab target, build an unauthenticated chain using benign proof markers and document each link.

### 8. Defensive Perspective

Feed findings back as secure-coding rules, regression tests and architecture fixes.

### 9. Tools and Technologies

- VS Code — code navigation
- Semgrep/CodeQL — sink hunting
- Burp Suite — dynamic confirmation
- Docker — local target deployment

### 10. Laboratory Requirements

Provided lab target only, isolated network, synthetic data. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map entry points and sinks in a small app.
- Intermediate: confirm one source-to-sink chain dynamically.
- Advanced: full unauthenticated chain with report and patches.

### 12. Assessment

Timed whitebox target scored on chain, evidence and remediation quality.

### 13. Expected Deliverables

- Exploit-chain writeup (lab)
- Source annotations
- Patch set with tests

### 14. Relevant Certifications

OSWE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M30]], [[M34]]
- Phase: [[Phase D — Web & API Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OffSec WEB-300 (OSWE)
- OWASP Code Review Guide
- PortSwigger research publications

---

## M129 — [[M129 Index|Specification Ambiguity & Parser Differentials]]

> [!info] Phase D · Web & API Exploitation (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Modern web/API/cloud bugs increasingly live between two parsers that disagree (HTTP, URL, JSON, XML, TLS, file formats). No provider flagship teaches this as a discipline; Gemini N2 corroborated by PortSwigger request-smuggling/parser topics.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Modern web/API/cloud bugs increasingly live between two parsers that disagree (HTTP, URL, JSON, XML, TLS, file formats). No provider flagship teaches this as a discipline; Gemini N2 corroborated by PortSwigger request-smuggling/parser topics.

### 3. Prerequisites

M16, M28

### 4. Learning Outcomes

- Close the verified gap: Modern web/API/cloud bugs increasingly live between two parsers that disagree (HTTP, URL, JSON, XML, TLS, file formats). No provider flagship teaches this as a discipline; Gemini N2 corroborated by PortSwigger request-smuggling/parser topics.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M129 P01 — Specifications as attack surface|Specifications as attack surface]] — Specifications as attack surface: RFC reading, ABNF, ambiguity hunting
- **P02** · [[M129 P02 — HTTP parser differentials and request-smuggling classes (lab only)|HTTP parser differentials and request-smuggling classes (lab only)]] — HTTP parser differentials and request-smuggling classes (lab only)
- **P03** · [[M129 P03 — URL/Unicode/JSON/XML/YAML parser disagreement|URL/Unicode/JSON/XML/YAML parser disagreement]] — URL/Unicode/JSON/XML/YAML parser disagreement
- **P04** · [[M129 P04 — TLS/X.509 and file-format parser differentials|TLS/X.509 and file-format parser differentials]] — TLS/X.509 and file-format parser differentials
- **P05** · [[M129 P05 — Differential fuzzing|Differential fuzzing]] — Differential fuzzing: feeding one input to two parsers and diffing verdicts
- **P06** · [[M129 P06 — Defence|Defence]] — Defence: canonicalisation, single-parser architectures, strict modes
- **P07** · [[M129 P07 — Lab|Lab]] — Lab: build a differential fuzzer for two lab parsers; report and fix disagreements

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M16]], [[M28]]
- Phase: [[Phase D — Web & API Exploitation (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Gemini N2; PortSwigger Web Security Academy parser/smuggling topics; PentesterLab code-review badges
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---


---

# PHASE E — System & Privilege Exploitation (M36, M37, M38, M39, M40, M41, M42, M107, M126)

> [!abstract] Phase goal
> System, privilege and Active Directory depth. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M36 — [[M36 Index|Linux Privilege Escalation]]

> [!info] Phase E · System & Privilege Exploitation · Suggested hours: 39 · Original module preserved · Core Spine: yes

### 1. Module Overview

you escalate from any Linux user to root through the full spectrum of misconfigurations

### 2. Why This Module Matters

Linux privesc is mostly misconfiguration archaeology: SUID, sudo, cron, capabilities and writable paths decide who becomes root.

### 3. Prerequisites

M05, M07

### 4. Learning Outcomes

- you escalate from any Linux user to root through the full spectrum of misconfigurations
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M36 P01 — The Privesc Mindset|The Privesc Mindset]] — enumerate everything, the path is almost always visible
- **P02** · [[M36 P02 — Automated & Manual Enumeration|Automated & Manual Enumeration]] — LinPEAS and doing it by hand
- **P03** · [[M36 P03 — SUID & SGID Abuse|SUID & SGID Abuse]] — misconfigured binaries that hand you root
- **P04** · [[M36 P04 — Sudo Misconfigurations|Sudo Misconfigurations]] — GTFOBins and the sudo rules that betray their owners
- **P05** · [[M36 P05 — Cron Job Exploitation|Cron Job Exploitation]] — scheduled tasks running your code as root
- **P06** · [[M36 P06 — Writable Files & PATH Abuse|Writable Files & PATH Abuse]] — hijacking what privileged processes trust
- **P07** · [[M36 P07 — Capabilities|Capabilities]] — the fine-grained privilege bits attackers abuse
- **P08** · [[M36 P08 — Kernel Exploit Selection|Kernel Exploit Selection]] — matching a kernel version to a working local exploit
- **P09** · [[M36 P09 — NFS & Shared Resource Abuse|NFS & Shared Resource Abuse]] — root-squash failures and shared mounts
- **P10** · [[M36 P10 — Docker & Container Group Escapes|Docker & Container Group Escapes]] — the docker group as a root equivalent
- **P11** · [[M36 P11 — Credential Hunting on Linux|Credential Hunting on Linux]] — the secrets left in configs, histories, and memory
- **P12** · [[M36 P12 — Hardening Against Privesc|Hardening Against Privesc]] — the defender's checklist for each vector
- **P13** · [[M36 P13 — The Linux-Root Lab|The Linux-Root Lab]] — escalate on a graded set of boxes (lab)

### 6. Internal Technical Understanding

- SUID/SGID and file capabilities
- sudo rules and dangerous binaries (GTFOBins concepts)
- Cron/systemd timers and writable scripts
- PATH, LD_PRELOAD and library hijack concepts
- Kernel version vs exploitability judgement

### 7. Offensive Research Perspective

On graded lab boxes, enumerate privilege boundaries and demonstrate escalation paths with benign root markers.

### 8. Defensive Perspective

Audit SUID/capabilities/sudoers, lock cron paths and monitor privilege transitions with auditd.

### 9. Tools and Technologies

- LinPEAS-style enumeration — lab auditing
- GTFOBins — binary capability reference
- auditd — privilege-transition logging
- getcap/find — permission audits

### 10. Laboratory Requirements

Disposable lab VMs with planted misconfigurations; snapshots per box. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: enumerate SUID/sudo/cron on a lab host.
- Intermediate: root three graded misconfigured boxes.
- Advanced: build a privesc audit script + hardening baseline.

### 12. Assessment

Unseen lab boxes rooted and documented within time, scored objectively.

### 13. Expected Deliverables

- Privesc writeups
- Enumeration checklist
- Hardening baseline

### 14. Relevant Certifications

OSCP

### 15. Cross-Module Relationships

- Prerequisites/related: [[M05]], [[M07]]
- Phase: [[Phase E — System & Privilege Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OffSec PEN-200 (OSCP)
- CIS Linux Benchmarks
- GTFOBins project

---

## M37 — [[M37 Index|Linux Kernel Exploitation]]

> [!info] Phase E · System & Privilege Exploitation · Suggested hours: 48 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand kernel vulnerability classes and exploit primitives well enough to escalate via the kernel itself

### 2. Why This Module Matters

Kernel exploitation corrupts the referee itself; understanding kernel memory and mitigations separates research from recklessness.

### 3. Prerequisites

M36, M43

### 4. Learning Outcomes

- you understand kernel vulnerability classes and exploit primitives well enough to escalate via the kernel itself
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M37 P01 — Kernel vs User Space|Kernel vs User Space]] — the privilege boundary and what crossing it means
- **P02** · [[M37 P02 — Kernel Memory & Structures|Kernel Memory & Structures]] — cred structs, task_struct, and the targets of exploitation
- **P03** · [[M37 P03 — Kernel Vulnerability Classes|Kernel Vulnerability Classes]] — the bugs unique to kernel code
- **P04** · [[M37 P04 — Writing a Vulnerable Kernel Module|Writing a Vulnerable Kernel Module]] — building the safe target to attack
- **P05** · [[M37 P05 — Kernel Stack & Heap Corruption|Kernel Stack & Heap Corruption]] — memory corruption inside ring 0
- **P06** · [[M37 P06 — Use-After-Free in the Kernel|Use-After-Free in the Kernel]] — the most impactful modern kernel bug class
- **P07** · [[M37 P07 — Privilege Escalation Primitives|Privilege Escalation Primitives]] — commit_creds and the road to root
- **P08** · [[M37 P08 — Kernel Mitigations|Kernel Mitigations]] — SMEP, SMAP, KASLR, and how they raise the bar
- **P09** · [[M37 P09 — Bypassing Kernel Mitigations|Bypassing Kernel Mitigations]] — the techniques that defeat each defense
- **P10** · [[M37 P10 — Race Conditions in the Kernel|Race Conditions in the Kernel]] — the Dirty-COW class of concurrency bugs
- **P11** · [[M37 P11 — Kernel Debugging|Kernel Debugging]] — driving the kernel under a debugger to build exploits
- **P12** · [[M37 P12 — The Kernel-Exploit Lab|The Kernel-Exploit Lab]] — escalate through a vulnerable module (lab)
- **P13** · [[M37 P13 — Modern kernel architecture|Modern kernel architecture]] — *(2028 addition: Modern Linux Kernel Internals & Hardening)* Modern kernel architecture: scheduler, mm, VFS, netfilter/eBPF hooks
- **P14** · [[M37 P14 — Namespaces, cgroups, seccomp, Landlock/LSM policy internals|Namespaces, cgroups, seccomp, Landlock/LSM policy internals]] — *(2028 addition: Modern Linux Kernel Internals & Hardening)* Namespaces, cgroups, seccomp, Landlock/LSM policy internals
- **P15** · [[M37 P15 — io_uring and new syscall surfaces|io_uring and new syscall surfaces]] — *(2028 addition: Modern Linux Kernel Internals & Hardening)* io_uring and new syscall surfaces; kernel attack-surface reduction
- **P16** · [[M37 P16 — Mitigations|Mitigations]] — *(2028 addition: Modern Linux Kernel Internals & Hardening)* Mitigations: KASLR, SMEP/SMAP, KPTI, CFI, hardened allocators, lockdown
- **P17** · [[M37 P17 — Kernel telemetry|Kernel telemetry]] — *(2028 addition: Modern Linux Kernel Internals & Hardening)* Kernel telemetry: audit, tracepoints, eBPF observability for defence
- **P18** · [[M37 P18 — Lab|Lab]] — *(2028 addition: Modern Linux Kernel Internals & Hardening)* Lab: harden a lab kernel config, measure attack-surface and telemetry change

### 6. Internal Technical Understanding

- Kernel/user boundary and syscall entry
- Kernel memory layout, SLAB/SLUB concepts
- Race and UAF bug classes in kernel
- KASLR, SMEP/SMAP, KPTI mitigations
- Kernel crash analysis and debugging

### 7. Offensive Research Perspective

In a purpose-built vulnerable kernel module lab, study how a memory bug affects kernel state at mechanism level with benign outcomes.

### 8. Defensive Perspective

Patch promptly, restrict unprivileged syscall surface, enable kernel lockdown and monitor for crash anomalies.

### 9. Tools and Technologies

- QEMU — kernel lab virtualization
- GDB — kernel debugging
- crash utility — dump analysis
- KASAN — kernel sanitizer builds

### 10. Laboratory Requirements

QEMU lab kernel only, never the host kernel; vulnerable modules are self-built teaching code. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: build/boot a debug kernel in QEMU.
- Intermediate: analyze a kernel crash to root cause.
- Advanced: explain mitigation interactions for a known bug class.

### 12. Assessment

Crash-analysis exercise scored on root-cause accuracy.

### 13. Expected Deliverables

- Kernel lab build notes
- Crash root-cause report
- Mitigation matrix

### 14. Relevant Certifications

OSEE foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M36]], [[M43]]
- Phase: [[Phase E — System & Privilege Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Linux Kernel documentation
- OST2 kernel courses
- pwn.college kernel security modules

---

## M38 — [[M38 Index|Windows Privilege Escalation]]

> [!info] Phase E · System & Privilege Exploitation · Suggested hours: 39 · Original module preserved · Core Spine: yes

### 1. Module Overview

you escalate from any Windows user to SYSTEM across the full misconfiguration spectrum

### 2. Why This Module Matters

Windows privesc mirrors Linux: service ACLs, unquoted paths, token privileges and stored secrets decide SYSTEM access.

### 3. Prerequisites

M06, M07

### 4. Learning Outcomes

- you escalate from any Windows user to SYSTEM across the full misconfiguration spectrum
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M38 P01 — The Windows Privesc Landscape|The Windows Privesc Landscape]] — where privileges leak on Windows
- **P02** · [[M38 P02 — Automated & Manual Enumeration|Automated & Manual Enumeration]] — WinPEAS, PowerUp, and manual checks
- **P03** · [[M38 P03 — Service Misconfigurations|Service Misconfigurations]] — unquoted paths, weak permissions, and binary hijacks
- **P04** · [[M38 P04 — Registry-Based Escalation|Registry-Based Escalation]] — autoruns and AlwaysInstallElevated
- **P05** · [[M38 P05 — Token Impersonation|Token Impersonation]] — the Potato family and SeImpersonate abuse
- **P06** · [[M38 P06 — Privilege Abuse|Privilege Abuse]] — SeBackup, SeDebug, and the rights that equal SYSTEM
- **P07** · [[M38 P07 — DLL Hijacking|DLL Hijacking]] — planting a library where a privileged process loads it
- **P08** · [[M38 P08 — UAC Bypasses|UAC Bypasses]] — crossing the integrity boundary
- **P09** · [[M38 P09 — Credential Hunting on Windows|Credential Hunting on Windows]] — stored creds, DPAPI, and memory secrets
- **P10** · [[M38 P10 — Scheduled Task Abuse|Scheduled Task Abuse]] — the Windows equivalent of cron privesc
- **P11** · [[M38 P11 — Kernel & Driver Exploitation on Windows|Kernel & Driver Exploitation on Windows]] — BYOVD and vulnerable driver abuse
- **P12** · [[M38 P12 — Hardening Windows Against Privesc|Hardening Windows Against Privesc]] — the defensive countermeasures
- **P13** · [[M38 P13 — The Windows-SYSTEM Lab|The Windows-SYSTEM Lab]] — escalate on a graded set of boxes (lab)

### 6. Internal Technical Understanding

- Service binary/path ACL weaknesses
- Token privileges (SeImpersonate etc.) concepts
- Scheduled tasks and autoruns
- Registry and installer weaknesses
- Credential storage locations (defensive audit)

### 7. Offensive Research Perspective

On graded lab hosts, enumerate privilege boundaries and prove escalation with benign SYSTEM markers.

### 8. Defensive Perspective

Harden service ACLs, remove dangerous privileges, audit autoruns/tasks and monitor with Sysmon.

### 9. Tools and Technologies

- WinPEAS-style enumeration — lab auditing
- AccessChk — ACL review
- Sysinternals Autoruns — persistence surface
- Sysmon — telemetry

### 10. Laboratory Requirements

Isolated Windows lab VMs with planted misconfigurations and test accounts. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: enumerate services/tasks/privileges.
- Intermediate: escalate on three graded boxes.
- Advanced: privesc audit script + GPO hardening set.

### 12. Assessment

Unseen lab hosts scored on escalation paths found and documented.

### 13. Expected Deliverables

- Privesc writeups
- Windows hardening GPO list
- Audit script

### 14. Relevant Certifications

OSCP/OSEP

### 15. Cross-Module Relationships

- Prerequisites/related: [[M06]], [[M07]]
- Phase: [[Phase E — System & Privilege Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OffSec PEN-200 (OSCP)
- Microsoft Windows security documentation
- CIS Windows Benchmarks

---

## M39 — [[M39 Index|Active Directory Attacks I — Enumeration & Lateral Movement]]

> [!info] Phase E · System & Privilege Exploitation · Suggested hours: 51 · Original module preserved · Core Spine: yes

### 1. Module Overview

you enumerate a domain and move laterally through it like a red-team operator

### 2. Why This Module Matters

Active Directory is a graph of trust: enumeration reveals paths from any foothold to domain dominance if ACLs and sessions allow.

### 3. Prerequisites

M38

### 4. Learning Outcomes

- you enumerate a domain and move laterally through it like a red-team operator
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M39 P01 — Active Directory Explained|Active Directory Explained]] — domains, forests, and trust for a 10th-grader
- **P02** · [[M39 P02 — AD Enumeration|AD Enumeration]] — BloodHound and mapping the attack paths
- **P03** · [[M39 P03 — Users, Groups & ACLs|Users, Groups & ACLs]] — the permission graph attackers traverse
- **P04** · [[M39 P04 — Kerberos Fundamentals|Kerberos Fundamentals]] — how AD authentication actually works
- **P05** · [[M39 P05 — Credential Access in AD|Credential Access in AD]] — dumping and reusing secrets
- **P06** · [[M39 P06 — Pass-the-Hash|Pass-the-Hash]] — authenticating with a hash instead of a password
- **P07** · [[M39 P07 — Pass-the-Ticket & Overpass-the-Hash|Pass-the-Ticket & Overpass-the-Hash]] — reusing Kerberos tickets
- **P08** · [[M39 P08 — Lateral Movement Techniques|Lateral Movement Techniques]] — WMI, WinRM, PsExec, and moving host to host
- **P09** · [[M39 P09 — Kerberoasting|Kerberoasting]] — cracking service accounts from their tickets
- **P10** · [[M39 P10 — AS-REP Roasting|AS-REP Roasting]] — attacking accounts without pre-authentication
- **P11** · [[M39 P11 — Session & Trust Enumeration|Session & Trust Enumeration]] — finding where privileged users are logged in
- **P12** · [[M39 P12 — Detecting Lateral Movement|Detecting Lateral Movement]] — the defender's view of every technique above
- **P13** · [[M39 P13 — The Domain-Compromise Lab|The Domain-Compromise Lab]] — foothold to lateral movement in a lab domain (lab)
- **P14** · [[M39 P14 — Graph modelling of principals, permissions, sessions, trusts|Graph modelling of principals, permissions, sessions, trusts]] — *(2028 addition: Identity Attack-Path Analysis & Graph Defense)* Graph modelling of principals, permissions, sessions, trusts
- **P15** · [[M39 P15 — Attack-path enumeration and choke-point analysis|Attack-path enumeration and choke-point analysis]] — *(2028 addition: Identity Attack-Path Analysis & Graph Defense)* Attack-path enumeration and choke-point analysis
- **P16** · [[M39 P16 — Entra/Okta/cloud identity graphs beyond AD|Entra/Okta/cloud identity graphs beyond AD]] — *(2028 addition: Identity Attack-Path Analysis & Graph Defense)* Entra/Okta/cloud identity graphs beyond AD
- **P17** · [[M39 P17 — Path remediation prioritization and regression monitoring|Path remediation prioritization and regression monitoring]] — *(2028 addition: Identity Attack-Path Analysis & Graph Defense)* Path remediation prioritization and regression monitoring
- **P18** · [[M39 P18 — Detection of path-enabling changes|Detection of path-enabling changes]] — *(2028 addition: Identity Attack-Path Analysis & Graph Defense)* Detection of path-enabling changes
- **P19** · [[M39 P19 — Lab|Lab]] — *(2028 addition: Identity Attack-Path Analysis & Graph Defense)* Lab: map lab hybrid identity graph; close top paths, re-measure

### 6. Internal Technical Understanding

- AD objects, ACLs and delegation basics
- LDAP/SMB/Kerberos service enumeration
- BloodHound graph analysis concepts
- Lateral movement protocol concepts (SMB/WinRM)
- Session and local-admin mapping

### 7. Offensive Research Perspective

In a multi-host lab domain, map attack paths from a single test foothold using graph analysis, with benign markers per hop.

### 8. Defensive Perspective

Tier administration, remove standing local admin, restrict session exposure and monitor LDAP/SMB anomalies.

### 9. Tools and Technologies

- BloodHound — AD graph analysis (lab domain)
- ldapsearch — directory queries
- CrackMapExec/NetExec concepts — lab protocol checks
- Sysmon/Windows events — detection

### 10. Laboratory Requirements

Self-built lab domain with synthetic users; no production directory data. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: enumerate users/groups/computers in lab AD.
- Intermediate: find shortest path to DA in BloodHound.
- Advanced: remediate paths and re-graph to prove closure.

### 12. Assessment

Blinded lab domain scored on path identification and remediation.

### 13. Expected Deliverables

- AD enumeration report
- Attack-path graph
- Remediation plan

### 14. Relevant Certifications

OSCP/OSEP/CRTO

### 15. Cross-Module Relationships

- Prerequisites/related: [[M38]]
- Phase: [[Phase E — System & Privilege Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SpecterOps BloodHound documentation
- Microsoft AD security documentation
- Zero-Point Security CRTO course

---

## M40 — [[M40 Index|Active Directory Attacks II — Kerberos, DCSync & Delegation]]

> [!info] Phase E · System & Privilege Exploitation · Suggested hours: 39 · Original module preserved · Core Spine: yes

### 1. Module Overview

you reach domain dominance through the advanced AD attack paths and understand each detection

### 2. Why This Module Matters

Kerberos and replication mechanics are AD's crown jewels: ticket, delegation and DCSync concepts explain domain dominance and its detection.

### 3. Prerequisites

M39

### 4. Learning Outcomes

- you reach domain dominance through the advanced AD attack paths and understand each detection
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M40 P01 — Kerberos Deep|Kerberos Deep]] — TGTs, TGS, and the protocol's exploitable design
- **P02** · [[M40 P02 — Unconstrained Delegation|Unconstrained Delegation]] — the misconfiguration that hands over the domain
- **P03** · [[M40 P03 — Constrained & Resource-Based Delegation|Constrained & Resource-Based Delegation]] — the subtle delegation attack paths
- **P04** · [[M40 P04 — DCSync|DCSync]] — impersonating a domain controller to dump every secret
- **P05** · [[M40 P05 — Golden & Silver Tickets|Golden & Silver Tickets]] — forging Kerberos tickets for total control
- **P06** · [[M40 P06 — ACL-Based Attacks|ACL-Based Attacks]] — abusing write permissions into privilege
- **P07** · [[M40 P07 — AD Certificate Services Attacks|AD Certificate Services Attacks]] — the ADCS misconfigurations (ESC1-ESC8)
- **P08** · [[M40 P08 — Domain Trust Attacks|Domain Trust Attacks]] — moving between domains and forests
- **P09** · [[M40 P09 — Persistence in AD|Persistence in AD]] — the durable footholds attackers plant
- **P10** · [[M40 P10 — DPAPI & Credential Vault Attacks|DPAPI & Credential Vault Attacks]] — extracting protected secrets at scale
- **P11** · [[M40 P11 — LAPS & gMSA Attacks|LAPS & gMSA Attacks]] — abusing managed-password mechanisms
- **P12** · [[M40 P12 — Detecting Domain Dominance|Detecting Domain Dominance]] — the telemetry that catches golden tickets and DCSync
- **P13** · [[M40 P13 — The Domain-Admin Lab|The Domain-Admin Lab]] — reach DA, persist, then detect it from the blue side (lab)

### 6. Internal Technical Understanding

- Kerberos AS/TGS exchange and ticket lifetimes
- Service accounts and SPN exposure concepts
- Delegation types and abuse preconditions
- Directory replication permissions
- Golden/silver ticket concepts (defensive)
- Event IDs for ticket/replication anomalies

### 7. Offensive Research Perspective

In a lab domain, study ticket/delegation mechanics with test accounts and observe the telemetry each abuse precondition generates, without harvesting real credentials.

### 8. Defensive Perspective

Use gMSA/long random service passwords, restrict replication rights, tier delegation and alert on anomalous ticket/replication events.

### 9. Tools and Technologies

- BloodHound — delegation path analysis
- Windows Event Logs — Kerberos/replication telemetry
- Mimikatz concepts — studied defensively in lab only
- ADSI/LDAP tools — permission audit

### 10. Laboratory Requirements

Isolated lab domain, synthetic accounts; focus on preconditions and detection, no credential theft from real systems. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: diagram Kerberos exchanges and ticket types.
- Intermediate: audit delegation/replication rights in lab.
- Advanced: detection rules for ticket/replication anomalies, tested in lab.

### 12. Assessment

Lab audit scored on rights found, telemetry identified and rules validated.

### 13. Expected Deliverables

- Kerberos mechanics note
- Delegation/replication audit
- Detection rules

### 14. Relevant Certifications

OSEP/CRTO

### 15. Cross-Module Relationships

- Prerequisites/related: [[M39]]
- Phase: [[Phase E — System & Privilege Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Microsoft Kerberos/AD security documentation
- SpecterOps research publications
- SANS SEC560 Network Penetration Testing

---

## M41 — [[M41 Index|Pivoting, Tunneling & Network Lateral Movement]]

> [!info] Phase E · System & Privilege Exploitation · Suggested hours: 30 · Original module preserved · Core Spine: yes

### 1. Module Overview

you route traffic through compromised hosts to reach otherwise unreachable networks

### 2. Why This Module Matters

Segmentation only works if pivoting is understood: a compromised host becomes a router into networks the attacker cannot directly reach.

### 3. Prerequisites

M39

### 4. Learning Outcomes

- you route traffic through compromised hosts to reach otherwise unreachable networks
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M41 P01 — Why Pivoting Exists|Why Pivoting Exists]] — reaching networks you can't touch directly
- **P02** · [[M41 P02 — Port Forwarding|Port Forwarding]] — local, remote, and dynamic forwarding explained simply
- **P03** · [[M41 P03 — SSH Tunneling Mastery|SSH Tunneling Mastery]] — the pivoting Swiss army knife
- **P04** · [[M41 P04 — SOCKS Proxies & proxychains|SOCKS Proxies & proxychains]] — routing any tool through a foothold
- **P05** · [[M41 P05 — Purpose-Built Pivot Tools|Purpose-Built Pivot Tools]] — Chisel, Ligolo, and modern tunneling
- **P06** · [[M41 P06 — Double Pivots & Chained Hops|Double Pivots & Chained Hops]] — reaching deep into segmented networks
- **P07** · [[M41 P07 — Pivoting Through Windows|Pivoting Through Windows]] — netsh, port proxies, and Windows-native tunneling
- **P08** · [[M41 P08 — DNS & ICMP Tunneling|DNS & ICMP Tunneling]] — covert channels through restrictive egress
- **P09** · [[M41 P09 — Detecting Pivots & Tunnels|Detecting Pivots & Tunnels]] — the network signatures defenders hunt
- **P10** · [[M41 P10 — The Multi-Hop Pivot Lab|The Multi-Hop Pivot Lab]] — tunnel through two hosts to a hidden subnet (lab)

### 6. Internal Technical Understanding

- Port forwarding vs SOCKS proxying concepts
- Tunnelling over allowed protocols (concepts)
- Route management through pivot hosts
- Segmentation and jump-host design
- Egress control and tunnel detection

### 7. Offensive Research Perspective

In a two-hop lab, route benign test traffic through pivot VMs to a segmented target and record what telemetry appears.

### 8. Defensive Perspective

Enforce segmentation with identity-aware jump hosts, egress allowlists and tunnel-anomaly detection.

### 9. Tools and Technologies

- SSH — lab port forwarding
- Chisel/ligolo concepts — tunnelling study in lab
- Wireshark — tunnel traffic analysis
- pfSense — segment policy

### 10. Laboratory Requirements

Three-segment virtual lab; tunnels only between your VMs, internet egress disabled. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: single-hop forward to a lab service.
- Intermediate: two-hop pivot with route documentation.
- Advanced: detect and block tunnelling while preserving admin access.

### 12. Assessment

Lab pivot exercise scored on reachability achieved and detection notes.

### 13. Expected Deliverables

- Pivot topology diagram
- Tunnel detection notes
- Segmentation policy

### 14. Relevant Certifications

OSCP/OSEP

### 15. Cross-Module Relationships

- Prerequisites/related: [[M39]]
- Phase: [[Phase E — System & Privilege Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OffSec PEN-200 (OSCP)
- MITRE ATT&CK Proxy/Tunneling techniques
- NIST SP 800-41 Firewall Policy guidance

---

## M42 — [[M42 Index|Post-Exploitation & Credential Harvesting]]

> [!info] Phase E · System & Privilege Exploitation · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you consolidate access — collecting credentials and situational awareness — the way an operator does after the breach

### 2. Why This Module Matters

Post-exploitation consolidates access; studying its mechanics defensively reveals what to log, hunt and revoke first.

### 3. Prerequisites

M40

### 4. Learning Outcomes

- you consolidate access — collecting credentials and situational awareness — the way an operator does after the breach
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M42 P01 — The Post-Exploitation Phase|The Post-Exploitation Phase]] — what happens after the shell
- **P02** · [[M42 P02 — Situational Awareness|Situational Awareness]] — understanding where you landed and what's reachable
- **P03** · [[M42 P03 — Credential Harvesting|Credential Harvesting]] — memory, files, browsers, and keychains
- **P04** · [[M42 P04 — LSASS & Windows Secrets|LSASS & Windows Secrets]] — the credential goldmine and how it's dumped
- **P05** · [[M42 P05 — Living-Off-the-Land|Living-Off-the-Land]] — using built-in tools to avoid detection
- **P06** · [[M42 P06 — Data Discovery & Staging|Data Discovery & Staging]] — finding what matters in an authorized objective
- **P07** · [[M42 P07 — Exfiltration Concepts|Exfiltration Concepts]] — how data leaves, and how egress is monitored
- **P08** · [[M42 P08 — Cleanup & Anti-Forensics Awareness|Cleanup & Anti-Forensics Awareness]] — what attackers do, so defenders can catch it
- **P09** · [[M42 P09 — Detecting Post-Exploitation|Detecting Post-Exploitation]] — the artifacts every technique above leaves behind
- **P10** · [[M42 P10 — The Post-Ex Lab|The Post-Ex Lab]] — full workflow attack, then blue-team detection (lab)

### 6. Internal Technical Understanding

- Situational awareness collection concepts
- Credential material locations (defensive inventory)
- Persistence vs access trade-offs
- Data staging and exfiltration indicators
- Cleanup and anti-forensics indicators

### 7. Offensive Research Perspective

In a lab, run a benign post-ex workflow with marker data and then detect every step from logs, without harvesting real credentials.

### 8. Defensive Perspective

Rotate exposed secrets, tier credentials, alert on LSASS-access and staging behaviours, and hunt persistence.

### 9. Tools and Technologies

- Sysmon — process/access telemetry
- Velociraptor — endpoint collection concepts
- Windows Event Logs — logon/object access
- MITRE ATT&CK — technique mapping

### 10. Laboratory Requirements

Lab hosts with synthetic accounts/marker files; blue-side detection is the deliverable. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: inventory what a foothold can see.
- Intermediate: benign workflow + log correlation.
- Advanced: detection pack covering each workflow step.

### 12. Assessment

Blinded lab workflow scored on detections built and evidence timeline.

### 13. Expected Deliverables

- Post-ex workflow map
- Detection pack
- Credential-rotation playbook

### 14. Relevant Certifications

OSEP/CRTO

### 15. Cross-Module Relationships

- Prerequisites/related: [[M40]]
- Phase: [[Phase E — System & Privilege Exploitation]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- MITRE ATT&CK Credential Access/Collection tactics
- SANS FOR508 Advanced Incident Response
- SpecterOps research publications

---

## M107 — [[M107 Index|AD Architecture & Defense]]

> [!info] Phase E · System & Privilege Exploitation (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: AD attack depth without tiering, recovery and hardening design produces operators who cannot defend the domain they just owned.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: AD attack depth without tiering, recovery and hardening design produces operators who cannot defend the domain they just owned.

### 3. Prerequisites

M40

### 4. Learning Outcomes

- Close the verified gap: AD attack depth without tiering, recovery and hardening design produces operators who cannot defend the domain they just owned.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M107 P01 — Tiering/ESAE, PAW, credential-theft containment design|Tiering/ESAE, PAW, credential-theft containment design]] — Tiering/ESAE, PAW, credential-theft containment design
- **P02** · [[M107 P02 — LDAP signing/channel binding, Kerberos hardening, gMSA/LAPS design|LDAP signing/channel binding, Kerberos hardening, gMSA/LAPS design]] — LDAP signing/channel binding, Kerberos hardening, gMSA/LAPS design
- **P03** · [[M107 P03 — ADCS architecture and ESC-family hardening (beyond M40 P07)|ADCS architecture and ESC-family hardening (beyond M40 P07)]] — ADCS architecture and ESC-family hardening (beyond M40 P07)
- **P04** · [[M107 P04 — Trust design, SID filtering, selective authentication|Trust design, SID filtering, selective authentication]] — Trust design, SID filtering, selective authentication
- **P05** · [[M107 P05 — AD backup, forest recovery, authoritative restore drills|AD backup, forest recovery, authoritative restore drills]] — AD backup, forest recovery, authoritative restore drills
- **P06** · [[M107 P06 — Lab|Lab]] — Lab: harden the M39–M40 lab domain; re-run attack paths and measure closure

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M40]]
- Phase: [[Phase E — System & Privilege Exploitation (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SpecterOps Adversary Perspectives AD + WinADSec (Outflank); SANS SEC559; Tenable Identity Exposure; Antisyphon AD Hardening
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M126 — [[M126 Index|macOS Security, Management & Forensics]]

> [!info] Phase E · System & Privilege Exploitation (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: macOS is enterprise-standard and forensically distinct; MOC is Windows/Linux-only except iOS app security.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: macOS is enterprise-standard and forensically distinct; MOC is Windows/Linux-only except iOS app security.

### 3. Prerequisites

M06, M81

### 4. Learning Outcomes

- Close the verified gap: macOS is enterprise-standard and forensically distinct; MOC is Windows/Linux-only except iOS app security.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M126 P01 — macOS internals|macOS internals]] — macOS internals: XNU, TCC, SIP, Gatekeeper, code signing
- **P02** · [[M126 P02 — Enterprise management|Enterprise management]] — Enterprise management: MDM, profiles, compliance signals
- **P03** · [[M126 P03 — macOS attack surfaces and detection telemetry (authorized lab)|macOS attack surfaces and detection telemetry (authorized lab)]] — macOS attack surfaces and detection telemetry (authorized lab)
- **P04** · [[M126 P04 — macOS forensics artefacts and timeline analysis|macOS forensics artefacts and timeline analysis]] — macOS forensics artefacts and timeline analysis
- **P05** · [[M126 P05 — Apple Silicon/SEP implications|Apple Silicon/SEP implications]] — Apple Silicon/SEP implications
- **P06** · [[M126 P06 — Lab|Lab]] — Lab: investigate a lab macOS intrusion; build detections

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M06]], [[M81]]
- Phase: [[Phase E — System & Privilege Exploitation (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OffSec EXP-312 macOS; SANS FOR518; Magnet AX350 macOS; WKL macOS Red Team Ops; OST2 XNU internals
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---


---

# PHASE F — Binary Exploitation & Reverse Engineering (M43, M44, M45, M46, M47, M48, M49, M50, M51, M52, M106)

> [!abstract] Phase goal
> Binary exploitation, reverse engineering, fuzzing. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M43 — [[M43 Index|Assembly & the Memory Model for Exploitation]]

> [!info] Phase F · Binary Exploitation & Reverse Engineering · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you read disassembly fluently and reason about memory the way an exploit developer must

### 2. Why This Module Matters

Fluent disassembly reading is the gateway skill for exploitation and malware analysis alike.

### 3. Prerequisites

M08, M11

### 4. Learning Outcomes

- you read disassembly fluently and reason about memory the way an exploit developer must
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M43 P01 — Assembly for Exploitation|Assembly for Exploitation]] — the subset of x86-64 that matters for bugs
- **P02** · [[M43 P02 — The Stack in Exhaustive Detail|The Stack in Exhaustive Detail]] — frames, saved return addresses, and locals
- **P03** · [[M43 P03 — Calling Conventions Deep|Calling Conventions Deep]] — how control and data flow through calls
- **P04** · [[M43 P04 — The Heap in Exhaustive Detail|The Heap in Exhaustive Detail]] — chunks, metadata, and allocator behavior
- **P05** · [[M43 P05 — GDB & Exploitation Debugging|GDB & Exploitation Debugging]] — GEF/pwndbg and watching memory corruption happen
- **P06** · [[M43 P06 — ELF & PE Formats|ELF & PE Formats]] — the anatomy of the binaries you attack
- **P07** · [[M43 P07 — Dynamic Linking & the GOT-PLT|Dynamic Linking & the GOT-PLT]] — the tables exploits love to rewrite
- **P08** · [[M43 P08 — Registers Under Corruption|Registers Under Corruption]] — what controlling RIP, RSP, and RDI buys you
- **P09** · [[M43 P09 — Reading Compiler-Generated Code|Reading Compiler-Generated Code]] — optimization, inlining, and the reality of real binaries
- **P10** · [[M43 P10 — Windows vs Linux Memory Models|Windows vs Linux Memory Models]] — the differences that matter for exploitation
- **P11** · [[M43 P11 — Static Analysis with Ghidra & IDA|Static Analysis with Ghidra & IDA]] — first look at the decompiler
- **P12** · [[M43 P12 — The Binary-Comprehension Lab|The Binary-Comprehension Lab]] — fully reverse a small program (lab)

### 6. Internal Technical Understanding

- x86-64 instruction patterns and idioms
- Stack frames, locals and saved registers
- Compiler optimizations and their signatures
- PLT/GOT and dynamic linking
- Calling conventions in practice

### 7. Offensive Research Perspective

Reverse a small self-compiled binary to source-level understanding and predict behaviour before running it.

### 8. Defensive Perspective

Use the same reading skill to audit binaries, verify patches and triage suspicious samples.

### 9. Tools and Technologies

- Ghidra — decompilation
- GDB — dynamic confirmation
- objdump/readelf — ELF structure
- Compiler Explorer — optimization comparison

### 10. Laboratory Requirements

Own binaries and crackmes only; analysis VM isolated. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: annotate a hello-world disassembly.
- Intermediate: reverse a licence-check crackme.
- Advanced: reconstruct a stripped binary's logic with notes.

### 12. Assessment

Unseen binary reversed under time, scored on behavioural accuracy.

### 13. Expected Deliverables

- Annotated disassembly
- Reconstructed logic note
- Idiom cheat-sheet

### 14. Relevant Certifications

OSED

### 15. Cross-Module Relationships

- Prerequisites/related: [[M08]], [[M11]]
- Phase: [[Phase F — Binary Exploitation & Reverse Engineering]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Practical Binary Analysis (Andriesse)
- Ghidra documentation
- OST2 reverse-engineering courses

---

## M44 — [[M44 Index|Stack Buffer Overflows — Linux]]

> [!info] Phase F · Binary Exploitation & Reverse Engineering · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you write a working stack overflow exploit from scratch on Linux

### 2. Why This Module Matters

The stack overflow is the canonical memory bug: controlling saved instruction pointer teaches exploitation fundamentals.

### 3. Prerequisites

M43

### 4. Learning Outcomes

- you write a working stack overflow exploit from scratch on Linux
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M44 P01 — What a Buffer Overflow Is|What a Buffer Overflow Is]] — writing past the edge, explained with a bucket
- **P02** · [[M44 P02 — Overwriting the Return Address|Overwriting the Return Address]] — the moment you seize control flow
- **P03** · [[M44 P03 — Finding the Offset|Finding the Offset]] — cyclic patterns and locating the exact bytes
- **P04** · [[M44 P04 — Controlling RIP|Controlling RIP]] — proving you own the instruction pointer
- **P05** · [[M44 P05 — Redirecting to Your Code|Redirecting to Your Code]] — jumping into a buffer you control (no mitigations)
- **P06** · [[M44 P06 — Bad Characters|Bad Characters]] — the bytes that break payloads and how to find them
- **P07** · [[M44 P07 — Building the Exploit in pwntools|Building the Exploit in pwntools]] — automating delivery and interaction
- **P08** · [[M44 P08 — Return-to-libc|Return-to-libc]] — reusing existing code when the stack isn't executable
- **P09** · [[M44 P09 — Local vs Remote Exploitation|Local vs Remote Exploitation]] — the differences for a networked service
- **P10** · [[M44 P10 — Debugging a Failing Exploit|Debugging a Failing Exploit]] — the methodical hunt when it doesn't fire
- **P11** · [[M44 P11 — Overflow Defenses|Overflow Defenses]] — what canaries and NX do to this attack
- **P12** · [[M44 P12 — The Linux-Overflow Lab|The Linux-Overflow Lab]] — end-to-end exploit of a vulnerable binary (lab)

### 6. Internal Technical Understanding

- Buffer layout and saved RIP offset
- Input length control and bad characters
- Crash triage and register control
- NX/canary presence checks
- Exploit reliability and environment variance

### 7. Offensive Research Perspective

Overflow your own vulnerable lab binary to controlled execution of a benign marker, documenting offset and constraints.

### 8. Defensive Perspective

Compile with canaries/FORTIFY/PIE, use bounds-checked functions and fuzz parsers.

### 9. Tools and Technologies

- GDB + PEDA/GEF — crash analysis
- pwntools — exploit scaffolding for lab binaries
- checksec — mitigation inspection
- gcc — controlled vulnerable builds

### 10. Laboratory Requirements

Self-compiled binaries in VM; benign marker output instead of shells on any shared system. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: crash and find offset with a pattern.
- Intermediate: controlled RIP to a benign function.
- Advanced: reliable exploit across rebuilds with writeup.

### 12. Assessment

Unseen vulnerable binary exploited to marker, scored objectively.

### 13. Expected Deliverables

- Exploit script (lab binary)
- Crash analysis note
- Hardened rebuild comparison

### 14. Relevant Certifications

OSED

### 15. Cross-Module Relationships

- Prerequisites/related: [[M43]]
- Phase: [[Phase F — Binary Exploitation & Reverse Engineering]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Hacking: The Art of Exploitation (Erickson)
- pwn.college binary exploitation
- OffSec EXP-301 (OSED)

---

## M45 — [[M45 Index|Stack Buffer Overflows — Windows (OSED)]]

> [!info] Phase F · Binary Exploitation & Reverse Engineering · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you exploit Windows stack overflows through the full classic methodology

### 2. Why This Module Matters

Windows stack exploitation adds SEH, bad-char and module constraints; the methodology transfers to real service bugs.

### 3. Prerequisites

M44

### 4. Learning Outcomes

- you exploit Windows stack overflows through the full classic methodology
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M45 P01 — The Windows Exploitation Environment|The Windows Exploitation Environment]] — Immunity/x64dbg and mona.py
- **P02** · [[M45 P02 — Fuzzing to a Crash|Fuzzing to a Crash]] — finding the input that breaks the service
- **P03** · [[M45 P03 — Replicating & Controlling the Crash|Replicating & Controlling the Crash]] — turning a crash into EIP control
- **P04** · [[M45 P04 — Finding the Offset on Windows|Finding the Offset on Windows]] — the pattern methodology on Win32
- **P05** · [[M45 P05 — Identifying Bad Characters|Identifying Bad Characters]] — the Windows bad-char hunt
- **P06** · [[M45 P06 — Finding a JMP ESP|Finding a JMP ESP]] — the reliable redirect into your shellcode
- **P07** · [[M45 P07 — Generating & Encoding Shellcode|Generating & Encoding Shellcode]] — msfvenom and encoders, understood
- **P08** · [[M45 P08 — SEH-Based Overflows|SEH-Based Overflows]] — abusing structured exception handling
- **P09** · [[M45 P09 — Egghunters|Egghunters]] — finding your payload in a fragmented address space
- **P10** · [[M45 P10 — Space Constraints & Staging|Space Constraints & Staging]] — exploiting when the buffer is tiny
- **P11** · [[M45 P11 — The OSED Methodology Checklist|The OSED Methodology Checklist]] — the repeatable process under exam pressure
- **P12** · [[M45 P12 — The Windows-Service Lab|The Windows-Service Lab]] — full exploit of a vulnerable Windows service (lab)

### 6. Internal Technical Understanding

- Windows stack layout and SEH chains
- Egghunter concepts
- Bad characters and encoding constraints
- Module selection and ASLR/DEP checks
- Debugger-driven offset discovery

### 7. Offensive Research Perspective

Exploit a vulnerable lab Windows service to a benign marker using classic methodology in an isolated VM.

### 8. Defensive Perspective

Enable DEP/ASLR/CFG, compile with /GS and audit services handling untrusted input.

### 9. Tools and Technologies

- x64dbg/WinDbg — Windows debugging
- mona.py concepts — pattern/module analysis
- Immunity Debugger legacy methodology — study
- checksec-equivalents — mitigation review

### 10. Laboratory Requirements

Isolated Windows VM, intentionally vulnerable lab service, host-only network. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: crash triage and offset discovery.
- Intermediate: SEH-based control to marker.
- Advanced: full writeup with constraint analysis.

### 12. Assessment

Timed lab service exploitation scored on control achieved and documentation.

### 13. Expected Deliverables

- Exploit writeup
- Constraint/bad-char analysis
- Mitigation review

### 14. Relevant Certifications

OSED

### 15. Cross-Module Relationships

- Prerequisites/related: [[M44]]
- Phase: [[Phase F — Binary Exploitation & Reverse Engineering]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OffSec EXP-301 (OSED)
- Corelan exploit development tutorials
- Microsoft exploit mitigation documentation

---

## M46 — [[M46 Index|Shellcoding from Scratch]]

> [!info] Phase F · Binary Exploitation & Reverse Engineering · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you write your own position-independent shellcode instead of trusting a generator

### 2. Why This Module Matters

Hand-written shellcode teaches position independence and syscall interfaces; studied at mechanism level it also explains implant loaders.

### 3. Prerequisites

M45

### 4. Learning Outcomes

- you write your own position-independent shellcode instead of trusting a generator
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M46 P01 — What Shellcode Is|What Shellcode Is]] — machine code as a payload, explained simply
- **P02** · [[M46 P02 — Position-Independent Code|Position-Independent Code]] — why shellcode can't assume where it lives
- **P03** · [[M46 P03 — Syscalls in Assembly (Linux)|Syscalls in Assembly (Linux)]] — invoking the kernel directly from a payload
- **P04** · [[M46 P04 — Writing execve Shellcode|Writing execve Shellcode]] — the classic spawn-a-shell payload by hand
- **P05** · [[M46 P05 — Null-Free Shellcode|Null-Free Shellcode]] — writing payloads that survive string handling
- **P06** · [[M46 P06 — Windows Shellcode & PEB Walking|Windows Shellcode & PEB Walking]] — finding APIs without a null-terminated import
- **P07** · [[M46 P07 — Reverse & Bind Shell Shellcode|Reverse & Bind Shell Shellcode]] — networked payloads from scratch
- **P08** · [[M46 P08 — Encoders & Decoders|Encoders & Decoders]] — reshaping shellcode past bad-char filters
- **P09** · [[M46 P09 — Staged vs Stageless Payloads|Staged vs Stageless Payloads]] — the size and reliability trade-off
- **P10** · [[M46 P10 — Shellcode Size Optimization|Shellcode Size Optimization]] — squeezing payloads into tiny buffers
- **P11** · [[M46 P11 — Testing Shellcode Safely|Testing Shellcode Safely]] — harnesses for running payloads in the lab
- **P12** · [[M46 P12 — The Shellcode Lab|The Shellcode Lab]] — hand-write working shellcode for both OSes (lab)

### 6. Internal Technical Understanding

- Position-independent code principles
- Syscall numbers and calling conventions
- Null-byte and size constraints
- Encoding/decoding stubs concepts
- Cross-platform (Linux/Windows) differences

### 7. Offensive Research Perspective

Write minimal assembly that performs a benign action (e.g. exit/print) in your own test harness, studying constraints rather than weaponizing payloads.

### 8. Defensive Perspective

Detect in-memory code execution via NX, memory-scanning EDR and syscall telemetry.

### 9. Tools and Technologies

- NASM — assembly
- GDB — execution tracing
- pwntools asm — assembly/disassembly checks
- objdump — shellcode disassembly verification

### 10. Laboratory Requirements

Local test harness only; benign actions, no network shells or persistence. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: syscall hello-world in assembly.
- Intermediate: position-independent benign routine with constraints.
- Advanced: compare Linux/Windows syscall interfaces in a note.

### 12. Assessment

Assembly routine checked automatically for benign behaviour and constraints.

### 13. Expected Deliverables

- Benign shellcode study
- Constraint analysis
- Detection note

### 14. Relevant Certifications

OSED/OSEE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M45]]
- Phase: [[Phase F — Binary Exploitation & Reverse Engineering]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Shellcoder's Handbook (Anley et al.)
- Linux syscall man-pages
- OffSec EXP-301 (OSED)

---

## M47 — [[M47 Index|Bypassing Mitigations — ASLR, DEP-NX & Canaries]]

> [!info] Phase F · Binary Exploitation & Reverse Engineering · Suggested hours: 60 · Original module preserved · Core Spine: yes

### 1. Module Overview

you defeat each modern memory-protection mitigation with the right primitive

### 2. Why This Module Matters

Modern exploitation is mitigation arithmetic: each layer (ASLR, NX, canaries, CFG) demands a leak or a different primitive.

### 3. Prerequisites

M46

### 4. Learning Outcomes

- you defeat each modern memory-protection mitigation with the right primitive
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M47 P01 — The Mitigation Arms Race|The Mitigation Arms Race]] — how defenses evolved and why exploits kept working
- **P02** · [[M47 P02 — DEP-NX Explained|DEP-NX Explained]] — non-executable memory and what it forbids
- **P03** · [[M47 P03 — Defeating DEP with Code Reuse|Defeating DEP with Code Reuse]] — the pivot to ROP (deep in the next module)
- **P04** · [[M47 P04 — Stack Canaries|Stack Canaries]] — how cookies detect overflows, and how they leak
- **P05** · [[M47 P05 — Defeating Canaries|Defeating Canaries]] — leaking, brute-forcing, and avoiding the cookie
- **P06** · [[M47 P06 — ASLR Explained|ASLR Explained]] — randomizing the address space
- **P07** · [[M47 P07 — Information Leaks|Information Leaks]] — the bug that reveals an address and breaks ASLR
- **P08** · [[M47 P08 — PIE & Full RELRO|PIE & Full RELRO]] — position independence and read-only relocations
- **P09** · [[M47 P09 — Control-Flow Guard & CET|Control-Flow Guard & CET]] — modern control-flow integrity and its limits
- **P10** · [[M47 P10 — Chaining Leaks into Reliable Exploits|Chaining Leaks into Reliable Exploits]] — combining primitives into a working chain
- **P11** · [[M47 P11 — Mitigation Defense in Depth|Mitigation Defense in Depth]] — the defender's stacking of protections
- **P12** · [[M47 P12 — The Fully-Mitigated Lab|The Fully-Mitigated Lab]] — exploit a hardened binary via a leak (lab)
- **P13** · [[M47 P13 — Caches, TLB, branch prediction, speculative execution|Caches, TLB, branch prediction, speculative execution]] — *(2028 addition: Microarchitecture & Speculation Attacks)* Caches, TLB, branch prediction, speculative execution
- **P14** · [[M47 P14 — Timing side channels and measurement discipline|Timing side channels and measurement discipline]] — *(2028 addition: Microarchitecture & Speculation Attacks)* Timing side channels and measurement discipline
- **P15** · [[M47 P15 — Spectre/Meltdown variants at concept level (lab-safe demos)|Spectre/Meltdown variants at concept level (lab-safe demos)]] — *(2028 addition: Microarchitecture & Speculation Attacks)* Spectre/Meltdown variants at concept level (lab-safe demos)
- **P16** · [[M47 P16 — Mitigations|Mitigations]] — *(2028 addition: Microarchitecture & Speculation Attacks)* Mitigations: retpoline, IBRS, process isolation, site isolation link
- **P17** · [[M47 P17 — Cloud/multi-tenancy implications|Cloud/multi-tenancy implications]] — *(2028 addition: Microarchitecture & Speculation Attacks)* Cloud/multi-tenancy implications
- **P18** · [[M47 P18 — Lab|Lab]] — *(2028 addition: Microarchitecture & Speculation Attacks)* Lab: cache-timing measurement on own hardware/VM; evaluate mitigations
- **P19** · [[M47 P19 — Windows kernel architecture, drivers, IRQL, callbacks|Windows kernel architecture, drivers, IRQL, callbacks]] — *(2028 addition: Windows Kernel, Driver & Hypervisor Exploitation)* Windows kernel architecture, drivers, IRQL, callbacks
- **P20** · [[M47 P20 — Driver vulnerability classes and lab-safe exploitation concepts|Driver vulnerability classes and lab-safe exploitation concepts]] — *(2028 addition: Windows Kernel, Driver & Hypervisor Exploitation)* Driver vulnerability classes and lab-safe exploitation concepts
- **P21** · [[M47 P21 — BYOVD defence|BYOVD defence]] — *(2028 addition: Windows Kernel, Driver & Hypervisor Exploitation)* BYOVD defence: blocklists, HVCI, driver signing
- **P22** · [[M47 P22 — Hypervisor architecture and VM-escape classes|Hypervisor architecture and VM-escape classes]] — *(2028 addition: Windows Kernel, Driver & Hypervisor Exploitation)* Hypervisor architecture and VM-escape classes
- **P23** · [[M47 P23 — Kernel telemetry and detection (ETW-TI, callbacks)|Kernel telemetry and detection (ETW-TI, callbacks)]] — *(2028 addition: Windows Kernel, Driver & Hypervisor Exploitation)* Kernel telemetry and detection (ETW-TI, callbacks)
- **P24** · [[M47 P24 — Lab|Lab]] — *(2028 addition: Windows Kernel, Driver & Hypervisor Exploitation)* Lab: analyse a patched driver CVE; validate HVCI/blocklist defence

### 6. Internal Technical Understanding

- ASLR entropy and information leaks
- DEP/NX and W^X policy
- Stack canaries and leak/overwrite paths
- PIE, RELRO and GOT protection
- CFG/CET control-flow integrity concepts

### 7. Offensive Research Perspective

Against lab binaries with mitigations toggled, show which primitive each layer blocks and what leak restores exploitability, using benign markers.

### 8. Defensive Perspective

Enable full mitigation sets, minimize info leaks and verify with checksec/hardening audits.

### 9. Tools and Technologies

- checksec — mitigation audit
- GDB/GEF — leak inspection
- pwntools — lab exploit scaffolding
- ROPgadget — gadget inventory

### 10. Laboratory Requirements

Self-built binaries with controlled mitigation flags in VM. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: audit mitigations on sample binaries.
- Intermediate: leak-then-control lab exploit to marker.
- Advanced: mitigation interaction matrix for a real bug class.

### 12. Assessment

Blinded binaries scored on mitigation identification and viable path reasoning.

### 13. Expected Deliverables

- Mitigation matrix
- Leak analysis writeup
- Hardening audit

### 14. Relevant Certifications

OSED/OSEE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M46]]
- Phase: [[Phase F — Binary Exploitation & Reverse Engineering]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OffSec EXP-301/EXP-401 (OSED/OSEE)
- Microsoft/Intel CET documentation
- pwn.college mitigations modules

---

## M48 — [[M48 Index|Return-Oriented Programming (ROP)]]

> [!info] Phase F · Binary Exploitation & Reverse Engineering · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you build ROP chains that execute arbitrary logic from a target's own code

### 2. Why This Module Matters

ROP reuses the target's own code to defeat NX; understanding gadget chains is essential to judging modern exploitability.

### 3. Prerequisites

M47

### 4. Learning Outcomes

- you build ROP chains that execute arbitrary logic from a target's own code
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M48 P01 — Why ROP Exists|Why ROP Exists]] — computing without injecting code, explained simply
- **P02** · [[M48 P02 — Gadgets|Gadgets]] — the tiny instruction sequences you stitch together
- **P03** · [[M48 P03 — Finding Gadgets|Finding Gadgets]] — ROPgadget, ropper, and building a gadget catalog
- **P04** · [[M48 P04 — The Stack as a Program|The Stack as a Program]] — how a ROP chain drives execution
- **P05** · [[M48 P05 — Calling Functions with ROP|Calling Functions with ROP]] — controlling arguments through gadgets
- **P06** · [[M48 P06 — ret2libc & ret2plt|ret2libc & ret2plt]] — reaching library functions from a chain
- **P07** · [[M48 P07 — Defeating NX with mprotect-VirtualProtect|Defeating NX with mprotect-VirtualProtect]] — making memory executable via ROP
- **P08** · [[M48 P08 — Stack Pivoting|Stack Pivoting]] — relocating the stack when space is tight
- **P09** · [[M48 P09 — ROP Against ASLR|ROP Against ASLR]] — combining leaks with chains
- **P10** · [[M48 P10 — Advanced Code Reuse|Advanced Code Reuse]] — JOP, COP, and sigreturn-oriented programming
- **P11** · [[M48 P11 — Automating Chain Construction|Automating Chain Construction]] — pwntools ROP and angrop
- **P12** · [[M48 P12 — The ROP-Chain Lab|The ROP-Chain Lab]] — build a chain that defeats NX end to end (lab)

### 6. Internal Technical Understanding

- Gadget types and stack pivoting
- Calling functions via ROP (mprotect concepts)
- Register control and chain layout
- ASLR interaction and base leaks
- CET/shadow-stack impact on ROP

### 7. Offensive Research Perspective

Build a ROP chain in a lab binary that calls a benign function, documenting gadget selection and constraints.

### 8. Defensive Perspective

Deploy CET, minimize gadget surface and patch info leaks that enable chain placement.

### 9. Tools and Technologies

- ROPgadget/ropper — gadget search
- pwntools — chain construction
- GDB — chain tracing
- checksec — NX/PIE verification before chaining

### 10. Laboratory Requirements

Self-compiled lab binaries; benign function calls as proof. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: find and catalogue gadgets.
- Intermediate: chain to a benign call with arguments.
- Advanced: chain under ASLR with a leak, reliability analysis.

### 12. Assessment

Unseen lab binary: ROP to marker scored objectively.

### 13. Expected Deliverables

- ROP chain writeup
- Gadget catalogue
- Mitigation note

### 14. Relevant Certifications

OSED/OSEE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M47]]
- Phase: [[Phase F — Binary Exploitation & Reverse Engineering]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OffSec EXP-301 (OSED)
- Return-Oriented Programming (Shacham, 2007)
- pwn.college ROP modules

---

## M49 — [[M49 Index|Heap Exploitation — glibc & tcache Poisoning]]

> [!info] Phase F · Binary Exploitation & Reverse Engineering · Suggested hours: 51 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you exploit heap-based vulnerabilities using modern allocator-manipulation techniques

### 2. Why This Module Matters

Heap exploitation manipulates allocator metadata; tcache-era techniques show why allocator hardening matters.

### 3. Prerequisites

M48

### 4. Learning Outcomes

- you exploit heap-based vulnerabilities using modern allocator-manipulation techniques
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M49 P01 — The Heap Allocator Explained|The Heap Allocator Explained]] — malloc, free, and chunks for a 10th-grader
- **P02** · [[M49 P02 — glibc malloc Internals|glibc malloc Internals]] — bins, chunk metadata, and the free lists
- **P03** · [[M49 P03 — Heap Overflow|Heap Overflow]] — corrupting adjacent chunk metadata
- **P04** · [[M49 P04 — Use-After-Free|Use-After-Free]] — the dangling pointer that becomes an exploit primitive
- **P05** · [[M49 P05 — Double-Free|Double-Free]] — freeing twice to corrupt allocator state
- **P06** · [[M49 P06 — tcache Poisoning|tcache Poisoning]] — the modern technique for arbitrary allocation
- **P07** · [[M49 P07 — Fastbin Attacks|Fastbin Attacks]] — manipulating the fast free lists
- **P08** · [[M49 P08 — Unsafe Unlink & House Techniques|Unsafe Unlink & House Techniques]] — the classic and named heap attacks
- **P09** · [[M49 P09 — Heap Grooming & Feng Shui|Heap Grooming & Feng Shui]] — arranging the heap to make corruption reliable
- **P10** · [[M49 P10 — From Primitive to Control|From Primitive to Control]] — turning arbitrary write into code execution
- **P11** · [[M49 P11 — Heap Mitigations|Heap Mitigations]] — safe-linking, pointer mangling, and their bypasses
- **P12** · [[M49 P12 — Modern Allocator Hardening|Modern Allocator Hardening]] — how hardened allocators change the game
- **P13** · [[M49 P13 — The Heap-Exploit Lab|The Heap-Exploit Lab]] — tcache poisoning to arbitrary write (lab)
- **P14** · [[M49 P14 — Browser architecture|Browser architecture]] — *(2028 addition: Browser Engine & Sandbox Exploitation)* Browser architecture: processes, site isolation, sandbox policy
- **P15** · [[M49 P15 — JS engine internals|JS engine internals]] — *(2028 addition: Browser Engine & Sandbox Exploitation)* JS engine internals: JIT, type confusion surfaces (concept + lab)
- **P16** · [[M49 P16 — Sandbox escape classes and mitigation design|Sandbox escape classes and mitigation design]] — *(2028 addition: Browser Engine & Sandbox Exploitation)* Sandbox escape classes and mitigation design
- **P17** · [[M49 P17 — Fuzzing browsers/JS engines in lab|Fuzzing browsers/JS engines in lab]] — *(2028 addition: Browser Engine & Sandbox Exploitation)* Fuzzing browsers/JS engines in lab
- **P18** · [[M49 P18 — Detection telemetry for renderer compromise|Detection telemetry for renderer compromise]] — *(2028 addition: Browser Engine & Sandbox Exploitation)* Detection telemetry for renderer compromise
- **P19** · [[M49 P19 — Lab|Lab]] — *(2028 addition: Browser Engine & Sandbox Exploitation)* Lab: analyse a patched browser CVE in a lab build; write detection

### 6. Internal Technical Understanding

- glibc chunks, bins, tcache and fastbins
- UAF/double-free into allocator control concepts
- Pointer mangling (safe-linking) mitigations
- Arbitrary-write primitive concepts
- Allocator choice as defence

### 7. Offensive Research Perspective

In a purpose-built lab binary, study how allocator state changes after UAF/double-free at mechanism level with benign markers.

### 8. Defensive Perspective

Use hardened allocators, safe-linking glibc, and memory-safe languages for parsers; fuzz heap-heavy code.

### 9. Tools and Technologies

- GDB + heap inspection — allocator state
- pwntools — lab interaction
- AddressSanitizer — bug confirmation
- Valgrind — heap error corroboration

### 10. Laboratory Requirements

Teaching binaries in VM only; no third-party targets. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: diagram tcache behaviour across alloc/free.
- Intermediate: UAF aliasing demonstration with marker.
- Advanced: analyse how safe-linking changes the primitive.

### 12. Assessment

Heap-state questions and lab primitive scored against expected allocator behaviour.

### 13. Expected Deliverables

- Allocator state diagrams
- Primitive analysis
- Allocator-hardening note

### 14. Relevant Certifications

OSEE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M48]]
- Phase: [[Phase F — Binary Exploitation & Reverse Engineering]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- glibc malloc internals documentation
- how2heap project
- OffSec EXP-401 (OSEE)

---

## M50 — [[M50 Index|Format-String & Integer Bugs]]

> [!info] Phase F · Binary Exploitation & Reverse Engineering · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you exploit the two subtle bug classes that grant read/write and corrupt lengths

### 2. Why This Module Matters

Format-string and integer bugs grant read/write or corrupt lengths quietly; they reward precise C semantics knowledge.

### 3. Prerequisites

M44

### 4. Learning Outcomes

- you exploit the two subtle bug classes that grant read/write and corrupt lengths
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M50 P01 — What a Format-String Bug Is|What a Format-String Bug Is]] — when user input becomes a format specifier
- **P02** · [[M50 P02 — Arbitrary Read via %x and %s|Arbitrary Read via %x and %s]] — leaking memory through printf
- **P03** · [[M50 P03 — Arbitrary Write via %n|Arbitrary Write via %n]] — writing to memory through a format string
- **P04** · [[M50 P04 — Defeating ASLR with Format Strings|Defeating ASLR with Format Strings]] — the leak that unlocks the exploit
- **P05** · [[M50 P05 — GOT Overwrite via Format String|GOT Overwrite via Format String]] — redirecting execution with a write primitive
- **P06** · [[M50 P06 — Integer Overflows|Integer Overflows]] — arithmetic wrapping into memory corruption
- **P07** · [[M50 P07 — Signedness & Truncation Bugs|Signedness & Truncation Bugs]] — the subtle type errors that break bounds checks
- **P08** · [[M50 P08 — Integer Bugs to Heap Corruption|Integer Bugs to Heap Corruption]] — how a bad size becomes an overflow
- **P09** · [[M50 P09 — Finding These Bugs in Code|Finding These Bugs in Code]] — the source patterns that betray them
- **P10** · [[M50 P10 — The Format-String Lab|The Format-String Lab]] — arbitrary read and write from one bug (lab)

### 6. Internal Technical Understanding

- Variadic functions and format specifiers
- %n write primitive concepts
- Integer overflow, sign and truncation
- Length-field trust in parsers
- Compiler warnings as detection

### 7. Offensive Research Perspective

In lab programs, demonstrate format-string read/write and integer-wrap effects with benign markers, then fix both.

### 8. Defensive Perspective

Use fixed format strings, checked arithmetic and sanitizers (UBSan) in CI.

### 9. Tools and Technologies

- gcc/clang warnings — format checking
- GDB — stack inspection
- UBSan — integer error detection
- Semgrep — pattern detection

### 10. Laboratory Requirements

Self-written vulnerable programs in VM. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: spot format/integer bugs in snippets.
- Intermediate: lab read/write primitive to marker.
- Advanced: audit a parser for length/integer flaws and patch.

### 12. Assessment

Blinded snippets + lab binary scored on bugs and fixes.

### 13. Expected Deliverables

- Bug analysis writeup
- Patched parser
- Checked-arithmetic helpers

### 14. Relevant Certifications

OSED/OSEE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M44]]
- Phase: [[Phase F — Binary Exploitation & Reverse Engineering]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SEI CERT C Coding Standard
- CWE-134/CWE-190 entries
- OffSec EXP-301 (OSED)

---

## M51 — [[M51 Index|Reverse Engineering — Static & Dynamic]]

> [!info] Phase F · Binary Exploitation & Reverse Engineering · Suggested hours: 51 · Original module preserved · Core Spine: yes

### 1. Module Overview

you reverse-engineer unknown binaries to understand and find bugs in them

### 2. Why This Module Matters

Reverse engineering turns unknown binaries into understood systems — for vuln research, malware analysis and patch verification.

### 3. Prerequisites

M43

### 4. Learning Outcomes

- you reverse-engineer unknown binaries to understand and find bugs in them
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M51 P01 — What Reverse Engineering Is|What Reverse Engineering Is]] — recovering understanding from a compiled binary
- **P02** · [[M51 P02 — Static Analysis with Ghidra|Static Analysis with Ghidra]] — the free decompiler that changed the field
- **P03** · [[M51 P03 — IDA & Binary Ninja|IDA & Binary Ninja]] — the professional disassemblers
- **P04** · [[M51 P04 — Reading Decompiler Output|Reading Decompiler Output]] — mapping pseudo-C back to real logic
- **P05** · [[M51 P05 — Dynamic Analysis|Dynamic Analysis]] — watching a binary run under a debugger
- **P06** · [[M51 P06 — Identifying Functions & Structures|Identifying Functions & Structures]] — recovering the program's shape
- **P07** · [[M51 P07 — Defeating Anti-Analysis|Defeating Anti-Analysis]] — packers, anti-debug, and obfuscation
- **P08** · [[M51 P08 — Unpacking Binaries|Unpacking Binaries]] — getting to the real code under a packer
- **P09** · [[M51 P09 — Reversing for Vulnerabilities|Reversing for Vulnerabilities]] — spotting the exploitable bug in disassembly
- **P10** · [[M51 P10 — Patch Diffing|Patch Diffing]] — finding the fixed bug by comparing versions
- **P11** · [[M51 P11 — Symbolic & Concolic Execution|Symbolic & Concolic Execution]] — angr and reasoning about all paths
- **P12** · [[M51 P12 — Reversing Malware Safely|Reversing Malware Safely]] — the bridge into Phase J's malware analysis
- **P13** · [[M51 P13 — The Reverse-Engineering Lab|The Reverse-Engineering Lab]] — fully reverse a crackme and a real binary (lab)
- **P14** · [[M51 P14 — Go runtime, goroutines, interface/type recovery in stripped binaries|Go runtime, goroutines, interface/type recovery in stripped binaries]] — *(2028 addition: Language Internals I: Go & Rust)* Go runtime, goroutines, interface/type recovery in stripped binaries
- **P15** · [[M51 P15 — Rust ownership, lifetimes, panic paths, unsafe boundaries|Rust ownership, lifetimes, panic paths, unsafe boundaries]] — *(2028 addition: Language Internals I: Go & Rust)* Rust ownership, lifetimes, panic paths, unsafe boundaries
- **P16** · [[M51 P16 — Memory-safety guarantees and where they break (FFI, unsafe)|Memory-safety guarantees and where they break (FFI, unsafe)]] — *(2028 addition: Language Internals I: Go & Rust)* Memory-safety guarantees and where they break (FFI, unsafe)
- **P17** · [[M51 P17 — Reversing Go/Rust with Ghidra/IDA|Reversing Go/Rust with Ghidra/IDA]] — *(2028 addition: Language Internals I: Go & Rust)* Reversing Go/Rust with Ghidra/IDA: strings, types, library identification
- **P18** · [[M51 P18 — Secure coding patterns in Go/Rust|Secure coding patterns in Go/Rust]] — *(2028 addition: Language Internals I: Go & Rust)* Secure coding patterns in Go/Rust
- **P19** · [[M51 P19 — Lab|Lab]] — *(2028 addition: Language Internals I: Go & Rust)* Lab: reverse a benign Go and a Rust sample; extract config/IOCs

### 6. Internal Technical Understanding

- Static analysis: strings, imports, xrefs
- Dynamic analysis: debugging, tracing
- Decompiler output validation
- Anti-analysis technique concepts (defensive)
- Patch diffing between versions

### 7. Offensive Research Perspective

Reverse a crackme and a benign real-world binary to full behavioural understanding with evidence.

### 8. Defensive Perspective

Apply RE to verify vendor patches, triage samples and write YARA/detection content.

### 9. Tools and Technologies

- Ghidra — static/decompiler
- IDA Free/Hex-Rays concepts — disassembly
- x64dbg/GDB — dynamic analysis
- FLOSS/strings — string extraction
- ProcMon/strace — behaviour tracing

### 10. Laboratory Requirements

Isolated analysis VM; crackmes and benign binaries, snapshots before dynamic runs. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: triage a binary (strings/imports/capabilities).
- Intermediate: reverse a crackme's check logic.
- Advanced: patch-diff two versions and explain the fix.

### 12. Assessment

Unseen binary behaviour report scored against ground truth.

### 13. Expected Deliverables

- RE report
- Function annotations
- Patch-diff note

### 14. Relevant Certifications

OSED/OSEE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M43]]
- Phase: [[Phase F — Binary Exploitation & Reverse Engineering]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Practical Malware Analysis (Sikorski & Honig)
- Ghidra documentation
- Hex-Rays IDA training

---

## M52 — [[M52 Index|Fuzzing & Vulnerability Discovery]]

> [!info] Phase F · Binary Exploitation & Reverse Engineering · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you discover unknown vulnerabilities through fuzzing and analysis — the front of the zero-day pipeline

### 2. Why This Module Matters

Fuzzing finds the bugs code review misses; crash triage and minimization turn noise into root causes.

### 3. Prerequisites

M51

### 4. Learning Outcomes

- you discover unknown vulnerabilities through fuzzing and analysis — the front of the zero-day pipeline
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M52 P01 — What Fuzzing Is|What Fuzzing Is]] — finding bugs by throwing chaos at a program
- **P02** · [[M52 P02 — Dumb vs Smart Fuzzing|Dumb vs Smart Fuzzing]] — random mutation vs structure-aware generation
- **P03** · [[M52 P03 — Coverage-Guided Fuzzing|Coverage-Guided Fuzzing]] — AFL++ and letting the fuzzer learn the program
- **P04** · [[M52 P04 — Instrumentation & Sanitizers|Instrumentation & Sanitizers]] — ASAN and catching corruption the moment it happens
- **P05** · [[M52 P05 — libFuzzer & Harnessing|libFuzzer & Harnessing]] — writing fuzz targets for libraries
- **P06** · [[M52 P06 — Fuzzing Network Protocols|Fuzzing Network Protocols]] — mutating stateful, structured inputs
- **P07** · [[M52 P07 — Corpus & Dictionary Engineering|Corpus & Dictionary Engineering]] — feeding the fuzzer to reach deep code
- **P08** · [[M52 P08 — Triage & Crash Deduplication|Triage & Crash Deduplication]] — turning thousands of crashes into unique bugs
- **P09** · [[M52 P09 — Root-Cause Analysis|Root-Cause Analysis]] — determining whether a crash is exploitable
- **P10** · [[M52 P10 — From Crash to Vulnerability|From Crash to Vulnerability]] — the bridge to writing the exploit
- **P11** · [[M52 P11 — Coordinated Disclosure in Practice|Coordinated Disclosure in Practice]] — reporting a discovered bug responsibly
- **P12** · [[M52 P12 — The Fuzzing Lab|The Fuzzing Lab]] — fuzz a target, triage, and root-cause a crash (lab)

### 6. Internal Technical Understanding

- Coverage-guided fuzzing principles
- Corpus, dictionaries and harness design
- Sanitizers as crash oracles
- Crash minimization and deduplication
- Structure-aware fuzzing concepts

### 7. Offensive Research Perspective

Fuzz a lab target you built or an open-source parser locally, triage crashes to root cause and prepare a responsible report.

### 8. Defensive Perspective

Run continuous fuzzing in CI (OSS-Fuzz-style) with sanitizers and regression corpora.

### 9. Tools and Technologies

- AFL++/libFuzzer — coverage fuzzing
- AddressSanitizer/UBSan — oracles
- GDB — crash triage
- ClusterFuzzLite concepts — CI fuzzing

### 10. Laboratory Requirements

Local targets only, resource-capped; crashes handled as potential vulnerabilities with disclosure discipline. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: fuzz a toy parser and triage a crash.
- Intermediate: write a harness for a real library function.
- Advanced: sustained campaign with deduplicated root causes.

### 12. Assessment

Seeded-bug target fuzzed and triaged, scored on unique root causes found.

### 13. Expected Deliverables

- Fuzzing harness
- Crash triage reports
- Corpus + regression set

### 14. Relevant Certifications

OSEE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M51]]
- Phase: [[Phase F — Binary Exploitation & Reverse Engineering]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Fuzzing Book (Zeller et al.)
- OSS-Fuzz documentation
- OffSec EXP-401 (OSEE)

---

## M106 — [[M106 Index|Program Analysis: Dataflow, Taint & Patch Diffing]]

> [!info] Phase F · Binary Exploitation & Reverse Engineering (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Senior vuln research is program analysis: finding source-to-sink flows and diffing patches at scale, increasingly AI-assisted.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Senior vuln research is program analysis: finding source-to-sink flows and diffing patches at scale, increasingly AI-assisted.

### 3. Prerequisites

M35, M51

### 4. Learning Outcomes

- Close the verified gap: Senior vuln research is program analysis: finding source-to-sink flows and diffing patches at scale, increasingly AI-assisted.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M106 P01 — IRs, control/data-flow graphs, reaching definitions|IRs, control/data-flow graphs, reaching definitions]] — IRs, control/data-flow graphs, reaching definitions
- **P02** · [[M106 P02 — Taint analysis and sink/source catalogues by language|Taint analysis and sink/source catalogues by language]] — Taint analysis and sink/source catalogues by language
- **P03** · [[M106 P03 — Abstract interpretation and false-positive economics|Abstract interpretation and false-positive economics]] — Abstract interpretation and false-positive economics
- **P04** · [[M106 P04 — Semgrep/CodeQL query authoring|Semgrep/CodeQL query authoring]] — Semgrep/CodeQL query authoring
- **P05** · [[M106 P05 — Binary patch diffing and 1-day triage|Binary patch diffing and 1-day triage]] — Binary patch diffing and 1-day triage
- **P06** · [[M106 P06 — Lab|Lab]] — Lab: write CodeQL/Semgrep queries; diff a patched CVE in a lab binary

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M35]], [[M51]]
- Phase: [[Phase F — Binary Exploitation & Reverse Engineering (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- GitHub GH-500 CodeQL; PentesterLab code review; SANS SEC543; Trail of Bits Slither; OST2 symbolic analysis
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---


---

# PHASE G — Malware, C2 & Advanced Offense (M53, M54, M55, M56, M57, M58, M59, M60, M125)

> [!abstract] Phase goal
> Malware, C2 and advanced offence — detection-paired. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M53 — [[M53 Index|Malware Development I — Loaders & Droppers]]

> [!info] Phase G · Malware, C2 & Advanced Offense · Suggested hours: 48 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand how implants are constructed and delivered, and how each stage is detected

### 2. Why This Module Matters

Understanding loader/dropper staging explains how implants arrive and where each stage can be detected or blocked.

### 3. Prerequisites

M11, M42

### 4. Learning Outcomes

- you understand how implants are constructed and delivered, and how each stage is detected
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M53 P01 — What Malware Actually Is|What Malware Actually Is]] — code with an unauthorized purpose, demystified
- **P02** · [[M53 P02 — The Malware Taxonomy|The Malware Taxonomy]] — droppers, loaders, stagers, implants, RATs
- **P03** · [[M53 P03 — The Execution Pipeline|The Execution Pipeline]] — from delivery to running code, stage by stage
- **P04** · [[M53 P04 — Loaders & Staging|Loaders & Staging]] — how a small first stage pulls the real payload
- **P05** · [[M53 P05 — Payload Encryption & Packing|Payload Encryption & Packing]] — hiding the payload from static analysis
- **P06** · [[M53 P06 — Windows Loader Internals for Malware|Windows Loader Internals for Malware]] — how implants abuse the loading process
- **P07** · [[M53 P07 — Benign Lab Implant Construction|Benign Lab Implant Construction]] — building a harmless implant to study and detect
- **P08** · [[M53 P08 — Command Execution Techniques|Command Execution Techniques]] — how implants run operator commands
- **P09** · [[M53 P09 — Static Detection of Loaders|Static Detection of Loaders]] — signatures, YARA, and what defenders catch
- **P10** · [[M53 P10 — Behavioral Detection of Loaders|Behavioral Detection of Loaders]] — the runtime patterns that betray a dropper
- **P11** · [[M53 P11 — Sandbox Analysis|Sandbox Analysis]] — how automated analysis dissects a sample
- **P12** · [[M53 P12 — The Loader-and-Detection Lab|The Loader-and-Detection Lab]] — build a benign loader, then detect it (lab)
- **P13** · [[M53 P13 — C2 architecture, redirectors, profile design (lab, detection-paired)|C2 architecture, redirectors, profile design (lab, detection-paired)]] — *(2028 addition: Offensive Tooling & C2 Tradecraft Depth (Detection-Paired))* C2 architecture, redirectors, profile design (lab, detection-paired)
- **P14** · [[M53 P14 — BOF/COFF loader concepts and situational-awareness tooling|BOF/COFF loader concepts and situational-awareness tooling]] — *(2028 addition: Offensive Tooling & C2 Tradecraft Depth (Detection-Paired))* BOF/COFF loader concepts and situational-awareness tooling
- **P15** · [[M53 P15 — Loader design principles and EDR telemetry consequences|Loader design principles and EDR telemetry consequences]] — *(2028 addition: Offensive Tooling & C2 Tradecraft Depth (Detection-Paired))* Loader design principles and EDR telemetry consequences
- **P16** · [[M53 P16 — Infrastructure detection|Infrastructure detection]] — *(2028 addition: Offensive Tooling & C2 Tradecraft Depth (Detection-Paired))* Infrastructure detection: fingerprinting, takedown, attribution risk
- **P17** · [[M53 P17 — Engagement OPSEC, legal authorization and deconfliction|Engagement OPSEC, legal authorization and deconfliction]] — *(2028 addition: Offensive Tooling & C2 Tradecraft Depth (Detection-Paired))* Engagement OPSEC, legal authorization and deconfliction
- **P18** · [[M53 P18 — Lab|Lab]] — *(2028 addition: Offensive Tooling & C2 Tradecraft Depth (Detection-Paired))* Lab: build benign lab tooling; detect it from defender telemetry

### 6. Internal Technical Understanding

- Staged vs stageless delivery concepts
- PE structure and loading process
- Obfuscation/encoding concepts (defensive)
- Download cradle indicators
- Stage-transition telemetry

### 7. Offensive Research Perspective

Build a benign lab loader that loads a harmless marker module, then write detections for each stage transition; no malicious payloads.

### 8. Defensive Perspective

Block unsigned/untrusted code paths, monitor process/network stage transitions and alert on loader behaviours.

### 9. Tools and Technologies

- PE-bear/CFF Explorer — PE inspection
- Sysmon — stage telemetry
- YARA — loader detection rules
- Wireshark — delivery traffic

### 10. Laboratory Requirements

Isolated VM, benign marker module only, no evasion features or real payloads. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: diagram PE loading and staging.
- Intermediate: benign loader + telemetry capture.
- Advanced: YARA/Sigma detections tested against variants.

### 12. Assessment

Benign loader variants scored on detection coverage, not stealth.

### 13. Expected Deliverables

- Staging analysis
- Detection rules
- Telemetry timeline

### 14. Relevant Certifications

OSEP/CRTO

### 15. Cross-Module Relationships

- Prerequisites/related: [[M11]], [[M42]]
- Phase: [[Phase G — Malware, C2 & Advanced Offense]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- MITRE ATT&CK Defense Evasion tactic
- SANS FOR610 Reverse-Engineering Malware
- Maldev Academy curriculum (studied defensively)

---

## M54 — [[M54 Index|Malware Development II — Injection & In-Memory Execution]]

> [!info] Phase G · Malware, C2 & Advanced Offense · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand process injection and fileless execution and how EDRs detect each

### 2. Why This Module Matters

Process injection and in-memory execution are core EDR battlegrounds; mechanism knowledge drives memory-scanning detections.

### 3. Prerequisites

M53

### 4. Learning Outcomes

- you understand process injection and fileless execution and how EDRs detect each
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M54 P01 — Why In-Memory Execution|Why In-Memory Execution]] — defeating disk-based detection, conceptually
- **P02** · [[M54 P02 — Process Injection Fundamentals|Process Injection Fundamentals]] — running code inside another process
- **P03** · [[M54 P03 — Classic Injection Techniques|Classic Injection Techniques]] — CreateRemoteThread and the well-known methods
- **P04** · [[M54 P04 — Advanced Injection|Advanced Injection]] — APC injection, thread hijacking, and process hollowing
- **P05** · [[M54 P05 — Reflective Loading|Reflective Loading]] — loading a DLL from memory without the loader
- **P06** · [[M54 P06 — PE Injection & Manual Mapping|PE Injection & Manual Mapping]] — the stealthiest loading techniques
- **P07** · [[M54 P07 — Shellcode Execution In Memory|Shellcode Execution In Memory]] — the many ways payloads run without a file
- **P08** · [[M54 P08 — Living-Off-the-Land Binaries|Living-Off-the-Land Binaries]] — LOLBins and abusing trusted tools
- **P09** · [[M54 P09 — Detecting Injection|Detecting Injection]] — the API-call and memory signatures EDRs hunt
- **P10** · [[M54 P10 — Memory Scanning & Hunting|Memory Scanning & Hunting]] — finding injected code in a live process
- **P11** · [[M54 P11 — ETW & Kernel Telemetry|ETW & Kernel Telemetry]] — the sensors that observe injection
- **P12** · [[M54 P12 — The Injection-Detection Lab|The Injection-Detection Lab]] — study techniques and catch them in memory (lab)

### 6. Internal Technical Understanding

- Process memory layout and permissions
- Injection technique families (concepts)
- Reflective/in-memory loading concepts
- EDR sensors: ETW, callbacks, memory scans
- Fileless execution indicators

### 7. Offensive Research Perspective

Study injection mechanics with a benign marker in your own processes and build memory-scanning detections; no credential access or stealth tooling.

### 8. Defensive Perspective

Deploy EDR with memory scanning, restrict debug privileges and alert on cross-process memory operations.

### 9. Tools and Technologies

- Process Hacker — memory inspection
- Sysmon — cross-process events
- Volatility — memory analysis
- YARA — memory signatures

### 10. Laboratory Requirements

Own processes in isolated VM; benign markers only. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map process memory regions/permissions.
- Intermediate: benign in-memory marker + telemetry.
- Advanced: memory-scan detection validated in lab.

### 12. Assessment

Detection exercise scored on telemetry identified and rules validated.

### 13. Expected Deliverables

- Injection mechanics note
- Memory-scan detections
- Telemetry timeline

### 14. Relevant Certifications

OSEP/CRTO

### 15. Cross-Module Relationships

- Prerequisites/related: [[M53]]
- Phase: [[Phase G — Malware, C2 & Advanced Offense]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- MITRE ATT&CK Process Injection technique
- SANS SEC504/FOR610
- Elastic/EDR research publications

---

## M55 — [[M55 Index|AV & EDR Evasion]]

> [!info] Phase G · Malware, C2 & Advanced Offense · Suggested hours: 39 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand how defenses detect and how adversaries evade, so you can test and harden both

### 2. Why This Module Matters

Evasion research is valuable only paired with detection improvement; this module measures both sides honestly.

### 3. Prerequisites

M54

### 4. Learning Outcomes

- you understand how defenses detect and how adversaries evade, so you can test and harden both
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M55 P01 — How AV Actually Works|How AV Actually Works]] — signatures, heuristics, and machine learning
- **P02** · [[M55 P02 — How EDR Actually Works|How EDR Actually Works]] — hooks, telemetry, and behavioral analytics
- **P03** · [[M55 P03 — The Detection Surface|The Detection Surface]] — every point where a defense can catch an implant
- **P04** · [[M55 P04 — Static Evasion Concepts|Static Evasion Concepts]] — defeating signature matching
- **P05** · [[M55 P05 — AMSI & Script-Based Detection|AMSI & Script-Based Detection]] — the Windows anti-malware scan interface
- **P06** · [[M55 P06 — Behavioral Evasion Concepts|Behavioral Evasion Concepts]] — avoiding the runtime patterns defenses flag
- **P07** · [[M55 P07 — Unhooking & Direct Syscalls|Unhooking & Direct Syscalls]] — how implants dodge userland hooks
- **P08** · [[M55 P08 — Sleep Obfuscation & Beacon Evasion|Sleep Obfuscation & Beacon Evasion]] — hiding in-memory between callbacks
- **P09** · [[M55 P09 — The Evasion Arms Race|The Evasion Arms Race]] — why detection and evasion co-evolve forever
- **P10** · [[M55 P10 — Building Better Detections|Building Better Detections]] — turning evasion knowledge into robust telemetry
- **P11** · [[M55 P11 — Purple-Team Validation|Purple-Team Validation]] — measuring detection coverage honestly
- **P12** · [[M55 P12 — Threat-Informed Defense|Threat-Informed Defense]] — prioritizing detections by real adversary behavior
- **P13** · [[M55 P13 — The Detection-Engineering Lab|The Detection-Engineering Lab]] — improve coverage against a benign test implant (lab)

### 6. Internal Technical Understanding

- Signature vs behavioural detection
- Static, dynamic and memory scanning layers
- AMSI/ETW telemetry concepts
- False-positive economics
- Detection validation methodology

### 7. Offensive Research Perspective

Measure how a benign implant-like marker is detected across layers and improve the detection side; no evasion playbooks or bypass development.

### 8. Defensive Perspective

Tune behavioural rules, enable tamper protection and validate with atomic tests rather than vendor claims.

### 9. Tools and Technologies

- Atomic Red Team — benign technique tests
- Sigma — detection rules
- Sysmon — telemetry
- Windows Defender lab VM — sensor behaviour

### 10. Laboratory Requirements

Benign markers in isolated VM; goal is detection coverage measurement. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map detection layers for one technique.
- Intermediate: atomic tests + alert review.
- Advanced: detection improvement with FP analysis.

### 12. Assessment

Blinded technique set scored on detection coverage achieved.

### 13. Expected Deliverables

- Detection coverage report
- Tuned rules
- FP analysis

### 14. Relevant Certifications

OSEP/CRTO

### 15. Cross-Module Relationships

- Prerequisites/related: [[M54]]
- Phase: [[Phase G — Malware, C2 & Advanced Offense]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- MITRE ATT&CK Evaluations
- Sigma project documentation
- SANS SEC504

---

## M56 — [[M56 Index|Command & Control Frameworks]]

> [!info] Phase G · Malware, C2 & Advanced Offense · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand C2 architecture and traffic well enough to operate one in an authorized op and to detect one as a defender

### 2. Why This Module Matters

C2 architecture knowledge lets defenders recognize beaconing and operators run authorized emulations safely.

### 3. Prerequisites

M55

### 4. Learning Outcomes

- you understand C2 architecture and traffic well enough to operate one in an authorized op and to detect one as a defender
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M56 P01 — What C2 Is|What C2 Is]] — the remote-control channel behind every intrusion
- **P02** · [[M56 P02 — C2 Architecture|C2 Architecture]] — implants, listeners, redirectors, and team servers
- **P03** · [[M56 P03 — The Framework Landscape|The Framework Landscape]] — Cobalt Strike, Mythic, Sliver, and open-source options
- **P04** · [[M56 P04 — Beaconing|Beaconing]] — the callback rhythm and its detectable signature
- **P05** · [[M56 P05 — C2 Channels|C2 Channels]] — HTTP, DNS, and covert transports
- **P06** · [[M56 P06 — Malleable Profiles & Traffic Shaping|Malleable Profiles & Traffic Shaping]] — making C2 blend into normal traffic
- **P07** · [[M56 P07 — Redirectors & Infrastructure|Redirectors & Infrastructure]] — the operational infrastructure of a campaign
- **P08** · [[M56 P08 — Domain Fronting & Modern Channels|Domain Fronting & Modern Channels]] — advanced hiding techniques and their decline
- **P09** · [[M56 P09 — Detecting C2 Traffic|Detecting C2 Traffic]] — beacon analysis, JA3, and the network hunt
- **P10** · [[M56 P10 — Detecting C2 on the Host|Detecting C2 on the Host]] — the endpoint artifacts of an implant
- **P11** · [[M56 P11 — Threat-Hunting for C2|Threat-Hunting for C2]] — proactively finding the channel
- **P12** · [[M56 P12 — The C2-Detection Lab|The C2-Detection Lab]] — operate and then detect a lab C2 (lab)

### 6. Internal Technical Understanding

- Beaconing, jitter and sleep concepts
- C2 channels: HTTP/DNS/custom (concepts)
- Redirectors and infrastructure design concepts
- TLS/domain fronting history (defensive)
- Network detection of beacon patterns

### 7. Offensive Research Perspective

Stand up a lab C2 with benign agents on an isolated segment and detect its traffic patterns; no external infrastructure.

### 8. Defensive Perspective

Deploy egress filtering, DNS monitoring and beacon analytics; hunt periodic low-volume connections.

### 9. Tools and Technologies

- Sliver/Havoc concepts — lab C2 study
- Zeek — network metadata
- RITA concepts — beacon analysis
- Suricata — signatures

### 10. Laboratory Requirements

Host-only segment, benign agents, no internet-facing C2 or third-party targets. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: diagram C2 components and channels.
- Intermediate: lab C2 + traffic capture analysis.
- Advanced: beacon detection rules with FP tuning.

### 12. Assessment

Blinded traffic set scored on C2 identification accuracy.

### 13. Expected Deliverables

- C2 architecture note
- Traffic analysis
- Beacon detection rules

### 14. Relevant Certifications

OSEP/CRTO

### 15. Cross-Module Relationships

- Prerequisites/related: [[M55]]
- Phase: [[Phase G — Malware, C2 & Advanced Offense]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- MITRE ATT&CK Command and Control tactic
- SANS SEC504
- Zero-Point Security CRTO course

---

## M57 — [[M57 Index|Advanced Persistence & Rootkits]]

> [!info] Phase G · Malware, C2 & Advanced Offense · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand persistence and rootkit techniques across the stack and how each is detected

### 2. Why This Module Matters

Persistence and rootkits hide in autostarts, services, kernel and firmware; hunting them requires knowing each layer's inventory.

### 3. Prerequisites

M37, M54

### 4. Learning Outcomes

- you understand persistence and rootkit techniques across the stack and how each is detected
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M57 P01 — The Persistence Problem|The Persistence Problem]] — surviving reboots and remediation
- **P02** · [[M57 P02 — Userland Persistence — Windows|Userland Persistence — Windows]] — run keys, services, tasks, and WMI subscriptions
- **P03** · [[M57 P03 — Userland Persistence — Linux|Userland Persistence — Linux]] — cron, systemd, shell profiles, and library preloading
- **P04** · [[M57 P04 — Persistence in Active Directory|Persistence in Active Directory]] — the durable domain footholds
- **P05** · [[M57 P05 — Bootkit & Firmware Concepts|Bootkit & Firmware Concepts]] — persistence below the OS
- **P06** · [[M57 P06 — What a Rootkit Is|What a Rootkit Is]] — hiding from the operating system itself
- **P07** · [[M57 P07 — Userland Rootkits|Userland Rootkits]] — hooking APIs to hide processes and files
- **P08** · [[M57 P08 — Kernel Rootkits|Kernel Rootkits]] — manipulating kernel structures to become invisible
- **P09** · [[M57 P09 — eBPF & Modern Rootkit Techniques|eBPF & Modern Rootkit Techniques]] — the newest persistence and hiding surface
- **P10** · [[M57 P10 — Detecting Persistence|Detecting Persistence]] — autoruns analysis and baseline comparison
- **P11** · [[M57 P11 — Detecting Rootkits|Detecting Rootkits]] — cross-view detection and memory forensics
- **P12** · [[M57 P12 — The Persistence-Hunt Lab|The Persistence-Hunt Lab]] — plant benign persistence and hunt it down (lab)

### 6. Internal Technical Understanding

- Autostart/service/task persistence concepts
- Kernel vs userland rootkit concepts
- Bootkit/firmware persistence concepts
- Integrity measurement and Secure Boot
- Persistence hunting methodology

### 7. Offensive Research Perspective

Plant benign persistence markers in a lab VM, then hunt and remove them from the blue side with full inventory checks.

### 8. Defensive Perspective

Baseline autostarts, enable Secure Boot/TPM attestation and alert on new persistence mechanisms.

### 9. Tools and Technologies

- Sysinternals Autoruns — autostart inventory
- Velociraptor — fleet hunting concepts
- Volatility — rootkit indicators in memory
- UEFI/Secure Boot documentation — boot integrity

### 10. Laboratory Requirements

Lab VM snapshots; benign markers only, no rootkit development. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: inventory all autostart locations.
- Intermediate: plant/hunt benign persistence.
- Advanced: fleet hunt queries + integrity baseline.

### 12. Assessment

Blinded lab host scored on persistence markers found and removed.

### 13. Expected Deliverables

- Persistence inventory
- Hunt queries
- Integrity baseline

### 14. Relevant Certifications

OSEP/CRTO

### 15. Cross-Module Relationships

- Prerequisites/related: [[M37]], [[M54]]
- Phase: [[Phase G — Malware, C2 & Advanced Offense]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- MITRE ATT&CK Persistence tactic
- SANS FOR508
- Microsoft Secure Boot documentation

---

## M58 — [[M58 Index|OSEP-Grade Evasion & Advanced Pentest]]

> [!info] Phase G · Malware, C2 & Advanced Offense · Suggested hours: 39 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you run a full evasive attack chain through a defended enterprise lab

### 2. Why This Module Matters

Advanced pentest chains identity, evasion-awareness and detection feedback; success is measured by both access and lessons for defence.

### 3. Prerequisites

M55, M40

### 4. Learning Outcomes

- you run a full evasive attack chain through a defended enterprise lab
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M58 P01 — The Evasive Operator Mindset|The Evasive Operator Mindset]] — thinking about detection at every step
- **P02** · [[M58 P02 — Defended Environment Recon|Defended Environment Recon]] — mapping the defenses before acting
- **P03** · [[M58 P03 — Evasive Initial Access|Evasive Initial Access]] — getting in past email and endpoint defenses
- **P04** · [[M58 P04 — Application Allowlisting Bypass|Application Allowlisting Bypass]] — defeating AppLocker and WDAC
- **P05** · [[M58 P05 — Evasive Privilege Escalation|Evasive Privilege Escalation]] — escalating without triggering EDR
- **P06** · [[M58 P06 — Evasive Lateral Movement|Evasive Lateral Movement]] — moving quietly through the domain
- **P07** · [[M58 P07 — Antivirus & EDR Bypass in Context|Antivirus & EDR Bypass in Context]] — applying M55 across the chain
- **P08** · [[M58 P08 — Kiosk & Restricted Environment Breakout|Kiosk & Restricted Environment Breakout]] — escaping locked-down hosts
- **P09** · [[M58 P09 — Chaining It All Together|Chaining It All Together]] — the full quiet path to the objective
- **P10** · [[M58 P10 — Measuring Your Footprint|Measuring Your Footprint]] — reviewing what you triggered and tightening it
- **P11** · [[M58 P11 — The Blue-Team Counter-View|The Blue-Team Counter-View]] — how a good SOC would have caught you
- **P12** · [[M58 P12 — Reporting an Evasive Engagement|Reporting an Evasive Engagement]] — communicating detection gaps to the client
- **P13** · [[M58 P13 — The Defended-Enterprise Lab|The Defended-Enterprise Lab]] — full evasive compromise of a monitored range (lab)

### 6. Internal Technical Understanding

- Enterprise attack-path chaining
- Detection-aware operations concepts
- AD + endpoint + network integration
- Operator OPSEC and safety stops
- Purple-team feedback loops

### 7. Offensive Research Perspective

Run an authorized chain through a monitored lab enterprise using benign markers, minimizing noise while recording every detection opportunity.

### 8. Defensive Perspective

Convert each step into detection/hardening actions and retest until paths close.

### 9. Tools and Technologies

- BloodHound — path planning (lab)
- Sysmon/Security Onion — detection feedback
- Atomic Red Team — technique validation
- Obsidian — operations/detection log

### 10. Laboratory Requirements

Monitored lab enterprise only, written scope, benign markers, blue team informed per exercise design. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: single-path chain with detection log.
- Intermediate: multi-path chain with pivot decisions.
- Advanced: purple-team retest after remediations.

### 12. Assessment

Exercise scored on objectives reached, detections generated and report quality.

### 13. Expected Deliverables

- Attack-chain report
- Detection gap list
- Retest results

### 14. Relevant Certifications

OSEP

### 15. Cross-Module Relationships

- Prerequisites/related: [[M40]], [[M55]]
- Phase: [[Phase G — Malware, C2 & Advanced Offense]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OffSec PEN-300 (OSEP)
- Zero-Point Security CRTO
- MITRE ATT&CK Evaluations

---

## M59 — [[M59 Index|Red Team Operations & Adversary Simulation]]

> [!info] Phase G · Malware, C2 & Advanced Offense · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you plan and run a full-scope adversary-emulation engagement end to end

### 2. Why This Module Matters

Red teaming is adversary emulation with governance: objectives, safety, deconfliction and reporting matter as much as technique.

### 3. Prerequisites

M58

### 4. Learning Outcomes

- you plan and run a full-scope adversary-emulation engagement end to end
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M59 P01 — Red Team vs Pentest|Red Team vs Pentest]] — objective-based emulation vs vulnerability assessment
- **P02** · [[M59 P02 — Engagement Planning & Scoping|Engagement Planning & Scoping]] — rules of engagement for a red team
- **P03** · [[M59 P03 — Threat Emulation|Threat Emulation]] — modeling a specific adversary's TTPs
- **P04** · [[M59 P04 — Infrastructure Setup|Infrastructure Setup]] — building resilient, OPSEC-safe operator infrastructure
- **P05** · [[M59 P05 — The Full Attack Lifecycle|The Full Attack Lifecycle]] — recon to objective as one coordinated operation
- **P06** · [[M59 P06 — OPSEC for Operators|OPSEC for Operators]] — not burning the operation or the infrastructure
- **P07** · [[M59 P07 — Objective-Based Operations|Objective-Based Operations]] — flags, crown jewels, and proving impact
- **P08** · [[M59 P08 — Working With the Blue Team|Working With the Blue Team]] — deconfliction and the value of getting caught
- **P09** · [[M59 P09 — Purple Teaming|Purple Teaming]] — collaborative attack-defense to improve detection
- **P10** · [[M59 P10 — Red Team Reporting|Red Team Reporting]] — narrative, impact, and actionable recommendations
- **P11** · [[M59 P11 — Metrics & Maturity|Metrics & Maturity]] — measuring a program's improvement over time
- **P12** · [[M59 P12 — The Red-Team-Op Lab|The Red-Team-Op Lab]] — run and report a scoped engagement (lab)

### 6. Internal Technical Understanding

- Emulation vs pentest vs purple team
- Threat-informed objective design
- Rules, safety and deconfliction
- C2/infrastructure governance concepts
- Executive and technical reporting

### 7. Offensive Research Perspective

Plan and run a scoped emulation against your lab enterprise with benign objectives and a full written report.

### 8. Defensive Perspective

Use results to prioritize detection engineering and control investment by observed adversary paths.

### 9. Tools and Technologies

- MITRE ATT&CK Navigator — emulation planning
- Caldera concepts — automated emulation in lab
- Obsidian — operations log
- Atomic Red Team — emulation technique library

### 10. Laboratory Requirements

Lab enterprise or formally authorized scope only; safety stops and data-handling defined upfront. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: emulation plan from a threat profile.
- Intermediate: scoped lab operation with log.
- Advanced: executive + technical reports with remediation roadmap.

### 12. Assessment

Operation reviewed against plan, scope discipline and report rubric.

### 13. Expected Deliverables

- Emulation plan
- Operations log
- Red team report

### 14. Relevant Certifications

CRTO

### 15. Cross-Module Relationships

- Prerequisites/related: [[M58]]
- Phase: [[Phase G — Malware, C2 & Advanced Offense]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- MITRE ATT&CK-based adversary emulation resources
- SANS SEC560/SEC760
- Zero-Point Security CRTO

---

## M60 — [[M60 Index|Exploit Development & the Zero-Day Mindset]]

> [!info] Phase G · Malware, C2 & Advanced Offense · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you combine RE, fuzzing, and exploitation into original vulnerability research — the pipeline behind the M99 capstone

### 2. Why This Module Matters

Original vulnerability research combines RE, fuzzing and exploitation with disclosure ethics — the pipeline behind real zero-days.

### 3. Prerequisites

M52, M49

### 4. Learning Outcomes

- you combine RE, fuzzing, and exploitation into original vulnerability research — the pipeline behind the M99 capstone
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M60 P01 — The Zero-Day Pipeline|The Zero-Day Pipeline]] — target selection to working exploit to disclosure
- **P02** · [[M60 P02 — Choosing a Research Target|Choosing a Research Target]] — attack surface, impact, and tractability
- **P03** · [[M60 P03 — Attack Surface Mapping|Attack Surface Mapping]] — finding where untrusted input reaches code
- **P04** · [[M60 P04 — Bug Hunting Strategies|Bug Hunting Strategies]] — fuzzing, auditing, and variant analysis combined
- **P05** · [[M60 P05 — Triaging Your Own Findings|Triaging Your Own Findings]] — separating crashes from exploitable bugs
- **P06** · [[M60 P06 — Building the Primitive|Building the Primitive]] — turning a bug into read, write, or control
- **P07** · [[M60 P07 — Exploit Reliability|Exploit Reliability]] — making a proof-of-concept work every time
- **P08** · [[M60 P08 — Weaponization Concepts|Weaponization Concepts]] — the theory of a full working exploit, in a research context
- **P09** · [[M60 P09 — N-Day Analysis|N-Day Analysis]] — learning by reconstructing patched vulnerabilities
- **P10** · [[M60 P10 — Coordinated Disclosure Deep|Coordinated Disclosure Deep]] — the ethics and process of reporting a zero-day
- **P11** · [[M60 P11 — The Researcher's Toolkit|The Researcher's Toolkit]] — the workflow and tools of a full-time bug hunter
- **P12** · [[M60 P12 — The Original-Research Lab|The Original-Research Lab]] — find and document a real bug responsibly (lab)

### 6. Internal Technical Understanding

- Target selection and attack-surface mapping
- Bug-class hunting strategies
- Exploitability assessment
- Coordinated disclosure process
- Research writeup standards

### 7. Offensive Research Perspective

Find and document a bug in a chosen open-source target locally, prove impact with a benign marker and disclose responsibly if real.

### 8. Defensive Perspective

Publish defensive guidance, patches and detections alongside any research release.

### 9. Tools and Technologies

- AFL++/libFuzzer — discovery
- Ghidra — root-cause analysis
- GDB — proof development
- Git — patch preparation

### 10. Laboratory Requirements

Open-source/local targets; no exploitation of third-party systems; disclosure timelines honoured. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: audit a small parser end-to-end.
- Intermediate: fuzz + root-cause a real crash.
- Advanced: full research writeup with patch/detection.

### 12. Assessment

Research portfolio reviewed on rigour, ethics and reproducibility.

### 13. Expected Deliverables

- Research writeup
- Proof-of-concept (benign marker)
- Patch/detection contribution

### 14. Relevant Certifications

OSEE

### 15. Cross-Module Relationships

- Prerequisites/related: [[M49]], [[M52]]
- Phase: [[Phase G — Malware, C2 & Advanced Offense]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Google Project Zero research publications
- OSS-Fuzz documentation
- OffSec EXP-401 (OSEE)

---

## M125 — [[M125 Index|Adversary Emulation & Purple-Team Engineering]]

> [!info] Phase G · Malware, C2 & Advanced Offense (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Emulation engineering (CALDERA/atomic authoring, detection validation) bridges red operations and detection engineering.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Emulation engineering (CALDERA/atomic authoring, detection validation) bridges red operations and detection engineering.

### 3. Prerequisites

M59, M86

### 4. Learning Outcomes

- Close the verified gap: Emulation engineering (CALDERA/atomic authoring, detection validation) bridges red operations and detection engineering.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M125 P01 — Emulation plan design from CTI and ATT&CK/ATLAS|Emulation plan design from CTI and ATT&CK/ATLAS]] — Emulation plan design from CTI and ATT&CK/ATLAS
- **P02** · [[M125 P02 — Atomic test authoring and CALDERA-style operations (lab)|Atomic test authoring and CALDERA-style operations (lab)]] — Atomic test authoring and CALDERA-style operations (lab)
- **P03** · [[M125 P03 — Purple-team exercise design, safety and deconfliction|Purple-team exercise design, safety and deconfliction]] — Purple-team exercise design, safety and deconfliction
- **P04** · [[M125 P04 — Detection validation metrics and control-effectiveness measurement|Detection validation metrics and control-effectiveness measurement]] — Detection validation metrics and control-effectiveness measurement
- **P05** · [[M125 P05 — Reporting that drives engineering backlog|Reporting that drives engineering backlog]] — Reporting that drives engineering backlog
- **P06** · [[M125 P06 — Lab|Lab]] — Lab: run purple exercise on M12 range; close detection gaps

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M59]], [[M86]]
- Phase: [[Phase G — Malware, C2 & Advanced Offense (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SANS SEC565/599/699; SpecterOps Detection/Tradecraft Analysis; Outflank DAMTA; Antisyphon purple courses
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---


---

# PHASE H — Wireless, RF & Hardware Hacking (M61, M62, M63, M64, M65, M66, M67, M68, M69, M70, M71, M72, M116, M117)

> [!abstract] Phase goal
> Wireless, RF and hardware research. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M61 — [[M61 Index|Wireless Security — 802.11 Deep (WPA2-WPA3)]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand Wi-Fi to the frame level and attack/defend WPA2 and WPA3 on your own networks

### 2. Why This Module Matters

Wi-Fi security is frame-level protocol design: WPA2/WPA3 handshake and management-frame protections decide real-world resistance.

### 3. Prerequisites

M04

### 4. Learning Outcomes

- you understand Wi-Fi to the frame level and attack/defend WPA2 and WPA3 on your own networks
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M61 P01 — How Wi-Fi Actually Works|How Wi-Fi Actually Works]] — radios, channels, and frames for a 10th-grader
- **P02** · [[M61 P02 — 802.11 Frame Types|802.11 Frame Types]] — management, control, and data frames
- **P03** · [[M61 P03 — Monitor Mode & Packet Injection|Monitor Mode & Packet Injection]] — the capabilities that make Wi-Fi testing possible
- **P04** · [[M61 P04 — The WPA2 Handshake|The WPA2 Handshake]] — the four-way handshake and what it protects
- **P05** · [[M61 P05 — Capturing Handshakes|Capturing Handshakes]] — the authorized capture on a network you own
- **P06** · [[M61 P06 — Cracking WPA2|Cracking WPA2]] — offline attacks against the captured handshake
- **P07** · [[M61 P07 — PMKID Attacks|PMKID Attacks]] — the clientless capture technique
- **P08** · [[M61 P08 — WPS Weaknesses|WPS Weaknesses]] — the PIN-based flaw in easy-setup
- **P09** · [[M61 P09 — WPA3 & SAE|WPA3 & SAE]] — the modern protocol and its Dragonblood-class weaknesses
- **P10** · [[M61 P10 — Enterprise Wi-Fi Attacks|Enterprise Wi-Fi Attacks]] — 802.1X, RADIUS, and credential capture
- **P11** · [[M61 P11 — Defending Wireless Networks|Defending Wireless Networks]] — the correct hardening for each attack
- **P12** · [[M61 P12 — The WPA2-Crack Lab|The WPA2-Crack Lab]] — capture and crack on your own AP (lab)

### 6. Internal Technical Understanding

- 802.11 frame types and association
- WPA2 4-way handshake mechanics
- WPA3 SAE and PMF
- Enterprise 802.1X/EAP concepts
- Channel, band and roaming behaviour

### 7. Offensive Research Perspective

On your own lab AP, capture handshakes and test password strength offline against self-chosen passphrases.

### 8. Defensive Perspective

Deploy WPA3/enterprise auth, strong passphrases, PMF and rogue-AP monitoring.

### 9. Tools and Technologies

- Wireshark — 802.11 dissection
- aircrack-ng suite — lab capture/audit of own AP
- hostapd — lab AP
- hashcat — offline strength testing of own handshake

### 10. Laboratory Requirements

Own AP/devices in a shielded/low-power lab setup; no neighbours' networks touched. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: capture and annotate association + handshake.
- Intermediate: WPA2 vs WPA3 comparison captures.
- Advanced: enterprise EAP lab with certificate auth.

### 12. Assessment

Blinded captures scored on protocol identification and weakness analysis.

### 13. Expected Deliverables

- Handshake annotation
- WPA2/WPA3 comparison
- Hardened AP config

### 14. Relevant Certifications

OSWP

### 15. Cross-Module Relationships

- Prerequisites/related: [[M04]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- IEEE 802.11 standard
- Wi-Fi Alliance WPA3 specification
- OffSec PEN-210 (OSWP)

---

## M62 — [[M62 Index|Wi-Fi Attacks — Deauth, Evil Twin & Rogue AP]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand active Wi-Fi attacks and their detection, in an authorized/lab context

### 2. Why This Module Matters

Active Wi-Fi attacks exploit unauthenticated management frames and user trust; detection requires RF-aware monitoring.

### 3. Prerequisites

M61

### 4. Learning Outcomes

- you understand active Wi-Fi attacks and their detection, in an authorized/lab context
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M62 P01 — Active vs Passive Wi-Fi Attacks|Active vs Passive Wi-Fi Attacks]] — the line between listening and interfering
- **P02** · [[M62 P02 — Deauthentication Attacks|Deauthentication Attacks]] — how a forged frame disconnects a client, and why it works
- **P03** · [[M62 P03 — Jamming — Concept and Why It's Illegal|Jamming — Concept and Why It's Illegal]] — understanding RF denial without building one
- **P04** · [[M62 P04 — Evil Twin Attacks|Evil Twin Attacks]] — the rogue AP that impersonates a real one
- **P05** · [[M62 P05 — Captive Portal Credential Capture|Captive Portal Credential Capture]] — the authorized-test social layer of evil twins
- **P06** · [[M62 P06 — Rogue AP & Karma Attacks|Rogue AP & Karma Attacks]] — abusing how clients probe for known networks
- **P07** · [[M62 P07 — Handshake Capture via Deauth|Handshake Capture via Deauth]] — combining the techniques on your own network
- **P08** · [[M62 P08 — Man-in-the-Middle over Wi-Fi|Man-in-the-Middle over Wi-Fi]] — positioning once a client connects
- **P09** · [[M62 P09 — Detecting Rogue APs & Deauth|Detecting Rogue APs & Deauth]] — wireless intrusion detection systems
- **P10** · [[M62 P10 — 802.11w & Management Frame Protection|802.11w & Management Frame Protection]] — the fix that stops deauth
- **P11** · [[M62 P11 — Defending the Wireless Perimeter|Defending the Wireless Perimeter]] — the full defensive posture
- **P12** · [[M62 P12 — The Wireless-Defense Lab|The Wireless-Defense Lab]] — run and then detect the attacks on your own kit (lab)

### 6. Internal Technical Understanding

- Deauthentication and PMF mitigation
- Evil-twin/rogue-AP mechanics
- Captive-portal trust abuse concepts
- WIDS/WIPS detection
- Client behaviour and auto-join risks

### 7. Offensive Research Perspective

Against your own devices/AP, run a deauth/evil-twin scenario at low power and record detection, then enable PMF and retest.

### 8. Defensive Perspective

Enable PMF/WPA3, WIDS alerting, 802.1X and user guidance on network verification.

### 9. Tools and Technologies

- aircrack-ng suite — lab scenario on own devices
- Kismet — wireless IDS/monitoring
- Wireshark — management-frame analysis
- hostapd — controlled lab AP configuration

### 10. Laboratory Requirements

Own devices only, minimal transmit power, short tests, no disruption to others. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: identify deauth frames in a capture.
- Intermediate: evil-twin lab + detection log.
- Advanced: WIDS rules and PMF rollout plan.

### 12. Assessment

Scenario scored on detection achieved and mitigation verified.

### 13. Expected Deliverables

- Attack/detection timeline
- WIDS configuration
- Mitigation verification

### 14. Relevant Certifications

OSWP

### 15. Cross-Module Relationships

- Prerequisites/related: [[M61]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- IEEE 802.11w PMF
- OffSec PEN-210 (OSWP)
- NIST SP 800-153 WLAN Security

---

## M63 — [[M63 Index|Software-Defined Radio (SDR) Fundamentals]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 54 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand radio and can receive, visualize, and decode signals with an SDR

### 2. Why This Module Matters

SDR turns radio into software: sampling, modulation and spectrum awareness underpin all RF security research.

### 3. Prerequisites

M04

### 4. Learning Outcomes

- you understand radio and can receive, visualize, and decode signals with an SDR
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M63 P01 — What Radio Actually Is|What Radio Actually Is]] — waves, frequency, and modulation for a 10th-grader
- **P02** · [[M63 P02 — The Electromagnetic Spectrum|The Electromagnetic Spectrum]] — bands, allocations, and what lives where
- **P03** · [[M63 P03 — SDR Hardware|SDR Hardware]] — RTL-SDR, HackRF, and what each can do (and legally can't)
- **P04** · [[M63 P04 — Sampling & IQ Data|Sampling & IQ Data]] — how a radio becomes numbers
- **P05** · [[M63 P05 — GNU Radio & SDR Software|GNU Radio & SDR Software]] — the toolchain for signal processing
- **P06** · [[M63 P06 — Reading a Waterfall|Reading a Waterfall]] — visualizing the spectrum and finding signals
- **P07** · [[M63 P07 — Modulation Schemes|Modulation Schemes]] — AM, FM, ASK, FSK, and how data rides a wave
- **P08** · [[M63 P08 — Demodulating a Signal|Demodulating a Signal]] — turning a captured wave back into data
- **P09** · [[M63 P09 — Legal Reception|Legal Reception]] — what you may receive, and the hard limits on transmission
- **P10** · [[M63 P10 — The SDR-Decode Lab|The SDR-Decode Lab]] — capture and decode a legal signal you own (lab)
- **P11** · [[M63 P11 — CAN/CAN-FD, ECUs, telematics, SecOC, OTA|CAN/CAN-FD, ECUs, telematics, SecOC, OTA]] — *(2028 addition: Automotive & Emerging Wireless: CAN, Cellular, LoRa/Thread/Matter, UWB)* CAN/CAN-FD, ECUs, telematics, SecOC, OTA
- **P12** · [[M63 P12 — ISO/SAE 21434 TARA, UN R155/R156 obligations|ISO/SAE 21434 TARA, UN R155/R156 obligations]] — *(2028 addition: Automotive & Emerging Wireless: CAN, Cellular, LoRa/Thread/Matter, UWB)* ISO/SAE 21434 TARA, UN R155/R156 obligations
- **P13** · [[M63 P13 — Cellular 4G/5G security and baseband awareness (lab/legal bounds)|Cellular 4G/5G security and baseband awareness (lab/legal bounds)]] — *(2028 addition: Automotive & Emerging Wireless: CAN, Cellular, LoRa/Thread/Matter, UWB)* Cellular 4G/5G security and baseband awareness (lab/legal bounds)
- **P14** · [[M63 P14 — LoRaWAN, Zigbee/Thread/Matter, UWB ranging security|LoRaWAN, Zigbee/Thread/Matter, UWB ranging security]] — *(2028 addition: Automotive & Emerging Wireless: CAN, Cellular, LoRa/Thread/Matter, UWB)* LoRaWAN, Zigbee/Thread/Matter, UWB ranging security
- **P15** · [[M63 P15 — EV charging (ISO 15118) and fleet/cloud backend|EV charging (ISO 15118) and fleet/cloud backend]] — *(2028 addition: Automotive & Emerging Wireless: CAN, Cellular, LoRa/Thread/Matter, UWB)* EV charging (ISO 15118) and fleet/cloud backend
- **P16** · [[M63 P16 — Lab|Lab]] — *(2028 addition: Automotive & Emerging Wireless: CAN, Cellular, LoRa/Thread/Matter, UWB)* Lab: CAN analysis on bench simulator; LoRa/Matter lab network assessment
- **P17** · [[M63 P17 — GNSS spoofing/jamming concepts and detection (receive-only lab, legal bounds)|GNSS spoofing/jamming concepts and detection (receive-only lab, legal bounds)]] — *(2028 addition: Satellite, GNSS & Space Systems Security)* GNSS spoofing/jamming concepts and detection (receive-only lab, legal bounds)
- **P18** · [[M63 P18 — Satellite link budgets, ground-segment architecture|Satellite link budgets, ground-segment architecture]] — *(2028 addition: Satellite, GNSS & Space Systems Security)* Satellite link budgets, ground-segment architecture
- **P19** · [[M63 P19 — Space-system threat models and supply chain|Space-system threat models and supply chain]] — *(2028 addition: Satellite, GNSS & Space Systems Security)* Space-system threat models and supply chain
- **P20** · [[M63 P20 — Timing-dependence failures in finance/OT/telecom|Timing-dependence failures in finance/OT/telecom]] — *(2028 addition: Satellite, GNSS & Space Systems Security)* Timing-dependence failures in finance/OT/telecom
- **P21** · [[M63 P21 — Regulation and spectrum legality|Regulation and spectrum legality]] — *(2028 addition: Satellite, GNSS & Space Systems Security)* Regulation and spectrum legality
- **P22** · [[M63 P22 — Lab|Lab]] — *(2028 addition: Satellite, GNSS & Space Systems Security)* Lab: GNSS signal analysis with SDR receiver; anomaly detection

### 6. Internal Technical Understanding

- Sampling, bandwidth and Nyquist
- Modulations: ASK/FSK/PSK/QAM concepts
- Spectrum, gain and noise floor
- Demodulation chains in GNU Radio
- Legal bands and transmission rules

### 7. Offensive Research Perspective

Receive and decode legal unencrypted signals from your own devices; transmit only where licensed/permitted and at lab power.

### 8. Defensive Perspective

Assess RF exposure of facilities/devices and choose encrypted, authenticated protocols for sensitive links.

### 9. Tools and Technologies

- RTL-SDR — receive-only starter
- GNU Radio — DSP flowgraphs
- GQRX/SDR# — spectrum visualization
- Universal Radio Hacker — protocol analysis

### 10. Laboratory Requirements

Receive-focused lab; own remotes/sensors; no interception of private communications. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: visualize FM/ISM spectrum and identify signals.
- Intermediate: demodulate an own-device signal.
- Advanced: build a GNU Radio decoder chain with notes.

### 12. Assessment

Unknown own-device signal identified/decoded, scored on method.

### 13. Expected Deliverables

- Spectrum captures
- Decoder flowgraph
- RF legality checklist

### 14. Relevant Certifications

research foundation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M04]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- GNU Radio documentation
- ARRL Handbook (radio fundamentals)
- SDR with GNU Radio resources

---

## M64 — [[M64 Index|RF Signal Interception & Analysis]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you analyze and understand the weaknesses of common RF protocols using your own devices

### 2. Why This Module Matters

Many RF protocols lack authentication or replay protection; analysing your own devices reveals systemic design flaws.

### 3. Prerequisites

M63

### 4. Learning Outcomes

- you analyze and understand the weaknesses of common RF protocols using your own devices
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M64 P01 — RF Protocol Analysis|RF Protocol Analysis]] — reverse-engineering an unknown signal
- **P02** · [[M64 P02 — Fixed-Code Remotes|Fixed-Code Remotes]] — why the simplest remotes are the weakest, on your own hardware
- **P03** · [[M64 P03 — Rolling-Code Systems|Rolling-Code Systems]] — how modern remotes defend against replay
- **P04** · [[M64 P04 — Replay Attack Concepts|Replay Attack Concepts]] — the theory, demonstrated only on devices you own
- **P05** · [[M64 P05 — Common ISM-Band Protocols|Common ISM-Band Protocols]] — 433MHz, 315MHz, and the devices that use them
- **P06** · [[M64 P06 — Decoding with Universal Radio Hacker|Decoding with Universal Radio Hacker]] — the tool for protocol reversing
- **P07** · [[M64 P07 — Wireless Keyboards & Peripherals|Wireless Keyboards & Peripherals]] — the research behind mouse/keyboard vulnerabilities
- **P08** · [[M64 P08 — GPS & GNSS Concepts|GPS & GNSS Concepts]] — how location signals work and their spoofing risk (theory)
- **P09** · [[M64 P09 — Defending RF Systems|Defending RF Systems]] — encryption, rolling codes, and mutual authentication
- **P10** · [[M64 P10 — The RF-Analysis Lab|The RF-Analysis Lab]] — document a real weakness in a device you own (lab)

### 6. Internal Technical Understanding

- Fixed vs rolling codes
- Replay and relay concepts
- Protocol framing and checksums
- Frequency/regulatory constraints
- Secure RF design: challenge-response, encryption

### 7. Offensive Research Perspective

Analyse a device you own, document replay/authentication weaknesses conceptually and propose a secure redesign; no attacks on others' property.

### 8. Defensive Perspective

Specify authenticated encrypted RF protocols, rolling codes and physical controls for critical actuators.

### 9. Tools and Technologies

- HackRF/RTL-SDR — capture/analysis
- Universal Radio Hacker — framing analysis
- GNU Radio — demodulation
- Audacity/inspectrum — signal visualization

### 10. Laboratory Requirements

Own devices, shielded/low-power, receive/analysis focus. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: capture and frame an own remote's signal.
- Intermediate: assess replay resistance in lab.
- Advanced: secure protocol redesign with threat model.

### 12. Assessment

Device analysis scored on weakness identification and redesign quality.

### 13. Expected Deliverables

- RF protocol analysis
- Weakness report
- Secure redesign

### 14. Relevant Certifications

research

### 15. Cross-Module Relationships

- Prerequisites/related: [[M63]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-121 Bluetooth/RF guidance (concepts)
- ETSI EN 303 645 IoT security
- Applied Cryptography (Schneier)

---

## M65 — [[M65 Index|RFID & NFC Security]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand access-card and NFC technology and its weaknesses, using your own tags and readers

### 2. Why This Module Matters

Access cards range from trivially cloneable to properly cryptographic; knowing which you hold decides physical security.

### 3. Prerequisites

M63

### 4. Learning Outcomes

- you understand access-card and NFC technology and its weaknesses, using your own tags and readers
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M65 P01 — How RFID & NFC Work|How RFID & NFC Work]] — powering a chip with a radio wave
- **P02** · [[M65 P02 — Low-Frequency vs High-Frequency|Low-Frequency vs High-Frequency]] — 125kHz vs 13.56MHz and their uses
- **P03** · [[M65 P03 — The Proxmark & Flipper|The Proxmark & Flipper]] — the research tools for card analysis
- **P04** · [[M65 P04 — Weak Access-Card Systems|Weak Access-Card Systems]] — the fixed-ID cards that are trivially cloned
- **P05** · [[M65 P05 — MIFARE & Crypto-1|MIFARE & Crypto-1]] — the broken cipher behind many access systems
- **P06** · [[M65 P06 — NFC Protocols|NFC Protocols]] — NDEF, tags, and phone-based NFC
- **P07** · [[M65 P07 — Cloning & Emulation Concepts|Cloning & Emulation Concepts]] — the theory, on your own test credentials
- **P08** · [[M65 P08 — Access-Control System Weaknesses|Access-Control System Weaknesses]] — where badge systems fail in the real world
- **P09** · [[M65 P09 — Defending Physical Access|Defending Physical Access]] — secure cards, mutual auth, and defense in depth
- **P10** · [[M65 P10 — The RFID-Analysis Lab|The RFID-Analysis Lab]] — analyze and clone a test tag you own (lab)

### 6. Internal Technical Understanding

- 125kHz prox vs 13.56MHz NFC
- MIFARE Classic weakness concepts
- DESFire/Seos cryptographic cards
- NFC NDEF and phone interactions
- Reader/controller trust boundaries

### 7. Offensive Research Perspective

Read and clone a test card you own to demonstrate weakness, then specify a cryptographic replacement.

### 8. Defensive Perspective

Migrate to DESFire EV3/Seos-style credentials, diversified keys and reader authentication.

### 9. Tools and Technologies

- Proxmark3 — RFID/NFC research on own tags
- libnfc/nfc-tools — NFC inspection
- Flipper Zero concepts — multi-protocol study
- Chameleon Ultra concepts — card emulation study on own tags

### 10. Laboratory Requirements

Own tags/readers only; no access systems you do not own. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: identify card technologies and UIDs.
- Intermediate: clone own test card + risk note.
- Advanced: migration plan to cryptographic credentials.

### 12. Assessment

Blinded tag set classified by technology and risk.

### 13. Expected Deliverables

- Card technology inventory
- Clone demonstration note (own card)
- Migration plan

### 14. Relevant Certifications

research

### 15. Cross-Module Relationships

- Prerequisites/related: [[M63]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- ISO/IEC 14443 standard
- NXP MIFARE DESFire documentation
- HID Seos documentation

---

## M66 — [[M66 Index|Bluetooth & BLE Attacks]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand Bluetooth Low Energy and its weaknesses, testing your own devices

### 2. Why This Module Matters

BLE's pairing, GATT services and advertisement privacy decide whether nearby attackers learn or control your devices.

### 3. Prerequisites

M63

### 4. Learning Outcomes

- you understand Bluetooth Low Energy and its weaknesses, testing your own devices
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M66 P01 — Bluetooth vs BLE|Bluetooth vs BLE]] — the two protocols and where each is used
- **P02** · [[M66 P02 — The BLE Stack|The BLE Stack]] — GAP, GATT, and how BLE devices communicate
- **P03** · [[M66 P03 — BLE Enumeration|BLE Enumeration]] — discovering services and characteristics
- **P04** · [[M66 P04 — Sniffing BLE|Sniffing BLE]] — capturing the traffic with the right hardware
- **P05** · [[M66 P05 — BLE Pairing & Its Weaknesses|BLE Pairing & Its Weaknesses]] — the security modes and their flaws
- **P06** · [[M66 P06 — Replay & MITM on BLE|Replay & MITM on BLE]] — the attack classes, on your own devices
- **P07** · [[M66 P07 — Attacking IoT over BLE|Attacking IoT over BLE]] — the smart-lock and wearable research angle
- **P08** · [[M66 P08 — Classic Bluetooth Concepts|Classic Bluetooth Concepts]] — the older protocol's attack surface
- **P09** · [[M66 P09 — Defending Bluetooth Devices|Defending Bluetooth Devices]] — secure pairing and the hardening checklist
- **P10** · [[M66 P10 — The BLE-Analysis Lab|The BLE-Analysis Lab]] — enumerate and analyze your own BLE device (lab)

### 6. Internal Technical Understanding

- BLE advertising and connections
- Pairing methods and key distribution
- GATT services/characteristics
- Tracking via static addresses
- Just-works vs numeric comparison security

### 7. Offensive Research Perspective

Enumerate a BLE device you own, map its GATT surface and assess pairing/privacy choices.

### 8. Defensive Perspective

Require authenticated pairing, rotate addresses, encrypt characteristics and minimize advertised data.

### 9. Tools and Technologies

- nRF Connect — BLE exploration
- Wireshark + sniffer — BLE capture
- bettercap concepts — BLE recon in lab
- gatttool — characteristic inspection

### 10. Laboratory Requirements

Own BLE devices in lab; no tracking/interference with others' devices. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: scan and map own device advertisements.
- Intermediate: GATT enumeration + permission audit.
- Advanced: pairing/privacy hardening recommendations tested.

### 12. Assessment

Unseen own-lab device profiled and scored on findings.

### 13. Expected Deliverables

- BLE device profile
- GATT audit
- Hardening recommendations

### 14. Relevant Certifications

research

### 15. Cross-Module Relationships

- Prerequisites/related: [[M63]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Bluetooth Core Specification
- NIST SP 800-121 Rev. 2 Bluetooth Security
- OWASP IoT Security Testing Guide

---

## M67 — [[M67 Index|Hardware Hacking Foundations — Electronics & Soldering]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you can read a circuit, use a multimeter and logic analyzer, and solder — the physical skills behind every hardware attack

### 2. Why This Module Matters

Hardware attacks start with electronics literacy: voltage, signals and soldering decide whether you can even talk to a board.

### 3. Prerequisites

none (parallel-track friendly)

### 4. Learning Outcomes

- you can read a circuit, use a multimeter and logic analyzer, and solder — the physical skills behind every hardware attack
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M67 P01 — Electronics for Hackers|Electronics for Hackers]] — voltage, current, and resistance, intuitively
- **P02** · [[M67 P02 — Reading Schematics|Reading Schematics]] — understanding a circuit diagram
- **P03** · [[M67 P03 — The Multimeter|The Multimeter]] — measuring and probing a live board
- **P04** · [[M67 P04 — Breadboarding|Breadboarding]] — prototyping circuits without soldering
- **P05** · [[M67 P05 — Soldering Fundamentals|Soldering Fundamentals]] — the core physical skill, step by step
- **P06** · [[M67 P06 — The Logic Analyzer|The Logic Analyzer]] — seeing digital signals on the wire
- **P07** · [[M67 P07 — Common Components|Common Components]] — resistors, capacitors, transistors, and ICs
- **P08** · [[M67 P08 — Powering Devices Safely|Powering Devices Safely]] — voltage levels and not frying your target
- **P09** · [[M67 P09 — Identifying Chips & Datasheets|Identifying Chips & Datasheets]] — reading a board like a map
- **P10** · [[M67 P10 — Test Points & Debug Headers|Test Points & Debug Headers]] — finding where to probe on a real device
- **P11** · [[M67 P11 — The Hardware Lab Bench|The Hardware Lab Bench]] — the tools and setup for hardware work
- **P12** · [[M67 P12 — The Circuit-Build Lab|The Circuit-Build Lab]] — build, solder, and debug a simple board (lab)

### 6. Internal Technical Understanding

- Voltage, current, resistance and power
- Digital logic levels and buses
- Multimeter and oscilloscope use
- Soldering and rework technique
- ESD and bench safety

### 7. Offensive Research Perspective

Build and debug simple circuits, then solder headers onto a practice board and verify continuity/signals.

### 8. Defensive Perspective

Apply the same skills to inspect devices for debug ports, tampering and supply-chain anomalies.

### 9. Tools and Technologies

- Multimeter — electrical measurement
- Logic analyzer — digital signals
- Soldering station — assembly/rework
- Oscilloscope — waveform inspection

### 10. Laboratory Requirements

Bench lab with ESD precautions, low-voltage circuits and eye protection. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: LED/resistor circuit with measurements.
- Intermediate: solder headers and verify with continuity/scope.
- Advanced: debug a faulty board from schematics.

### 12. Assessment

Practical bench test scored on measurements and solder quality.

### 13. Expected Deliverables

- Circuit build log
- Soldered practice board
- Bench safety checklist

### 14. Relevant Certifications

research

### 15. Cross-Module Relationships

- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- The Art of Electronics (Horowitz & Hill)
- SparkFun/Adafruit electronics tutorials
- Practical Hardware Pentesting resources

---

## M68 — [[M68 Index|Microcontroller HID Weaponization — Arduino & Digispark]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you build and program microcontroller-based HID research tools and understand how they're defended against

### 2. Why This Module Matters

HID trust is implicit: keyboards are believed. Studying microcontroller HID tools teaches USB control design.

### 3. Prerequisites

M67, M11

### 4. Learning Outcomes

- you build and program microcontroller-based HID research tools and understand how they're defended against
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M68 P01 — What a HID Attack Is|What a HID Attack Is]] — why a computer trusts anything claiming to be a keyboard
- **P02** · [[M68 P02 — Microcontrollers 101|Microcontrollers 101]] — Arduino, ATtiny, and the tiny computers you'll weaponize
- **P03** · [[M68 P03 — The Arduino Toolchain|The Arduino Toolchain]] — writing and flashing firmware in C/C++
- **P04** · [[M68 P04 — USB HID Emulation|USB HID Emulation]] — making a microcontroller present as a keyboard
- **P05** · [[M68 P05 — The DIY Rubber Ducky|The DIY Rubber Ducky]] — building the Hak5 tool from a Digispark for a fraction of the price
- **P06** · [[M68 P06 — Keystroke-Injection Scripting|Keystroke-Injection Scripting]] — the payload language and benign lab scripts
- **P07** · [[M68 P07 — Timing & Reliability|Timing & Reliability]] — making injection work across target machines
- **P08** · [[M68 P08 — Cross-Platform Payloads|Cross-Platform Payloads]] — adapting to Windows, macOS, and Linux targets
- **P09** · [[M68 P09 — Concealment & Form Factors|Concealment & Form Factors]] — the physical side of a red-team drop device
- **P10** · [[M68 P10 — Detecting & Blocking HID Attacks|Detecting & Blocking HID Attacks]] — USB device control and endpoint policy
- **P11** · [[M68 P11 — Physical-Access Countermeasures|Physical-Access Countermeasures]] — the defensive side of the drop
- **P12** · [[M68 P12 — The DIY-Ducky Lab|The DIY-Ducky Lab]] — build the tool, then build the block (lab)

### 6. Internal Technical Understanding

- USB HID enumeration and trust
- Microcontroller HID libraries
- Keystroke injection mechanics (concepts)
- USB device control policies
- Physical port security

### 7. Offensive Research Perspective

Program a Digispark-class device to type a benign marker string into your own VM, then build the USB policy that blocks unapproved HIDs.

### 8. Defensive Perspective

Deploy USB device control, port locks, screen-lock discipline and user reporting for unknown devices.

### 9. Tools and Technologies

- Arduino/Digispark — HID research device
- USBGuard — device authorization
- Wireshark/USBPcap concepts — USB traffic
- Sysmon — USB/HID insertion telemetry (Windows lab)

### 10. Laboratory Requirements

Own computers/VMs only; benign marker text; no credential or payload delivery. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: HID device types benign marker in VM.
- Intermediate: USBGuard policy allowing only known devices.
- Advanced: detection/logging for new HID insertion.

### 12. Assessment

Lab test scored on policy effectiveness against unknown HID.

### 13. Expected Deliverables

- HID research note
- USB control policy
- Insertion detection log

### 14. Relevant Certifications

physical red-team

### 15. Cross-Module Relationships

- Prerequisites/related: [[M11]], [[M67]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- USB HID specification
- NIST SP 800-53 SI/CM controls
- CIS Controls device management

---

## M69 — [[M69 Index|ESP32 & ESP8266 Wireless Research Platforms]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you build ESP-based wireless research tools and the detections that catch them

### 2. Why This Module Matters

ESP32/8266 platforms make wireless research cheap and programmable — and make rogue-device detection a real enterprise need.

### 3. Prerequisites

M62, M67

### 4. Learning Outcomes

- you build ESP-based wireless research tools and the detections that catch them
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M69 P01 — The ESP Family|The ESP Family]] — the cheap Wi-Fi microcontrollers behind DIY wireless tools
- **P02** · [[M69 P02 — Flashing & Development|Flashing & Development]] — the toolchain for ESP firmware
- **P03** · [[M69 P03 — ESP Wi-Fi Capabilities|ESP Wi-Fi Capabilities]] — what these chips can do on 2.4GHz
- **P04** · [[M69 P04 — Deauther Firmware Explained|Deauther Firmware Explained]] — how open-source deauthers work, and their legal limits
- **P05** · [[M69 P05 — Evil-Twin Platforms|Evil-Twin Platforms]] — the ESP as a rogue AP, for authorized tests
- **P06** · [[M69 P06 — Beacon & Probe Manipulation|Beacon & Probe Manipulation]] — the frames these tools forge
- **P07** · [[M69 P07 — The ESP as an Attack Dropbox|The ESP as an Attack Dropbox]] — small, cheap, deployable research nodes
- **P08** · [[M69 P08 — Building Custom Wireless Tools|Building Custom Wireless Tools]] — going beyond off-the-shelf firmware
- **P09** · [[M69 P09 — Detecting ESP-Based Attacks|Detecting ESP-Based Attacks]] — the wireless IDS view of these devices
- **P10** · [[M69 P10 — Sensor Networks for Defense|Sensor Networks for Defense]] — turning ESPs into defensive monitors
- **P11** · [[M69 P11 — Responsible Wireless Research|Responsible Wireless Research]] — staying legal with transmitting hardware
- **P12** · [[M69 P12 — The ESP-Research Lab|The ESP-Research Lab]] — flash a research tool, then detect it (lab)

### 6. Internal Technical Understanding

- ESP32/8266 architecture and toolchains
- Wi-Fi promiscuous/monitor concepts
- BLE on ESP platforms
- Firmware flashing and OTA risks
- Rogue-device detection signatures

### 7. Offensive Research Perspective

Flash research firmware to your ESP device and detect its activity on your own network with WIDS/logging.

### 8. Defensive Perspective

Monitor for rogue APs/devices, enforce 802.1X and inventory IoT/embedded endpoints.

### 9. Tools and Technologies

- ESP-IDF/Arduino — firmware development
- Kismet — rogue detection
- Wireshark — traffic analysis
- ESP32 Marauder concepts — wireless research firmware study on own network

### 10. Laboratory Requirements

Own network/devices, low power, no deauth or disruption beyond your lab AP. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: blink/sensor firmware + serial logs.
- Intermediate: Wi-Fi scanner firmware for own network.
- Advanced: detection rules for ESP rogue behaviour.

### 12. Assessment

Lab device activity detected and classified, scored on accuracy.

### 13. Expected Deliverables

- ESP firmware project
- Detection rules
- Rogue-device playbook

### 14. Relevant Certifications

research

### 15. Cross-Module Relationships

- Prerequisites/related: [[M62]], [[M67]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Espressif ESP-IDF documentation
- IEEE 802.11 standard
- NIST SP 800-153 WLAN Security

---

## M70 — [[M70 Index|Firmware Extraction & Analysis]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 60 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you extract and reverse-engineer device firmware to find vulnerabilities — the core of IoT security research

### 2. Why This Module Matters

Firmware is where IoT trust lives: extraction and analysis reveal hardcoded secrets, unsigned updates and debug leftovers.

### 3. Prerequisites

M51, M67

### 4. Learning Outcomes

- you extract and reverse-engineer device firmware to find vulnerabilities — the core of IoT security research
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M70 P01 — What Firmware Is|What Firmware Is]] — the software that runs the hardware
- **P02** · [[M70 P02 — Obtaining Firmware|Obtaining Firmware]] — downloads, updates, and pulling it off the chip
- **P03** · [[M70 P03 — Flash Memory & Dumping|Flash Memory & Dumping]] — reading firmware directly from storage chips
- **P04** · [[M70 P04 — Firmware Unpacking|Firmware Unpacking]] — binwalk and extracting the filesystem
- **P05** · [[M70 P05 — Analyzing the Filesystem|Analyzing the Filesystem]] — finding secrets, configs, and binaries
- **P06** · [[M70 P06 — Hardcoded Credentials & Keys|Hardcoded Credentials & Keys]] — the secrets manufacturers leave inside
- **P07** · [[M70 P07 — Reversing Firmware Binaries|Reversing Firmware Binaries]] — applying M51 to embedded targets
- **P08** · [[M70 P08 — Emulating Firmware|Emulating Firmware]] — running the firmware without the hardware
- **P09** · [[M70 P09 — Firmware Modification|Firmware Modification]] — patching and re-flashing for research
- **P10** · [[M70 P10 — Finding IoT Vulnerabilities|Finding IoT Vulnerabilities]] — the bug classes common to embedded devices
- **P11** · [[M70 P11 — Secure Firmware Practices|Secure Firmware Practices]] — signing, encryption, and secure boot
- **P12** · [[M70 P12 — The Firmware-Analysis Lab|The Firmware-Analysis Lab]] — dump and analyze a device you own (lab)
- **P13** · [[M70 P13 — U-Boot, TF-A, OP-TEE, device tree, init systems|U-Boot, TF-A, OP-TEE, device tree, init systems]] — *(2028 addition: Embedded Linux & IoT Systems Security)* U-Boot, TF-A, OP-TEE, device tree, init systems
- **P14** · [[M70 P14 — Yocto/Buildroot hardening, dm-verity, OTA (SWUpdate/Mender/RAUC)|Yocto/Buildroot hardening, dm-verity, OTA (SWUpdate/Mender/RAUC)]] — *(2028 addition: Embedded Linux & IoT Systems Security)* Yocto/Buildroot hardening, dm-verity, OTA (SWUpdate/Mender/RAUC)
- **P15** · [[M70 P15 — IoT device-cloud-app architecture, MQTT/CoAP security|IoT device-cloud-app architecture, MQTT/CoAP security]] — *(2028 addition: Embedded Linux & IoT Systems Security)* IoT device-cloud-app architecture, MQTT/CoAP security
- **P16** · [[M70 P16 — Firmware SBOM and long-life patch lifecycle|Firmware SBOM and long-life patch lifecycle]] — *(2028 addition: Embedded Linux & IoT Systems Security)* Firmware SBOM and long-life patch lifecycle
- **P17** · [[M70 P17 — EU CRA/RED/PSTI product-security obligations|EU CRA/RED/PSTI product-security obligations]] — *(2028 addition: Embedded Linux & IoT Systems Security)* EU CRA/RED/PSTI product-security obligations
- **P18** · [[M70 P18 — Lab|Lab]] — *(2028 addition: Embedded Linux & IoT Systems Security)* Lab: extract, emulate and harden lab embedded-Linux firmware
- **P19** · [[M70 P19 — Firmware SBOM, vulnerability monitoring, patch SLAs|Firmware SBOM, vulnerability monitoring, patch SLAs]] — *(2028 addition: Firmware Lifecycle, Product Security & CRA Compliance)* Firmware SBOM, vulnerability monitoring, patch SLAs
- **P20** · [[M70 P20 — Secure update, rollback, end-of-life planning|Secure update, rollback, end-of-life planning]] — *(2028 addition: Firmware Lifecycle, Product Security & CRA Compliance)* Secure update, rollback, end-of-life planning
- **P21** · [[M70 P21 — EU CRA/RED, PSTI and procurement security requirements|EU CRA/RED, PSTI and procurement security requirements]] — *(2028 addition: Firmware Lifecycle, Product Security & CRA Compliance)* EU CRA/RED, PSTI and procurement security requirements
- **P22** · [[M70 P22 — Supplier/factory key provisioning and manufacturing security|Supplier/factory key provisioning and manufacturing security]] — *(2028 addition: Firmware Lifecycle, Product Security & CRA Compliance)* Supplier/factory key provisioning and manufacturing security
- **P23** · [[M70 P23 — Coordinated disclosure for products|Coordinated disclosure for products]] — *(2028 addition: Firmware Lifecycle, Product Security & CRA Compliance)* Coordinated disclosure for products
- **P24** · [[M70 P24 — Lab|Lab]] — *(2028 addition: Firmware Lifecycle, Product Security & CRA Compliance)* Lab: lifecycle plan + SBOM for lab device; simulate critical CVE response

### 6. Internal Technical Understanding

- Firmware formats and filesystems (SquashFS etc.)
- Bootloaders and secure boot
- Update mechanisms and signing
- Hardcoded credentials/keys (audit)
- Emulation of firmware services

### 7. Offensive Research Perspective

Dump and analyse firmware from a device you own, inventory secrets/services and test update signing behaviour.

### 8. Defensive Perspective

Require signed updates, unique per-device credentials, secure boot and SBOM/firmware transparency.

### 9. Tools and Technologies

- binwalk — firmware extraction
- Ghidra — binary analysis
- Firmadyne/QEMU concepts — emulation
- flashrom — chip reading (own device)

### 10. Laboratory Requirements

Own devices only; backups before flashing; no bricking others' property. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: extract filesystem and inventory files.
- Intermediate: find hardcoded secrets/services in own firmware.
- Advanced: emulation + vulnerability report with fixes.

### 12. Assessment

Blinded firmware image scored on findings extracted.

### 13. Expected Deliverables

- Firmware analysis report
- Secrets/service inventory
- Secure-update recommendations

### 14. Relevant Certifications

research

### 15. Cross-Module Relationships

- Prerequisites/related: [[M51]], [[M67]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP Firmware Security Testing Methodology
- ETSI EN 303 645
- NIST SP 800-193 Platform Firmware Resiliency

---

## M71 — [[M71 Index|Hardware Interfaces — UART, JTAG, SPI & Glitching]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 48 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you access devices through their debug and memory interfaces and understand fault-injection attacks

### 2. Why This Module Matters

Debug interfaces are intentional backdoors for development that become vulnerabilities in production; glitching shows physical fault limits.

### 3. Prerequisites

M67, M70

### 4. Learning Outcomes

- you access devices through their debug and memory interfaces and understand fault-injection attacks
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M71 P01 — Why Debug Interfaces Exist|Why Debug Interfaces Exist]] — the ports manufacturers forget to disable
- **P02** · [[M71 P02 — UART|UART]] — the serial console that often hands you a root shell
- **P03** · [[M71 P03 — Finding UART Pins|Finding UART Pins]] — identifying TX, RX, and ground on an unknown board
- **P04** · [[M71 P04 — JTAG & SWD|JTAG & SWD]] — the debug interfaces that give full chip control
- **P05** · [[M71 P05 — Dumping Memory over JTAG|Dumping Memory over JTAG]] — extracting firmware and secrets through debug
- **P06** · [[M71 P06 — SPI & I2C|SPI & I2C]] — the buses connecting chips, and reading flash directly
- **P07** · [[M71 P07 — The Bus Pirate & Interface Tools|The Bus Pirate & Interface Tools]] — the hardware for talking to these buses
- **P08** · [[M71 P08 — Voltage Glitching|Voltage Glitching]] — fault injection to skip security checks, conceptually and in the lab
- **P09** · [[M71 P09 — Clock & EM Glitching|Clock & EM Glitching]] — the advanced fault-injection techniques
- **P10** · [[M71 P10 — Side-Channel Concepts|Side-Channel Concepts]] — power and timing analysis of secrets
- **P11** · [[M71 P11 — Defending Hardware Interfaces|Defending Hardware Interfaces]] — disabling debug, secure boot, and tamper resistance
- **P12** · [[M71 P12 — The UART-Root Lab|The UART-Root Lab]] — get a shell over the serial console (lab)
- **P13** · [[M71 P13 — Power/EM measurement setup, triggering, trace capture|Power/EM measurement setup, triggering, trace capture]] — *(2028 addition: Side-Channel & Fault-Injection Practice)* Power/EM measurement setup, triggering, trace capture
- **P14** · [[M71 P14 — SPA/DPA/CPA on lab AES targets|SPA/DPA/CPA on lab AES targets]] — *(2028 addition: Side-Channel & Fault-Injection Practice)* SPA/DPA/CPA on lab AES targets
- **P15** · [[M71 P15 — Voltage/clock/EM fault injection and fault models|Voltage/clock/EM fault injection and fault models]] — *(2028 addition: Side-Channel & Fault-Injection Practice)* Voltage/clock/EM fault injection and fault models
- **P16** · [[M71 P16 — Countermeasures|Countermeasures]] — *(2028 addition: Side-Channel & Fault-Injection Practice)* Countermeasures: masking, hiding, redundancy, sensors
- **P17** · [[M71 P17 — Evaluation methodology and certification context (EMVCo/PCI)|Evaluation methodology and certification context (EMVCo/PCI)]] — *(2028 addition: Side-Channel & Fault-Injection Practice)* Evaluation methodology and certification context (EMVCo/PCI)
- **P18** · [[M71 P18 — Lab|Lab]] — *(2028 addition: Side-Channel & Fault-Injection Practice)* Lab: ChipWhisperer-style CPA + glitch on own target board

### 6. Internal Technical Understanding

- UART console access
- JTAG/SWD debug and boundary scan
- SPI/I2C flash interfaces
- Voltage/clock glitching concepts
- Secure boot vs debug lock fuses

### 7. Offensive Research Perspective

Obtain a UART console on a device you own and document what production hardening should have disabled; glitching studied conceptually on sacrificial boards.

### 8. Defensive Perspective

Disable/lock debug ports in production, enable secure boot and tamper detection.

### 9. Tools and Technologies

- USB-UART adapter — serial console
- Logic analyzer — bus decoding
- OpenOCD — JTAG/SWD (own board)
- flashrom — SPI flash (own device)

### 10. Laboratory Requirements

Own/sacrificial boards, current-limited supply, ESD care. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: identify UART pins with multimeter/scope.
- Intermediate: serial console session + hardening note.
- Advanced: SPI flash dump/analysis of own device.

### 12. Assessment

Practical board exercise scored on interface identification and access documentation.

### 13. Expected Deliverables

- Interface map
- Console session log
- Production-hardening checklist

### 14. Relevant Certifications

research

### 15. Cross-Module Relationships

- Prerequisites/related: [[M67]], [[M70]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- ARM debug architecture documentation
- OWASP Hardware Security resources
- Practical IoT Hacking (Fotios Chantzis et al.)

---

## M72 — [[M72 Index|Custom PCB Implants & Covert Devices]]

> [!info] Phase H · Wireless, RF & Hardware Hacking · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you design custom hardware research devices and understand hardware supply-chain defense

### 2. Why This Module Matters

Custom hardware research devices concentrate RF, HID and implant risks; designing them teaches supply-chain defence.

### 3. Prerequisites

M68, M71

### 4. Learning Outcomes

- you design custom hardware research devices and understand hardware supply-chain defense
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M72 P01 — What a Hardware Implant Is|What a Hardware Implant Is]] — the physical device in the threat model
- **P02** · [[M72 P02 — PCB Design Fundamentals|PCB Design Fundamentals]] — from schematic to board layout
- **P03** · [[M72 P03 — KiCad & EDA Tools|KiCad & EDA Tools]] — the free toolchain for designing boards
- **P04** · [[M72 P04 — Component Selection|Component Selection]] — choosing microcontrollers, radios, and power for a covert device
- **P05** · [[M72 P05 — Getting Boards Manufactured|Getting Boards Manufactured]] — from design files to a fabricated PCB
- **P06** · [[M72 P06 — Implant Firmware Concepts|Implant Firmware Concepts]] — the software side of a custom device
- **P07** · [[M72 P07 — Covert Form Factors|Covert Form Factors]] — implants that hide in cables, plugs, and peripherals
- **P08** · [[M72 P08 — Air-Gap & Exfiltration Concepts|Air-Gap & Exfiltration Concepts]] — how implants bridge isolated networks, in theory
- **P09** · [[M72 P09 — The Professional Physical Engagement|The Professional Physical Engagement]] — scope, legality, and safety of hardware drops
- **P10** · [[M72 P10 — Hardware Supply-Chain Threats|Hardware Supply-Chain Threats]] — malicious implants in the manufacturing chain
- **P11** · [[M72 P11 — Detecting Hardware Implants|Detecting Hardware Implants]] — inspection, X-ray, and anomaly detection
- **P12** · [[M72 P12 — The Implant-Design Lab|The Implant-Design Lab]] — design a board and write its detection guidance (lab)

### 6. Internal Technical Understanding

- PCB design flow: schematic, layout, fab
- Power, antenna and enclosure constraints
- Component selection and BOM risk
- Hardware supply-chain attack concepts
- Tamper evidence and inspection

### 7. Offensive Research Perspective

Design (in CAD) a simple benign research board and write detection/inspection guidance; no covert deployment.

### 8. Defensive Perspective

Implement hardware inventory, tamper seals, port control and procurement verification.

### 9. Tools and Technologies

- KiCad — PCB design
- JLCPCB-style fab services — prototyping concepts
- Multimeter/scope — board bring-up
- FreeCAD — enclosure design

### 10. Laboratory Requirements

CAD/bench lab; benign sensor/logger board; no covert or weaponized devices. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: schematic + layout for a simple board.
- Intermediate: fabricated board bring-up and test.
- Advanced: supply-chain threat model + inspection guide.

### 12. Assessment

Design review scored on correctness, safety and defensive guidance.

### 13. Expected Deliverables

- PCB design files
- Bring-up test log
- Hardware inspection guide

### 14. Relevant Certifications

physical red-team

### 15. Cross-Module Relationships

- Prerequisites/related: [[M68]], [[M71]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- KiCad documentation
- NIST SP 800-161 Supply Chain Risk Management
- IPC PCB design standards

---

## M116 — [[M116 Index|Hardware Trust Architecture: Secure Boot, TPM/TEE, Attestation]]

> [!info] Phase H · Wireless, RF & Hardware Hacking (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Firmware attacks (M70–M72) without root-of-trust architecture cannot teach defence; boot-chain design is the fix.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Firmware attacks (M70–M72) without root-of-trust architecture cannot teach defence; boot-chain design is the fix.

### 3. Prerequisites

M67

### 4. Learning Outcomes

- Close the verified gap: Firmware attacks (M70–M72) without root-of-trust architecture cannot teach defence; boot-chain design is the fix.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M116 P01 — Secure/measured boot chain ROM→bootloader→kernel|Secure/measured boot chain ROM→bootloader→kernel]] — Secure/measured boot chain ROM→bootloader→kernel
- **P02** · [[M116 P02 — TPM, TEE/TrustZone, Secure Enclave, HSM roles|TPM, TEE/TrustZone, Secure Enclave, HSM roles]] — TPM, TEE/TrustZone, Secure Enclave, HSM roles
- **P03** · [[M116 P03 — Firmware signing, anti-rollback, secure update design|Firmware signing, anti-rollback, secure update design]] — Firmware signing, anti-rollback, secure update design
- **P04** · [[M116 P04 — Remote attestation and device identity provisioning|Remote attestation and device identity provisioning]] — Remote attestation and device identity provisioning
- **P05** · [[M116 P05 — Debug-lock lifecycle and key fusing|Debug-lock lifecycle and key fusing]] — Debug-lock lifecycle and key fusing
- **P06** · [[M116 P06 — Lab|Lab]] — Lab: verify a lab device boot chain; tamper and observe attestation failure

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M67]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OST2 firmware/UEFI/TPM trees; Hardwear.io secure boot/TrustZone; specialist hardware gap signals
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M117 — [[M117 Index|Physical Security Engineering & Converged Red Teaming]]

> [!info] Phase H · Wireless, RF & Hardware Hacking (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: M98 implant capstone assumes physical competence Phase H only partially builds; badge→network convergence is untaught.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: M98 implant capstone assumes physical competence Phase H only partially builds; badge→network convergence is untaught.

### 3. Prerequisites

M65

### 4. Learning Outcomes

- Close the verified gap: M98 implant capstone assumes physical competence Phase H only partially builds; badge→network convergence is untaught.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M117 P01 — Locks, alarms, CCTV, guarding, TSCM fundamentals|Locks, alarms, CCTV, guarding, TSCM fundamentals]] — Locks, alarms, CCTV, guarding, TSCM fundamentals
- **P02** · [[M117 P02 — Electronic access control|Electronic access control]] — Electronic access control: Wiegand/OSDP, MIFARE/DESFire/Seos, mobile credentials
- **P03** · [[M117 P03 — Converged physical-cyber attack paths (authorized scope only)|Converged physical-cyber attack paths (authorized scope only)]] — Converged physical-cyber attack paths (authorized scope only)
- **P04** · [[M117 P04 — SE-resistant process design|SE-resistant process design]] — SE-resistant process design: helpdesk verification, visitor/vendor controls
- **P05** · [[M117 P05 — Physical defence design and audit|Physical defence design and audit]] — Physical defence design and audit
- **P06** · [[M117 P06 — Lab|Lab]] — Lab: authorized lab-door/badge assessment; design the countermeasures

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M65]]
- Phase: [[Phase H — Wireless, RF & Hardware Hacking (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Red Team Alliance/CORE covert entry; Antisyphon physical exploitation; Social-Engineer.org; TOOOL
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---


---

# PHASE I — Modern Infrastructure Security (M73, M74, M75, M76, M77, M78, M79, M80, M81, M82, M105, M108, M109, M112, M113, M118)

> [!abstract] Phase goal
> Cloud, containers, Kubernetes, mobile, OT. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M73 — [[M73 Index|Cloud Security I — AWS]]

> [!info] Phase I · Modern Infrastructure Security · Suggested hours: 60 · Original module preserved · Core Spine: yes

### 1. Module Overview

you attack and defend AWS environments, where most modern breaches now happen

### 2. Why This Module Matters

AWS breaches are identity and configuration failures at scale: IAM, storage and metadata decide blast radius.

### 3. Prerequisites

M19

### 4. Learning Outcomes

- you attack and defend AWS environments, where most modern breaches now happen
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M73 P01 — The Shared Responsibility Model|The Shared Responsibility Model]] — what the cloud secures and what you must
- **P02** · [[M73 P02 — AWS Core Services|AWS Core Services]] — EC2, S3, IAM, Lambda, and the services attackers target
- **P03** · [[M73 P03 — IAM Deep|IAM Deep]] — the policy model behind nearly every cloud breach
- **P04** · [[M73 P04 — IAM Privilege Escalation|IAM Privilege Escalation]] — the misconfigurations that grant admin
- **P05** · [[M73 P05 — S3 & Storage Misconfigurations|S3 & Storage Misconfigurations]] — the exposed buckets behind countless leaks
- **P06** · [[M73 P06 — Metadata Service Attacks|Metadata Service Attacks]] — SSRF to cloud credentials (IMDS)
- **P07** · [[M73 P07 — Enumerating an AWS Account|Enumerating an AWS Account]] — mapping the attack surface with Pacu and CloudMapper
- **P08** · [[M73 P08 — Lateral Movement in the Cloud|Lateral Movement in the Cloud]] — pivoting through roles and services
- **P09** · [[M73 P09 — Cloud Persistence|Cloud Persistence]] — how attackers stay in a compromised account
- **P10** · [[M73 P10 — Logging & Detection in AWS|Logging & Detection in AWS]] — CloudTrail, GuardDuty, and the defender's view
- **P11** · [[M73 P11 — Cloud Security Posture Management|Cloud Security Posture Management]] — finding misconfigurations at scale
- **P12** · [[M73 P12 — The AWS-Attack Lab|The AWS-Attack Lab]] — exploit and remediate a misconfigured account (lab)
- **P13** · [[M73 P13 — CSPM/CIEM/CWPP/DSPM model and attack-path analysis|CSPM/CIEM/CWPP/DSPM model and attack-path analysis]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* CSPM/CIEM/CWPP/DSPM model and attack-path analysis
- **P14** · [[M73 P14 — Workload identity, SPIFFE/SPIRE, federation depth|Workload identity, SPIFFE/SPIRE, federation depth]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* Workload identity, SPIFFE/SPIRE, federation depth
- **P15** · [[M73 P15 — Serverless/event-driven security and injection surfaces|Serverless/event-driven security and injection surfaces]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* Serverless/event-driven security and injection surfaces
- **P16** · [[M73 P16 — SaaS security posture (SSPM), OAuth grant governance|SaaS security posture (SSPM), OAuth grant governance]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* SaaS security posture (SSPM), OAuth grant governance
- **P17** · [[M73 P17 — Exposure prioritization with identity context|Exposure prioritization with identity context]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* Exposure prioritization with identity context
- **P18** · [[M73 P18 — Lab|Lab]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* Lab: triage lab-cloud attack paths; remediate identity-first
- **P19** · [[M73 P19 — (Merged Addition 67|(Merged Addition 67]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* [Merged Addition 67: SaaS Security & SSPM Deep] SSPM posture, SaaS configuration baselines
- **P20** · [[M73 P20 — (Merged Addition 67|(Merged Addition 67]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* [Merged Addition 67: SaaS Security & SSPM Deep] OAuth grants, third-party app governance, token lifecycle
- **P21** · [[M73 P21 — (Merged Addition 67|(Merged Addition 67]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* [Merged Addition 67: SaaS Security & SSPM Deep] SaaS data exposure, sharing-link and DLP design
- **P22** · [[M73 P22 — (Merged Addition 67|(Merged Addition 67]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* [Merged Addition 67: SaaS Security & SSPM Deep] SaaS IR/forensics and audit-log investigation
- **P23** · [[M73 P23 — (Merged Addition 67|(Merged Addition 67]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* [Merged Addition 67: SaaS Security & SSPM Deep] Shadow SaaS discovery and sanctioning workflow
- **P24** · [[M73 P24 — (Merged Addition 67|(Merged Addition 67]] — *(2028 addition: Cloud Posture & Identity: CSPM/CIEM/CNAPP, SaaS/SSPM, Serverless)* [Merged Addition 67: SaaS Security & SSPM Deep] Lab: audit lab SaaS tenant; remediate grants and sharing
- **P25** · [[M73 P25 — Model serving/inference-server attack surface|Model serving/inference-server attack surface]] — *(2028 addition: AI Infrastructure Security: Serving, GPU, MLOps)* Model serving/inference-server attack surface
- **P26** · [[M73 P26 — GPU/multi-tenancy isolation and resource exhaustion|GPU/multi-tenancy isolation and resource exhaustion]] — *(2028 addition: AI Infrastructure Security: Serving, GPU, MLOps)* GPU/multi-tenancy isolation and resource exhaustion
- **P27** · [[M73 P27 — Training-pipeline and dataset provenance security|Training-pipeline and dataset provenance security]] — *(2028 addition: AI Infrastructure Security: Serving, GPU, MLOps)* Training-pipeline and dataset provenance security
- **P28** · [[M73 P28 — Vector-DB authorization and data-exfiltration paths|Vector-DB authorization and data-exfiltration paths]] — *(2028 addition: AI Infrastructure Security: Serving, GPU, MLOps)* Vector-DB authorization and data-exfiltration paths
- **P29** · [[M73 P29 — Model/adapter signing, registry security, cost attacks|Model/adapter signing, registry security, cost attacks]] — *(2028 addition: AI Infrastructure Security: Serving, GPU, MLOps)* Model/adapter signing, registry security, cost attacks
- **P30** · [[M73 P30 — Lab|Lab]] — *(2028 addition: AI Infrastructure Security: Serving, GPU, MLOps)* Lab: secure a lab inference deployment; test tenant isolation

### 6. Internal Technical Understanding

- IAM users/roles/policies and evaluation logic
- S3 exposure and bucket policies
- EC2 metadata service (IMDSv2)
- VPC, security groups and logging (CloudTrail)
- KMS and secrets management

### 7. Offensive Research Perspective

In a sandbox AWS account, exploit planted misconfigurations with test data, then remediate and verify with policy checks.

### 8. Defensive Perspective

Least-privilege IAM, SCPs, CloudTrail/GuardDuty, encryption and continuous config rules.

### 9. Tools and Technologies

- AWS CLI — account operations
- Prowler/ScoutSuite — config auditing
- CloudMapper concepts — attack-surface mapping
- Terraform — reproducible lab infra

### 10. Laboratory Requirements

Dedicated sandbox account, synthetic data, budget alarms, teardown after exercises. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: IAM policy evaluation exercises.
- Intermediate: find/remediate S3+IAM misconfigs.
- Advanced: detection rules from CloudTrail for attack paths.

### 12. Assessment

Blinded sandbox account scored on misconfigs found/fixed.

### 13. Expected Deliverables

- AWS audit report
- Remediated Terraform
- CloudTrail detections

### 14. Relevant Certifications

cloud security

### 15. Cross-Module Relationships

- Prerequisites/related: [[M19]]
- Phase: [[Phase I — Modern Infrastructure Security]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- AWS Security Best Practices / Well-Architected Security Pillar
- CIS AWS Foundations Benchmark
- SANS SEC510 Public Cloud Security

---

## M74 — [[M74 Index|Cloud Security II — Azure & GCP]]

> [!info] Phase I · Modern Infrastructure Security · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you attack and defend Azure/Entra and GCP, including the hybrid AD attack paths

### 2. Why This Module Matters

Azure/Entra and GCP add hybrid identity paths: on-prem compromise becomes cloud dominance if federation is weak.

### 3. Prerequisites

M73

### 4. Learning Outcomes

- you attack and defend Azure/Entra and GCP, including the hybrid AD attack paths
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M74 P01 — Azure & Entra ID Fundamentals|Azure & Entra ID Fundamentals]] — the Microsoft cloud identity model
- **P02** · [[M74 P02 — Entra ID Attacks|Entra ID Attacks]] — the cloud-identity attack paths
- **P03** · [[M74 P03 — Hybrid Identity Attacks|Hybrid Identity Attacks]] — the bridge between on-prem AD and the cloud
- **P04** · [[M74 P04 — Azure Resource Attacks|Azure Resource Attacks]] — VMs, storage, and managed identities
- **P05** · [[M74 P05 — Azure Privilege Escalation|Azure Privilege Escalation]] — role and permission abuse in Azure
- **P06** · [[M74 P06 — GCP Fundamentals|GCP Fundamentals]] — the Google Cloud model and its differences
- **P07** · [[M74 P07 — GCP IAM & Service Accounts|GCP IAM & Service Accounts]] — the GCP-specific attack surface
- **P08** · [[M74 P08 — GCP Privilege Escalation|GCP Privilege Escalation]] — the token and permission abuse paths
- **P09** · [[M74 P09 — Multi-Cloud Attack Paths|Multi-Cloud Attack Paths]] — moving across cloud providers and on-prem
- **P10** · [[M74 P10 — Cloud Detection & Response|Cloud Detection & Response]] — the defensive tooling across Azure and GCP
- **P11** · [[M74 P11 — Cloud Hardening Baselines|Cloud Hardening Baselines]] — the CIS benchmarks and secure defaults
- **P12** · [[M74 P12 — The Azure-GCP Lab|The Azure-GCP Lab]] — attack a hybrid tenant end to end (lab)

### 6. Internal Technical Understanding

- Entra ID roles, Conditional Access, PIM
- Hybrid sync and federation concepts
- GCP IAM, service accounts and org policies
- Cloud audit logging differences
- Cross-cloud identity attack paths

### 7. Offensive Research Perspective

In lab tenants/projects, test identity misconfigurations and hybrid paths with synthetic accounts, then harden.

### 8. Defensive Perspective

Conditional Access/MFA, PIM just-in-time admin, org policies and unified cloud logging.

### 9. Tools and Technologies

- Azure CLI / gcloud — administration
- ScoutSuite/Prowler — multi-cloud audit
- Microsoft Entra documentation tooling — policy review
- Terraform — reproducible lab tenant resources

### 10. Laboratory Requirements

Trial/lab tenants only, synthetic identities, cost controls and teardown. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: compare IAM models AWS/Azure/GCP.
- Intermediate: Conditional Access + PIM lab.
- Advanced: hybrid attack-path analysis with detections.

### 12. Assessment

Lab tenant audit scored on identity findings and fixes.

### 13. Expected Deliverables

- Multi-cloud IAM comparison
- Entra/GCP hardening config
- Identity detection rules

### 14. Relevant Certifications

cloud security

### 15. Cross-Module Relationships

- Prerequisites/related: [[M73]]
- Phase: [[Phase I — Modern Infrastructure Security]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Microsoft Cloud Adoption Framework security guidance
- Google Cloud Security Best Practices
- CIS Azure/GCP Benchmarks

---

## M75 — [[M75 Index|Container Security & Docker Escapes]]

> [!info] Phase I · Modern Infrastructure Security · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you attack and defend containers, including breaking out to the host

### 2. Why This Module Matters

Containers share a kernel: misconfigured privileges, sockets and capabilities turn app compromise into host compromise.

### 3. Prerequisites

M05, M73

### 4. Learning Outcomes

- you attack and defend containers, including breaking out to the host
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M75 P01 — What a Container Actually Is|What a Container Actually Is]] — namespaces and cgroups, not magic
- **P02** · [[M75 P02 — Docker Architecture|Docker Architecture]] — images, layers, the daemon, and the socket
- **P03** · [[M75 P03 — Container Misconfigurations|Container Misconfigurations]] — privileged mode, mounts, and dangerous flags
- **P04** · [[M75 P04 — Container Escape Techniques|Container Escape Techniques]] — the paths from container to host
- **P05** · [[M75 P05 — The Docker Socket|The Docker Socket]] — the single most dangerous mount
- **P06** · [[M75 P06 — Capabilities & Container Privilege|Capabilities & Container Privilege]] — the Linux caps that enable escapes
- **P07** · [[M75 P07 — Image Security|Image Security]] — vulnerable base images and embedded secrets
- **P08** · [[M75 P08 — Registry Attacks|Registry Attacks]] — poisoning and pulling from image registries
- **P09** · [[M75 P09 — Runtime Security|Runtime Security]] — Falco and detecting malicious container behavior
- **P10** · [[M75 P10 — Container Hardening|Container Hardening]] — rootless, seccomp, AppArmor, and least privilege
- **P11** · [[M75 P11 — Supply-Chain for Containers|Supply-Chain for Containers]] — signing, scanning, and provenance
- **P12** · [[M75 P12 — The Container-Escape Lab|The Container-Escape Lab]] — break out of a misconfigured container (lab)

### 6. Internal Technical Understanding

- Namespaces, cgroups and capabilities
- Image layers and supply chain
- Docker socket and privileged containers
- Seccomp/AppArmor/SELinux profiles
- Runtime detection concepts

### 7. Offensive Research Perspective

Escape a deliberately misconfigured lab container to a benign host marker, then apply least-privilege runtime settings and retest.

### 8. Defensive Perspective

Non-root users, dropped capabilities, read-only FS, image scanning/signing and runtime monitoring.

### 9. Tools and Technologies

- Docker — container lab
- Trivy — image scanning
- Falco — runtime detection
- dive — image layer inspection

### 10. Laboratory Requirements

Local Docker lab, no production images/secrets; host is a disposable VM. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: build minimal non-root image.
- Intermediate: container-escape lab + fix.
- Advanced: Falco rules for escape behaviours.

### 12. Assessment

Blinded container configs scored on escape paths and fixes.

### 13. Expected Deliverables

- Escape writeup
- Hardened Dockerfile/compose
- Falco rules

### 14. Relevant Certifications

cloud/container

### 15. Cross-Module Relationships

- Prerequisites/related: [[M05]], [[M73]]
- Phase: [[Phase I — Modern Infrastructure Security]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- CIS Docker Benchmark
- NIST SP 800-190 Application Container Security
- OWASP Docker Security Cheat Sheet

---

## M76 — [[M76 Index|Kubernetes Attack & Defense]]

> [!info] Phase I · Modern Infrastructure Security · Suggested hours: 48 · Original module preserved · Core Spine: yes

### 1. Module Overview

you attack and defend Kubernetes clusters, the backbone of modern infrastructure

### 2. Why This Module Matters

Kubernetes concentrates orchestration power in its API and RBAC; one pod should never become cluster admin.

### 3. Prerequisites

M75

### 4. Learning Outcomes

- you attack and defend Kubernetes clusters, the backbone of modern infrastructure
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M76 P01 — Kubernetes Explained|Kubernetes Explained]] — pods, nodes, and the control plane for a 10th-grader
- **P02** · [[M76 P02 — The Cluster Attack Surface|The Cluster Attack Surface]] — the API server, kubelet, and etcd
- **P03** · [[M76 P03 — RBAC in Kubernetes|RBAC in Kubernetes]] — the permission model and its misconfigurations
- **P04** · [[M76 P04 — Pod Compromise & Breakout|Pod Compromise & Breakout]] — from a foothold in one pod to the node
- **P05** · [[M76 P05 — Service Account Abuse|Service Account Abuse]] — the tokens mounted in every pod
- **P06** · [[M76 P06 — Lateral Movement in a Cluster|Lateral Movement in a Cluster]] — moving pod to pod and pod to node
- **P07** · [[M76 P07 — etcd & Secrets Attacks|etcd & Secrets Attacks]] — reaching the cluster's crown jewels
- **P08** · [[M76 P08 — Cluster Privilege Escalation|Cluster Privilege Escalation]] — from namespace to cluster admin
- **P09** · [[M76 P09 — Admission Control & Policy|Admission Control & Policy]] — OPA, Kyverno, and enforcing security
- **P10** · [[M76 P10 — Network Policy & Segmentation|Network Policy & Segmentation]] — limiting lateral movement in the cluster
- **P11** · [[M76 P11 — Detecting Cluster Attacks|Detecting Cluster Attacks]] — audit logs and runtime detection
- **P12** · [[M76 P12 — The Cluster-Compromise Lab|The Cluster-Compromise Lab]] — pod to cluster admin (lab)
- **P13** · [[M76 P13 — API server, etcd, scheduler, controller internals|API server, etcd, scheduler, controller internals]] — *(2028 addition: Kubernetes Internals & Platform Security)* API server, etcd, scheduler, controller internals
- **P14** · [[M76 P14 — CNI/CSI, service mesh, network policy enforcement|CNI/CSI, service mesh, network policy enforcement]] — *(2028 addition: Kubernetes Internals & Platform Security)* CNI/CSI, service mesh, network policy enforcement
- **P15** · [[M76 P15 — Admission control, policy engines, runtime security (eBPF)|Admission control, policy engines, runtime security (eBPF)]] — *(2028 addition: Kubernetes Internals & Platform Security)* Admission control, policy engines, runtime security (eBPF)
- **P16** · [[M76 P16 — Multi-tenancy, node compromise blast radius|Multi-tenancy, node compromise blast radius]] — *(2028 addition: Kubernetes Internals & Platform Security)* Multi-tenancy, node compromise blast radius
- **P17** · [[M76 P17 — K8s detection telemetry and audit logging|K8s detection telemetry and audit logging]] — *(2028 addition: Kubernetes Internals & Platform Security)* K8s detection telemetry and audit logging
- **P18** · [[M76 P18 — Lab|Lab]] — *(2028 addition: Kubernetes Internals & Platform Security)* Lab: harden a lab cluster; simulate node compromise and contain it

### 6. Internal Technical Understanding

- Control plane, etcd and API server
- RBAC, service accounts and tokens
- Pod security standards and network policies
- Secrets management in clusters
- Admission control and policy engines

### 7. Offensive Research Perspective

From a single lab pod, map RBAC/network paths toward cluster compromise with benign markers, then lock down policies.

### 8. Defensive Perspective

Least-privilege RBAC, network policies, Pod Security Standards, audit logging and image admission control.

### 9. Tools and Technologies

- kubectl — cluster operations
- kind/minikube — lab clusters
- kube-bench — CIS checks
- Kyverno/OPA Gatekeeper — policy
- Falco — runtime detection

### 10. Laboratory Requirements

Local kind cluster with synthetic workloads; no cloud production clusters. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: deploy app with RBAC + network policy.
- Intermediate: pod-to-cluster path analysis in lab.
- Advanced: admission policies + audit detections.

### 12. Assessment

Blinded lab cluster scored on paths found and policies enforced.

### 13. Expected Deliverables

- Cluster attack-path report
- RBAC/network policies
- Admission policy set

### 14. Relevant Certifications

CKS

### 15. Cross-Module Relationships

- Prerequisites/related: [[M75]]
- Phase: [[Phase I — Modern Infrastructure Security]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- CIS Kubernetes Benchmark
- Kubernetes security documentation
- CNCF Kubernetes security resources (CKS)

---

## M77 — [[M77 Index|DevSecOps & CI-CD Security]]

> [!info] Phase I · Modern Infrastructure Security · Suggested hours: 42 · Original module preserved · Core Spine: yes

### 1. Module Overview

you secure the pipeline that ships code, and attack the ones that aren't secured

### 2. Why This Module Matters

The pipeline ships trust: poisoned builds, leaked secrets and unsigned artefacts compromise everything downstream.

### 3. Prerequisites

M18, M75

### 4. Learning Outcomes

- you secure the pipeline that ships code, and attack the ones that aren't secured
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M77 P01 — The CI-CD Attack Surface|The CI-CD Attack Surface]] — why the pipeline is a high-value target
- **P02** · [[M77 P02 — Pipeline Poisoning|Pipeline Poisoning]] — injecting into the build to compromise everything downstream
- **P03** · [[M77 P03 — Secrets in Pipelines|Secrets in Pipelines]] — the credentials that leak through CI
- **P04** · [[M77 P04 — Supply-Chain Attacks|Supply-Chain Attacks]] — dependency confusion, typosquatting, and SolarWinds-class threats
- **P05** · [[M77 P05 — SAST|SAST]] — static analysis in the pipeline
- **P06** · [[M77 P06 — DAST & IAST|DAST & IAST]] — dynamic testing of running applications
- **P07** · [[M77 P07 — Dependency & SCA Scanning|Dependency & SCA Scanning]] — finding vulnerable libraries automatically
- **P08** · [[M77 P08 — IaC Security|IaC Security]] — scanning Terraform and Kubernetes manifests for misconfig
- **P09** · [[M77 P09 — Securing the Pipeline|Securing the Pipeline]] — least privilege, signing, and SLSA
- **P10** · [[M77 P10 — The Pipeline Lab|The Pipeline Lab]] — attack then harden a CI-CD workflow (lab)
- **P11** · [[M77 P11 — Terraform/OpenTofu state security, module provenance|Terraform/OpenTofu state security, module provenance]] — *(2028 addition: IaC & Platform Engineering Security)* Terraform/OpenTofu state security, module provenance
- **P12** · [[M77 P12 — Policy-as-code (OPA/Sentinel-style) and drift detection|Policy-as-code (OPA/Sentinel-style) and drift detection]] — *(2028 addition: IaC & Platform Engineering Security)* Policy-as-code (OPA/Sentinel-style) and drift detection
- **P13** · [[M77 P13 — GitOps security, runner hardening, OIDC federation|GitOps security, runner hardening, OIDC federation]] — *(2028 addition: IaC & Platform Engineering Security)* GitOps security, runner hardening, OIDC federation
- **P14** · [[M77 P14 — Artifact registries, image signing, admission control|Artifact registries, image signing, admission control]] — *(2028 addition: IaC & Platform Engineering Security)* Artifact registries, image signing, admission control
- **P15** · [[M77 P15 — Platform-team threat modelling|Platform-team threat modelling]] — *(2028 addition: IaC & Platform Engineering Security)* Platform-team threat modelling
- **P16** · [[M77 P16 — Lab|Lab]] — *(2028 addition: IaC & Platform Engineering Security)* Lab: secure a lab IaC pipeline; inject and detect a malicious module

### 6. Internal Technical Understanding

- CI/CD threat model (poisoned pipeline execution)
- Secrets in pipelines and OIDC federation
- Dependency confusion and typosquatting concepts
- SBOM, signing and provenance (SLSA)
- Branch protection and code review gates

### 7. Offensive Research Perspective

Compromise a deliberately vulnerable lab pipeline with benign markers, then harden with OIDC, signing and protected branches.

### 8. Defensive Perspective

Ephemeral runners, least-privilege tokens, artefact signing/verification and dependency pinning.

### 9. Tools and Technologies

- GitHub Actions/GitLab CI — lab pipelines
- Sigstore/cosign — artefact signing
- Syft/Grype — SBOM and vuln scan
- Gitleaks — secret scanning

### 10. Laboratory Requirements

Lab repos/runners only; synthetic secrets; no real signing keys. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: pipeline with SAST + secret scanning.
- Intermediate: vulnerable pipeline exploit + fix.
- Advanced: SLSA-style provenance and verification gate.

### 12. Assessment

Blinded pipeline scored on weaknesses and hardened controls.

### 13. Expected Deliverables

- Pipeline threat model
- Hardened workflow files
- SBOM + signing evidence

### 14. Relevant Certifications

DevSecOps

### 15. Cross-Module Relationships

- Prerequisites/related: [[M18]], [[M75]]
- Phase: [[Phase I — Modern Infrastructure Security]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SLSA framework
- OWASP CI/CD Security Top 10
- NIST SP 800-218 Secure Software Development Framework

---

## M78 — [[M78 Index|API Security at Production Scale]]

> [!info] Phase I · Modern Infrastructure Security · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you secure APIs at production scale, beyond the single-app assessment

### 2. Why This Module Matters

Production APIs need gateway, schema, quota and observability design beyond single-app bug hunting.

### 3. Prerequisites

M32

### 4. Learning Outcomes

- you secure APIs at production scale, beyond the single-app assessment
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M78 P01 — The OWASP API Top 10|The OWASP API Top 10]] — the production API threat model
- **P02** · [[M78 P02 — Authentication at Scale|Authentication at Scale]] — OAuth, mTLS, and service identity in production
- **P03** · [[M78 P03 — Authorization at Scale|Authorization at Scale]] — enforcing fine-grained access across services
- **P04** · [[M78 P04 — Rate Limiting & Abuse Prevention|Rate Limiting & Abuse Prevention]] — protecting against automated abuse
- **P05** · [[M78 P05 — API Gateways|API Gateways]] — the enforcement point for production API security
- **P06** · [[M78 P06 — API Discovery & Shadow APIs|API Discovery & Shadow APIs]] — finding the endpoints nobody documented
- **P07** · [[M78 P07 — GraphQL at Scale|GraphQL at Scale]] — production GraphQL security concerns
- **P08** · [[M78 P08 — API Monitoring & Detection|API Monitoring & Detection]] — spotting abuse in API telemetry
- **P09** · [[M78 P09 — API Security Testing in CI|API Security Testing in CI]] — automating API security checks
- **P10** · [[M78 P10 — The Production-API Lab|The Production-API Lab]] — design and validate production API defenses (lab)

### 6. Internal Technical Understanding

- API gateway and WAF roles
- Schema validation and contract testing
- Authentication at scale: OAuth, mTLS
- Rate limiting, quotas and abuse economics
- API observability and anomaly detection

### 7. Offensive Research Perspective

Load/abuse-test your lab API's limits and authz, then design gateway/schema/quota defences and verify.

### 8. Defensive Perspective

Positive schema security, scoped tokens, bot/abuse controls and per-client analytics.

### 9. Tools and Technologies

- Kong/NGINX — API gateway lab
- OWASP ZAP — API scanning
- k6 — load/abuse testing
- OpenAPI — schema contracts

### 10. Laboratory Requirements

Local API + gateway; synthetic clients; rate tests capped. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: OpenAPI schema + validation.
- Intermediate: gateway auth/rate-limit lab.
- Advanced: abuse-detection analytics on API logs.

### 12. Assessment

Design exercise scored on controls and measured abuse resistance.

### 13. Expected Deliverables

- Production API defence design
- Gateway configuration
- Abuse test results

### 14. Relevant Certifications

API security

### 15. Cross-Module Relationships

- Prerequisites/related: [[M32]]
- Phase: [[Phase I — Modern Infrastructure Security]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP API Security Top 10
- IETF OAuth 2.0 specifications
- NIST SP 800-204 Microservices Security

---

## M79 — [[M79 Index|Zero Trust & Enterprise IAM]]

> [!info] Phase I · Modern Infrastructure Security · Suggested hours: 54 · Original module preserved · Core Spine: yes

### 1. Module Overview

you understand and can design modern zero-trust enterprise identity architecture

### 2. Why This Module Matters

Zero trust replaces network location with identity, device and context — architecture that must still resist token theft and policy gaps.

### 3. Prerequisites

M15, M74

### 4. Learning Outcomes

- you understand and can design modern zero-trust enterprise identity architecture
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M79 P01 — What Zero Trust Actually Means|What Zero Trust Actually Means]] — never trust, always verify, beyond the buzzword
- **P02** · [[M79 P02 — The Death of the Perimeter|The Death of the Perimeter]] — why the old castle-and-moat model failed
- **P03** · [[M79 P03 — Identity as the New Perimeter|Identity as the New Perimeter]] — why IAM is the core of modern security
- **P04** · [[M79 P04 — Enterprise IAM Architecture|Enterprise IAM Architecture]] — directories, federation, and lifecycle
- **P05** · [[M79 P05 — Conditional Access & Policy|Conditional Access & Policy]] — context-aware access decisions
- **P06** · [[M79 P06 — Privileged Access Management|Privileged Access Management]] — protecting and monitoring admin accounts
- **P07** · [[M79 P07 — Microsegmentation|Microsegmentation]] — limiting lateral movement by design
- **P08** · [[M79 P08 — Device Trust & Posture|Device Trust & Posture]] — verifying the endpoint, not just the user
- **P09** · [[M79 P09 — Attacking Zero Trust|Attacking Zero Trust]] — the residual attack paths even ZT leaves open
- **P10** · [[M79 P10 — The Zero-Trust-Design Lab|The Zero-Trust-Design Lab]] — architect and stress-test a ZT model (lab)
- **P11** · [[M79 P11 — PAM vaulting, JIT elevation, session recording, break-glass|PAM vaulting, JIT elevation, session recording, break-glass]] — *(2028 addition: PAM, Secrets Management & IGA)* PAM vaulting, JIT elevation, session recording, break-glass
- **P12** · [[M79 P12 — Secrets management|Secrets management]] — *(2028 addition: PAM, Secrets Management & IGA)* Secrets management: vaults, rotation, workload secrets, SPIFFE link
- **P13** · [[M79 P13 — IGA|IGA]] — *(2028 addition: PAM, Secrets Management & IGA)* IGA: JML lifecycle, access reviews, SoD, entitlement mining
- **P14** · [[M79 P14 — Non-human identity governance (service accounts, API keys, agents)|Non-human identity governance (service accounts, API keys, agents)]] — *(2028 addition: PAM, Secrets Management & IGA)* Non-human identity governance (service accounts, API keys, agents)
- **P15** · [[M79 P15 — Metrics|Metrics]] — *(2028 addition: PAM, Secrets Management & IGA)* Metrics: standing privilege, orphan accounts, review quality
- **P16** · [[M79 P16 — Lab|Lab]] — *(2028 addition: PAM, Secrets Management & IGA)* Lab: implement JIT admin + secrets rotation in lab; audit the trail
- **P17** · [[M79 P17 — SASE/SSE components|SASE/SSE components]] — *(2028 addition: SASE, ZTNA & Secure Remote Access Architecture)* SASE/SSE components: SWG, CASB, ZTNA, FWaaS
- **P18** · [[M79 P18 — ZTNA vs VPN threat model and migration patterns|ZTNA vs VPN threat model and migration patterns]] — *(2028 addition: SASE, ZTNA & Secure Remote Access Architecture)* ZTNA vs VPN threat model and migration patterns
- **P19** · [[M79 P19 — SD-WAN security and branch architecture|SD-WAN security and branch architecture]] — *(2028 addition: SASE, ZTNA & Secure Remote Access Architecture)* SD-WAN security and branch architecture
- **P20** · [[M79 P20 — Private-access publishing and device posture integration|Private-access publishing and device posture integration]] — *(2028 addition: SASE, ZTNA & Secure Remote Access Architecture)* Private-access publishing and device posture integration
- **P21** · [[M79 P21 — Egress control and data-protection integration|Egress control and data-protection integration]] — *(2028 addition: SASE, ZTNA & Secure Remote Access Architecture)* Egress control and data-protection integration
- **P22** · [[M79 P22 — Lab|Lab]] — *(2028 addition: SASE, ZTNA & Secure Remote Access Architecture)* Lab: design ZTNA access for a lab app; test bypass and logging

### 6. Internal Technical Understanding

- Identity/device/context policy engines
- Micro-segmentation concepts
- Continuous verification and session risk
- Enterprise IAM lifecycle (joiner/mover/leaver)
- Residual attack paths in zero-trust designs

### 7. Offensive Research Perspective

Design a zero-trust architecture for a fictional enterprise and red-team the design on paper for residual paths.

### 8. Defensive Perspective

Phishing-resistant MFA, device certificates, least-privilege access and continuous session evaluation.

### 9. Tools and Technologies

- Keycloak/Entra concepts — identity provider
- OPA — policy as code
- draw.io — architecture diagrams
- Conditional Access policy review — Entra lab checks

### 10. Laboratory Requirements

Design lab with fictional org; optional Keycloak policy prototype. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map trust decisions for one application.
- Intermediate: policy-as-code prototype with tests.
- Advanced: full architecture + residual-risk register.

### 12. Assessment

Architecture review scored on threats, controls and residual paths.

### 13. Expected Deliverables

- Zero-trust architecture
- Policy code + tests
- Residual attack-path register

### 14. Relevant Certifications

enterprise security

### 15. Cross-Module Relationships

- Prerequisites/related: [[M15]], [[M74]]
- Phase: [[Phase I — Modern Infrastructure Security]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-207 Zero Trust Architecture
- Microsoft Zero Trust guidance
- CISA Zero Trust Maturity Model

---

## M80 — [[M80 Index|Mobile Security — Android]]

> [!info] Phase I · Modern Infrastructure Security · Suggested hours: 48 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you attack and defend Android apps and the platform

### 2. Why This Module Matters

Android's permission, component and storage model decides app security; reversing your own apps reveals embedded secrets and logic flaws.

### 3. Prerequisites

M11, M16

### 4. Learning Outcomes

- you attack and defend Android apps and the platform
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M80 P01 — The Android Security Model|The Android Security Model]] — the sandbox, permissions, and app isolation
- **P02** · [[M80 P02 — APK Structure|APK Structure]] — the anatomy of an Android app
- **P03** · [[M80 P03 — Static Analysis of Android Apps|Static Analysis of Android Apps]] — decompiling and reading the code
- **P04** · [[M80 P04 — Dynamic Analysis & Frida|Dynamic Analysis & Frida]] — hooking a running app to bend it
- **P05** · [[M80 P05 — Insecure Data Storage|Insecure Data Storage]] — the secrets apps leave on the device
- **P06** · [[M80 P06 — Insecure Communication|Insecure Communication]] — traffic interception and cert pinning bypass
- **P07** · [[M80 P07 — Attacking App Components|Attacking App Components]] — activities, services, and exported components
- **P08** · [[M80 P08 — Deep Links & IPC Attacks|Deep Links & IPC Attacks]] — the inter-app attack surface
- **P09** · [[M80 P09 — Root Detection & Bypass|Root Detection & Bypass]] — the cat-and-mouse of anti-tampering
- **P10** · [[M80 P10 — Android Malware Concepts|Android Malware Concepts]] — how mobile malware works, for defenders
- **P11** · [[M80 P11 — Secure Android Development|Secure Android Development]] — the defensive checklist
- **P12** · [[M80 P12 — The Android-App Lab|The Android-App Lab]] — reverse and exploit a vulnerable app (lab)
- **P13** · [[M80 P13 — Android internals|Android internals]] — *(2028 addition: Mobile Platform Internals & Enterprise Mobility)* Android internals: ART, Binder, SELinux, verified boot
- **P14** · [[M80 P14 — iOS internals|iOS internals]] — *(2028 addition: Mobile Platform Internals & Enterprise Mobility)* iOS internals: XNU, SEP, code signing, sandbox
- **P15** · [[M80 P15 — Play Integrity/App Attest and attestation design|Play Integrity/App Attest and attestation design]] — *(2028 addition: Mobile Platform Internals & Enterprise Mobility)* Play Integrity/App Attest and attestation design
- **P16** · [[M80 P16 — MDM/MAM, managed app config, conditional launch|MDM/MAM, managed app config, conditional launch]] — *(2028 addition: Mobile Platform Internals & Enterprise Mobility)* MDM/MAM, managed app config, conditional launch
- **P17** · [[M80 P17 — Baseband/SoC awareness and limits|Baseband/SoC awareness and limits]] — *(2028 addition: Mobile Platform Internals & Enterprise Mobility)* Baseband/SoC awareness and limits
- **P18** · [[M80 P18 — Lab|Lab]] — *(2028 addition: Mobile Platform Internals & Enterprise Mobility)* Lab: assess lab Android/iOS apps against MASVS; test attestation bypass defences

### 6. Internal Technical Understanding

- Android sandbox, permissions and components
- APK structure, manifest and signing
- Insecure storage and IPC (intents/providers)
- Network security config and pinning
- Root/emulator detection concepts (defensive)

### 7. Offensive Research Perspective

Reverse and attack a vulnerable lab Android app on an emulator with synthetic data, then patch storage/IPC flaws.

### 8. Defensive Perspective

Use Keystore, scoped storage, exported-component discipline and Play Integrity concepts.

### 9. Tools and Technologies

- Android Studio/emulator — lab device
- jadx — APK decompilation
- MobSF — static/dynamic analysis
- Frida concepts — runtime instrumentation of own app
- adb — device interaction

### 10. Laboratory Requirements

Emulator + intentionally vulnerable apps; no real user data. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: manifest/permission audit of lab app.
- Intermediate: storage/IPC flaw demonstration + patch.
- Advanced: full MASVS-style assessment report.

### 12. Assessment

Blinded lab APK scored on findings and fixes.

### 13. Expected Deliverables

- Android assessment report
- Patched app
- MASVS checklist

### 14. Relevant Certifications

mobile security

### 15. Cross-Module Relationships

- Prerequisites/related: [[M11]], [[M16]]
- Phase: [[Phase I — Modern Infrastructure Security]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP MASVS/MASTG
- Android security documentation
- SANS SEC575 Mobile Device Security

---

## M81 — [[M81 Index|Mobile Security — iOS]]

> [!info] Phase I · Modern Infrastructure Security · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you attack and defend iOS apps within the platform's tighter constraints

### 2. Why This Module Matters

iOS sandboxing, entitlements and code signing raise the bar; assessment focuses on storage, IPC and network trust within constraints.

### 3. Prerequisites

M80

### 4. Learning Outcomes

- you attack and defend iOS apps within the platform's tighter constraints
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M81 P01 — The iOS Security Model|The iOS Security Model]] — the tightest mainstream consumer sandbox
- **P02** · [[M81 P02 — IPA Structure & Mach-O|IPA Structure & Mach-O]] — the anatomy of an iOS app and binary
- **P03** · [[M81 P03 — Static Analysis of iOS Apps|Static Analysis of iOS Apps]] — reversing Objective-C and Swift
- **P04** · [[M81 P04 — Dynamic Analysis on iOS|Dynamic Analysis on iOS]] — Frida and instrumentation on Apple's platform
- **P05** · [[M81 P05 — Keychain & Data Protection|Keychain & Data Protection]] — how iOS stores secrets, and where it leaks
- **P06** · [[M81 P06 — Insecure Communication on iOS|Insecure Communication on iOS]] — traffic analysis and pinning bypass
- **P07** · [[M81 P07 — Jailbreak Concepts|Jailbreak Concepts]] — what jailbreaking is and why it matters to research
- **P08** · [[M81 P08 — IPC & URL Scheme Attacks|IPC & URL Scheme Attacks]] — the inter-app surface on iOS
- **P09** · [[M81 P09 — iOS Anti-Tampering|iOS Anti-Tampering]] — jailbreak detection and its bypasses
- **P10** · [[M81 P10 — Mobile Threat Landscape|Mobile Threat Landscape]] — spyware, zero-clicks, and the high-end threat
- **P11** · [[M81 P11 — Secure iOS Development|Secure iOS Development]] — the defensive checklist
- **P12** · [[M81 P12 — The iOS-App Lab|The iOS-App Lab]] — analyze a vulnerable app in a lab (lab)

### 6. Internal Technical Understanding

- iOS sandbox, entitlements and signing
- Keychain and data-protection classes
- URL schemes and universal links
- ATS and certificate pinning
- Jailbreak detection concepts (defensive)

### 7. Offensive Research Perspective

Analyse a vulnerable lab iOS app (simulator/test device you own) for storage/transport flaws with synthetic data.

### 8. Defensive Perspective

Keychain with proper accessibility, ATS enforcement, entitlements minimization and secure IPC validation.

### 9. Tools and Technologies

- Xcode/simulator — lab environment
- MobSF — iOS analysis
- class-dump/Hopper concepts — binary inspection
- OWASP MASTG tooling — test procedures

### 10. Laboratory Requirements

Own test device/simulator and lab apps only; respect platform terms. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: plist/entitlements audit.
- Intermediate: storage/transport assessment + fixes.
- Advanced: MASVS report with evidence.

### 12. Assessment

Lab app assessment scored on findings accuracy.

### 13. Expected Deliverables

- iOS assessment report
- Hardening checklist
- MASVS evidence

### 14. Relevant Certifications

mobile security

### 15. Cross-Module Relationships

- Prerequisites/related: [[M80]]
- Phase: [[Phase I — Modern Infrastructure Security]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP MASVS/MASTG
- Apple Platform Security guide
- SANS SEC575 Mobile Device Security

---

## M82 — [[M82 Index|Industrial & OT-ICS Security]]

> [!info] Phase I · Modern Infrastructure Security · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you understand ICS protocols and threats and how these critical networks are defended

### 2. Why This Module Matters

OT/ICS security protects physical processes: safety, availability and protocol trust outweigh conventional IT priorities.

### 3. Prerequisites

M03, M19

### 4. Learning Outcomes

- you understand ICS protocols and threats and how these critical networks are defended
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M82 P01 — What OT & ICS Are|What OT & ICS Are]] — the computers that run the physical world
- **P02** · [[M82 P02 — The Purdue Model|The Purdue Model]] — the reference architecture for industrial networks
- **P03** · [[M82 P03 — PLCs, RTUs & SCADA|PLCs, RTUs & SCADA]] — the devices and systems of industrial control
- **P04** · [[M82 P04 — ICS Protocols|ICS Protocols]] — Modbus, DNP3, and their complete lack of built-in security
- **P05** · [[M82 P05 — The IT-OT Convergence Risk|The IT-OT Convergence Risk]] — how office networks now reach the plant floor
- **P06** · [[M82 P06 — ICS Attack Case Studies|ICS Attack Case Studies]] — Stuxnet, Industroyer, and Triton, dissected as lessons
- **P07** · [[M82 P07 — Safety Instrumented Systems|Safety Instrumented Systems]] — the last line before physical catastrophe
- **P08** · [[M82 P08 — ICS Threat Actors|ICS Threat Actors]] — the groups that specifically target critical infrastructure
- **P09** · [[M82 P09 — Defending OT Networks|Defending OT Networks]] — segmentation, monitoring, and the OT-specific challenges
- **P10** · [[M82 P10 — ICS Incident Response|ICS Incident Response]] — responding when downtime can't be an option
- **P11** · [[M82 P11 — OT Detection & Monitoring|OT Detection & Monitoring]] — passive monitoring for fragile networks
- **P12** · [[M82 P12 — The ICS-Simulator Lab|The ICS-Simulator Lab]] — analyze industrial protocols safely (lab)

### 6. Internal Technical Understanding

- Purdue model and IT/OT segmentation
- Modbus/DNP3/OPC UA protocol concepts
- PLCs, HMIs and engineering workstations
- Safety instrumented systems concepts
- OT monitoring and anomaly detection

### 7. Offensive Research Perspective

Analyse ICS protocols in a simulator, map trust assumptions and design segmentation/monitoring without touching real plant.

### 8. Defensive Perspective

Conduits/zones, unidirectional gateways concepts, allowlisted engineering access and passive OT monitoring.

### 9. Tools and Technologies

- Wireshark — ICS protocol dissection
- OpenPLC/Factory I/O concepts — simulation
- Zeek/Suricata ICS parsers — monitoring
- GRASSMARLIN concepts — OT network mapping

### 10. Laboratory Requirements

Simulator only; never connect exercises to real industrial systems. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: Purdue-model map of a fictional plant.
- Intermediate: Modbus capture analysis in simulator.
- Advanced: OT segmentation + detection design.

### 12. Assessment

Scenario design scored on safety, segmentation and detection quality.

### 13. Expected Deliverables

- OT architecture map
- Protocol analysis
- Segmentation/detection design

### 14. Relevant Certifications

ICS security (GICSP)

### 15. Cross-Module Relationships

- Prerequisites/related: [[M03]], [[M19]]
- Phase: [[Phase I — Modern Infrastructure Security]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-82 Guide to OT Security
- IEC 62443 standards
- SANS ICS410/GICSP curriculum

---

## M105 — [[M105 Index|Distributed Systems for Security]]

> [!info] Phase I · Modern Infrastructure Security (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Kubernetes (etcd), blockchain consensus, cloud control planes and SIEM pipelines are distributed systems; failure modes are security modes.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Kubernetes (etcd), blockchain consensus, cloud control planes and SIEM pipelines are distributed systems; failure modes are security modes.

### 3. Prerequisites

M03

### 4. Learning Outcomes

- Close the verified gap: Kubernetes (etcd), blockchain consensus, cloud control planes and SIEM pipelines are distributed systems; failure modes are security modes.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M105 P01 — Replication, quorum, consensus (Raft/Paxos intuition)|Replication, quorum, consensus (Raft/Paxos intuition)]] — Replication, quorum, consensus (Raft/Paxos intuition)
- **P02** · [[M105 P02 — Consistency models, CAP trade-offs, partition behaviour|Consistency models, CAP trade-offs, partition behaviour]] — Consistency models, CAP trade-offs, partition behaviour
- **P03** · [[M105 P03 — Distributed identity, leases, fencing tokens|Distributed identity, leases, fencing tokens]] — Distributed identity, leases, fencing tokens
- **P04** · [[M105 P04 — Failure injection and split-brain security consequences|Failure injection and split-brain security consequences]] — Failure injection and split-brain security consequences
- **P05** · [[M105 P05 — Event streaming and exactly-once illusions in telemetry|Event streaming and exactly-once illusions in telemetry]] — Event streaming and exactly-once illusions in telemetry
- **P06** · [[M105 P06 — Lab|Lab]] — Lab: break a 3-node Raft lab cluster; observe auth/consistency fallout

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M03]]
- Phase: [[Phase I — Modern Infrastructure Security (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Google PCSE/SRE-adjacent paths; Wiz/Datadog platform engineering; audit §6.1/§6.5
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M108 — [[M108 Index|Entra ID & Hybrid Identity Deep]]

> [!info] Phase I · Modern Infrastructure Security (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Hybrid identity is the enterprise control plane and the top initial-access/lateral path; one shared module cannot carry it.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Hybrid identity is the enterprise control plane and the top initial-access/lateral path; one shared module cannot carry it.

### 3. Prerequisites

M40, M15

### 4. Learning Outcomes

- Close the verified gap: Hybrid identity is the enterprise control plane and the top initial-access/lateral path; one shared module cannot carry it.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M108 P01 — Entra Connect sync, federation, PTA/PHS, Seamless SSO internals|Entra Connect sync, federation, PTA/PHS, Seamless SSO internals]] — Entra Connect sync, federation, PTA/PHS, Seamless SSO internals
- **P02** · [[M108 P02 — Conditional Access design, PIM, Identity Protection risk policies|Conditional Access design, PIM, Identity Protection risk policies]] — Conditional Access design, PIM, Identity Protection risk policies
- **P03** · [[M108 P03 — Token architecture, PRT, device compliance signals|Token architecture, PRT, device compliance signals]] — Token architecture, PRT, device compliance signals
- **P04** · [[M108 P04 — Hybrid attack paths and detection (authorized lab)|Hybrid attack paths and detection (authorized lab)]] — Hybrid attack paths and detection (authorized lab)
- **P05** · [[M108 P05 — Break-glass, tenant governance, cross-tenant access|Break-glass, tenant governance, cross-tenant access]] — Break-glass, tenant governance, cross-tenant access
- **P06** · [[M108 P06 — Lab|Lab]] — Lab: attack and defend a hybrid lab tenant; detection rules for each path

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M15]], [[M40]]
- Phase: [[Phase I — Modern Infrastructure Security (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Altered CARTP/CARTE; SpecterOps Azure/Identity-Driven; Microsoft SC-300/SC-500; SANS SEC559
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M109 — [[M109 Index|Network Defense Engineering]]

> [!info] Phase I · Modern Infrastructure Security (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: The MOC attacks networks expertly and defends them barely; NGFW/IDS/NAC/WAF/segmentation design is core senior work.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: The MOC attacks networks expertly and defends them barely; NGFW/IDS/NAC/WAF/segmentation design is core senior work.

### 3. Prerequisites

M03, M04

### 4. Learning Outcomes

- Close the verified gap: The MOC attacks networks expertly and defends them barely; NGFW/IDS/NAC/WAF/segmentation design is core senior work.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M109 P01 — NGFW policy engineering, TLS inspection trade-offs, rule lifecycle|NGFW policy engineering, TLS inspection trade-offs, rule lifecycle]] — NGFW policy engineering, TLS inspection trade-offs, rule lifecycle
- **P02** · [[M109 P02 — IDS/IPS placement, signature tuning, evasion-aware validation|IDS/IPS placement, signature tuning, evasion-aware validation]] — IDS/IPS placement, signature tuning, evasion-aware validation
- **P03** · [[M109 P03 — NAC/802.1X wired+wireless, posture, bypass defence|NAC/802.1X wired+wireless, posture, bypass defence]] — NAC/802.1X wired+wireless, posture, bypass defence
- **P04** · [[M109 P04 — WAF rules, virtual patching, API gateway overlap|WAF rules, virtual patching, API gateway overlap]] — WAF rules, virtual patching, API gateway overlap
- **P05** · [[M109 P05 — Segmentation/microsegmentation design and validation testing|Segmentation/microsegmentation design and validation testing]] — Segmentation/microsegmentation design and validation testing
- **P06** · [[M109 P06 — Lab|Lab]] — Lab: build and validate a segmented lab network; purple-test each control

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M03]], [[M04]]
- Phase: [[Phase I — Modern Infrastructure Security (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Fortinet NSE 4–7; Palo Alto NGFW Engineer; Check Point CCSA/CCSE; Cisco CCNP Security; SANS SEC503/511
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M112 — [[M112 Index|Cloud Architecture & Landing Zones (AWS/Azure/GCP)]]

> [!info] Phase I · Modern Infrastructure Security (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Attacking cloud without landing-zone architecture produces findings without fixes; guardrail design is senior cloud security.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Attacking cloud without landing-zone architecture produces findings without fixes; guardrail design is senior cloud security.

### 3. Prerequisites

M19

### 4. Learning Outcomes

- Close the verified gap: Attacking cloud without landing-zone architecture produces findings without fixes; guardrail design is senior cloud security.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M112 P01 — Multi-account/subscription/project design, org policies/SCPs|Multi-account/subscription/project design, org policies/SCPs]] — Multi-account/subscription/project design, org policies/SCPs
- **P02** · [[M112 P02 — Cloud networking|Cloud networking]] — Cloud networking: VPC/VNet, private endpoints, egress, DNS
- **P03** · [[M112 P03 — Identity federation and workload identity architecture|Identity federation and workload identity architecture]] — Identity federation and workload identity architecture
- **P04** · [[M112 P04 — Guardrails|Guardrails]] — Guardrails: preventive/detective controls, policy-as-code
- **P05** · [[M112 P05 — Network segmentation and inspection in cloud|Network segmentation and inspection in cloud]] — Network segmentation and inspection in cloud
- **P06** · [[M112 P06 — Lab|Lab]] — Lab: build a guarded lab landing zone; attempt and detect policy bypass

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M19]]
- Phase: [[Phase I — Modern Infrastructure Security (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SANS SEC549/510; AWS Security Engineer plan; Microsoft SC-100/SC-500; Google PCSE
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M113 — [[M113 Index|Cloud Detection, IR & Forensics]]

> [!info] Phase I · Modern Infrastructure Security (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Cloud incidents are investigated in control-plane logs and snapshots, not disk images; MOC cloud IR/forensics is absent.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Cloud incidents are investigated in control-plane logs and snapshots, not disk images; MOC cloud IR/forensics is absent.

### 3. Prerequisites

M73, M89

### 4. Learning Outcomes

- Close the verified gap: Cloud incidents are investigated in control-plane logs and snapshots, not disk images; MOC cloud IR/forensics is absent.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M113 P01 — Control-plane log forensics (CloudTrail/Activity/Audit)|Control-plane log forensics (CloudTrail/Activity/Audit)]] — Control-plane log forensics (CloudTrail/Activity/Audit)
- **P02** · [[M113 P02 — Workload snapshot, memory and container forensics|Workload snapshot, memory and container forensics]] — Workload snapshot, memory and container forensics
- **P03** · [[M113 P03 — IdP/SaaS log investigation and token-theft timelines|IdP/SaaS log investigation and token-theft timelines]] — IdP/SaaS log investigation and token-theft timelines
- **P04** · [[M113 P04 — Cloud containment|Cloud containment]] — Cloud containment: credential revocation, isolation, key rotation
- **P05** · [[M113 P05 — Evidence preservation across accounts/regions|Evidence preservation across accounts/regions]] — Evidence preservation across accounts/regions
- **P06** · [[M113 P06 — Lab|Lab]] — Lab: investigate a simulated lab-cloud intrusion end-to-end

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M73]], [[M89]]
- Phase: [[Phase I — Modern Infrastructure Security (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SANS FOR509; Mandiant IR in Google Cloud; CyberDefenders cloud forensics; Wiz Defend; Datadog Cloud SIEM
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M118 — [[M118 Index|OT/ICS Deep: IEC 62443, OPC UA, Protocols, Safety Lifecycle]]

> [!info] Phase I · Modern Infrastructure Security (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: One module cannot carry process safety, 62443 design, protocol labs and OT IR; OT is a full specialization track.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: One module cannot carry process safety, 62443 design, protocol labs and OT IR; OT is a full specialization track.

### 3. Prerequisites

M82

### 4. Learning Outcomes

- Close the verified gap: One module cannot carry process safety, 62443 design, protocol labs and OT IR; OT is a full specialization track.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M118 P01 — Process/safety first|Process/safety first]] — Process/safety first: hazards, SIS, consequence-driven defence (CCE)
- **P02** · [[M118 P02 — IEC 62443 zones/conduits, SL-T/SL-A, lifecycle, CRS|IEC 62443 zones/conduits, SL-T/SL-A, lifecycle, CRS]] — IEC 62443 zones/conduits, SL-T/SL-A, lifecycle, CRS
- **P03** · [[M118 P03 — Modbus/DNP3/IEC 61850/OPC UA protocol labs (GRFICS-style range)|Modbus/DNP3/IEC 61850/OPC UA protocol labs (GRFICS-style range)]] — Modbus/DNP3/IEC 61850/OPC UA protocol labs (GRFICS-style range)
- **P04** · [[M118 P04 — OT asset inventory without active scanning, passive monitoring|OT asset inventory without active scanning, passive monitoring]] — OT asset inventory without active scanning, passive monitoring
- **P05** · [[M118 P05 — OT IR/recovery, manual operations, controller backup/restore|OT IR/recovery, manual operations, controller backup/restore]] — OT IR/recovery, manual operations, controller backup/restore
- **P06** · [[M118 P06 — Vendor remote-access governance and OT supply chain|Vendor remote-access governance and OT supply chain]] — Vendor remote-access governance and OT supply chain

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M82]]
- Phase: [[Phase I — Modern Infrastructure Security (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SANS ICS410/515/612/613; ISA/IEC 62443 IC32–IC37; CISA/INL 301/311; Dragos; GRFICS; CompTIA SecOT+
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---


---

# PHASE J — Defensive Security & DFIR (M83, M84, M85, M86, M87, M88, M89, M90, M91, M92, M114, M115, M123)

> [!abstract] Phase goal
> Defensive security, SOC, detection, DFIR. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M83 — [[M83 Index|Blue Team Fundamentals & Defense Mindset]]

> [!info] Phase J · Defensive Security & DFIR · Suggested hours: 42 · Original module preserved · Core Spine: yes

### 1. Module Overview

you think like a defender and understand the full defensive stack

### 2. Why This Module Matters

Defence is a system, not a product: asset knowledge, logging, segmentation and response readiness decide outcomes.

### 3. Prerequisites

Phase C–G awareness

### 4. Learning Outcomes

- you think like a defender and understand the full defensive stack
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M83 P01 — The Defender's Mindset|The Defender's Mindset]] — assume breach, defense in depth, and thinking in graphs
- **P02** · [[M83 P02 — The Defensive Stack|The Defensive Stack]] — prevention, detection, and response layers
- **P03** · [[M83 P03 — The Attack Surface from the Inside|The Attack Surface from the Inside]] — seeing your own environment as a target
- **P04** · [[M83 P04 — Security Controls|Security Controls]] — the taxonomy of controls and where each fits
- **P05** · [[M83 P05 — Telemetry Sources|Telemetry Sources]] — the logs and sensors that feed detection
- **P06** · [[M83 P06 — The Detection Maturity Model|The Detection Maturity Model]] — from no visibility to threat-informed defense
- **P07** · [[M83 P07 — Defense in Depth in Practice|Defense in Depth in Practice]] — layering controls against a real attack chain
- **P08** · [[M83 P08 — Asset & Attack-Surface Management|Asset & Attack-Surface Management]] — you can't defend what you don't know you have
- **P09** · [[M83 P09 — Purple-Team Thinking|Purple-Team Thinking]] — closing the loop between red and blue
- **P10** · [[M83 P10 — The Defense-Mapping Lab|The Defense-Mapping Lab]] — map defenses to your own prior attacks (lab)
- **P11** · [[M83 P11 — Deception strategy|Deception strategy]] — *(2028 addition: Deception Engineering)* Deception strategy: See-Think-Do style design
- **P12** · [[M83 P12 — Honey services, tokens, credentials, documents|Honey services, tokens, credentials, documents]] — *(2028 addition: Deception Engineering)* Honey services, tokens, credentials, documents
- **P13** · [[M83 P13 — Anti-Kerberoasting/LLMNR-style identity deception (lab)|Anti-Kerberoasting/LLMNR-style identity deception (lab)]] — *(2028 addition: Deception Engineering)* Anti-Kerberoasting/LLMNR-style identity deception (lab)
- **P14** · [[M83 P14 — Deception telemetry, alert triage, attacker interaction safety|Deception telemetry, alert triage, attacker interaction safety]] — *(2028 addition: Deception Engineering)* Deception telemetry, alert triage, attacker interaction safety
- **P15** · [[M83 P15 — Measuring deception value and avoiding self-deception|Measuring deception value and avoiding self-deception]] — *(2028 addition: Deception Engineering)* Measuring deception value and avoiding self-deception
- **P16** · [[M83 P16 — Lab|Lab]] — *(2028 addition: Deception Engineering)* Lab: deploy honeypots/tokens in M12 range; hunt interactions

### 6. Internal Technical Understanding

- Defensive stack layers and coverage
- Asset inventory and attack-surface management
- Logging completeness and time sync
- Prevent/detect/respond balance
- Metrics that matter vs vanity metrics

### 7. Offensive Research Perspective

Map your lab's defences against attacks you already ran and identify uncovered techniques.

### 8. Defensive Perspective

Prioritize coverage by ATT&CK prevalence, fix logging gaps and rehearse response before buying tools.

### 9. Tools and Technologies

- MITRE ATT&CK Navigator — coverage
- Wazuh/Security Onion — lab defence stack
- osquery — endpoint inventory
- Atomic Red Team — coverage validation tests

### 10. Laboratory Requirements

Your segmented lab as the defended estate; benign atomic tests for validation. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: inventory lab assets and logs.
- Intermediate: coverage map vs prior attacks.
- Advanced: defence improvement roadmap with metrics.

### 12. Assessment

Coverage assessment scored against reference technique set.

### 13. Expected Deliverables

- Defence coverage map
- Logging gap list
- Improvement roadmap

### 14. Relevant Certifications

Blue Team Level

### 15. Cross-Module Relationships

- Phase: [[Phase J — Defensive Security & DFIR]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST Cybersecurity Framework
- CIS Controls v8
- SANS SEC504/SEC511

---

## M84 — [[M84 Index|SOC Operations]]

> [!info] Phase J · Defensive Security & DFIR · Suggested hours: 42 · Original module preserved · Core Spine: yes

### 1. Module Overview

you operate as a SOC analyst — triaging alerts and escalating real incidents

### 2. Why This Module Matters

SOC work is triage under uncertainty: severity, context and escalation discipline separate signal from alert fatigue.

### 3. Prerequisites

M83

### 4. Learning Outcomes

- you operate as a SOC analyst — triaging alerts and escalating real incidents
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M84 P01 — What a SOC Does|What a SOC Does]] — the security operations center and its rhythm
- **P02** · [[M84 P02 — The Alert Lifecycle|The Alert Lifecycle]] — from signal to triage to escalation
- **P03** · [[M84 P03 — Triage Fundamentals|Triage Fundamentals]] — separating true positives from the noise
- **P04** · [[M84 P04 — Analyst Tiers & Escalation|Analyst Tiers & Escalation]] — how a SOC is structured and work flows
- **P05** · [[M84 P05 — Investigating an Alert|Investigating an Alert]] — the pivots that reveal what actually happened
- **P06** · [[M84 P06 — Playbooks & Runbooks|Playbooks & Runbooks]] — the documented response to common scenarios
- **P07** · [[M84 P07 — Metrics & MTTR|Metrics & MTTR]] — measuring a SOC without gaming the numbers
- **P08** · [[M84 P08 — Alert Fatigue & Tuning|Alert Fatigue & Tuning]] — the human factor and the fight against noise
- **P09** · [[M84 P09 — Case Management|Case Management]] — tracking incidents from open to closed
- **P10** · [[M84 P10 — The SOC-Shift Lab|The SOC-Shift Lab]] — triage a stream of simulated alerts (lab)
- **P11** · [[M84 P11 — Investigation theory|Investigation theory]] — *(2028 addition: Investigation Theory & Analyst Craft)* Investigation theory: hypothesis, evidence, alternative explanations
- **P12** · [[M84 P12 — Hunting systematics|Hunting systematics]] — *(2028 addition: Investigation Theory & Analyst Craft)* Hunting systematics: attack-based vs data-based, anomaly taxonomy
- **P13** · [[M84 P13 — Analyst CLI/regex/query craft across platforms|Analyst CLI/regex/query craft across platforms]] — *(2028 addition: Investigation Theory & Analyst Craft)* Analyst CLI/regex/query craft across platforms
- **P14** · [[M84 P14 — Case notes, timelines, handover and report writing|Case notes, timelines, handover and report writing]] — *(2028 addition: Investigation Theory & Analyst Craft)* Case notes, timelines, handover and report writing
- **P15** · [[M84 P15 — Cognitive bias and decision quality under pressure|Cognitive bias and decision quality under pressure]] — *(2028 addition: Investigation Theory & Analyst Craft)* Cognitive bias and decision quality under pressure
- **P16** · [[M84 P16 — Lab|Lab]] — *(2028 addition: Investigation Theory & Analyst Craft)* Lab: investigate ambiguous lab case; defend conclusions with evidence

### 6. Internal Technical Understanding

- Alert triage and severity models
- SIEM/EDR/email queue workflows
- Escalation and incident declaration criteria
- Shift handover and documentation
- Analyst metrics and burnout management

### 7. Offensive Research Perspective

Run a simulated alert shift, triage with evidence and escalate true incidents with clear timelines.

### 8. Defensive Perspective

Tune noisy rules, enrich alerts with asset/identity context and automate enrichment.

### 9. Tools and Technologies

- Security Onion/Wazuh — alert queues
- TheHive concepts — case management
- MISP — intel context
- Sigma — alert rule context during triage

### 10. Laboratory Requirements

Simulated alerts/datasets only; no real user data. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: triage ten alerts with rationale.
- Intermediate: full shift simulation with handover.
- Advanced: tuning proposal from false-positive analysis.

### 12. Assessment

Blinded alert set scored on triage accuracy and escalation quality.

### 13. Expected Deliverables

- Triage log
- Escalation reports
- Tuning proposals

### 14. Relevant Certifications

Blue Team Level

### 15. Cross-Module Relationships

- Prerequisites/related: [[M83]]
- Phase: [[Phase J — Defensive Security & DFIR]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SANS SEC450 SOC Analyst / SEC511
- NIST SP 800-61 Incident Handling
- Blue Team Level 1 (Security Blue Team)

---

## M85 — [[M85 Index|SIEM Engineering — Splunk & ELK]]

> [!info] Phase J · Defensive Security & DFIR · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you ingest, normalize, and query security data and build detection content in a SIEM

### 2. Why This Module Matters

SIEM engineering is data engineering for security: parsing, normalization and query performance decide detection quality.

### 3. Prerequisites

M84

### 4. Learning Outcomes

- you ingest, normalize, and query security data and build detection content in a SIEM
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M85 P01 — What a SIEM Is|What a SIEM Is]] — the central nervous system of a SOC
- **P02** · [[M85 P02 — Log Ingestion & Pipelines|Log Ingestion & Pipelines]] — getting data in from everywhere
- **P03** · [[M85 P03 — Parsing & Normalization|Parsing & Normalization]] — turning chaos into queryable fields
- **P04** · [[M85 P04 — Data Models & Schemas|Data Models & Schemas]] — CIM, ECS, and consistent data
- **P05** · [[M85 P05 — Splunk & SPL|Splunk & SPL]] — searching and correlating at scale
- **P06** · [[M85 P06 — The Elastic Stack|The Elastic Stack]] — Elasticsearch, Logstash, Kibana for security
- **P07** · [[M85 P07 — Writing Correlation Searches|Writing Correlation Searches]] — turning data into alerts
- **P08** · [[M85 P08 — Dashboards & Visualization|Dashboards & Visualization]] — making the data tell the story
- **P09** · [[M85 P09 — SIEM Performance & Cost|SIEM Performance & Cost]] — the operational reality of data at scale
- **P10** · [[M85 P10 — Log Retention & Compliance|Log Retention & Compliance]] — keeping the right data for the right time
- **P11** · [[M85 P11 — SIEM Use-Case Development|SIEM Use-Case Development]] — building a detection program, not just rules
- **P12** · [[M85 P12 — The SIEM-Build Lab|The SIEM-Build Lab]] — pipeline plus detections against attack data (lab)

### 6. Internal Technical Understanding

- Log sources and ingestion pipelines
- Parsing/normalization (CIM/ECS concepts)
- Indexing, retention and cost trade-offs
- Search/query languages (SPL/KQL/Lucene)
- Detection content lifecycle

### 7. Offensive Research Perspective

Build a working pipeline from lab endpoints/network into Splunk/ELK and write detections against your own attack data.

### 8. Defensive Perspective

Validate source completeness, normalize fields and monitor pipeline health as a security control.

### 9. Tools and Technologies

- Splunk — SIEM queries/detections
- Elastic Stack — ingestion/search
- Logstash/Vector — pipelines
- Sysmon/Zeek — telemetry sources

### 10. Laboratory Requirements

Lab telemetry only; synthetic users/hosts. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: ingest and search one log source.
- Intermediate: normalized multi-source pipeline.
- Advanced: detections + pipeline health dashboard.

### 12. Assessment

Unseen dataset queried under time, scored on answers.

### 13. Expected Deliverables

- SIEM pipeline config
- Detection searches
- Data-source matrix

### 14. Relevant Certifications

Splunk/GCIA

### 15. Cross-Module Relationships

- Prerequisites/related: [[M84]]
- Phase: [[Phase J — Defensive Security & DFIR]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Splunk documentation/training
- Elastic Security documentation
- SANS SEC511 Continuous Monitoring

---

## M86 — [[M86 Index|Detection Engineering — Sigma & Log Analysis]]

> [!info] Phase J · Defensive Security & DFIR · Suggested hours: 72 · Original module preserved · Core Spine: yes

### 1. Module Overview

you engineer high-fidelity detections mapped to real adversary behavior

### 2. Why This Module Matters

Detection engineering turns adversary behaviour into high-fidelity, tested rules — the blue team's core craft.

### 3. Prerequisites

M85, M24

### 4. Learning Outcomes

- you engineer high-fidelity detections mapped to real adversary behavior
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M86 P01 — What Detection Engineering Is|What Detection Engineering Is]] — building detections as a software discipline
- **P02** · [[M86 P02 — The Detection Lifecycle|The Detection Lifecycle]] — from idea to deployed, tuned rule
- **P03** · [[M86 P03 — Sigma Rules|Sigma Rules]] — the portable detection language
- **P04** · [[M86 P04 — Detecting ATT&CK Techniques|Detecting ATT&CK Techniques]] — turning the matrix into coverage
- **P05** · [[M86 P05 — Windows Event Log Analysis|Windows Event Log Analysis]] — the richest detection source on Windows
- **P06** · [[M86 P06 — Sysmon|Sysmon]] — the free sensor that transforms endpoint visibility
- **P07** · [[M86 P07 — Log Analysis at Scale|Log Analysis at Scale]] — finding the needle across billions of events
- **P08** · [[M86 P08 — Detection Quality|Detection Quality]] — fidelity, coverage, and reducing false positives
- **P09** · [[M86 P09 — Testing & Validating Detections|Testing & Validating Detections]] — Atomic Red Team and proving a rule works
- **P10** · [[M86 P10 — Detection-as-Code|Detection-as-Code]] — versioning, CI, and managing detections like software
- **P11** · [[M86 P11 — The Detection Gap Analysis|The Detection Gap Analysis]] — knowing what you can't see
- **P12** · [[M86 P12 — The Detection-Engineering Lab|The Detection-Engineering Lab]] — cover your own Phase E attacks with detections (lab)
- **P13** · [[M86 P13 — Entra/AD/Okta detection content and risk signals|Entra/AD/Okta detection content and risk signals]] — *(2028 addition: Identity, Cloud & SaaS Detection Engineering)* Entra/AD/Okta detection content and risk signals
- **P14** · [[M86 P14 — Cloud control-plane detections and attack-path alerting|Cloud control-plane detections and attack-path alerting]] — *(2028 addition: Identity, Cloud & SaaS Detection Engineering)* Cloud control-plane detections and attack-path alerting
- **P15** · [[M86 P15 — SaaS/OAuth-grant abuse detection|SaaS/OAuth-grant abuse detection]] — *(2028 addition: Identity, Cloud & SaaS Detection Engineering)* SaaS/OAuth-grant abuse detection
- **P16** · [[M86 P16 — Token-theft and session-hijack analytics|Token-theft and session-hijack analytics]] — *(2028 addition: Identity, Cloud & SaaS Detection Engineering)* Token-theft and session-hijack analytics
- **P17** · [[M86 P17 — Detection coverage mapping for identity techniques|Detection coverage mapping for identity techniques]] — *(2028 addition: Identity, Cloud & SaaS Detection Engineering)* Detection coverage mapping for identity techniques
- **P18** · [[M86 P18 — Lab|Lab]] — *(2028 addition: Identity, Cloud & SaaS Detection Engineering)* Lab: build identity detections; validate with authorized lab emulation
- **P19** · [[M86 P19 — Detection lifecycle|Detection lifecycle]] — *(2028 addition: Detection-as-Code Lifecycle & Emulation Testing)* Detection lifecycle: threat model → author → test → deploy → tune → retire
- **P20** · [[M86 P20 — Sigma/YARA/KQL/YARA-L in Git with review workflow|Sigma/YARA/KQL/YARA-L in Git with review workflow]] — *(2028 addition: Detection-as-Code Lifecycle & Emulation Testing)* Sigma/YARA/KQL/YARA-L in Git with review workflow
- **P21** · [[M86 P21 — Atomic emulation and regression testing (authorized lab)|Atomic emulation and regression testing (authorized lab)]] — *(2028 addition: Detection-as-Code Lifecycle & Emulation Testing)* Atomic emulation and regression testing (authorized lab)
- **P22** · [[M86 P22 — False-positive economics and alert-quality metrics|False-positive economics and alert-quality metrics]] — *(2028 addition: Detection-as-Code Lifecycle & Emulation Testing)* False-positive economics and alert-quality metrics
- **P23** · [[M86 P23 — Coverage mapping|Coverage mapping]] — *(2028 addition: Detection-as-Code Lifecycle & Emulation Testing)* Coverage mapping: ATT&CK/DeTT&CT, gap prioritization
- **P24** · [[M86 P24 — Lab|Lab]] — *(2028 addition: Detection-as-Code Lifecycle & Emulation Testing)* Lab: ship a detection through full lifecycle; break it with emulation, fix it
- **P25** · [[M86 P25 — AI-assisted source-code auditing with human verification loops|AI-assisted source-code auditing with human verification loops]] — *(2028 addition: AI-Assisted Auditing, Detection & SOC Workflows)* AI-assisted source-code auditing with human verification loops
- **P26** · [[M86 P26 — LLM-assisted detection authoring and rule evaluation|LLM-assisted detection authoring and rule evaluation]] — *(2028 addition: AI-Assisted Auditing, Detection & SOC Workflows)* LLM-assisted detection authoring and rule evaluation
- **P27** · [[M86 P27 — SOC triage copilots|SOC triage copilots]] — *(2028 addition: AI-Assisted Auditing, Detection & SOC Workflows)* SOC triage copilots: data boundaries, PII/secrets handling, audit trails
- **P28** · [[M86 P28 — Evaluating AI assistants|Evaluating AI assistants]] — *(2028 addition: AI-Assisted Auditing, Detection & SOC Workflows)* Evaluating AI assistants: benchmarks, hallucination/false-confidence failure modes
- **P29** · [[M86 P29 — Prompt/tool-use security inside defensive workflows|Prompt/tool-use security inside defensive workflows]] — *(2028 addition: AI-Assisted Auditing, Detection & SOC Workflows)* Prompt/tool-use security inside defensive workflows
- **P30** · [[M86 P30 — Lab|Lab]] — *(2028 addition: AI-Assisted Auditing, Detection & SOC Workflows)* Lab: audit a lab codebase with and without AI assistance; measure precision/recall and verify every finding

### 6. Internal Technical Understanding

- Sigma rule structure and conversion
- Log-source requirements per technique
- False-positive tuning and allowlists
- Detection testing with atomics
- Coverage mapping to ATT&CK

### 7. Offensive Research Perspective

Write detections for techniques from your Phase E lab attacks and validate each with benign atomic tests.

### 8. Defensive Perspective

Version rules as code, test in CI and measure precision/recall on lab data.

### 9. Tools and Technologies

- Sigma — portable detections
- Atomic Red Team — validation tests
- Splunk/Elastic — rule execution
- Git — detection-as-code

### 10. Laboratory Requirements

Lab telemetry from benign simulations; no production data. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: one Sigma rule + atomic test.
- Intermediate: detection pack for five techniques.
- Advanced: CI-tested rules with FP metrics.

### 12. Assessment

Blinded technique set scored on detection coverage/precision.

### 13. Expected Deliverables

- Sigma detection pack
- Validation results
- Coverage map

### 14. Relevant Certifications

GCDA

### 15. Cross-Module Relationships

- Prerequisites/related: [[M24]], [[M85]]
- Phase: [[Phase J — Defensive Security & DFIR]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Sigma project documentation
- MITRE ATT&CK
- SANS SEC555 SIEM with Tactical Analytics

---

## M87 — [[M87 Index|Endpoint Security — EDR-XDR Internals]]

> [!info] Phase J · Defensive Security & DFIR · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you understand how EDR works from the inside — its sensors, its blind spots, and how to maximize its coverage

### 2. Why This Module Matters

EDR internals — sensors, ETW, callbacks and cloud analytics — explain both coverage and blind spots.

### 3. Prerequisites

M06, M54

### 4. Learning Outcomes

- you understand how EDR works from the inside — its sensors, its blind spots, and how to maximize its coverage
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M87 P01 — What EDR Actually Does|What EDR Actually Does]] — the endpoint sensor demystified
- **P02** · [[M87 P02 — EDR Architecture|EDR Architecture]] — agents, sensors, and cloud analytics
- **P03** · [[M87 P03 — Kernel Callbacks & Hooks|Kernel Callbacks & Hooks]] — how EDR observes the system
- **P04** · [[M87 P04 — ETW|ETW]] — the Windows telemetry firehose EDRs consume
- **P05** · [[M87 P05 — eBPF for Endpoint Telemetry|eBPF for Endpoint Telemetry]] — the modern Linux observation layer
- **P06** · [[M87 P06 — Behavioral Detection|Behavioral Detection]] — how EDRs reason about sequences of actions
- **P07** · [[M87 P07 — EDR Blind Spots|EDR Blind Spots]] — where sensors don't see, and why it matters
- **P08** · [[M87 P08 — Understanding Evasion as a Defender|Understanding Evasion as a Defender]] — applying M55 to improve coverage
- **P09** · [[M87 P09 — XDR & Correlation|XDR & Correlation]] — extending detection across endpoint, network, and cloud
- **P10** · [[M87 P10 — Tuning & Response Actions|Tuning & Response Actions]] — from detection to automated containment
- **P11** · [[M87 P11 — Deploying EDR at Scale|Deploying EDR at Scale]] — the operational reality across thousands of hosts
- **P12** · [[M87 P12 — The EDR-Coverage Lab|The EDR-Coverage Lab]] — instrument and test an endpoint sensor (lab)

### 6. Internal Technical Understanding

- Kernel callbacks and minifilters concepts
- ETW providers and AMSI
- Behavioural analytics and ML scoring concepts
- Tamper protection and sensor health
- XDR correlation across email/identity/network

### 7. Offensive Research Perspective

Instrument a lab endpoint with open-source EDR/telemetry and test coverage against benign technique simulations.

### 8. Defensive Perspective

Ensure sensor coverage/health, tune exclusions tightly and forward telemetry to SIEM.

### 9. Tools and Technologies

- Wazuh — open-source endpoint security
- Sysmon — sensor telemetry
- Velociraptor — endpoint visibility
- Elastic Defend concepts — EDR behaviour

### 10. Laboratory Requirements

Lab endpoints, benign atomics, snapshot revert. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map EDR sensors to ATT&CK techniques.
- Intermediate: coverage test with atomics.
- Advanced: blind-spot analysis + compensating detections.

### 12. Assessment

Technique set scored on telemetry visibility achieved.

### 13. Expected Deliverables

- EDR coverage matrix
- Sensor configuration
- Blind-spot compensations

### 14. Relevant Certifications

endpoint security

### 15. Cross-Module Relationships

- Prerequisites/related: [[M06]], [[M54]]
- Phase: [[Phase J — Defensive Security & DFIR]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- MITRE ATT&CK Evaluations
- Elastic/Microsoft Defender documentation
- SANS FOR508/SEC504

---

## M88 — [[M88 Index|Threat Hunting]]

> [!info] Phase J · Defensive Security & DFIR · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you proactively hunt adversaries who slipped past the alerts

### 2. Why This Module Matters

Threat hunting finds what alerts missed: hypothesis, data and adversary knowledge combined proactively.

### 3. Prerequisites

M86, M24

### 4. Learning Outcomes

- you proactively hunt adversaries who slipped past the alerts
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M88 P01 — What Threat Hunting Is|What Threat Hunting Is]] — finding what alerts missed, proactively
- **P02** · [[M88 P02 — The Hunt Loop|The Hunt Loop]] — hypothesis, hunt, discover, refine
- **P03** · [[M88 P03 — Hypothesis-Driven Hunting|Hypothesis-Driven Hunting]] — building on ATT&CK and threat intel
- **P04** · [[M88 P04 — Behavioral & Anomaly Analysis|Behavioral & Anomaly Analysis]] — finding the abnormal in the baseline
- **P05** · [[M88 P05 — Hunting for C2|Hunting for C2]] — beacon analysis and finding the channel
- **P06** · [[M88 P06 — Hunting for Persistence|Hunting for Persistence]] — the durable footholds attackers plant
- **P07** · [[M88 P07 — Hunting for Lateral Movement|Hunting for Lateral Movement]] — the tracks left crossing a network
- **P08** · [[M88 P08 — Data Stacking & Frequency Analysis|Data Stacking & Frequency Analysis]] — the least-frequent-occurrence technique
- **P09** · [[M88 P09 — Turning Hunts into Detections|Turning Hunts into Detections]] — operationalizing what you find
- **P10** · [[M88 P10 — Measuring a Hunt Program|Measuring a Hunt Program]] — coverage and improvement over time
- **P11** · [[M88 P11 — Threat-Intel-Driven Hunting|Threat-Intel-Driven Hunting]] — hunting specific adversaries by their TTPs
- **P12** · [[M88 P12 — The Threat-Hunt Lab|The Threat-Hunt Lab]] — run a full hunt against a compromised environment (lab)

### 6. Internal Technical Understanding

- Hypothesis-driven vs indicator hunting
- Baseline and anomaly analysis
- Hunt data sources: EDR, DNS, proxy, auth
- Stack counting and rarity analysis
- Hunt-to-detection feedback loop

### 7. Offensive Research Perspective

Run a hypothesis-driven hunt in a compromised lab dataset and convert findings into permanent detections.

### 8. Defensive Perspective

Institutionalize hunts by technique prevalence and feed results into detection engineering.

### 9. Tools and Technologies

- Splunk/Elastic — hunt queries
- Velociraptor — endpoint hunts
- ATT&CK Navigator — hunt planning
- Jupyter — hunt notebooks

### 10. Laboratory Requirements

Lab/compromised-simulation datasets with synthetic identities. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: rarity analysis on process/DNS data.
- Intermediate: full hypothesis hunt with report.
- Advanced: hunt programme calendar + detection conversions.

### 12. Assessment

Blinded dataset hunt scored on true findings and methodology.

### 13. Expected Deliverables

- Hunt report
- Hunt queries/notebooks
- New detections

### 14. Relevant Certifications

GCTI/GCDA

### 15. Cross-Module Relationships

- Prerequisites/related: [[M24]], [[M86]]
- Phase: [[Phase J — Defensive Security & DFIR]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SANS FOR578/SEC511
- Threat Hunting Project resources
- MITRE ATT&CK

---

## M89 — [[M89 Index|Incident Response & DFIR]]

> [!info] Phase J · Defensive Security & DFIR · Suggested hours: 63 · Original module preserved · Core Spine: yes

### 1. Module Overview

you lead an incident from detection to eradication and recovery, preserving evidence throughout

### 2. Why This Module Matters

Incident response is controlled chaos management: preserve evidence, contain harm and communicate while facts are incomplete.

### 3. Prerequisites

M88

### 4. Learning Outcomes

- you lead an incident from detection to eradication and recovery, preserving evidence throughout
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M89 P01 — The Incident Response Lifecycle|The Incident Response Lifecycle]] — prepare, detect, contain, eradicate, recover, learn
- **P02** · [[M89 P02 — Preparation|Preparation]] — the work done before the incident that decides the outcome
- **P03** · [[M89 P03 — Detection & Analysis|Detection & Analysis]] — confirming and scoping an incident
- **P04** · [[M89 P04 — Evidence Preservation|Evidence Preservation]] — order of volatility and chain of custody
- **P05** · [[M89 P05 — Disk Forensics|Disk Forensics]] — imaging, timelines, and recovering the attack story from disk
- **P06** · [[M89 P06 — Triage Collection|Triage Collection]] — fast, targeted evidence gathering under pressure
- **P07** · [[M89 P07 — Containment Strategy|Containment Strategy]] — stopping the bleed without tipping off the adversary
- **P08** · [[M89 P08 — Eradication & Recovery|Eradication & Recovery]] — removing the adversary and safely restoring
- **P09** · [[M89 P09 — Timeline Reconstruction|Timeline Reconstruction]] — assembling the who, what, and when
- **P10** · [[M89 P10 — Root-Cause Analysis|Root-Cause Analysis]] — finding how they got in so it can't happen again
- **P11** · [[M89 P11 — Reporting & Communication|Reporting & Communication]] — the incident report and briefing executives
- **P12** · [[M89 P12 — The Post-Incident Review|The Post-Incident Review]] — the blameless lessons that harden the org
- **P13** · [[M89 P13 — The Full-IR Lab|The Full-IR Lab]] — lead an incident end to end on a compromised host (lab)
- **P14** · [[M89 P14 — Filesystem internals and Windows artefact depth|Filesystem internals and Windows artefact depth]] — *(2028 addition: DFIR Artefacts Deep: Disk, Email, Browser, Mobile & Cloud)* Filesystem internals and Windows artefact depth
- **P15** · [[M89 P15 — Email forensics and BEC investigation|Email forensics and BEC investigation]] — *(2028 addition: DFIR Artefacts Deep: Disk, Email, Browser, Mobile & Cloud)* Email forensics and BEC investigation
- **P16** · [[M89 P16 — Browser forensics (history, sessions, extensions)|Browser forensics (history, sessions, extensions)]] — *(2028 addition: DFIR Artefacts Deep: Disk, Email, Browser, Mobile & Cloud)* Browser forensics (history, sessions, extensions)
- **P17** · [[M89 P17 — Mobile acquisition/analysis and legal constraints|Mobile acquisition/analysis and legal constraints]] — *(2028 addition: DFIR Artefacts Deep: Disk, Email, Browser, Mobile & Cloud)* Mobile acquisition/analysis and legal constraints
- **P18** · [[M89 P18 — macOS artefacts (with Addition 54)|macOS artefacts (with Addition 54)]] — *(2028 addition: DFIR Artefacts Deep: Disk, Email, Browser, Mobile & Cloud)* macOS artefacts (with Addition 54)
- **P19** · [[M89 P19 — Lab|Lab]] — *(2028 addition: DFIR Artefacts Deep: Disk, Email, Browser, Mobile & Cloud)* Lab: full timeline reconstruction from mixed lab artefacts
- **P20** · [[M89 P20 — Ransomware/extortion lifecycle and affiliate economics|Ransomware/extortion lifecycle and affiliate economics]] — *(2028 addition: Ransomware, Extortion & Incident Command)* Ransomware/extortion lifecycle and affiliate economics
- **P21** · [[M89 P21 — Containment, decryptor validation, recovery sequencing|Containment, decryptor validation, recovery sequencing]] — *(2028 addition: Ransomware, Extortion & Incident Command)* Containment, decryptor validation, recovery sequencing
- **P22** · [[M89 P22 — Negotiation ethics, legal/regulatory notification, sanctions risk|Negotiation ethics, legal/regulatory notification, sanctions risk]] — *(2028 addition: Ransomware, Extortion & Incident Command)* Negotiation ethics, legal/regulatory notification, sanctions risk
- **P23** · [[M89 P23 — Incident command roles, executive/board communication|Incident command roles, executive/board communication]] — *(2028 addition: Ransomware, Extortion & Incident Command)* Incident command roles, executive/board communication
- **P24** · [[M89 P24 — Tabletop design and decision logging|Tabletop design and decision logging]] — *(2028 addition: Ransomware, Extortion & Incident Command)* Tabletop design and decision logging
- **P25** · [[M89 P25 — Lab|Lab]] — *(2028 addition: Ransomware, Extortion & Incident Command)* Lab: ransomware tabletop + recovery drill on lab range (Addition 62)
- **P26** · [[M89 P26 — (Merged Addition 62|(Merged Addition 62]] — *(2028 addition: Ransomware, Extortion & Incident Command)* [Merged Addition 62: Crisis Exercising, Tabletop & Readiness Measurement] Tabletop and crisis-sim design (ransomware, OT, AI incidents)
- **P27** · [[M89 P27 — (Merged Addition 62|(Merged Addition 62]] — *(2028 addition: Ransomware, Extortion & Incident Command)* [Merged Addition 62: Crisis Exercising, Tabletop & Readiness Measurement] Team roles: command, legal, comms, technical, executive
- **P28** · [[M89 P28 — (Merged Addition 62|(Merged Addition 62]] — *(2028 addition: Ransomware, Extortion & Incident Command)* [Merged Addition 62: Crisis Exercising, Tabletop & Readiness Measurement] Readiness metrics, resilience scoring, ATT&CK/NIST heatmaps
- **P29** · [[M89 P29 — (Merged Addition 62|(Merged Addition 62]] — *(2028 addition: Ransomware, Extortion & Incident Command)* [Merged Addition 62: Crisis Exercising, Tabletop & Readiness Measurement] Exercise safety, deconfliction, lessons-learned engineering
- **P30** · [[M89 P30 — (Merged Addition 62|(Merged Addition 62]] — *(2028 addition: Ransomware, Extortion & Incident Command)* [Merged Addition 62: Crisis Exercising, Tabletop & Readiness Measurement] Board/executive briefing under uncertainty
- **P31** · [[M89 P31 — (Merged Addition 62|(Merged Addition 62]] — *(2028 addition: Ransomware, Extortion & Incident Command)* [Merged Addition 62: Crisis Exercising, Tabletop & Readiness Measurement] Lab: run multi-role crisis exercise; produce improvement backlog

### 6. Internal Technical Understanding

- IR lifecycle: prepare-detect-contain-eradicate-recover
- Evidence preservation and chain of custody
- Triage imaging vs live response
- Containment decision trade-offs
- Stakeholder/legal communication

### 7. Offensive Research Perspective

Run a full IR on a compromised lab host: image, timeline, contain, eradicate and write the incident record.

### 8. Defensive Perspective

Pre-build playbooks, retainers, backups and tabletop exercises so response is rehearsed.

### 9. Tools and Technologies

- Velociraptor/KAPE concepts — triage collection
- FTK Imager/Autopsy — imaging/analysis
- Volatility — memory evidence
- TheHive — case tracking

### 10. Laboratory Requirements

Lab host with simulated compromise; evidence handling practised as if real. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: tabletop a ransomware scenario.
- Intermediate: host IR with timeline.
- Advanced: multi-host incident with executive updates.

### 12. Assessment

Simulated incident scored on containment, evidence and communication.

### 13. Expected Deliverables

- Incident timeline
- Evidence log
- IR report + lessons learned

### 14. Relevant Certifications

GCFA/GCIH

### 15. Cross-Module Relationships

- Prerequisites/related: [[M88]]
- Phase: [[Phase J — Defensive Security & DFIR]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-61 Rev. 2 Incident Handling
- SANS FOR508/GCIH curriculum
- ISO/IEC 27035 Incident Management

---

## M90 — [[M90 Index|Malware Analysis — Static & Dynamic]]

> [!info] Phase J · Defensive Security & DFIR · Suggested hours: 39 · Original module preserved · Core Spine: yes

### 1. Module Overview

you analyze malware to understand its capabilities, extract indicators, and write detections

### 2. Why This Module Matters

Malware analysis extracts capabilities and indicators safely, turning a sample into detections and scope decisions.

### 3. Prerequisites

M51, M53

### 4. Learning Outcomes

- you analyze malware to understand its capabilities, extract indicators, and write detections
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M90 P01 — The Malware Analysis Lab|The Malware Analysis Lab]] — the isolated, safe environment for handling samples
- **P02** · [[M90 P02 — Handling Malware Safely|Handling Malware Safely]] — the discipline that keeps a sample contained
- **P03** · [[M90 P03 — Static Analysis|Static Analysis]] — understanding a sample without running it
- **P04** · [[M90 P04 — Strings, Imports & Indicators|Strings, Imports & Indicators]] — the fast triage of a binary
- **P05** · [[M90 P05 — Dynamic Analysis|Dynamic Analysis]] — detonating a sample and watching its behavior
- **P06** · [[M90 P06 — Behavioral Monitoring|Behavioral Monitoring]] — filesystem, registry, network, and process activity
- **P07** · [[M90 P07 — Defeating Anti-Analysis|Defeating Anti-Analysis]] — sandbox detection, packing, and obfuscation
- **P08** · [[M90 P08 — Unpacking & Deobfuscation|Unpacking & Deobfuscation]] — getting to the real payload
- **P09** · [[M90 P09 — Code Analysis with a Disassembler|Code Analysis with a Disassembler]] — the deep reverse of the sample's logic
- **P10** · [[M90 P10 — Extracting IOCs|Extracting IOCs]] — turning analysis into defensive value
- **P11** · [[M90 P11 — Writing YARA Rules|Writing YARA Rules]] — signatures that catch the sample and its variants
- **P12** · [[M90 P12 — Malware Analysis Reporting|Malware Analysis Reporting]] — communicating capabilities and indicators
- **P13** · [[M90 P13 — The Sample-Analysis Lab|The Sample-Analysis Lab]] — full analysis and report of a real sample (lab)

### 6. Internal Technical Understanding

- Static triage: hashes, strings, imports, PE structure
- Dynamic analysis in isolated sandbox
- Behavioural indicators and C2 extraction concepts
- YARA rule authoring
- Reporting for SOC/IR audiences

### 7. Offensive Research Perspective

Fully analyse a sample in an isolated lab (or benign simulator), extract indicators and produce detections; never run samples outside containment.

### 8. Defensive Perspective

Feed YARA/Sigma/network indicators into EDR/SIEM and hunt historically for the same behaviours.

### 9. Tools and Technologies

- Ghidra — static analysis
- CAPE sandbox concepts — dynamic analysis
- FLOSS — string decoding
- YARA — detection rules
- Wireshark — C2 traffic

### 10. Laboratory Requirements

Air-gapped/isolated analysis VM, snapshots, no shared folders/clipboard with host. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: static triage report.
- Intermediate: dynamic behaviour + IOCs.
- Advanced: YARA + hunt queries validated in lab.

### 12. Assessment

Blinded sample/simulator scored on capability/IOC accuracy.

### 13. Expected Deliverables

- Malware analysis report
- IOC list
- YARA/detection rules

### 14. Relevant Certifications

GREM

### 15. Cross-Module Relationships

- Prerequisites/related: [[M51]], [[M53]]
- Phase: [[Phase J — Defensive Security & DFIR]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Practical Malware Analysis (Sikorski & Honig)
- SANS FOR610/GREM curriculum
- MITRE ATT&CK

---

## M91 — [[M91 Index|Memory Forensics — Volatility]]

> [!info] Phase J · Defensive Security & DFIR · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you extract the full attack story from a memory image

### 2. Why This Module Matters

RAM holds ground truth disk cannot: injected code, fileless payloads and rootkit-hidden processes appear in memory images.

### 3. Prerequisites

M90, M54

### 4. Learning Outcomes

- you extract the full attack story from a memory image
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M91 P01 — Why Memory Forensics|Why Memory Forensics]] — the evidence that only exists in RAM
- **P02** · [[M91 P02 — Acquiring Memory|Acquiring Memory]] — capturing RAM without corrupting the evidence
- **P03** · [[M91 P03 — Volatility Fundamentals|Volatility Fundamentals]] — the framework for memory analysis
- **P04** · [[M91 P04 — Process Analysis|Process Analysis]] — listing and examining processes from a memory image
- **P05** · [[M91 P05 — Finding Hidden Processes|Finding Hidden Processes]] — the rootkits that lie to the live OS
- **P06** · [[M91 P06 — Detecting Code Injection|Detecting Code Injection]] — finding injected and hollowed processes in memory
- **P07** · [[M91 P07 — Network Artifacts|Network Artifacts]] — the connections that reveal C2
- **P08** · [[M91 P08 — Extracting Credentials & Secrets|Extracting Credentials & Secrets]] — what attackers left in memory
- **P09** · [[M91 P09 — Recovering Malware from Memory|Recovering Malware from Memory]] — dumping the payload for analysis
- **P10** · [[M91 P10 — Registry & File Artifacts in Memory|Registry & File Artifacts in Memory]] — the cached evidence in RAM
- **P11** · [[M91 P11 — Building a Memory Timeline|Building a Memory Timeline]] — reconstructing events from the image
- **P12** · [[M91 P12 — The Memory-Forensics Lab|The Memory-Forensics Lab]] — find the malware in a compromised image (lab)

### 6. Internal Technical Understanding

- Memory acquisition and formats
- Process/thread/module enumeration in images
- Code injection and hollowing indicators
- Network connections from memory
- Rootkit hiding vs cross-view detection

### 7. Offensive Research Perspective

Analyse a lab memory image containing benign simulated injection and reconstruct processes/connections.

### 8. Defensive Perspective

Acquire memory before reboot in IR, hunt injected regions and feed findings to EDR rules.

### 9. Tools and Technologies

- Volatility 3 — memory forensics
- WinPmem/LiME concepts — acquisition
- YARA — memory scanning
- Autopsy — disk/memory artefact correlation

### 10. Laboratory Requirements

Lab VM memory images with synthetic compromise markers. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: list processes/connections from an image.
- Intermediate: find injected/hidden artefacts.
- Advanced: full memory IR timeline + detections.

### 12. Assessment

Blinded memory image scored on artefacts recovered.

### 13. Expected Deliverables

- Memory forensics report
- Artefact timeline
- Detection recommendations

### 14. Relevant Certifications

GCFA

### 15. Cross-Module Relationships

- Prerequisites/related: [[M54]], [[M90]]
- Phase: [[Phase J — Defensive Security & DFIR]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Volatility Foundation documentation
- The Art of Memory Forensics (Ligh et al.)
- SANS FOR508

---

## M92 — [[M92 Index|Security Automation & SOAR]]

> [!info] Phase J · Defensive Security & DFIR · Suggested hours: 30 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you automate detection and response, scaling a small team's impact

### 2. Why This Module Matters

SOAR multiplies small teams when playbooks are safe: automate enrichment and reversible actions, keep humans on destructive ones.

### 3. Prerequisites

M84, M10

### 4. Learning Outcomes

- you automate detection and response, scaling a small team's impact
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M92 P01 — Why Automate Security|Why Automate Security]] — scaling defenders against an automated adversary
- **P02** · [[M92 P02 — What SOAR Is|What SOAR Is]] — orchestration, automation, and response
- **P03** · [[M92 P03 — Playbooks as Code|Playbooks as Code]] — encoding response into repeatable automation
- **P04** · [[M92 P04 — Enrichment Automation|Enrichment Automation]] — automatically gathering context on an alert
- **P05** · [[M92 P05 — Automated Response Actions|Automated Response Actions]] — containment at machine speed
- **P06** · [[M92 P06 — Integrating the Security Stack|Integrating the Security Stack]] — connecting SIEM, EDR, and ticketing
- **P07** · [[M92 P07 — Scripting for Defense|Scripting for Defense]] — Python automation for the blue team
- **P08** · [[M92 P08 — When Not to Automate|When Not to Automate]] — the actions that must stay human
- **P09** · [[M92 P09 — AI-Assisted Operations|AI-Assisted Operations]] — LLMs in the SOC, and their limits
- **P10** · [[M92 P10 — The SOAR-Playbook Lab|The SOAR-Playbook Lab]] — build an automated response to an alert (lab)

### 6. Internal Technical Understanding

- Playbook design and approval gates
- Enrichment: intel, asset, identity context
- Automated containment risks and rollback
- API integration patterns
- Metrics: MTTR and automation coverage

### 7. Offensive Research Perspective

Build an automated response that enriches and contains a lab alert with human approval and full audit logging.

### 8. Defensive Perspective

Start with enrichment/ticketing automation; require approval for isolation/account actions.

### 9. Tools and Technologies

- Shuffle/TheHive-Cortex concepts — SOAR
- Python — custom actions
- MISP — intel enrichment
- Wazuh active response — lab actions

### 10. Laboratory Requirements

Lab alerts/hosts only; approval gates on any disruptive action. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: enrichment playbook for phishing alerts.
- Intermediate: containment playbook with approval.
- Advanced: metrics dashboard + failure-mode tests.

### 12. Assessment

Simulated alerts scored on playbook correctness and safety.

### 13. Expected Deliverables

- SOAR playbooks
- Integration code
- Automation metrics

### 14. Relevant Certifications

automation

### 15. Cross-Module Relationships

- Prerequisites/related: [[M10]], [[M84]]
- Phase: [[Phase J — Defensive Security & DFIR]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-61 Incident Handling
- SANS SEC450/SEC511
- OASIS CACAO playbook standard

---

## M114 — [[M114 Index|Telemetry & Detection Data Engineering]]

> [!info] Phase J · Defensive Security & DFIR (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Telemetry design — what to collect, schema, pipeline, cost — is the defensive core every provider converges on; tool clicks without it fail.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Telemetry design — what to collect, schema, pipeline, cost — is the defensive core every provider converges on; tool clicks without it fail.

### 3. Prerequisites

M83

### 4. Learning Outcomes

- Close the verified gap: Telemetry design — what to collect, schema, pipeline, cost — is the defensive core every provider converges on; tool clicks without it fail.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M114 P01 — Telemetry source design|Telemetry source design]] — Telemetry source design: endpoint, identity, network, cloud, email
- **P02** · [[M114 P02 — ETW/Sysmon/auditd/eBPF deep configuration|ETW/Sysmon/auditd/eBPF deep configuration]] — ETW/Sysmon/auditd/eBPF deep configuration
- **P03** · [[M114 P03 — Schema normalization|Schema normalization]] — Schema normalization: OCSF, ECS, CIM, UDM, Sentinel tables
- **P04** · [[M114 P04 — Pipelines, parsing, enrichment, retention and cost engineering|Pipelines, parsing, enrichment, retention and cost engineering]] — Pipelines, parsing, enrichment, retention and cost engineering
- **P05** · [[M114 P05 — Data quality, coverage measurement, blind-spot mapping|Data quality, coverage measurement, blind-spot mapping]] — Data quality, coverage measurement, blind-spot mapping
- **P06** · [[M114 P06 — Lab|Lab]] — Lab: build a telemetry pipeline for the M12 range; measure coverage vs ATT&CK

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M83]]
- Phase: [[Phase J — Defensive Security & DFIR (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SANS SEC503/511/555; CyberDefenders/BTL SIEM; Splunk CIM/ES; Elastic ECS; Chronicle UDM; Datadog pipelines
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M115 — [[M115 Index|Network Detection & Forensics: Zeek, Suricata, NetFlow, PCAP at Scale]]

> [!info] Phase J · Defensive Security & DFIR (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Network evidence catches what endpoint agents miss; Zeek/Suricata absence is a named hole in an otherwise strong Phase J.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Network evidence catches what endpoint agents miss; Zeek/Suricata absence is a named hole in an otherwise strong Phase J.

### 3. Prerequisites

M04, M86

### 4. Learning Outcomes

- Close the verified gap: Network evidence catches what endpoint agents miss; Zeek/Suricata absence is a named hole in an otherwise strong Phase J.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M115 P01 — Zeek logs, scripting, protocol analysers|Zeek logs, scripting, protocol analysers]] — Zeek logs, scripting, protocol analysers
- **P02** · [[M115 P02 — Suricata rules, tuning, EVE JSON pipelines|Suricata rules, tuning, EVE JSON pipelines]] — Suricata rules, tuning, EVE JSON pipelines
- **P03** · [[M115 P03 — NetFlow/IPFIX hunting and beacon analysis (RITA-style)|NetFlow/IPFIX hunting and beacon analysis (RITA-style)]] — NetFlow/IPFIX hunting and beacon analysis (RITA-style)
- **P04** · [[M115 P04 — PCAP capture strategy, storage, legal/privacy limits|PCAP capture strategy, storage, legal/privacy limits]] — PCAP capture strategy, storage, legal/privacy limits
- **P05** · [[M115 P05 — Encrypted-traffic analysis (JA3/JA4, metadata)|Encrypted-traffic analysis (JA3/JA4, metadata)]] — Encrypted-traffic analysis (JA3/JA4, metadata)
- **P06** · [[M115 P06 — Lab|Lab]] — Lab: hunt C2 in lab PCAP/Zeek data; write and tune detections

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M04]], [[M86]]
- Phase: [[Phase J — Defensive Security & DFIR (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SANS SEC503/FOR572; Security Onion; Kaspersky Suricata xTraining; BTL2 RITA/beacon hunting; Cisco CyberOps
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M123 — [[M123 Index|Resilience: BCP/DR, Backup Architecture & Recovery Testing]]

> [!info] Phase J · Defensive Security & DFIR (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Recovery capability decides ransomware outcomes; backup architecture and tested restoration are untaught.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Recovery capability decides ransomware outcomes; backup architecture and tested restoration are untaught.

### 3. Prerequisites

M89, Addition 31

### 4. Learning Outcomes

- Close the verified gap: Recovery capability decides ransomware outcomes; backup architecture and tested restoration are untaught.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M123 P01 — BCP/DR planning, RTO/RPO, dependency mapping|BCP/DR planning, RTO/RPO, dependency mapping]] — BCP/DR planning, RTO/RPO, dependency mapping
- **P02** · [[M123 P02 — Backup architecture|Backup architecture]] — Backup architecture: immutability, isolation, identity separation
- **P03** · [[M123 P03 — Recovery testing, restore drills, corruption detection|Recovery testing, restore drills, corruption detection]] — Recovery testing, restore drills, corruption detection
- **P04** · [[M123 P04 — Ransomware readiness and manual-operations fallbacks|Ransomware readiness and manual-operations fallbacks]] — Ransomware readiness and manual-operations fallbacks
- **P05** · [[M123 P05 — Resilience metrics and board reporting|Resilience metrics and board reporting]] — Resilience metrics and board reporting
- **P06** · [[M123 P06 — Lab|Lab]] — Lab: destroy and restore lab services from backups under time pressure

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M89]]
- Phase: [[Phase J — Defensive Security & DFIR (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- EC-Council EDRP (label); SANS FOR528/LDR553; Mandiant resilient program; audit §6.11
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---


---

# PHASE K — Research, Specialization & Career (M93, M94, M95, M96, M97, M119, M120, M121, M128)

> [!abstract] Phase goal
> Research, specialization, professional practice. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M93 — [[M93 Index|AI in Cybersecurity — Offense & Defense]]

> [!info] Phase K · Research, Specialization & Career · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you use AI to accelerate offense and defense, and you attack AI systems themselves

### 2. Why This Module Matters

AI accelerates both sides and is itself an attack surface: prompt injection, data leakage and model abuse need concrete controls.

### 3. Prerequisites

M10, M86

### 4. Learning Outcomes

- you use AI to accelerate offense and defense, and you attack AI systems themselves
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M93 P01 — AI in Security, Honestly|AI in Security, Honestly]] — separating the capability from the hype
- **P02** · [[M93 P02 — LLMs for Defenders|LLMs for Defenders]] — triage, summarization, and detection assistance
- **P03** · [[M93 P03 — LLMs for Offense|LLMs for Offense]] — recon, tooling, and where AI accelerates an operator
- **P04** · [[M93 P04 — Machine Learning for Detection|Machine Learning for Detection]] — anomaly detection and its false-positive reality
- **P05** · [[M93 P05 — Attacking AI Systems|Attacking AI Systems]] — the OWASP LLM Top 10
- **P06** · [[M93 P06 — Prompt Injection|Prompt Injection]] — the injection class of the AI era
- **P07** · [[M93 P07 — Attacking the AI Supply Chain|Attacking the AI Supply Chain]] — poisoned models, data, and dependencies
- **P08** · [[M93 P08 — Adversarial ML|Adversarial ML]] — evasion and model extraction attacks
- **P09** · [[M93 P09 — Securing AI Applications|Securing AI Applications]] — defending LLM-backed systems
- **P10** · [[M93 P10 — Autonomous Security Agents|Autonomous Security Agents]] — the promise and risk of agentic security tooling
- **P11** · [[M93 P11 — Deepfakes & AI-Enabled Social Engineering|Deepfakes & AI-Enabled Social Engineering]] — the new human-attack surface
- **P12** · [[M93 P12 — The AI-Security Lab|The AI-Security Lab]] — build a detector and break an LLM app (lab)

### 6. Internal Technical Understanding

- LLM app architecture: prompts, tools, RAG
- Prompt injection and tool-abuse concepts
- Training-data/model extraction risks
- AI-assisted detection and triage
- Evaluation of AI outputs and hallucination risk

### 7. Offensive Research Perspective

Attack a vulnerable lab LLM app with benign prompt-injection markers, then add input/output/tool guardrails and retest.

### 8. Defensive Perspective

Least-privilege tools for agents, data classification for RAG, output validation and AI usage logging.

### 9. Tools and Technologies

- OWASP LLM Top 10 — risk framework
- LangChain-style lab app — vulnerable target
- Python — detection prototypes
- MITRE ATLAS — AI adversary tactics

### 10. Laboratory Requirements

Local LLM/lab app with synthetic data; no real secrets in prompts/RAG. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: map LLM app trust boundaries.
- Intermediate: prompt-injection lab + guardrails.
- Advanced: AI-assisted detection tool with evaluation.

### 12. Assessment

Blinded LLM lab scored on flaws found and guardrail effectiveness.

### 13. Expected Deliverables

- AI threat model
- Guardrail implementation
- Detection tool evaluation

### 14. Relevant Certifications

emerging

### 15. Cross-Module Relationships

- Prerequisites/related: [[M10]], [[M86]]
- Phase: [[Phase K — Research, Specialization & Career]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP Top 10 for LLM Applications
- MITRE ATLAS
- NIST AI Risk Management Framework

---

## M94 — [[M94 Index|Blockchain & Smart-Contract Security]]

> [!info] Phase K · Research, Specialization & Career · Suggested hours: 60 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you audit smart contracts and understand blockchain-protocol attacks, a high-value specialization

### 2. Why This Module Matters

Smart contracts are immutable banks: reentrancy, access control and oracle flaws move real money irreversibly.

### 3. Prerequisites

M13, M11

### 4. Learning Outcomes

- you audit smart contracts and understand blockchain-protocol attacks, a high-value specialization
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M94 P01 — How Blockchains Work|How Blockchains Work]] — distributed ledgers and consensus for a 10th-grader
- **P02** · [[M94 P02 — Smart Contracts|Smart Contracts]] — code that runs on a blockchain, and why bugs are catastrophic
- **P03** · [[M94 P03 — The EVM & Solidity|The EVM & Solidity]] — the execution environment and its dominant language
- **P04** · [[M94 P04 — Reentrancy|Reentrancy]] — the bug class behind the biggest smart-contract hacks
- **P05** · [[M94 P05 — Integer & Arithmetic Bugs|Integer & Arithmetic Bugs]] — overflow and precision errors in contracts
- **P06** · [[M94 P06 — Access Control Flaws|Access Control Flaws]] — the missing modifier that loses millions
- **P07** · [[M94 P07 — Oracle Manipulation|Oracle Manipulation]] — attacking the data feeds contracts depend on
- **P08** · [[M94 P08 — Flash Loan Attacks|Flash Loan Attacks]] — the DeFi-specific exploitation technique
- **P09** · [[M94 P09 — Auditing Methodology|Auditing Methodology]] — how professional smart-contract audits are run
- **P10** · [[M94 P10 — Security Tooling|Security Tooling]] — Slither, Echidna, and Foundry for contract analysis
- **P11** · [[M94 P11 — Protocol & Bridge Attacks|Protocol & Bridge Attacks]] — the cross-chain and protocol-level threats
- **P12** · [[M94 P12 — The Smart-Contract Lab|The Smart-Contract Lab]] — find and exploit contract bugs (lab)
- **P13** · [[M94 P13 — Specification writing|Specification writing]] — *(2028 addition: Formal Methods & Verification)* Specification writing: invariants, pre/postconditions
- **P14** · [[M94 P14 — Model checking and counterexample reading|Model checking and counterexample reading]] — *(2028 addition: Formal Methods & Verification)* Model checking and counterexample reading
- **P15** · [[M94 P15 — Symbolic execution for verification (not just exploitation)|Symbolic execution for verification (not just exploitation)]] — *(2028 addition: Formal Methods & Verification)* Symbolic execution for verification (not just exploitation)
- **P16** · [[M94 P16 — Smart-contract formal verification workflows|Smart-contract formal verification workflows]] — *(2028 addition: Formal Methods & Verification)* Smart-contract formal verification workflows
- **P17** · [[M94 P17 — Protocol verification literacy (Tamarin/ProVerif concepts)|Protocol verification literacy (Tamarin/ProVerif concepts)]] — *(2028 addition: Formal Methods & Verification)* Protocol verification literacy (Tamarin/ProVerif concepts)
- **P18** · [[M94 P18 — Lab|Lab]] — *(2028 addition: Formal Methods & Verification)* Lab: specify and verify a small contract/protocol property
- **P19** · [[M94 P19 — AMM/lending/oracle economics and manipulation|AMM/lending/oracle economics and manipulation]] — *(2028 addition: DeFi & Cross-Chain Deep: Economics, Bridges, Custody)* AMM/lending/oracle economics and manipulation
- **P20** · [[M94 P20 — Flash-loan composition, MEV, governance attacks|Flash-loan composition, MEV, governance attacks]] — *(2028 addition: DeFi & Cross-Chain Deep: Economics, Bridges, Custody)* Flash-loan composition, MEV, governance attacks
- **P21** · [[M94 P21 — Bridge/L2 security, cross-domain messaging failures|Bridge/L2 security, cross-domain messaging failures]] — *(2028 addition: DeFi & Cross-Chain Deep: Economics, Bridges, Custody)* Bridge/L2 security, cross-domain messaging failures
- **P22** · [[M94 P22 — Wallet/custody|Wallet/custody]] — *(2028 addition: DeFi & Cross-Chain Deep: Economics, Bridges, Custody)* Wallet/custody: multisig, signing, calldata decoding
- **P23** · [[M94 P23 — Invariant/property fuzzing and formal verification in workflow|Invariant/property fuzzing and formal verification in workflow]] — *(2028 addition: DeFi & Cross-Chain Deep: Economics, Bridges, Custody)* Invariant/property fuzzing and formal verification in workflow
- **P24** · [[M94 P24 — On-chain monitoring and incident response|On-chain monitoring and incident response]] — *(2028 addition: DeFi & Cross-Chain Deep: Economics, Bridges, Custody)* On-chain monitoring and incident response

### 6. Internal Technical Understanding

- EVM execution and gas model
- Reentrancy and checks-effects-interactions
- Access control and upgradeability risks
- Oracle manipulation concepts
- MEV and transaction ordering concepts

### 7. Offensive Research Perspective

Find and exploit vulnerabilities in deliberately vulnerable lab contracts on a local chain, then patch with tests.

### 8. Defensive Perspective

Audits, formal verification where apt, timelocks/multisig and invariant testing before deployment.

### 9. Tools and Technologies

- Foundry/Hardhat — local chain and tests
- Slither — static analysis
- Echidna concepts — property fuzzing
- Solidity — contract development

### 10. Laboratory Requirements

Local testnet only; no mainnet funds or third-party contracts attacked. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: deploy and test a simple contract.
- Intermediate: reentrancy/access-control lab + patch.
- Advanced: invariant/fuzz campaign + audit report.

### 12. Assessment

Blinded vulnerable contracts scored on findings and patched tests.

### 13. Expected Deliverables

- Audit report
- Patched contracts
- Invariant test suite

### 14. Relevant Certifications

Web3 security

### 15. Cross-Module Relationships

- Prerequisites/related: [[M11]], [[M13]]
- Phase: [[Phase K — Research, Specialization & Career]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Consensys Smart Contract Best Practices
- OpenZeppelin security documentation
- Trail of Bits / Damn Vulnerable DeFi resources

---

## M95 — [[M95 Index|Security Research Methodology & Tool Building]]

> [!info] Phase K · Research, Specialization & Career · Suggested hours: 60 · Original module preserved · Core Spine: yes

### 1. Module Overview

you conduct original security research and build the tools the field lacks

### 2. Why This Module Matters

Research methodology separates discovery from luck: questions, measurement, tooling and honest reporting compound over a career.

### 3. Prerequisites

M52, M60

### 4. Learning Outcomes

- you conduct original security research and build the tools the field lacks
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M95 P01 — The Research Mindset|The Research Mindset]] — curiosity, rigor, and the willingness to go deep
- **P02** · [[M95 P02 — Choosing Research Targets|Choosing Research Targets]] — impact, novelty, and feasibility
- **P03** · [[M95 P03 — Literature & Prior Art|Literature & Prior Art]] — standing on the shoulders of existing work
- **P04** · [[M95 P04 — Systematic Vulnerability Discovery|Systematic Vulnerability Discovery]] — the disciplined hunt for new bugs
- **P05** · [[M95 P05 — Building Research Tooling|Building Research Tooling]] — the custom tools that enable discovery
- **P06** · [[M95 P06 — Tool Design & Engineering|Tool Design & Engineering]] — building tools others will actually use
- **P07** · [[M95 P07 — Reproducibility & Rigor|Reproducibility & Rigor]] — research that holds up to scrutiny
- **P08** · [[M95 P08 — Writing It Up|Writing It Up]] — the paper, the blog post, the conference talk
- **P09** · [[M95 P09 — Responsible Disclosure at Scale|Responsible Disclosure at Scale]] — coordinating multi-party vulnerability reports
- **P10** · [[M95 P10 — CVEs & Attribution|CVEs & Attribution]] — getting credit and contributing to the commons
- **P11** · [[M95 P11 — Open-Sourcing Your Work|Open-Sourcing Your Work]] — releasing tools and building reputation
- **P12** · [[M95 P12 — The Original-Research Lab|The Original-Research Lab]] — build a tool and publish real research (lab)
- **P13** · [[M95 P13 — Volumetric, protocol and application-layer attack taxonomy|Volumetric, protocol and application-layer attack taxonomy]] — *(2028 addition: DDoS & Availability Engineering)* Volumetric, protocol and application-layer attack taxonomy
- **P14** · [[M95 P14 — Anycast, scrubbing, CDN/WAF mitigation architecture|Anycast, scrubbing, CDN/WAF mitigation architecture]] — *(2028 addition: DDoS & Availability Engineering)* Anycast, scrubbing, CDN/WAF mitigation architecture
- **P15** · [[M95 P15 — Rate-limiting, challenge and proof-of-work trade-offs|Rate-limiting, challenge and proof-of-work trade-offs]] — *(2028 addition: DDoS & Availability Engineering)* Rate-limiting, challenge and proof-of-work trade-offs
- **P16** · [[M95 P16 — Capacity planning and cost-exhaustion (incl. AI inference) attacks|Capacity planning and cost-exhaustion (incl. AI inference) attacks]] — *(2028 addition: DDoS & Availability Engineering)* Capacity planning and cost-exhaustion (incl. AI inference) attacks
- **P17** · [[M95 P17 — Runbooks and provider escalation|Runbooks and provider escalation]] — *(2028 addition: DDoS & Availability Engineering)* Runbooks and provider escalation
- **P18** · [[M95 P18 — Lab|Lab]] — *(2028 addition: DDoS & Availability Engineering)* Lab: load-test own lab service; tune mitigations and measure false positives
- **P19** · [[M95 P19 — NIST AI RMF + GenAI profile, EU AI Act obligation mapping|NIST AI RMF + GenAI profile, EU AI Act obligation mapping]] — *(2028 addition: AI Governance, Risk & Evaluation Assurance)* NIST AI RMF + GenAI profile, EU AI Act obligation mapping
- **P20** · [[M95 P20 — AI system inventory, AIBOM, model/data governance|AI system inventory, AIBOM, model/data governance]] — *(2028 addition: AI Governance, Risk & Evaluation Assurance)* AI system inventory, AIBOM, model/data governance
- **P21** · [[M95 P21 — Evaluation assurance|Evaluation assurance]] — *(2028 addition: AI Governance, Risk & Evaluation Assurance)* Evaluation assurance: eval design, red-team evidence, monitoring
- **P22** · [[M95 P22 — Human oversight, incident reporting, vendor AI risk|Human oversight, incident reporting, vendor AI risk]] — *(2028 addition: AI Governance, Risk & Evaluation Assurance)* Human oversight, incident reporting, vendor AI risk
- **P23** · [[M95 P23 — Agentic identity and accountability design|Agentic identity and accountability design]] — *(2028 addition: AI Governance, Risk & Evaluation Assurance)* Agentic identity and accountability design
- **P24** · [[M95 P24 — Lab|Lab]] — *(2028 addition: AI Governance, Risk & Evaluation Assurance)* Lab: govern a lab AI app: risk register, eval plan, incident playbook

### 6. Internal Technical Understanding

- Research question and literature review
- Measurement and reproducibility
- Tool design: usability, performance, tests
- Responsible disclosure and ethics
- Writing for practitioners vs academics

### 7. Offensive Research Perspective

Build a security tool from scratch, evaluate it against alternatives and publish a piece of original lab research.

### 8. Defensive Perspective

Release defensive tooling/detections with research; maintain and document limitations honestly.

### 9. Tools and Technologies

- Git/GitHub — open-source release
- Python/Rust/Go — tool implementation
- Jupyter — experiments
- LaTeX/Markdown — writeups

### 10. Laboratory Requirements

Lab/open-source targets; disclosure discipline for any real findings. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce a published technique in lab.
- Intermediate: tool v1 with tests and docs.
- Advanced: original research writeup with evaluation.

### 12. Assessment

Portfolio review scored on rigour, reproducibility and impact.

### 13. Expected Deliverables

- Security tool release
- Research writeup
- Evaluation data

### 14. Relevant Certifications

research

### 15. Cross-Module Relationships

- Prerequisites/related: [[M52]], [[M60]]
- Phase: [[Phase K — Research, Specialization & Career]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Google Project Zero / PortSwigger research publications
- USENIX Security / IEEE S&P proceedings
- OSS-Fuzz and research tooling documentation

---

## M96 — [[M96 Index|Bug Bounty Mastery]]

> [!info] Phase K · Research, Specialization & Career · Suggested hours: 36 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

you hunt real vulnerabilities on authorized bug-bounty programs and get paid for them

### 2. Why This Module Matters

Bug bounty converts skill into income only with scope discipline, report quality and target selection strategy.

### 3. Prerequisites

Phase D, M35

### 4. Learning Outcomes

- you hunt real vulnerabilities on authorized bug-bounty programs and get paid for them
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M96 P01 — How Bug Bounties Work|How Bug Bounties Work]] — the legal, authorized way to hack real systems
- **P02** · [[M96 P02 — Reading Scope & Rules|Reading Scope & Rules]] — the boundary that keeps bounty hunting legal
- **P03** · [[M96 P03 — Reconnaissance for Bounties|Reconnaissance for Bounties]] — finding the assets others missed
- **P04** · [[M96 P04 — Attack-Surface Mapping at Scale|Attack-Surface Mapping at Scale]] — automating discovery across a large program
- **P05** · [[M96 P05 — Choosing What to Hunt|Choosing What to Hunt]] — playing to your strengths and the program's weaknesses
- **P06** · [[M96 P06 — The High-Value Bug Classes|The High-Value Bug Classes]] — where the big payouts actually come from
- **P07** · [[M96 P07 — Chaining for Impact|Chaining for Impact]] — turning low-severity bugs into critical findings
- **P08** · [[M96 P08 — Writing a Great Report|Writing a Great Report]] — the write-up that gets triaged fast and paid well
- **P09** · [[M96 P09 — Proof of Concept & Impact|Proof of Concept & Impact]] — demonstrating severity without crossing the line
- **P10** · [[M96 P10 — Duplicate & Triage Reality|Duplicate & Triage Reality]] — the frustrations and how pros manage them
- **P11** · [[M96 P11 — Building a Hunting Methodology|Building a Hunting Methodology]] — the repeatable process behind consistent finds
- **P12** · [[M96 P12 — The First-Bounty Lab|The First-Bounty Lab]] — find and report a valid, in-scope bug (lab)

### 6. Internal Technical Understanding

- Programme selection and scope reading
- Recon-to-bug workflow prioritization
- Duplicate avoidance and novelty
- Report writing that gets paid
- Legal/tax and disclosure boundaries

### 7. Offensive Research Perspective

Hunt only within authorized programme scope (or lab equivalents), submit valid findings with clear impact and remediation.

### 8. Defensive Perspective

Programmes benefit from triage quality; hunters protect reputation via scope and communication discipline.

### 9. Tools and Technologies

- Burp Suite — web testing
- subfinder/httpx concepts — scoped recon
- Obsidian — hunt notes
- HackerOne/Bugcrowd programme rules — scope source

### 10. Laboratory Requirements

Authorized programmes only, explicit scope verification before every test; no out-of-scope probing. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: lab targets with bounty-style reports.
- Intermediate: scoped programme recon + first submissions.
- Advanced: specialization niche with repeatable workflow.

### 12. Assessment

Reports scored on validity, impact clarity and scope compliance.

### 13. Expected Deliverables

- Bounty-style reports
- Hunt workflow notes
- Programme tracker

### 14. Relevant Certifications

portfolio

### 15. Cross-Module Relationships

- Prerequisites/related: [[M35]]
- Phase: [[Phase K — Research, Specialization & Career]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- HackerOne/Bugcrowd platform documentation
- PortSwigger Web Security Academy
- OWASP Web Security Testing Guide

---

## M97 — [[M97 Index|The Professional Operator — Reporting, Consulting & Career]]

> [!info] Phase K · Research, Specialization & Career · Suggested hours: 36 · Original module preserved · Core Spine: yes

### 1. Module Overview

you turn world-class skill into a career — communicating findings, running engagements, and positioning in the top tier

### 2. Why This Module Matters

Skill without communication stalls: reporting, consulting and positioning convert technical depth into a top-tier career.

### 3. Prerequisites

engagement experience from prior phases

### 4. Learning Outcomes

- you turn world-class skill into a career — communicating findings, running engagements, and positioning in the top tier
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M97 P01 — The Report Is the Product|The Report Is the Product]] — why writing separates good hackers from valued professionals
- **P02** · [[M97 P02 — Report Structure|Report Structure]] — executive summary, findings, and technical detail for two audiences
- **P03** · [[M97 P03 — Writing Findings|Writing Findings]] — clear, reproducible, impact-driven vulnerability write-ups
- **P04** · [[M97 P04 — Risk Communication|Risk Communication]] — translating technical severity into business risk
- **P05** · [[M97 P05 — Presenting to Executives|Presenting to Executives]] — the debrief that drives action
- **P06** · [[M97 P06 — Red vs Blue Team Exercises|Red vs Blue Team Exercises]] — running and reporting a full attack-defense engagement
- **P07** · [[M97 P07 — Cyber Ranges & Continuous Practice|Cyber Ranges & Continuous Practice]] — keeping skills sharp after the certs
- **P08** · [[M97 P08 — Freelance & Agency Work|Freelance & Agency Work]] — the business of independent security consulting
- **P09** · [[M97 P09 — Building a Reputation|Building a Reputation]] — research, disclosure, and community as career capital
- **P10** · [[M97 P10 — Certifications & Career Paths|Certifications & Career Paths]] — the map from junior to principal
- **P11** · [[M97 P11 — Ethics & the Long Game|Ethics & the Long Game]] — the reputation that takes years to build and a moment to lose
- **P12** · [[M97 P12 — The Professional-Portfolio Lab|The Professional-Portfolio Lab]] — a client-grade report plus a positioning plan (lab)

### 6. Internal Technical Understanding

- Executive vs technical reporting
- Risk quantification and remediation roadmaps
- Engagement management and scoping
- Personal brand: writing, talks, portfolio
- Career paths: red/blue/research/consulting

### 7. Offensive Research Perspective

Produce a client-grade report from a prior lab engagement and a positioning plan with evidence portfolio.

### 8. Defensive Perspective

Advisory value comes from prioritized, business-linked remediation — not finding counts.

### 9. Tools and Technologies

- Obsidian/LaTeX — report production
- Git — portfolio versioning
- Excalidraw — executive diagrams
- Pandoc — report format conversion

### 10. Laboratory Requirements

Use lab engagement data; anonymize any real-world references. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: rewrite a finding for executives.
- Intermediate: full client-grade report.
- Advanced: portfolio + 12-month positioning plan.

### 12. Assessment

Report reviewed against consulting rubric by blinded criteria.

### 13. Expected Deliverables

- Client-grade report
- Portfolio index
- Positioning plan

### 14. Relevant Certifications

the portfolio itself

### 15. Cross-Module Relationships

- Phase: [[Phase K — Research, Specialization & Career]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SANS SEC504 reporting guidance
- PTES reporting standard
- NIST SP 800-115

---

## M119 — [[M119 Index|ML & LLM Foundations for Security]]

> [!info] Phase K · Research, Specialization & Career (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: AI security without ML/transformer/embedding foundations is prompt-injection folklore; foundations are the prerequisite M93 lacks.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: AI security without ML/transformer/embedding foundations is prompt-injection folklore; foundations are the prerequisite M93 lacks.

### 3. Prerequisites

Addition 1, M10

### 4. Learning Outcomes

- Close the verified gap: AI security without ML/transformer/embedding foundations is prompt-injection folklore; foundations are the prerequisite M93 lacks.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M119 P01 — ML/NN fundamentals, training/inference, evaluation|ML/NN fundamentals, training/inference, evaluation]] — ML/NN fundamentals, training/inference, evaluation
- **P02** · [[M119 P02 — Transformers, tokenisation, context, sampling|Transformers, tokenisation, context, sampling]] — Transformers, tokenisation, context, sampling
- **P03** · [[M119 P03 — Embeddings, vector search, RAG architecture|Embeddings, vector search, RAG architecture]] — Embeddings, vector search, RAG architecture
- **P04** · [[M119 P04 — Fine-tuning, adapters/LoRA, model formats|Fine-tuning, adapters/LoRA, model formats]] — Fine-tuning, adapters/LoRA, model formats
- **P05** · [[M119 P05 — AI system architecture|AI system architecture]] — AI system architecture: serving, tools, memory, agents
- **P06** · [[M119 P06 — Lab|Lab]] — Lab: build and instrument a small RAG/agent app; map its attack surface

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M10]]
- Phase: [[Phase K — Research, Specialization & Career (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- SANS SEC595/545; DeepLearning.AI builder courses; NVIDIA DLI; audit §6.10
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M120 — [[M120 Index|AI Application Security: Prompt Injection, RAG, Agents & MCP]]

> [!info] Phase K · Research, Specialization & Career (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Agents with tools, memory and credentials are production attack surface; MCP/multi-agent security is its own discipline.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Agents with tools, memory and credentials are production attack surface; MCP/multi-agent security is its own discipline.

### 3. Prerequisites

Addition 41

### 4. Learning Outcomes

- Close the verified gap: Agents with tools, memory and credentials are production attack surface; MCP/multi-agent security is its own discipline.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M120 P01 — Direct/indirect/multimodal prompt injection and defence-in-depth|Direct/indirect/multimodal prompt injection and defence-in-depth]] — Direct/indirect/multimodal prompt injection and defence-in-depth
- **P02** · [[M120 P02 — RAG security|RAG security]] — RAG security: retrieval authorization, poisoning, cross-tenant leakage
- **P03** · [[M120 P03 — Agent/tool-use security|Agent/tool-use security]] — Agent/tool-use security: least agency, tool allow-listing/signing, approval fatigue
- **P04** · [[M120 P04 — MCP security|MCP security]] — MCP security: tool poisoning, context propagation, malicious servers
- **P05** · [[M120 P05 — Deterministic controls outside the model|Deterministic controls outside the model]] — Deterministic controls outside the model: schema validation, sandboxing, audit trails
- **P06** · [[M120 P06 — Lab|Lab]] — Lab: red-team and harden a lab RAG/agent app with tools (authorized)

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Phase: [[Phase K — Research, Specialization & Career (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- OWASP LLM/Agentic/MCP Top 10; SANS SEC545/546; PentesterLab AI badge; OffSec AI-300; Altered CAIRTP; CWL MCP-RTA (candidate)
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M121 — [[M121 Index|Adversarial ML & AI Red Teaming: Poisoning, Extraction, Evaluation]]

> [!info] Phase K · Research, Specialization & Career (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: track/elective

### 1. Module Overview

Close the verified gap: Classical adversarial ML still decides fraud/vision/biometrics outcomes; AI red teaming needs evaluation rigour, not jailbreak screenshots.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Classical adversarial ML still decides fraud/vision/biometrics outcomes; AI red teaming needs evaluation rigour, not jailbreak screenshots.

### 3. Prerequisites

Addition 41

### 4. Learning Outcomes

- Close the verified gap: Classical adversarial ML still decides fraud/vision/biometrics outcomes; AI red teaming needs evaluation rigour, not jailbreak screenshots.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M121 P01 — Evasion, poisoning, extraction, inversion, membership inference|Evasion, poisoning, extraction, inversion, membership inference]] — Evasion, poisoning, extraction, inversion, membership inference
- **P02** · [[M121 P02 — AI supply chain|AI supply chain]] — AI supply chain: weights/adapters/datasets, unsafe serialization, AIBOM
- **P03** · [[M121 P03 — Adaptive attacks and security-utility trade-offs|Adaptive attacks and security-utility trade-offs]] — Adaptive attacks and security-utility trade-offs
- **P04** · [[M121 P04 — Red-team methodology, benchmarks, statistical rigour, benchmark gaming|Red-team methodology, benchmarks, statistical rigour, benchmark gaming]] — Red-team methodology, benchmarks, statistical rigour, benchmark gaming
- **P05** · [[M121 P05 — MITRE ATLAS mapping and case-study analysis|MITRE ATLAS mapping and case-study analysis]] — MITRE ATLAS mapping and case-study analysis
- **P06** · [[M121 P06 — Lab|Lab]] — Lab: poison/extract a lab model; measure defence cost/benefit

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Phase: [[Phase K — Research, Specialization & Career (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- MITRE ATLAS; SANS SEC535/536; HTB COAE; Lakera Gandalf/PINT; HiddenLayer/Protect AI control taxonomy
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---

## M128 — [[M128 Index|Independent Research Craft & Primary-Source Reading]]

> [!info] Phase K · Research, Specialization & Career (2028 addition) · Suggested hours: 36 · New 2028 module · Core Spine: yes

### 1. Module Overview

Close the verified gap: Provider catalogues teach techniques; almost none teach how to read primary sources, reproduce N-day findings, do variant analysis, or run a research programme. Gemini Round 1/2 and audit blind spot 9 agree.

### 2. Why This Module Matters

This module builds a capability later modules assume: Close the verified gap: Provider catalogues teach techniques; almost none teach how to read primary sources, reproduce N-day findings, do variant analysis, or run a research programme. Gemini Round 1/2 and audit blind spot 9 agree.

### 3. Prerequisites

M51, M52

### 4. Learning Outcomes

- Close the verified gap: Provider catalogues teach techniques; almost none teach how to read primary sources, reproduce N-day findings, do variant analysis, or run a research programme. Gemini Round 1/2 and audit blind spot 9 agree.
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M128 P01 — Reading papers, advisories, patches and commit histories as primary so|Reading papers, advisories, patches and commit histories as primary so]] — Reading papers, advisories, patches and commit histories as primary sources
- **P02** · [[M128 P02 — N-day reproduction in pinned lab versions|N-day reproduction in pinned lab versions]] — N-day reproduction in pinned lab versions: root-cause, not exploit copying
- **P03** · [[M128 P03 — Variant analysis|Variant analysis]] — Variant analysis: searching sibling code paths for the same bug class
- **P04** · [[M128 P04 — Hypothesis-driven research notebooks, negative results, reproducibilit|Hypothesis-driven research notebooks, negative results, reproducibilit]] — Hypothesis-driven research notebooks, negative results, reproducibility
- **P05** · [[M128 P05 — Research ethics, disclosure timelines, writing for peer review|Research ethics, disclosure timelines, writing for peer review]] — Research ethics, disclosure timelines, writing for peer review
- **P06** · [[M128 P06 — Lab|Lab]] — Lab: reproduce a pinned, publicly disclosed vulnerability's root cause in an isolated lab and write a variant-analysis report

### 6. Internal Technical Understanding

- Architecture and components
- Execution/data flow
- Trust boundaries
- Failure modes
- Observable telemetry

### 7. Offensive Research Perspective

Investigate relevant weaknesses only in owned, intentionally vulnerable, CTF/range or explicitly scoped systems, at mechanism level with toy/lab implementations.

### 8. Defensive Perspective

Identify observable behaviour, logs and telemetry; design prevention, detection, investigation and remediation for the same mechanisms.

### 9. Tools and Technologies

- Lab hypervisor/range — isolated practice
- Packet/log analysis tooling — evidence
- Documentation notebook — reproducible write-ups

### 10. Laboratory Requirements

Isolated lab/range as specified in the Proposed Addition practical work. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: reproduce the core mechanism in the lab and document it
- Intermediate: build/detect pair — create the weakness in your own lab system, then detect and fix it
- Advanced: blinded variant or unseen dataset; root-cause, evidence and defence report

### 12. Assessment

Blinded/objective where the domain allows: unseen lab variant or dataset, rubric over mechanism, evidence, detection/defence and write-up.

### 13. Expected Deliverables

- Technical report with repro and evidence
- Lab build/detection artefact
- Defensive recommendations

### 14. Relevant Certifications

No direct certification mapping claimed unless named in provider evidence; verify current codes at study time.

### 15. Cross-Module Relationships

- Prerequisites/related: [[M51]], [[M52]]
- Phase: [[Phase K — Research, Specialization & Career (2028 addition)]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Gemini N1 (Rounds 1-2); audit blind spot 9; OST2/pwn.college research substrate; SANS FOR610/SEC760 research-adjacent
- Notion: Cybersecurity Education & Course Intelligence — https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693
- Research files 00–06 and reconciliation 09 (2026-12-13)

---


---

# PHASE L — The Three Capstones (M98, M99, M100)

> [!abstract] Phase goal
> Three integrative capstones. Prerequisites: prior phases per dependency graph. Practical milestone: build/detect labs with blinded stage gate. Expected outcome: module capabilities evidenced by artefacts.

## M98 — [[M98 Index|CAPSTONE — The Hardware Implant]]

> [!info] Phase L · The Three Capstones · Suggested hours: 60 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

Design, build, programme and lab-assess an authorized hardware/embedded research device and defend every design decision (see Capstone A specification)

### 2. Why This Module Matters

The hardware capstone integrates electronics, firmware and wireless into one defensible device — and the detection guidance that defeats it.

### 3. Prerequisites

Phase H complete (M67–M72) + hardware trust/embedded additions

### 4. Learning Outcomes

- Design, build, programme and lab-assess an authorized hardware/embedded research device and defend every design decision (see Capstone A specification)
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M98 P01 — The Mission & Threat Model|The Mission & Threat Model]] — defining the device's objective and the (authorized) scenario it emulates
- **P02** · [[M98 P02 — Requirements & Constraints|Requirements & Constraints]] — size, power, stealth, and capability trade-offs
- **P03** · [[M98 P03 — Microcontroller Selection|Microcontroller Selection]] — choosing the right chip for the mission (ATtiny, ESP, RP2040, and why)
- **P04** · [[M98 P04 — Radio & Connectivity Choices|Radio & Connectivity Choices]] — deciding how (and whether) the device communicates
- **P05** · [[M98 P05 — Power Design|Power Design]] — batteries, harvesting, and running covertly for the mission duration
- **P06** · [[M98 P06 — Schematic Design|Schematic Design]] — turning requirements into a circuit
- **P07** · [[M98 P07 — PCB Layout|PCB Layout]] — designing the board in KiCad for the chosen form factor
- **P08** · [[M98 P08 — Fabrication & Sourcing|Fabrication & Sourcing]] — getting the board made and parts sourced
- **P09** · [[M98 P09 — Assembly & Soldering|Assembly & Soldering]] — building the physical device by hand
- **P10** · [[M98 P10 — Firmware Architecture|Firmware Architecture]] — designing the device's software in C/C++
- **P11** · [[M98 P11 — Implementing Core Capability|Implementing Core Capability]] — writing the firmware that fulfills the mission
- **P12** · [[M98 P12 — HID & Injection Logic|HID & Injection Logic]] — the keystroke or interface behavior, from M68
- **P13** · [[M98 P13 — Covert Communication|Covert Communication]] — the exfil or callback path, and how egress monitoring would catch it
- **P14** · [[M98 P14 — Air-Gap Bridging — Theory & Lab Demo|Air-Gap Bridging — Theory & Lab Demo]] — how implants cross isolated networks, demonstrated only in your own lab
- **P15** · [[M98 P15 — Concealment & Form Factor|Concealment & Form Factor]] — hiding the device convincingly in a real object
- **P16** · [[M98 P16 — Lab Testing & Reliability|Lab Testing & Reliability]] — proving the device works before any deployment
- **P17** · [[M98 P17 — The Authorized Deployment Plan|The Authorized Deployment Plan]] — scope, safety, legal sign-off, and rules of engagement
- **P18** · [[M98 P18 — Executing the Physical Engagement|Executing the Physical Engagement]] — the deployment against your lab or an authorized target
- **P19** · [[M98 P19 — The Defensive Half|The Defensive Half]] — how an organization detects and prevents exactly this device
- **P20** · [[M98 P20 — The Capstone Writeup|The Capstone Writeup]] — full documentation, findings, and defensive recommendations (deliverable)

### 6. Internal Technical Understanding

- Threat model and authorized scenario design
- Hardware/firmware architecture trade-offs
- Power, size and reliability engineering
- Lab deployment and measurement
- Defensive detection/inspection guidance

### 7. Offensive Research Perspective

Design, build and lab-deploy a benign covert-form-factor research device against your own lab, proving function with harmless markers only.

### 8. Defensive Perspective

Deliver USB/RF/physical inspection guidance, device-control policy and detection tests alongside the device.

### 9. Tools and Technologies

- KiCad — board design
- ESP32/microcontroller toolchains — firmware
- Logic analyzer/scope — validation
- Kismet/USBGuard — detection testing

### 10. Laboratory Requirements

Own lab/physical space or formally authorized target only; benign markers, no credential theft or covert real-world deployment. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: mission/threat model + component selection.
- Intermediate: prototype build and reliability testing.
- Advanced: final device + engagement writeup + defences.

### 12. Assessment

Capstone reviewed on engineering rigour, safety/scope and defensive guidance quality.

### 13. Expected Deliverables

- Working lab device + firmware
- Engagement writeup
- Detection/inspection guidance

### 14. Relevant Certifications

Capstone — no certification claimed

### 15. Cross-Module Relationships

- Prerequisites/related: [[M67]], [[M72]]
- Phase: [[Phase L — The Three Capstones]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-161 Supply Chain Risk Management
- OWASP Hardware/IoT testing resources
- IPC/KiCad design standards

---

## M99 — [[M99 Index|CAPSTONE — The Zero-Day Exploit Chain]]

> [!info] Phase L · The Three Capstones · Suggested hours: 45 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

Blinded pinned N-day/variant vulnerability research: root-cause, controlled validation, responsible disclosure (see Capstone B)

### 2. Why This Module Matters

The exploit-chain capstone proves original research end-to-end: discovery, primitives, mitigations and disclosure handled professionally.

### 3. Prerequisites

Phase F complete + Research Craft addition

### 4. Learning Outcomes

- Blinded pinned N-day/variant vulnerability research: root-cause, controlled validation, responsible disclosure (see Capstone B)
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M99 P01 — The Mission & the Hardened Target|The Mission & the Hardened Target]] — building or receiving the impenetrable range
- **P02** · [[M99 P02 — Reconnaissance & Attack-Surface Mapping|Reconnaissance & Attack-Surface Mapping]] — finding where untrusted input reaches code
- **P03** · [[M99 P03 — Target Triage & Prioritization|Target Triage & Prioritization]] — choosing the most promising components to attack
- **P04** · [[M99 P04 — Fuzzing Campaign|Fuzzing Campaign]] — building harnesses and running the discovery engine
- **P05** · [[M99 P05 — Crash Triage & Root-Cause Analysis|Crash Triage & Root-Cause Analysis]] — turning thousands of crashes into real bugs
- **P06** · [[M99 P06 — Building the First Primitive|Building the First Primitive]] — from a bug to a read, write, or control primitive
- **P07** · [[M99 P07 — Defeating ASLR|Defeating ASLR]] — the information leak that unlocks the address space
- **P08** · [[M99 P08 — Defeating DEP-NX|Defeating DEP-NX]] — the ROP chain that regains execution
- **P09** · [[M99 P09 — Defeating Stack Canaries|Defeating Stack Canaries]] — leaking or bypassing the cookie
- **P10** · [[M99 P10 — Defeating CFG & Modern Mitigations|Defeating CFG & Modern Mitigations]] — the control-flow-integrity bypass
- **P11** · [[M99 P11 — Chaining the Exploits|Chaining the Exploits]] — combining primitives into one reliable compromise
- **P12** · [[M99 P12 — Achieving Reliable Code Execution|Achieving Reliable Code Execution]] — making the exploit fire every time
- **P13** · [[M99 P13 — Post-Exploitation Against the Range|Post-Exploitation Against the Range]] — proving full compromise of the hardened target
- **P14** · [[M99 P14 — Coordinated Disclosure|Coordinated Disclosure]] — responsibly reporting any real vulnerabilities discovered
- **P15** · [[M99 P15 — The Research Writeup|The Research Writeup]] — the full exploit-development documentation (deliverable)

### 6. Internal Technical Understanding

- Attack-surface selection and research plan
- Vulnerability discovery (fuzzing/audit)
- Primitive development and mitigation analysis
- Chain reliability engineering
- Coordinated disclosure and writeup

### 7. Offensive Research Perspective

Against a hardened range you built or a sanctioned lab, chain original findings to benign proof markers, defeating modern mitigations in that environment only.

### 8. Defensive Perspective

Publish patches, detections and mitigation guidance; disclose any real bugs coordinately before release.

### 9. Tools and Technologies

- AFL++/libFuzzer — discovery
- Ghidra/GDB — analysis
- pwntools — chain scaffolding
- checksec — mitigation verification

### 10. Laboratory Requirements

Self-built hardened range/sanctioned CTF only; no third-party systems; disclosure for real bugs. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: research plan + target mapping.
- Intermediate: first primitive with reliability data.
- Advanced: full chain + research writeup + disclosure.

### 12. Assessment

Capstone scored on originality, reliability, documentation and ethics.

### 13. Expected Deliverables

- Exploit chain (lab range)
- Research writeup
- Disclosure/patch artefacts

### 14. Relevant Certifications

Capstone — no certification claimed

### 15. Cross-Module Relationships

- Phase: [[Phase L — The Three Capstones]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- Google Project Zero research standards
- OffSec EXP-401 (OSEE)
- OSS-Fuzz documentation

---

## M100 — [[M100 Index|CAPSTONE — The Unstoppable APT Defense]]

> [!info] Phase L · The Three Capstones · Suggested hours: 45 · Original module preserved · Core Spine: track/elective

### 1. Module Overview

Blinded-dataset APT defence: investigate simulated intrusion with telemetry, memory/network forensics and detection engineering (see Capstone C)

### 2. Why This Module Matters

The defence capstone proves the whole blue stack under pressure: detect, analyse, evict and learn from a simulated APT.

### 3. Prerequisites

Phase J complete + detection/DFIR additions

### 4. Learning Outcomes

- Blinded-dataset APT defence: investigate simulated intrusion with telemetry, memory/network forensics and detection engineering (see Capstone C)
- Explain the internal mechanisms, not only tool operation.
- Produce detection/defence and a reproducible write-up.

### 5. Complete Table of Contents

- **P01** · [[M100 P01 — The Scenario & the First Signal|The Scenario & the First Signal]] — the faint anomaly that reveals a breach in progress
- **P02** · [[M100 P02 — Establishing Ground Truth|Establishing Ground Truth]] — trusting nothing the compromised systems tell you
- **P03** · [[M100 P03 — Scoping the Intrusion|Scoping the Intrusion]] — how deep, how wide, how long — the questions that shape everything
- **P04** · [[M100 P04 — Memory Forensics Under Fire|Memory Forensics Under Fire]] — finding the injected, fileless payload with Volatility
- **P05** · [[M100 P05 — eBPF & Live Telemetry|eBPF & Live Telemetry]] — instrumenting the live environment to watch the adversary
- **P06** · [[M100 P06 — Capturing the Live Malware|Capturing the Live Malware]] — safely extracting the polymorphic sample
- **P07** · [[M100 P07 — Reverse-Engineering the Implant|Reverse-Engineering the Implant]] — understanding the malware's capabilities and logic
- **P08** · [[M100 P08 — Defeating Polymorphism|Defeating Polymorphism]] — finding the behavioral invariants a shape-shifter can't hide
- **P09** · [[M100 P09 — Mapping the Full Attack Chain|Mapping the Full Attack Chain]] — reconstructing initial access to current foothold
- **P10** · [[M100 P10 — Finding Every Foothold|Finding Every Foothold]] — the persistence hunt that must miss nothing
- **P11** · [[M100 P11 — Building Detections in Real Time|Building Detections in Real Time]] — writing the telemetry that tracks the adversary
- **P12** · [[M100 P12 — The Containment Decision|The Containment Decision]] — stopping the bleed without tipping off the adversary
- **P13** · [[M100 P13 — Coordinated Eradication|Coordinated Eradication]] — evicting the adversary from everywhere at once
- **P14** · [[M100 P14 — Recovery & Hardening|Recovery & Hardening]] — safely restoring and closing the door for good
- **P15** · [[M100 P15 — The Incident Report|The Incident Report]] — the full record: timeline, root cause, and lessons (deliverable)

### 6. Internal Technical Understanding

- Incident command and communications
- Detection/hunt across endpoint/network/identity
- Malware/memory analysis integration
- Containment/eradication sequencing
- Post-incident improvement programme

### 7. Offensive Research Perspective

Detect, analyse and evict a sophisticated simulated APT from your lab enterprise, preserving evidence throughout.

### 8. Defensive Perspective

Convert every adversary step into detections, hardening and playbook updates; retest to prove closure.

### 9. Tools and Technologies

- Security Onion/Wazuh — detection
- Volatility/Ghidra — analysis
- Velociraptor — response collection
- Sigma — new detections

### 10. Laboratory Requirements

Simulated APT in lab enterprise with benign markers; evidence handling as if real. Safety boundary: owned/intentionally vulnerable/CTF/range/explicitly scoped systems only; snapshots and telemetry enabled; RF transmit only where lawful and authorized (receive-only default).

### 11. Practical Assignments

- Beginner: incident plan and roles rehearsal.
- Intermediate: detection/triage of simulated intrusion.
- Advanced: full eviction + report + retest.

### 12. Assessment

Capstone scored on time-to-detect/contain, evidence quality and improvements verified.

### 13. Expected Deliverables

- Incident report
- Malware/memory analysis
- Detection pack + retest results

### 14. Relevant Certifications

Capstone — no certification claimed

### 15. Cross-Module Relationships

- Phase: [[Phase L — The Three Capstones]] · Roadmap: [[#🗺️ The Roadmap at a Glance]]

### 16. References

- NIST SP 800-61 Rev. 2
- SANS FOR508/SEC511
- MITRE ATT&CK Evaluations

---

---
## Master Navigation & Graph Links

- **Phase A · [[Phase A — Foundations of the Machine]]:** [[M01 Index|M01]] · [[M02 Index|M02]] · [[M03 Index|M03]] · [[M04 Index|M04]] · [[M05 Index|M05]] · [[M06 Index|M06]] · [[M07 Index|M07]] · [[M08 Index|M08]] · [[M09 Index|M09]] · [[M10 Index|M10]] · [[M11 Index|M11]] · [[M12 Index|M12]] · [[M101 Index|M101]] · [[M102 Index|M102]] · [[M103 Index|M103]] · [[M104 Index|M104]] · [[M132 Index|M132]]
- **Phase B · [[Phase B — Security Building Blocks]]:** [[M13 Index|M13]] · [[M14 Index|M14]] · [[M15 Index|M15]] · [[M16 Index|M16]] · [[M17 Index|M17]] · [[M18 Index|M18]] · [[M19 Index|M19]] · [[M20 Index|M20]] · [[M110 Index|M110]] · [[M111 Index|M111]] · [[M122 Index|M122]] · [[M124 Index|M124]] · [[M127 Index|M127]] · [[M131 Index|M131]]
- **Phase C · [[Phase C — Reconnaissance & Access]]:** [[M21 Index|M21]] · [[M22 Index|M22]] · [[M23 Index|M23]] · [[M24 Index|M24]] · [[M25 Index|M25]] · [[M26 Index|M26]] · [[M27 Index|M27]] · [[M130 Index|M130]]
- **Phase D · [[Phase D — Web & API Exploitation]]:** [[M28 Index|M28]] · [[M29 Index|M29]] · [[M30 Index|M30]] · [[M31 Index|M31]] · [[M32 Index|M32]] · [[M33 Index|M33]] · [[M34 Index|M34]] · [[M35 Index|M35]] · [[M129 Index|M129]]
- **Phase E · [[Phase E — System & Privilege Exploitation]]:** [[M36 Index|M36]] · [[M37 Index|M37]] · [[M38 Index|M38]] · [[M39 Index|M39]] · [[M40 Index|M40]] · [[M41 Index|M41]] · [[M42 Index|M42]] · [[M107 Index|M107]] · [[M126 Index|M126]]
- **Phase F · [[Phase F — Binary Exploitation & Reverse Engineering]]:** [[M43 Index|M43]] · [[M44 Index|M44]] · [[M45 Index|M45]] · [[M46 Index|M46]] · [[M47 Index|M47]] · [[M48 Index|M48]] · [[M49 Index|M49]] · [[M50 Index|M50]] · [[M51 Index|M51]] · [[M52 Index|M52]] · [[M106 Index|M106]]
- **Phase G · [[Phase G — Malware, C2 & Advanced Offense]]:** [[M53 Index|M53]] · [[M54 Index|M54]] · [[M55 Index|M55]] · [[M56 Index|M56]] · [[M57 Index|M57]] · [[M58 Index|M58]] · [[M59 Index|M59]] · [[M60 Index|M60]] · [[M125 Index|M125]]
- **Phase H · [[Phase H — Wireless, RF & Hardware Hacking]]:** [[M61 Index|M61]] · [[M62 Index|M62]] · [[M63 Index|M63]] · [[M64 Index|M64]] · [[M65 Index|M65]] · [[M66 Index|M66]] · [[M67 Index|M67]] · [[M68 Index|M68]] · [[M69 Index|M69]] · [[M70 Index|M70]] · [[M71 Index|M71]] · [[M72 Index|M72]] · [[M116 Index|M116]] · [[M117 Index|M117]]
- **Phase I · [[Phase I — Modern Infrastructure Security]]:** [[M73 Index|M73]] · [[M74 Index|M74]] · [[M75 Index|M75]] · [[M76 Index|M76]] · [[M77 Index|M77]] · [[M78 Index|M78]] · [[M79 Index|M79]] · [[M80 Index|M80]] · [[M81 Index|M81]] · [[M82 Index|M82]] · [[M105 Index|M105]] · [[M108 Index|M108]] · [[M109 Index|M109]] · [[M112 Index|M112]] · [[M113 Index|M113]] · [[M118 Index|M118]]
- **Phase J · [[Phase J — Defensive Security & DFIR]]:** [[M83 Index|M83]] · [[M84 Index|M84]] · [[M85 Index|M85]] · [[M86 Index|M86]] · [[M87 Index|M87]] · [[M88 Index|M88]] · [[M89 Index|M89]] · [[M90 Index|M90]] · [[M91 Index|M91]] · [[M92 Index|M92]] · [[M114 Index|M114]] · [[M115 Index|M115]] · [[M123 Index|M123]]
- **Phase K · [[Phase K — Research, Specialization & Career]]:** [[M93 Index|M93]] · [[M94 Index|M94]] · [[M95 Index|M95]] · [[M96 Index|M96]] · [[M97 Index|M97]] · [[M119 Index|M119]] · [[M120 Index|M120]] · [[M121 Index|M121]] · [[M128 Index|M128]]
- **Phase L · [[Phase L — The Three Capstones]]:** [[M98 Index|M98]] · [[M99 Index|M99]] · [[M100 Index|M100]]
- **Capstones:** [[M98 Index|Capstone A — Hardware Implant]] · [[M99 Index|Capstone B — Zero-Day Exploit Chain]] · [[M100 Index|Capstone C — Unstoppable APT Defense]]
- **Research intelligence:** [Cybersecurity Education & Course Intelligence (Notion)](https://app.notion.com/p/4358270fe0a081acb18cc7d926aab693)
- **Track Your Progress:** [[PROGRESS_TRACKER|Vault Progress Tracker]]
---

<div align="center">

# 🛡️ From Dev To Attacker

**A field journal on why vulnerabilities exist — not just how to exploit them.**

*Written from 10+ years of hands-on Web App & API penetration testing across
Income Tax, Banking, Retail, E-commerce, Freight Logistics, and Education platforms —
by someone who spent years writing the code attackers now target.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dheeraj%20Kumar%20Jayaswal-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/dheerajkumarjayaswal)
[![GitHub](https://img.shields.io/badge/GitHub-dheeraj--jayaswal-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dheeraj-jayaswal)
[![Location](https://img.shields.io/badge/Location-Dublin%2C%20Ireland-FF6B6B?style=for-the-badge&logo=googlemaps&logoColor=white)](https://github.com/dheeraj-jayaswal)

</div>

---

## 📌 What Is This Repository?

Most AppSec content teaches you **how** to exploit a vulnerability. This journal spends
equal time on **why the vulnerability exists in the first place** — because I didn't
start my career as an attacker. I spent years as a full-stack developer (ASP.NET / SQL
Server) before moving into offensive security, and that background is the entire premise
of this repository: I've written the kind of code that gets exploited, so I know exactly
which shortcuts, deadline pressures, and assumptions lead to it.

I'm currently a Principal Penetration Tester at VikingCloud (previously Technology Lead – Offensive
Security at Infosys), with 16+ years in IT and 10+ years focused on Web Application & API Penetration Testing. Every write-up
here reflects real patterns seen across professional engagements (sanitised and
anonymised — no client-identifying detail is ever included).

Each entry follows the same structure:

| Section | What you'll find |
|---|---|
| 🔍 **What it is** | Plain-English explanation — no jargon wall |
| 🌱 **Why it exists** | The actual developer/architectural mistake behind it — the "dev" lens |
| ⚔️ **How to find it** | Recon and detection methodology, real tool commands |
| 💥 **How to exploit it** | Step-by-step exploitation, PoC-level detail — the "attacker" lens |
| 🌍 **Where this actually bites** | Real business impact, broken down by industry |
| 📋 **How to report it** | Severity rationale, business framing, remediation guidance |

---

## 🏢 Why the Domain Angle Matters

A vulnerability class doesn't carry the same weight everywhere. Having tested
applications across **Income Tax platforms, Banking systems, Retail & E-commerce
storefronts, Freight Logistics platforms, and Education portals**, I've seen the exact
same bug produce a shrug in one industry and a regulatory incident in another. The
**"Where this actually bites"** section in every write-up exists specifically to carry
that context — generically, without any real client data — so severity reasoning
reflects actual business risk, not just a CVSS score in isolation.

---

---


## 🧭 How This Fits With My Other Repos

| Repository | What's in it |
|---|---|
| **[From-Dev-To-Attacker](https://github.com/dheeraj-jayaswal/From-Dev-To-Attacker)** *(this repo)* | My flagship field journal — 67 original write-ups on vulnerability patterns, written from a developer's lens, with enterprise domain-impact framing across Income Tax, Banking, Retail, E-commerce, Freight Logistics, and Education |
| [Pentest-Engagement-Playbook](https://github.com/dheeraj-jayaswal/Pentest-Engagement-Playbook) | Consultant-grade scoping, ROE, severity rationale, and executive reporting templates — the client-facing operational playbook behind an engagement |
| [CICD-Goat-Vapt-Writeup](https://github.com/dheeraj-jayaswal/CICD-Goat-Vapt-Writeup) | Full VAPT writeup against OWASP CICD-Goat — 16 findings including CVE-2024-23897, mapped to the OWASP Top 10 CI/CD Security Risks, with PoCs and interview-ready summaries |
| [From-Pentester-To-Red-Teamer](https://github.com/dheeraj-jayaswal/From-Pentester-To-Red-Teamer) | My structured 24-month roadmap for transitioning from Web/API pentesting into Red Teaming — phases, labs, certifications, and progress tracked openly as I work through it |
| [AppSec-From-The-Trenches](https://github.com/dheeraj-jayaswal/AppSec-From-The-Trenches) | Pentest tools & methodology reference — how I actually use Burp Suite, Nmap, Metasploit, Hydra, Hashcat, and more, plus my WAPT methodology |
| [AI-LLM-From-The-Trenches](https://github.com/dheeraj-jayaswal/AI-LLM-From-The-Trenches) | LLM & agentic-AI security series — OWASP LLM/ASI risks (prompt injection, tool-abuse, RAG poisoning, the lethal trifecta) with runnable offline labs, a run_all harness, and CI |
| [Cloud-From-The-Trenches](https://github.com/dheeraj-jayaswal/Cloud-From-The-Trenches) | Cloud security series — IAM privilege-escalation, SSRF-to-metadata, Kubernetes/registry, cross-account trust, IaC & governance — with runnable offline labs and an optional LocalStack tier |
| [Mobile-From-The-Trenches](https://github.com/dheeraj-jayaswal/Mobile-From-The-Trenches) | Mobile (Android/iOS) security series — storage, pinning, IPC, biometrics, reversing, deep-links, overlays, backup/sync — with runnable offline labs and an optional MobSF/Frida tier |
| [API-From-The-Trenches](https://github.com/dheeraj-jayaswal/API-From-The-Trenches) | Deep-dive API security series — OWASP API Top 10 coverage, BOLA, JWT attacks, GraphQL testing, full methodology |
| [Bug-Bounty-Hunting-Companion](https://github.com/dheeraj-jayaswal/Bug-Bounty-Hunting-Companion) | Real, publicly-disclosed bug bounty reports broken into reproducible checklists |
| [DarkWeb-From-The-Trenches](https://github.com/dheeraj-jayaswal/DarkWeb-From-The-Trenches) | Threat intelligence & dark web OSINT methodology — credential leak monitoring, ransomware tracking, pre-engagement TI |
| [.pcap-Arsenal](https://github.com/dheeraj-jayaswal/.pcap-Arsenal) | Packet captures organized by protocol, for Web/API/Network-layer analysis and learning |
| [From-Zero-To-CVE](https://github.com/dheeraj-jayaswal/From-Zero-To-CVE) | My end-to-end playbook for taking a vulnerability from discovery to a published CVE with verified credit — CNA routing, responsible disclosure, GHSA/VulDB/MITRE CNA-LR submission walkthroughs, honest FACT/EVIDENCE grading, and copy-paste templates |

---


## 🗂️ Categories

This journal now spans the full breadth of enterprise Web App & API pentesting — 67 entries across 11 categories. New entries will continue to be added over time within these categories.

- **🔍 Recon & Fingerprinting** — subdomain enumeration, DNS zone transfer, wildcard detection, subdomain takeover, dangling CNAMEs, reverse DNS, ASN/IP range mapping, certificate transparency, JS endpoint extraction, Wayback Machine harvesting, directory/file bruteforce, hidden parameter discovery, API endpoint discovery, robots.txt/sitemap leaks, Shodan/Censys exposed services, server banner & framework version disclosure, admin panel discovery, Cloudflare origin IP leaks
- **🛡️ Access Control** — IDOR, BOLA, privilege escalation, mass assignment
- **🔑 Authentication & Session** — JWT attacks, auth bypass, MFA bypass, password reset flaws, brute force, username enumeration (response & timing), account lockout bypass
- **🗃️ Sensitive Data Exposure** — pastebin/gist leaks, backup file discovery, source map exposure, GitHub dorking for API keys, hardcoded credentials in git history, exposed S3 buckets
- **🔗 Supply Chain Security** — dependency confusion (npm/PyPI namespace squatting)
- **⚙️ Security Misconfiguration** — debug mode in production, error stack traces, phpinfo/debug endpoints, security header analysis
- **💉 Injection** — SQL injection, NoSQL injection, OS command injection, SSTI, XSS, CSV/formula injection
- **🌐 API Security** — BOLA, mass assignment, excessive data exposure, lack of rate limiting, GraphQL security, BFLA
- **☁️ Cloud & Infrastructure** — SSRF to cloud metadata, IAM privilege escalation, exposed Docker/Kubernetes APIs, CI/CD secrets exposure, Terraform state exposure
- **📁 File Upload & Path Traversal** — unrestricted file upload, path traversal/LFI, ZIP Slip, remote file inclusion
- **💼 Business Logic** — race conditions, price manipulation, workflow step bypass, coupon/discount abuse, negative quantity/value manipulation

---

## 📖 How To Use This

**New to AppSec?** Start with Recon & Fingerprinting — every entry builds up from first
principles before commands appear.

**Experienced tester or consultant?** Jump to any topic directly. The domain-impact
sections and reporting guidance are written to be adaptable for your own client-facing
reports.

**Developer reading this to secure your own code?** The "Why it exists" section in every
entry is written specifically for you — it names the actual coding/architecture mistake,
not just the attack.

---

---


## 🧠 Testing Philosophy

> *"The best penetration testers think like developers first and attackers second. If you understand why code was written a certain way, you'll always find more than a scanner ever will."*

I approach every engagement in three phases:

**1. Understand before you attack** — Read the application. Use it as a real user. Understand the business logic before touching a single tool.

**2. Manual first, tools second** — Automated scanners find what they're configured to find. The interesting bugs are always found by thinking, not scanning.

**3. Report like a developer** — A finding that developers can't understand or reproduce is a finding that doesn't get fixed.

---


## 👤 About Me

- 👤 **Name** — Dheeraj Kumar Jayaswal
- 🌍 **Location** — Dublin, County Dublin, Ireland
- 💼 **Role** — Principal Penetration Testing Consultant | VikingCloud (previously Technology Lead – Offensive Security, Infosys Limited)
- 🎯 **Primary Focus** — Web Application & API Security — Offensive Security Consulting
- 🏆 **Experience** — 16+ Years in IT | 10+ Years in Offensive Security
- 🔎 **Edge** — Started as a full-stack developer (ASP.NET / SQL Server) — I think like a developer and attack like a hacker
- 🎓 **Pursuing** — OSCP (OffSec) · OSED (OffSec) → OSCE3
- 🏢 **Domains** — Income Tax · Banking · Retail · E-commerce · Freight Logistics · Education
- 📝 **Sharing** — Enterprise pentest field notes, methodology, and practical write-ups from real-world engagements

---


## 🏅 Certifications

| Certification | Issuer | Status |
|---|---|---|
| Certified Ethical Hacker (CEH) | EC-Council | ✅ 2021 |
| AWS Certified Solutions Architect – Associate | Amazon Web Services | ✅ 2022 |
| AWS Certified Cloud Practitioner | Amazon Web Services | ✅ 2022 |
| Executive Certificate in Cyber Security | IIT Kanpur | ✅ 2026 |
| OSWE — OffSec Web Expert (OSCE3 track) | OffSec | ✅ 2026 |
| OSEP — OffSec Experienced Penetration Tester | OffSec | ✅ 2026 |
| CRTP — Certified Red Team Professional | Altered Security | ✅ 2026 |
| CRTL — Certified Red Team Lead | Zero-Point Security (Fortra) | ✅ 2026 |
| CRTO — Certified Red Team Operator | Zero-Point Security (Fortra) | ✅ 2026 |

**Future direction — Red Teaming:** OSCP · OSED · CRTE (→ OSCE3)

---


## 📄 License
[![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue)](LICENSE.md)
[![Last Commit](https://img.shields.io/github/last-commit/dheeraj-jayaswal/From-Dev-To-Attacker)](https://github.com/dheeraj-jayaswal/From-Dev-To-Attacker/commits/main)

⭐ If this helped you, consider starring the repo — it helps others find it too.

---

## 🤝 Connect

[LinkedIn](https://linkedin.com/in/dheerajkumarjayaswal) — open to consulting, collaboration, and security discussions.

---

<div align="center">

*Every vulnerability has two stories: how it was written, and how it was broken.*
*This journal tells both.*

**#FromDevToAttacker · #AppSec · #PenTest · #WebSecurity · #APISecurity · #OffensiveSecurity**

</div>

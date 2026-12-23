# Cyber Security Training

**English** | [日本語](jp/README.md)

A curated list of platforms, certifications, videos, CTFs, and books for learning offensive and defensive security.

- [Platforms](#platforms)
- [Certifications](#certifications)
- [YouTube](#youtube)
- [CTF](#ctf)
- [Books](#books)
- [References](#references)
- [Author](#author)

## Platforms

| Platform | Level | Description |
|---|---|---|
| [TryHackMe](https://tryhackme.com/) | Beginner and up | Guided, step-by-step rooms with virtual labs |
| [VulnHub](https://www.vulnhub.com/) | Beginner and up | Vulnerable VMs to download and attack locally in VirtualBox or VMware |
| [Hack The Box Academy](https://academy.hackthebox.com/) | Beginner to intermediate | Hands-on modules and job-role paths, from red team to blue team; some paths lead to a certification |
| [Hack The Box](https://www.hackthebox.com/) | Intermediate and up | Machines for penetration testing, CTF-style Challenges, and Pro Labs; retired machines need a paid plan |

## Certifications

### TryHackMe (start here)

Hands-on exams for people starting out, each with a matching learning path. See the [full list](https://tryhackme.com/certifications).

Suggested order: **SEC0 → SEC1 → PT1** (offensive) or **SAL1** (defensive). If you already know networking and operating systems, start with SEC1.

| Certification | Learning path | Focus |
|---|---|---|
| [SEC0: Pre Security](https://tryhackme.com/certification/pre-security) | Pre Security | Complete beginners: networking, operating systems, and how the web works |
| [SEC1: Cyber Security 101](https://tryhackme.com/certification/cyber-security-101) | Cyber Security 101 | Security basics, both offensive and defensive |
| [PT1: Junior Penetration Tester](https://tryhackme.com/certification/junior-penetration-tester) | Jr Penetration Tester | Offensive track: 48-hour practical exam on web, network, and Active Directory targets, with a graded report |
| [SAL1: Security Analyst Level 1](https://tryhackme.com/certification/security-analyst-level-1) | SOC Level 1 | Defensive track: alert triage and incident reports in a SOC simulator |

Next steps after the basics:

| Certification | Focus |
|---|---|
| [WEB1: Web App Pentester Level 1](https://tryhackme.com/certification/web-application-pentester-level-1) | Web application testing |
| [PT2: Penetration Tester Level 2](https://tryhackme.com/certification/penetration-tester-level-2) | Advanced penetration testing |
| [SAL2: Security Analyst Level 2](https://tryhackme.com/certification/security-analyst-level-2) | Advanced SOC investigation and threat hunting |
| [WinIR: Windows Incident Responder](https://tryhackme.com/certification/windows-incident-responder) | Incident response on Windows |
| [AI1: AI Security Level 1](https://tryhackme.com/certification/ai-security) | Attacking and defending AI systems |

### Hack The Box

Each exam requires completing the matching Academy path first. See the [full list](https://academy.hackthebox.com/preview/certifications).

| Certification | Focus |
|---|---|
| CPTS: Certified Penetration Testing Specialist ([video](https://www.youtube.com/watch?v=ZhqA1-8MnD8)) | Penetration testing and commercial-grade reporting |
| CWES: Certified Web Exploitation Specialist ([video, as CBBH](https://www.youtube.com/watch?v=eUYtNKuqzrU)) | Web application testing; [renamed from CBBH](https://www.hackthebox.com/blog/htb-cwes-announcement) in October 2025 |
| CDSA: Certified Defensive Security Analyst | Security analysis, SOC operations, and incident handling |

### OffSec

See the [full list](https://www.offsec.com/courses/).

#### Penetration testing and red teaming

| Certification | Course | Focus |
|---|---|---|
| OSCP / OSCP+: OffSec Certified Professional | [PEN-200](https://www.offsec.com/courses/pen-200/) | Foundational penetration testing. OSCP does not expire; the "+" [lasts three years](https://www.offsec.com/blog/everything-you-need-to-know-about-the-oscp-plus/) |
| OSEP: OffSec Experienced Penetration Tester | [PEN-300](https://www.offsec.com/courses/pen-300/) | Evasion techniques and breaching defenses |
| OSWP: OffSec Wireless Professional | [PEN-210](https://www.offsec.com/courses/pen-210/) | Wireless network attacks |
| OSAI / OSAI+: OffSec AI Red Teamer | [AI-300](https://www.offsec.com/courses/ai-300/) | Red teaming of AI systems, including LLMs and RAG pipelines |

#### Web application security

| Certification | Course | Focus |
|---|---|---|
| OSWA: OffSec Web Assessor | [WEB-200](https://www.offsec.com/courses/web-200/) | Foundations of web application assessment |
| OSWE: OffSec Web Expert | [WEB-300](https://www.offsec.com/courses/web-300/) | White-box web application testing and exploit development |

#### Exploit development

| Certification | Course | Focus |
|---|---|---|
| OSED: OffSec Exploit Developer | [EXP-301](https://www.offsec.com/courses/exp-301/) | Custom exploits that bypass modern security mitigations |
| OSEE: OffSec Exploitation Expert | [EXP-401](https://www.offsec.com/courses/exp-401/) | Advanced Windows exploitation. OffSec's most challenging course, taught in person only |

#### Defense

| Certification | Course | Focus |
|---|---|---|
| OSDA: OffSec Defense Analyst | [SOC-200](https://www.offsec.com/courses/soc-200/) | Security operations and SOC analysis |
| OSTH: OffSec Threat Hunter | [TH-200](https://www.offsec.com/courses/th-200/) | Threat hunting |
| OSIR: OffSec Incident Responder | [IR-200](https://www.offsec.com/courses/ir-200/) | Incident response |

#### Fundamentals

| Certification | Course | Focus |
|---|---|---|
| OSCC-SEC: OffSec CyberCore Certified | [SEC-100](https://www.offsec.com/courses/sec-100/) | Cybersecurity essentials |
| OSCC-SJD: OffSec CyberCore Certified | [SJD-100](https://www.offsec.com/courses/sjd-100/) | Secure Java development |
| KLCP: Kali Linux Certified Professional | [PEN-103](https://www.offsec.com/courses/pen-103/) | Kali Linux installation, configuration, and use |

**[OSCE³](https://help.offsec.com/hc/en-us/articles/4403282452628-OSCE-FAQ)** (OffSec Certified Expert³) is awarded automatically to anyone who earns OSWE, OSEP, and OSED.

OSMR (EXP-312, macOS) is [no longer offered](https://help.offsec.com/hc/en-us/articles/41591722499604-OSMR-Certification-Exam-Changes-FAQ); its exam ended in November 2025.

For Japanese speakers, [GMO Cybersecurity by Ierae](https://gmo-cybersecurity.com/service/ierae-academy/oscp/) offers an OSCP course in Japanese.

### HackTricks Training

Hands-on cloud, Kubernetes, and Linux courses from the HackTricks team. See the [full list](https://hacktricks-training.com/courses/).

#### Cloud and Kubernetes red teaming

| Target | Apprentice (certificate of completion) | Expert (certification exam) |
|---|---|---|
| AWS | [ARTA](https://hacktricks-training.com/courses/arta/) | [ARTE](https://hacktricks-training.com/courses/arte/) |
| Azure / Entra ID | [AzRTA](https://hacktricks-training.com/courses/azrta/) | [AzRTE](https://hacktricks-training.com/courses/azrte/) |
| GCP / Google Workspace | [GRTA](https://hacktricks-training.com/courses/grta/) | [GRTE](https://hacktricks-training.com/courses/grte/) |
| Kubernetes | [KRTA](https://hacktricks-training.com/courses/krta/) | [KRTE](https://hacktricks-training.com/courses/krte/) |

Apprentice is the introductory part of the matching Expert course. Expert also starts from the basics and does not require Apprentice first.

#### Linux

| Certification | Focus |
|---|---|
| [LHE](https://hacktricks-training.com/courses/lhe/): Linux Hardening Expert | Linux hardening and privilege escalation |
| [LEE](https://hacktricks-training.com/courses/lee/): Linux Exploitation Expert | Exploit development: userland, heap, ARM, kernel, and browser |

Two achievement certifications are awarded for completing a set: **CRTE** (Cloud Red Team Expert) for ARTE, AzRTE, and GRTE, and **LE** (Linux Expert) for LHE and LEE.

### IPA (Japan)

[Registered Information Security Specialist Examination](https://www.ipa.go.jp/shiken/kubun/sc.html) (情報処理安全確保支援士試験): a Japanese national exam covering security management, risk assessment, and incident response. There are no eligibility requirements. It moves to computer-based testing in fiscal year 2026.

- [Past exams](https://www.ipa.go.jp/shiken/mondai-kaiotu/index.html) (Japanese)
- [Exam textbook, 2023 edition](https://t.ly/wLLQK) (Japanese)

### Other providers

- [GIAC](https://www.giac.org/certifications)
- [ISC2](https://www.isc2.org/certifications)
- [INE](https://ine.com/certifications) (formerly eLearnSecurity)

## YouTube

### Creators

- [IppSec](https://www.youtube.com/@ippsec) ([X](https://x.com/ippsec))
- [John Hammond](https://www.youtube.com/@_JohnHammond)
- [LiveOverflow](https://www.youtube.com/@LiveOverflow)
- [xct](https://www.youtube.com/@xct_de)
- [geohot](https://www.youtube.com/@geohotarchive) ([Twitch](https://www.twitch.tv/georgehotz), [Instagram](https://www.instagram.com/georgehotz/))
- [kurenaif](https://www.youtube.com/@kurenaif) (Japanese)

### Conferences

- [Black Hat](https://www.youtube.com/@BlackHatOfficialYT): security research briefings held in the United States, Europe, and Asia
- [CODE BLUE](https://www.youtube.com/@CODEBLUE_jp): international security conference in Japan

## CTF

- [CTFtime](https://ctftime.org/): event calendar, team rankings, and write-ups
- [SECCON](https://www.seccon.jp/): Japanese security contest and conference
- [pwnable.kr](https://pwnable.kr/): always-open binary exploitation challenges
- [pwnable.tw](https://pwnable.tw/challenge/): always-open binary exploitation challenges

## Books

All of these are in Japanese.

- [入門セキュリティコンテスト ―― CTFを解きながら学ぶ実戦技術](https://www.amazon.co.jp/dp/4297131803) (introduction to CTFs)
- [サイバーセキュリティプログラミング 第2版 ―Pythonで学ぶハッカーの思考](https://www.amazon.co.jp/dp/4873119731) (Japanese edition of *Black Hat Python*, 2nd edition)
- [物理セキュリティの実践 (ハッカーの技術書)](https://www.amazon.co.jp/dp/4781702562) (physical security)
- [解析魔法少女 美咲ちゃん マジカル・オープン!](https://www.amazon.co.jp/dp/4798008532) (reverse engineering)

## References

- [HackTricks](https://book.hacktricks.wiki/en/index.html)
- [Yunolay's Web CheatSheet](https://yunolay.com/cheatsheet/): commands and techniques for pentesting and CTFs
- [OSCP Enumeration Checklist](https://yunolay.com/oscp-checklist.html) (Japanese)

## Author

If this list helps you, a follow is appreciated.

[X](https://x.com/Yunolay) | [YouTube](https://www.youtube.com/@Yunolay) | [GitHub](https://github.com/Yunolay) | [Website](https://yunolay.com/) | [Blog](https://blog.yunolay.com/)

---

Only test systems you own or are authorized to test.

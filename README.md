# Cyber Security Training

**English** | [日本語](jp/README.md)

A curated list of platforms, certifications, videos, CTFs, and books for learning offensive and defensive security.

- [Platforms](#platforms)
- [Certifications](#certifications)
- [YouTube](#youtube)
- [Conferences](#conferences)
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

- [IppSec](https://www.youtube.com/@ippsec) ([X](https://x.com/ippsec))
- [John Hammond](https://www.youtube.com/@_JohnHammond)
- [LiveOverflow](https://www.youtube.com/@LiveOverflow)
- [xct](https://www.youtube.com/@xct_de)
- [geohot](https://www.youtube.com/@geohotarchive) ([Twitch](https://www.twitch.tv/georgehotz), [Instagram](https://www.instagram.com/georgehotz/))
- [kurenaif](https://www.youtube.com/@kurenaif) (Japanese)

## Conferences

Many of these publish their talks for free. Check each site for current dates and locations.

### Major international events

| Conference | Location | Focus | Videos |
|---|---|---|---|
| [Black Hat](https://www.blackhat.com/) | US, Europe, Asia | Security research briefings and training | [YouTube](https://www.youtube.com/@BlackHatOfficialYT) |
| [DEF CON](https://defcon.org/) | Las Vegas, US | Hacker convention with villages and CTFs; [media archive](https://media.defcon.org/) | [YouTube](https://www.youtube.com/@DEFCONConference) |
| [RSAC](https://www.rsaconference.com/) | San Francisco, US | Industry and enterprise security | [YouTube](https://www.youtube.com/user/RSAConference) |
| [Chaos Communication Congress](https://events.ccc.de/) | Germany | Hacking, technology, and society | [YouTube](https://www.youtube.com/@mediacccde) |
| [OWASP Global AppSec](https://owasp.org/events/) | Worldwide | Application security | [YouTube](https://www.youtube.com/@OWASPGLOBAL) |
| [Security BSides](https://bsides.org/) | Worldwide | Community-run local events | - |

### Offensive security and exploitation

| Conference | Location | Focus | Videos |
|---|---|---|---|
| [OffensiveCon](https://www.offensivecon.org/) | Berlin, Germany | Vulnerability research and exploitation | [YouTube](https://www.youtube.com/@OffensiveCon) |
| [REcon](https://recon.cx/) | Montreal, Canada | Reverse engineering and exploitation | [YouTube](https://www.youtube.com/@reconmtl) |
| [RE//verse](https://re-verse.io/) | US | Reverse engineering, vulnerability research, and malware analysis | [YouTube](https://www.youtube.com/@REverseConf) |
| [Hexacon](https://www.hexacon.fr/) | Paris, France | Offensive security | - |
| [TyphoonCon](https://typhooncon.com/) | Seoul, South Korea | Offensive security | [YouTube](https://www.youtube.com/@ssdsecuredisclosure) |
| [POC](https://powerofcommunity.net/) | South Korea | Technical security and hacking research | - |
| [Zer0Con](https://zer0con.org/) | South Korea | Finding and exploiting vulnerabilities; closed event by POC | - |
| [CanSecWest](https://secwest.net/) | Vancouver, Canada | Applied security research | [YouTube](https://www.youtube.com/channel/UCUHIyEoUQupzqdMYzOhTfBw) |
| [DistrictCon](https://www.districtcon.org/) | Washington, D.C., US | Hacker conference for builders and breakers | [YouTube](https://www.youtube.com/@DistrictCon) |
| [SO-CON](https://specterops.io/so-con/) | US | Identity and attack paths, by SpecterOps | [YouTube](https://www.youtube.com/channel/UCWMKKqCCQkUjU8dIyiL1yhQ) |
| [x33fcon](https://www.x33fcon.com/) | Gdynia, Poland | Red, blue, and purple teaming | [YouTube](https://www.youtube.com/@x33fcon) |

### Asia

| Conference | Location | Focus | Videos |
|---|---|---|---|
| [SINCON](https://www.infosec-city.com/) | Singapore | Technical talks and workshops, by Infosec In the City | [YouTube](https://www.youtube.com/@InfosecIntheCity) |
| [Off-By-One](https://offbyone.sg/) | Singapore | Community security conference | [YouTube](https://www.youtube.com/@offbyoneconf) |
| [HITCON](https://hitcon.org/) | Taiwan | Hacker community conference | - |
| [Nullcon](https://nullcon.net/) | India, Germany | Security research, training, and CTFs | [YouTube](https://www.youtube.com/@nullcon) |
| [HITB (Hack In The Box)](https://www.youtube.com/@hitbsecconf) | Asia, Europe, Middle East | Talk archive on YouTube | [YouTube](https://www.youtube.com/@hitbsecconf) |

### Japan

| Conference | Location | Focus | Videos |
|---|---|---|---|
| [CODE BLUE](https://codeblue.jp/) | Tokyo | International security conference | [YouTube](https://www.youtube.com/@CODEBLUE_jp) |
| [SECCON](https://www.seccon.jp/) | Japan | CTF and conference | - |
| [JSAC](https://jsac.jpcert.or.jp/) | Tokyo | Incident analysis and response, by JPCERT/CC | [YouTube](https://www.youtube.com/channel/UCg3LUVPVFZMoMS0UFYVOdeg) |
| [AVTOKYO](https://www.avtokyo.org/) | Tokyo | Hacker party: "no drink, no hack" | - |
| [BSides Tokyo](https://bsides.tokyo/) | Tokyo | Community-run Security BSides event | - |

### Europe

| Conference | Location | Focus | Videos |
|---|---|---|---|
| [TROOPERS](https://troopers.de/) | Heidelberg, Germany | Attack and defense research, by ERNW | [YouTube](https://www.youtube.com/@TROOPERScon) |
| [Insomni'hack](https://www.insomnihack.ch/) | Switzerland | Conference and hacking contest | [YouTube](https://www.youtube.com/user/scrtinsomnihack) |
| [44CON](https://44con.com/) | London, UK | Technical security talks and training | [YouTube](https://www.youtube.com/@44contv) |
| [SSTIC](https://www.sstic.org/) | Rennes, France | Technical security research (mostly in French) | - |
| [leHACK](https://lehack.org/) | Paris, France | Hacker convention | [YouTube](https://www.youtube.com/user/hzvprod) |
| [GreHack](https://grehack.fr/) | Grenoble, France | Conference and CTF | [YouTube](https://www.youtube.com/channel/UCXpdxLSDlJmgphPCRK9kR_Q) |
| [BruCON](https://www.brucon.org/) | Belgium | Security and hacker conference | [YouTube](https://www.youtube.com/@brucontalks) |
| [hack.lu](https://hack.lu/) | Luxembourg | Open security convention | - |
| [No Hat](https://www.nohat.it/) | Bergamo, Italy | Technical security research | [YouTube](https://www.youtube.com/@BITMHacklab) |
| [RomHack](https://romhack.io/) | Italy | Conference, training, and hacker camp | [YouTube](https://www.youtube.com/channel/UC39Pjl50UdfIroKa-CHeaxw) |
| [RootedCON](https://www.rootedcon.com/) | Spain | Security conference in Spanish | - |
| [Security Fest](https://securityfest.com/) | Gothenburg, Sweden | Single-track technical conference | [YouTube](https://www.youtube.com/@securityfest) |
| [Disobey](https://disobey.fi/) | Finland | Nordic hacker event | [YouTube](https://www.youtube.com/channel/UCOtuVFYdy-Bu0zQ0rRyhQzg) |

### Americas

| Conference | Location | Focus | Videos |
|---|---|---|---|
| [NorthSec](https://nsec.io/) | Montreal, Canada | Conference, training, and CTF | [YouTube](https://www.youtube.com/c/NorthSecIo) |
| [SecTor](https://www.blackhat.com/sector/) | Toronto, Canada | Security conference by Black Hat | - |
| [Wild West Hackin' Fest](https://wildwesthackinfest.com/) | US | Hands-on, education-focused conference | [YouTube](https://www.youtube.com/@WildWestHackinFest) |
| [Ekoparty](https://ekoparty.org/) | Buenos Aires, Argentina | Largest hacking conference in Latin America | [YouTube](https://www.youtube.com/@ekopartyconference) |

### Specialized topics

| Conference | Location | Focus | Videos |
|---|---|---|---|
| [hardwear.io](https://hardwear.io/) | Netherlands, US | Hardware security | [YouTube](https://www.youtube.com/@hardweario) |
| [Objective by the Sea](https://objectivebythesea.org/) | Varies | Apple platform security | - |
| [fwd:cloudsec](https://fwdcloudsec.org/) | North America, Europe | Cloud security | [YouTube](https://www.youtube.com/@fwdcloudsec) |
| [Botconf](https://www.botconf.eu/) | Europe | Botnets and malware | - |
| [Virus Bulletin](https://www.virusbulletin.com/conference/) | Varies | Malware and threat intelligence | - |
| [LABScon](https://www.labscon.io/) | US | Threat research, by SentinelLABS | - |
| [FIRST Conference](https://www.first.org/conference/) | Varies | Incident response and CSIRTs | [YouTube](https://www.youtube.com/c/FIRSTdotorg) |

### Academic

| Conference | Location | Focus | Videos |
|---|---|---|---|
| [USENIX Security](https://www.usenix.org/conferences) | Varies | Systems and network security | [YouTube](https://www.youtube.com/@USENIX) |
| [IEEE S&P](https://www.ieee-security.org/) | US | Security and privacy | - |
| [ACM CCS](https://www.sigsac.org/ccs.html) | Varies | Computer and communications security | - |
| [NDSS](https://www.ndss-symposium.org/) | San Diego, US | Network and distributed system security | [YouTube](https://www.youtube.com/@NDSSSymposium) |

## CTF

- [CTFtime](https://ctftime.org/): event calendar, team rankings, and write-ups
- [SECCON](https://www.seccon.jp/): Japanese security contest and conference
- [pwnable.kr](https://pwnable.kr/): always-open binary exploitation challenges
- [pwnable.tw](https://pwnable.tw/challenge/): always-open binary exploitation challenges

## Books

Books are in Japanese unless noted. Stars are my personal ratings out of five; "-" means not rated.

### Programming

| Book | Rating | Comment |
|---|---|---|
| [リーダブルコード ―より良いコードを書くためのシンプルで実践的なテクニック](https://www.amazon.co.jp/dp/4873115655) (The Art of Readable Code) | ⭐⭐⭐ | Known for calling the "never use multiple return statements" rule nonsense ([source](https://x.com/Comamoca_/status/1562716789254934528)) |
| [サイバーセキュリティプログラミング 第2版 ―Pythonで学ぶハッカーの思考](https://www.amazon.co.jp/dp/4873119731) (Black Hat Python, 2nd edition) | - | - |

### Networking

| Book | Rating | Comment |
|---|---|---|
| [マスタリングTCP/IP 入門編(第6版)](https://www.amazon.co.jp/dp/B0827QNDNT) (Mastering TCP/IP: Introduction) | ⭐⭐⭐⭐ | - |
| [マスタリングTCP/IP 情報セキュリティ編(第2版)](https://www.amazon.co.jp/dp/B0B55YNL58) (Mastering TCP/IP: Information Security) | ⭐⭐⭐⭐ | - |

### Binary exploitation and reverse engineering

| Book | Rating | Comment |
|---|---|---|
| [解題pwnable セキュリティコンテストに挑戦しよう!](https://www.amazon.co.jp/dp/B08Q3JKBR3) (Pwnable challenges explained) | ⭐⭐⭐⭐⭐ | Covers simple buffer overflows through heap exploitation; a commercial edition of a self-published book by ksn |
| [解析魔法少女 美咲ちゃん マジカル・オープン!](https://www.amazon.co.jp/dp/4798008532) (Reverse engineering and cracking) | ⭐⭐⭐⭐⭐ | A great book that teaches binary cracking through conversations with a little sister |
| [Hacking: 美しき策謀 第2版 ―脆弱性攻撃の理論と実際](https://www.amazon.co.jp/dp/4873115140) (Hacking: The Art of Exploitation, 2nd edition) | ⭐⭐⭐⭐ | Mainly covers format string bugs; well regarded for the mindset it teaches |
| [デバッガによるx86プログラム解析入門【x64対応版】](https://www.amazon.co.jp/dp/B07H2VDJYD) (x86/x64 program analysis with a debugger) | ⭐⭐⭐⭐ | - |
| [リバースエンジニアリングツールGhidra実践ガイド](https://www.amazon.co.jp/dp/B08GFXDL8S) (Practical guide to Ghidra) | ⭐⭐ | Honestly, Ghidra is better learned by using it, but you may discover handy features here |

### Malware analysis

| Book | Rating | Comment |
|---|---|---|
| [マルウエアの教科書 増補改訂版](https://www.amazon.co.jp/dp/B0CF3XKGR4) (The malware textbook, expanded edition) | ⭐⭐⭐⭐ | Informative, from malware basics to antivirus evasion |

### Cryptography

| Book | Rating | Comment |
|---|---|---|
| [暗号技術入門 第3版 秘密の国のアリス](https://www.amazon.co.jp/dp/B015643CPE) (Introduction to cryptography, 3rd edition) | ⭐⭐⭐⭐ | Known as the "Alice book"; recommended for beginners |

### Penetration testing

| Book | Rating | Comment |
|---|---|---|
| [サイバーセキュリティテスト完全ガイド ~Kali Linuxによるペネトレーションテスト~](https://www.amazon.co.jp/dp/4839959552) (Penetration testing with Kali Linux) | ⭐⭐⭐⭐ | A very good introduction; the two editions differ a lot, and the 2nd is the one to get |
| [Pentesting Active Directory and Windows-based Infrastructure](https://www.amazon.co.jp/dp/1804611360) (*in English*) | ⭐⭐⭐⭐ | Comprehensive coverage of attacks on on-premises Active Directory |
| [権限上々↑↑](https://booth.pm/ja/items/4837707) (Windows privilege escalation) | ⭐⭐⭐⭐ | Windows security fundamentals and three privilege escalation examples, including ones abused in the wild |
| [Evading EDR: The Definitive Guide to Defeating Endpoint Detection Systems](https://www.amazon.co.jp/dp/B0BZH1RTVB) (*in English*) | ⭐⭐⭐ | - |
| [ミミミミミッミ](https://booth.pm/ja/items/1861943) (Mimikatz) | ⭐⭐⭐ | In-depth look at Mimikatz, from how it works to detection evasion |

### OSINT

| Book | Rating | Comment |
|---|---|---|
| [サイバー攻撃から企業システムを守る! OSINT実践ガイド](https://www.amazon.co.jp/dp/B0CQ1SPPQR) (Practical OSINT for defending corporate systems) | - | - |

### CTF books

| Book | Rating | Comment |
|---|---|---|
| [セキュリティコンテストチャレンジブック CTFで学ぼう!情報を守るための戦い方](https://www.amazon.co.jp/dp/B017X3D3GE) (CTF challenge book) | ⭐⭐⭐ | The most beginner-friendly book on this list |
| [セキュリティコンテストのためのCTF問題集](https://www.amazon.co.jp/dp/B074888F88) (CTF problem collection) | ⭐⭐⭐ | - |
| [入門セキュリティコンテスト ―― CTFを解きながら学ぶ実戦技術](https://www.amazon.co.jp/dp/4297131803) (Introduction to CTFs) | ⭐⭐ | Covers only the very basics |
| [CTF特训营:技术详解、解题方法与竞赛技巧](https://www.amazon.co.jp/dp/7111657357) (CTF training camp, *in Chinese*) | ⭐⭐ | Advanced, so not for beginners. Broad coverage of older CTFs across all categories, including King of the Hill |

### Physical security

| Book | Rating | Comment |
|---|---|---|
| [物理セキュリティの実践 (ハッカーの技術書)](https://www.amazon.co.jp/dp/4781702562) (Physical security in practice) | - | - |

## References

- [HackTricks](https://book.hacktricks.wiki/en/index.html)
- [Yunolay's Web CheatSheet](https://yunolay.com/cheatsheet/): commands and techniques for pentesting and CTFs
- [OSCP Enumeration Checklist](https://yunolay.com/oscp-checklist.html) (Japanese)

## Author

If this list helps you, a follow is appreciated.

[X](https://x.com/Yunolay) | [YouTube](https://www.youtube.com/@Yunolay) | [GitHub](https://github.com/Yunolay) | [Website](https://yunolay.com/) | [Blog](https://blog.yunolay.com/)

---

Only test systems you own or are authorized to test.

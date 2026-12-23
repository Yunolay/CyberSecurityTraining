# Cyber Security Training

[English](../README.md) | **日本語**

攻撃・防御の両面からセキュリティを学ぶための、学習プラットフォーム、資格、動画、CTF、書籍のリンク集です。

- [学習プラットフォーム](#学習プラットフォーム)
- [資格](#資格)
- [YouTube](#youtube)
- [CTF](#ctf)
- [書籍](#書籍)
- [参考サイト](#参考サイト)
- [作者](#作者)

## 学習プラットフォーム

| プラットフォーム | レベル | 説明 |
|---|---|---|
| [TryHackMe](https://tryhackme.com/) | 初心者から | 仮想ラボを使い、手順に沿って段階的に学べる |
| [VulnHub](https://www.vulnhub.com/) | 初心者から | 脆弱な仮想マシンをダウンロードし、VirtualBoxやVMwareで動かして攻略する |
| [Hack The Box Academy](https://academy.hackthebox.com/) | 初心者から中級者 | レッドチームからブルーチームまでハンズオンで学べる。資格試験につながるコースもある |
| [Hack The Box](https://www.hackthebox.com/) | 中級者から | ペネトレーションテスト用のMachines、CTF形式のChallenges、Pro Labsがある。リタイア済みマシンは有料プランが必要 |

## 資格

### TryHackMe(入門におすすめ)

これから始める人に向いた実技中心の資格で、それぞれに対応する学習パスがあります。[資格の一覧](https://tryhackme.com/certifications)

おすすめの順番: **SEC0 → SEC1 → PT1**(攻撃側)または **SAL1**(防御側)。ネットワークとOSの基礎がある人は、SEC1から始められます。

| 資格 | 学習パス | 内容 |
|---|---|---|
| [SEC0: Pre Security](https://tryhackme.com/certification/pre-security) | Pre Security | 完全な初心者向け。ネットワーク、OS、Webの仕組み |
| [SEC1: Cyber Security 101](https://tryhackme.com/certification/cyber-security-101) | Cyber Security 101 | 攻撃・防御両面のセキュリティの基礎 |
| [PT1: Junior Penetration Tester](https://tryhackme.com/certification/junior-penetration-tester) | Jr Penetration Tester | 攻撃側の入門。Web、ネットワーク、Active Directoryを対象とする48時間の実技試験で、報告書も採点される |
| [SAL1: Security Analyst Level 1](https://tryhackme.com/certification/security-analyst-level-1) | SOC Level 1 | 防御側の入門。SOCシミュレーターでのアラート対応とインシデント報告 |

基礎を終えた後の次のステップ:

| 資格 | 内容 |
|---|---|
| [WEB1: Web App Pentester Level 1](https://tryhackme.com/certification/web-application-pentester-level-1) | Webアプリケーション診断 |
| [PT2: Penetration Tester Level 2](https://tryhackme.com/certification/penetration-tester-level-2) | 高度なペネトレーションテスト |
| [SAL2: Security Analyst Level 2](https://tryhackme.com/certification/security-analyst-level-2) | 高度なSOC調査と脅威ハンティング |
| [WinIR: Windows Incident Responder](https://tryhackme.com/certification/windows-incident-responder) | Windowsのインシデント対応 |
| [AI1: AI Security Level 1](https://tryhackme.com/certification/ai-security) | AIシステムへの攻撃と防御 |

### Hack The Box

受験するには、対応するAcademyのコースを先に修了する必要があります。[資格の一覧](https://academy.hackthebox.com/preview/certifications)

| 資格 | 内容 |
|---|---|
| CPTS: Certified Penetration Testing Specialist([動画](https://www.youtube.com/watch?v=ZhqA1-8MnD8)) | ペネトレーションテストと、実務水準の報告書作成 |
| CWES: Certified Web Exploitation Specialist([CBBH時代の動画](https://www.youtube.com/watch?v=eUYtNKuqzrU)) | Webアプリケーションの診断。2025年10月に[CBBHから改称](https://www.hackthebox.com/blog/htb-cwes-announcement) |
| CDSA: Certified Defensive Security Analyst | セキュリティ分析、SOC運用、インシデント対応 |

### OffSec

[コース・資格の一覧](https://www.offsec.com/courses/)

#### ペネトレーションテスト・レッドチーム

| 資格 | コース | 内容 |
|---|---|---|
| OSCP / OSCP+: OffSec Certified Professional | [PEN-200](https://www.offsec.com/courses/pen-200/) | ペネトレーションテストの基礎。OSCPは無期限、「+」の[有効期限は3年](https://www.offsec.com/blog/everything-you-need-to-know-about-the-oscp-plus/) |
| OSEP: OffSec Experienced Penetration Tester | [PEN-300](https://www.offsec.com/courses/pen-300/) | 検知回避と防御の突破 |
| OSWP: OffSec Wireless Professional | [PEN-210](https://www.offsec.com/courses/pen-210/) | 無線ネットワークへの攻撃 |
| OSAI / OSAI+: OffSec AI Red Teamer | [AI-300](https://www.offsec.com/courses/ai-300/) | LLMやRAGを含むAIシステムのレッドチーム |

#### Webアプリケーション

| 資格 | コース | 内容 |
|---|---|---|
| OSWA: OffSec Web Assessor | [WEB-200](https://www.offsec.com/courses/web-200/) | Webアプリケーション診断の基礎 |
| OSWE: OffSec Web Expert | [WEB-300](https://www.offsec.com/courses/web-300/) | ホワイトボックス診断とエクスプロイト開発 |

#### エクスプロイト開発

| 資格 | コース | 内容 |
|---|---|---|
| OSED: OffSec Exploit Developer | [EXP-301](https://www.offsec.com/courses/exp-301/) | セキュリティ緩和策を回避するエクスプロイトの作成 |
| OSEE: OffSec Exploitation Expert | [EXP-401](https://www.offsec.com/courses/exp-401/) | 高度なWindowsエクスプロイト。OffSecの最難関コースで、対面講習のみ |

#### 防御

| 資格 | コース | 内容 |
|---|---|---|
| OSDA: OffSec Defense Analyst | [SOC-200](https://www.offsec.com/courses/soc-200/) | セキュリティ運用とSOC分析 |
| OSTH: OffSec Threat Hunter | [TH-200](https://www.offsec.com/courses/th-200/) | 脅威ハンティング |
| OSIR: OffSec Incident Responder | [IR-200](https://www.offsec.com/courses/ir-200/) | インシデント対応 |

#### 入門・基礎

| 資格 | コース | 内容 |
|---|---|---|
| OSCC-SEC: OffSec CyberCore Certified | [SEC-100](https://www.offsec.com/courses/sec-100/) | サイバーセキュリティの基礎 |
| OSCC-SJD: OffSec CyberCore Certified | [SJD-100](https://www.offsec.com/courses/sjd-100/) | Javaのセキュア開発 |
| KLCP: Kali Linux Certified Professional | [PEN-103](https://www.offsec.com/courses/pen-103/) | Kali Linuxの導入、設定、活用 |

**[OSCE³](https://help.offsec.com/hc/en-us/articles/4403282452628-OSCE-FAQ)**(OffSec Certified Expert³)は、OSWE、OSEP、OSEDの3つを取得すると自動的に授与されます。

OSMR(EXP-312、macOS)は2025年11月に試験の提供が[終了しました](https://help.offsec.com/hc/en-us/articles/41591722499604-OSMR-Certification-Exam-Changes-FAQ)。

[GMOサイバーセキュリティ byイエラエ](https://gmo-cybersecurity.com/service/ierae-academy/oscp/)が、日本語でOSCP取得コースを提供しています。

### HackTricks Training

HackTricksのチームによる、クラウド、Kubernetes、Linuxのハンズオンコースです。[コースの一覧](https://hacktricks-training.com/courses/)

#### クラウド・Kubernetesのレッドチーム

| 対象 | Apprentice(修了証) | Expert(認定試験あり) |
|---|---|---|
| AWS | [ARTA](https://hacktricks-training.com/courses/arta/) | [ARTE](https://hacktricks-training.com/courses/arte/) |
| Azure / Entra ID | [AzRTA](https://hacktricks-training.com/courses/azrta/) | [AzRTE](https://hacktricks-training.com/courses/azrte/) |
| GCP / Google Workspace | [GRTA](https://hacktricks-training.com/courses/grta/) | [GRTE](https://hacktricks-training.com/courses/grte/) |
| Kubernetes | [KRTA](https://hacktricks-training.com/courses/krta/) | [KRTE](https://hacktricks-training.com/courses/krte/) |

Apprenticeは、対応するExpertコースの入門部分です。Expertも基礎から始まるので、Apprenticeを先に修了する必要はありません。

#### Linux

| 資格 | 内容 |
|---|---|
| [LHE](https://hacktricks-training.com/courses/lhe/): Linux Hardening Expert | Linuxの堅牢化と権限昇格 |
| [LEE](https://hacktricks-training.com/courses/lee/): Linux Exploitation Expert | エクスプロイト開発(ユーザーランド、ヒープ、ARM、カーネル、ブラウザ) |

複数の資格をそろえると授与される称号もあります。**CRTE**(Cloud Red Team Expert)はARTE、AzRTE、GRTEの3つ、**LE**(Linux Expert)はLHEとLEEの2つが条件です。

### IPA

[情報処理安全確保支援士試験](https://www.ipa.go.jp/shiken/kubun/sc.html)(旧 情報セキュリティスペシャリスト試験): セキュリティ管理、リスク評価、インシデント対応などを問う国家試験です。受験資格の制限はありません。2026年度からCBT方式に移行します。

- [過去問](https://www.ipa.go.jp/shiken/mondai-kaiotu/index.html)
- [情報処理教科書 情報処理安全確保支援士 2023年版](https://t.ly/wLLQK)

### その他の資格団体

- [GIAC](https://www.giac.org/certifications)
- [ISC2](https://www.isc2.org/certifications)
- [INE](https://ine.com/certifications)(旧 eLearnSecurity)

## YouTube

### 配信者

- [IppSec](https://www.youtube.com/@ippsec)([X](https://x.com/ippsec))
- [John Hammond](https://www.youtube.com/@_JohnHammond)
- [LiveOverflow](https://www.youtube.com/@LiveOverflow)
- [xct](https://www.youtube.com/@xct_de)
- [geohot](https://www.youtube.com/@geohotarchive)([Twitch](https://www.twitch.tv/georgehotz)、[Instagram](https://www.instagram.com/georgehotz/))
- [kurenaif](https://www.youtube.com/@kurenaif)(日本語)

### カンファレンス

- [Black Hat](https://www.youtube.com/@BlackHatOfficialYT): 米国、欧州、アジアで開催されるセキュリティ研究の国際会議
- [CODE BLUE](https://www.youtube.com/@CODEBLUE_jp): 日本発の国際セキュリティ会議

## CTF

- [CTFtime](https://ctftime.org/): 大会の日程、チームランキング、Writeup
- [SECCON](https://www.seccon.jp/): 日本のセキュリティコンテスト・カンファレンス
- [pwnable.kr](https://pwnable.kr/): バイナリエクスプロイトの常設CTF
- [pwnable.tw](https://pwnable.tw/challenge/): バイナリエクスプロイトの常設CTF

## 書籍

- [入門セキュリティコンテスト ―― CTFを解きながら学ぶ実戦技術](https://www.amazon.co.jp/dp/4297131803)
- [サイバーセキュリティプログラミング 第2版 ―Pythonで学ぶハッカーの思考](https://www.amazon.co.jp/dp/4873119731)
- [物理セキュリティの実践 (ハッカーの技術書)](https://www.amazon.co.jp/dp/4781702562)
- [解析魔法少女 美咲ちゃん マジカル・オープン!](https://www.amazon.co.jp/dp/4798008532)

## 参考サイト

- [HackTricks](https://book.hacktricks.wiki/en/index.html)
- [Yunolay's Web CheatSheet](https://yunolay.com/cheatsheet/): ペネトレーションテスト・CTF向けのコマンドと手法
- [OSCP 列挙チェックリスト](https://yunolay.com/oscp-checklist.html)

## 作者

アウトプットを頑張るので、よければフォローをお願いします。

[X](https://x.com/Yunolay) | [YouTube](https://www.youtube.com/@Yunolay) | [GitHub](https://github.com/Yunolay) | [Webサイト](https://yunolay.com/) | [ブログ](https://blog.yunolay.com/)

---

自分が所有する、または許可を得たシステムに対してのみ試してください。

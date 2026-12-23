# Cyber Security Training

[English](../README.md) | **日本語**

攻撃・防御の両面からセキュリティを学ぶための、学習プラットフォーム、資格、動画、CTF、書籍のリンク集です。

- [学習プラットフォーム](#学習プラットフォーム)
- [資格](#資格)
- [YouTube](#youtube)
- [カンファレンス](#カンファレンス)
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

- [IppSec](https://www.youtube.com/@ippsec)([X](https://x.com/ippsec))
- [John Hammond](https://www.youtube.com/@_JohnHammond)
- [LiveOverflow](https://www.youtube.com/@LiveOverflow)
- [xct](https://www.youtube.com/@xct_de)
- [geohot](https://www.youtube.com/@geohotarchive)([Twitch](https://www.twitch.tv/georgehotz)、[Instagram](https://www.instagram.com/georgehotz/))
- [kurenaif](https://www.youtube.com/@kurenaif)(日本語)

## カンファレンス

講演動画を無料で公開しているものも多くあります。日程と開催地は各公式サイトで確認してください。

### 大規模な国際会議

| 名称 | 開催地 | 内容 | 動画 |
|---|---|---|---|
| [Black Hat](https://www.blackhat.com/) | 米国、欧州、アジア | セキュリティ研究の発表とトレーニング | [YouTube](https://www.youtube.com/@BlackHatOfficialYT) |
| [DEF CON](https://defcon.org/) | 米国 ラスベガス | VillageやCTFもあるハッカーの祭典。[メディアアーカイブ](https://media.defcon.org/) | [YouTube](https://www.youtube.com/@DEFCONConference) |
| [RSAC](https://www.rsaconference.com/) | 米国 サンフランシスコ | 業界・企業向けのセキュリティ全般 | [YouTube](https://www.youtube.com/user/RSAConference) |
| [Chaos Communication Congress](https://events.ccc.de/) | ドイツ | ハッキング、技術、社会 | [YouTube](https://www.youtube.com/@mediacccde) |
| [OWASP Global AppSec](https://owasp.org/events/) | 世界各地 | アプリケーションセキュリティ | [YouTube](https://www.youtube.com/@OWASPGLOBAL) |
| [Security BSides](https://bsides.org/) | 世界各地 | コミュニティ運営の地域イベント | - |

### 攻撃技術・エクスプロイト

| 名称 | 開催地 | 内容 | 動画 |
|---|---|---|---|
| [OffensiveCon](https://www.offensivecon.org/) | ドイツ ベルリン | 脆弱性研究とエクスプロイト | [YouTube](https://www.youtube.com/@OffensiveCon) |
| [REcon](https://recon.cx/) | カナダ モントリオール | リバースエンジニアリングとエクスプロイト | [YouTube](https://www.youtube.com/@reconmtl) |
| [RE//verse](https://re-verse.io/) | 米国 | リバースエンジニアリング、脆弱性研究、マルウェア解析 | [YouTube](https://www.youtube.com/@REverseConf) |
| [Hexacon](https://www.hexacon.fr/) | フランス パリ | オフェンシブセキュリティ | - |
| [TyphoonCon](https://typhooncon.com/) | 韓国 ソウル | オフェンシブセキュリティ | [YouTube](https://www.youtube.com/@ssdsecuredisclosure) |
| [POC](https://powerofcommunity.net/) | 韓国 | 技術重視のセキュリティ・ハッキング研究 | - |
| [Zer0Con](https://zer0con.org/) | 韓国 | 脆弱性の発見と悪用。POC主催の非公開型 | - |
| [CanSecWest](https://secwest.net/) | カナダ バンクーバー | 実践的なセキュリティ研究 | [YouTube](https://www.youtube.com/channel/UCUHIyEoUQupzqdMYzOhTfBw) |
| [DistrictCon](https://www.districtcon.org/) | 米国 ワシントンD.C. | 作る人と壊す人のハッカーカンファレンス | [YouTube](https://www.youtube.com/@DistrictCon) |
| [SO-CON](https://specterops.io/so-con/) | 米国 | アイデンティティと攻撃経路。SpecterOps主催 | [YouTube](https://www.youtube.com/channel/UCWMKKqCCQkUjU8dIyiL1yhQ) |
| [x33fcon](https://www.x33fcon.com/) | ポーランド グディニャ | レッド・ブルー・パープルチーム | [YouTube](https://www.youtube.com/@x33fcon) |

### アジア

| 名称 | 開催地 | 内容 | 動画 |
|---|---|---|---|
| [SINCON](https://www.infosec-city.com/) | シンガポール | 技術講演とワークショップ。Infosec In the City主催 | [YouTube](https://www.youtube.com/@InfosecIntheCity) |
| [Off-By-One](https://offbyone.sg/) | シンガポール | コミュニティ主体のセキュリティ会議 | [YouTube](https://www.youtube.com/@offbyoneconf) |
| [HITCON](https://hitcon.org/) | 台湾 | ハッカーコミュニティの会議 | - |
| [Nullcon](https://nullcon.net/) | インド、ドイツ | セキュリティ研究、トレーニング、CTF | [YouTube](https://www.youtube.com/@nullcon) |
| [HITB (Hack In The Box)](https://www.youtube.com/@hitbsecconf) | アジア、欧州、中東 | YouTubeの講演アーカイブ | [YouTube](https://www.youtube.com/@hitbsecconf) |

### 日本

| 名称 | 開催地 | 内容 | 動画 |
|---|---|---|---|
| [CODE BLUE](https://codeblue.jp/) | 東京 | 国際セキュリティ会議 | [YouTube](https://www.youtube.com/@CODEBLUE_jp) |
| [SECCON](https://www.seccon.jp/) | 日本 | CTFとカンファレンス | - |
| [JSAC](https://jsac.jpcert.or.jp/) | 東京 | インシデントの分析と対応。JPCERT/CC主催 | [YouTube](https://www.youtube.com/channel/UCg3LUVPVFZMoMS0UFYVOdeg) |
| [AVTOKYO](https://www.avtokyo.org/) | 東京 | お酒を楽しむハッカーイベント「no drink, no hack」 | - |
| [BSides Tokyo](https://bsides.tokyo/) | 東京 | コミュニティ運営のSecurity BSides | - |

### ヨーロッパ

| 名称 | 開催地 | 内容 | 動画 |
|---|---|---|---|
| [TROOPERS](https://troopers.de/) | ドイツ ハイデルベルク | 攻撃と防御の研究。ERNW主催 | [YouTube](https://www.youtube.com/@TROOPERScon) |
| [Insomni'hack](https://www.insomnihack.ch/) | スイス | 会議とハッキングコンテスト | [YouTube](https://www.youtube.com/user/scrtinsomnihack) |
| [44CON](https://44con.com/) | 英国 ロンドン | 技術講演とトレーニング | [YouTube](https://www.youtube.com/@44contv) |
| [SSTIC](https://www.sstic.org/) | フランス レンヌ | 技術的なセキュリティ研究(主にフランス語) | - |
| [leHACK](https://lehack.org/) | フランス パリ | ハッカーの祭典 | [YouTube](https://www.youtube.com/user/hzvprod) |
| [GreHack](https://grehack.fr/) | フランス グルノーブル | 会議とCTF | [YouTube](https://www.youtube.com/channel/UCXpdxLSDlJmgphPCRK9kR_Q) |
| [BruCON](https://www.brucon.org/) | ベルギー | セキュリティ・ハッカー会議 | [YouTube](https://www.youtube.com/@brucontalks) |
| [hack.lu](https://hack.lu/) | ルクセンブルク | オープンなセキュリティ会議 | - |
| [No Hat](https://www.nohat.it/) | イタリア ベルガモ | 技術的なセキュリティ研究 | [YouTube](https://www.youtube.com/@BITMHacklab) |
| [RomHack](https://romhack.io/) | イタリア | 会議、トレーニング、ハッカーキャンプ | [YouTube](https://www.youtube.com/channel/UC39Pjl50UdfIroKa-CHeaxw) |
| [RootedCON](https://www.rootedcon.com/) | スペイン | スペイン語圏のセキュリティ会議 | - |
| [Security Fest](https://securityfest.com/) | スウェーデン ヨーテボリ | 1トラック制の技術会議 | [YouTube](https://www.youtube.com/@securityfest) |
| [Disobey](https://disobey.fi/) | フィンランド | 北欧のハッカーイベント | [YouTube](https://www.youtube.com/channel/UCOtuVFYdy-Bu0zQ0rRyhQzg) |

### 南北アメリカ

| 名称 | 開催地 | 内容 | 動画 |
|---|---|---|---|
| [NorthSec](https://nsec.io/) | カナダ モントリオール | 会議、トレーニング、CTF | [YouTube](https://www.youtube.com/c/NorthSecIo) |
| [SecTor](https://www.blackhat.com/sector/) | カナダ トロント | Black Hat系列のセキュリティ会議 | - |
| [Wild West Hackin' Fest](https://wildwesthackinfest.com/) | 米国 | 教育と実践を重視した会議 | [YouTube](https://www.youtube.com/@WildWestHackinFest) |
| [Ekoparty](https://ekoparty.org/) | アルゼンチン ブエノスアイレス | 中南米最大のハッキング会議 | [YouTube](https://www.youtube.com/@ekopartyconference) |

### 専門分野

| 名称 | 開催地 | 内容 | 動画 |
|---|---|---|---|
| [hardwear.io](https://hardwear.io/) | オランダ、米国 | ハードウェアセキュリティ | [YouTube](https://www.youtube.com/@hardweario) |
| [Objective by the Sea](https://objectivebythesea.org/) | 開催地は変動 | Appleプラットフォームのセキュリティ | - |
| [fwd:cloudsec](https://fwdcloudsec.org/) | 北米、欧州 | クラウドセキュリティ | [YouTube](https://www.youtube.com/@fwdcloudsec) |
| [Botconf](https://www.botconf.eu/) | 欧州 | ボットネットとマルウェア | - |
| [Virus Bulletin](https://www.virusbulletin.com/conference/) | 開催地は変動 | マルウェアと脅威インテリジェンス | - |
| [LABScon](https://www.labscon.io/) | 米国 | 脅威リサーチ。SentinelLABS主催 | - |
| [FIRST Conference](https://www.first.org/conference/) | 開催地は変動 | インシデント対応とCSIRT | [YouTube](https://www.youtube.com/c/FIRSTdotorg) |

### 学術会議

| 名称 | 開催地 | 内容 | 動画 |
|---|---|---|---|
| [USENIX Security](https://www.usenix.org/conferences) | 開催地は変動 | システム・ネットワークセキュリティ | [YouTube](https://www.youtube.com/@USENIX) |
| [IEEE S&P](https://www.ieee-security.org/) | 米国 | セキュリティとプライバシー | - |
| [ACM CCS](https://www.sigsac.org/ccs.html) | 開催地は変動 | コンピュータ・通信セキュリティ | - |
| [NDSS](https://www.ndss-symposium.org/) | 米国 サンディエゴ | ネットワーク・分散システムのセキュリティ | [YouTube](https://www.youtube.com/@NDSSSymposium) |

## CTF

- [CTFtime](https://ctftime.org/): 大会の日程、チームランキング、Writeup
- [SECCON](https://www.seccon.jp/): 日本のセキュリティコンテスト・カンファレンス
- [pwnable.kr](https://pwnable.kr/): バイナリエクスプロイトの常設CTF
- [pwnable.tw](https://pwnable.tw/challenge/): バイナリエクスプロイトの常設CTF

## 書籍

⭐は個人的な評価(5段階)です。「-」は未評価です。

### プログラミング

| 書籍 | 評価 | コメント |
|---|---|---|
| [リーダブルコード ―より良いコードを書くためのシンプルで実践的なテクニック](https://www.amazon.co.jp/dp/4873115655) | ⭐⭐⭐ | 「関数で複数のreturn文を使ってはいけないと思っている人がいる。アホくさ。」([元ネタ](https://x.com/Comamoca_/status/1562716789254934528)) |
| [サイバーセキュリティプログラミング 第2版 ―Pythonで学ぶハッカーの思考](https://www.amazon.co.jp/dp/4873119731) | - | - |

### ネットワーク

| 書籍 | 評価 | コメント |
|---|---|---|
| [マスタリングTCP/IP 入門編(第6版)](https://www.amazon.co.jp/dp/B0827QNDNT) | ⭐⭐⭐⭐ | - |
| [マスタリングTCP/IP 情報セキュリティ編(第2版)](https://www.amazon.co.jp/dp/B0B55YNL58) | ⭐⭐⭐⭐ | - |

### バイナリエクスプロイト・リバースエンジニアリング

| 書籍 | 評価 | コメント |
|---|---|---|
| [解題pwnable セキュリティコンテストに挑戦しよう!](https://www.amazon.co.jp/dp/B08Q3JKBR3) | ⭐⭐⭐⭐⭐ | 簡単なBoFからHeapまで広く解説されている、ksnさんの同人誌が商用化された本 |
| [解析魔法少女 美咲ちゃん マジカル・オープン!](https://www.amazon.co.jp/dp/4798008532) | ⭐⭐⭐⭐⭐ | 妹との会話形式で、バイナリのクラッキング手法を解説してくれる良本 |
| [Hacking: 美しき策謀 第2版 ―脆弱性攻撃の理論と実際](https://www.amazon.co.jp/dp/4873115140) | ⭐⭐⭐⭐ | 主にFSBの手法について解説されている本。思考方法が良いと言われている |
| [デバッガによるx86プログラム解析入門【x64対応版】](https://www.amazon.co.jp/dp/B07H2VDJYD) | ⭐⭐⭐⭐ | - |
| [リバースエンジニアリングツールGhidra実践ガイド](https://www.amazon.co.jp/dp/B08GFXDL8S) | ⭐⭐ | Ghidraの使い方の本。正直、使いながら覚えたほうがいい。知らない便利な機能が見つかるかも |

### マルウェア解析

| 書籍 | 評価 | コメント |
|---|---|---|
| [マルウエアの教科書 増補改訂版](https://www.amazon.co.jp/dp/B0CF3XKGR4) | ⭐⭐⭐⭐ | マルウェアの基本からアンチウイルス回避の手法まで書いてあって勉強になった |

### 暗号

| 書籍 | 評価 | コメント |
|---|---|---|
| [暗号技術入門 第3版 秘密の国のアリス](https://www.amazon.co.jp/dp/B015643CPE) | ⭐⭐⭐⭐ | 通称アリス本。入門におすすめ |

### ペネトレーションテスト

| 書籍 | 評価 | コメント |
|---|---|---|
| [サイバーセキュリティテスト完全ガイド ~Kali Linuxによるペネトレーションテスト~](https://www.amazon.co.jp/dp/4839959552) | ⭐⭐⭐⭐ | 入門書としてとても良い。1版と2版で内容がかなり変わるが、2版でよいと思う |
| [Pentesting Active Directory and Windows-based Infrastructure](https://www.amazon.co.jp/dp/1804611360) | ⭐⭐⭐⭐ | オンプレADに対する攻撃が網羅的に書いてある |
| [権限上々↑↑](https://booth.pm/ja/items/4837707) | ⭐⭐⭐⭐ | Windowsの権限昇格に焦点を当てた解説書。セキュリティの基礎知識と、悪用事例もある権限昇格の例を3つ解説 |
| [Evading EDR: The Definitive Guide to Defeating Endpoint Detection Systems](https://www.amazon.co.jp/dp/B0BZH1RTVB) | ⭐⭐⭐ | - |
| [ミミミミミッミ](https://booth.pm/ja/items/1861943) | ⭐⭐⭐ | 認証情報の窃取に悪用されてきたMimikatzを、基本原理から検出回避方法まで徹底解説 |

### OSINT

| 書籍 | 評価 | コメント |
|---|---|---|
| [サイバー攻撃から企業システムを守る! OSINT実践ガイド](https://www.amazon.co.jp/dp/B0CQ1SPPQR) | - | - |

### CTFの本

| 書籍 | 評価 | コメント |
|---|---|---|
| [セキュリティコンテストチャレンジブック CTFで学ぼう!情報を守るための戦い方](https://www.amazon.co.jp/dp/B017X3D3GE) | ⭐⭐⭐ | この中ではもっとも入門的な本 |
| [セキュリティコンテストのためのCTF問題集](https://www.amazon.co.jp/dp/B074888F88) | ⭐⭐⭐ | - |
| [入門セキュリティコンテスト ―― CTFを解きながら学ぶ実戦技術](https://www.amazon.co.jp/dp/4297131803) | ⭐⭐ | 基礎中の基礎しか書いていない |
| [CTF特训营:技术详解、解题方法与竞赛技巧](https://www.amazon.co.jp/dp/7111657357) | ⭐⭐ | 中国語で内容も高度なため、初心者にはおすすめできない。ひと昔前のCTFをWeb、Pwnなど全ジャンルでかなり網羅していて、KoHの解説もある |

### 物理セキュリティ

| 書籍 | 評価 | コメント |
|---|---|---|
| [物理セキュリティの実践 (ハッカーの技術書)](https://www.amazon.co.jp/dp/4781702562) | - | - |

## 参考サイト

- [HackTricks](https://book.hacktricks.wiki/en/index.html)
- [Yunolay's Web CheatSheet](https://yunolay.com/cheatsheet/): ペネトレーションテスト・CTF向けのコマンドと手法
- [OSCP 列挙チェックリスト](https://yunolay.com/oscp-checklist.html)

## 作者

アウトプットを頑張るので、よければフォローをお願いします。

[X](https://x.com/Yunolay) | [YouTube](https://www.youtube.com/@Yunolay) | [GitHub](https://github.com/Yunolay) | [Webサイト](https://yunolay.com/) | [ブログ](https://blog.yunolay.com/)

---

自分が所有する、または許可を得たシステムに対してのみ試してください。

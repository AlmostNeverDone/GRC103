# ISO 27001 Annex A Audit of a Legacy HTTPS Lab Environment <br/>with a Private CA

以 ISO 27001 附錄 A 稽核含私有 CA 的舊版 HTTPS 實驗環境

<br/>

---------

<h2>Outline｜專題簡介</h2>

This project audits the technical controls of a legacy HTTPS lab environment and its private Certificate Authority (CA) against ten controls from ISO/IEC 27001:2022 Annex A. It covers the full audit cycle: planning, evidence review, finding classification, a corrective action plan and an audit report.

本專題以 ISO/IEC 27001:2022 附錄 A 的 10 項控制為準則，稽核舊版 HTTPS 實驗環境及其私有憑證授權中心 (CA) 的技術控制，涵蓋完整的稽核流程：規劃、證據審查、發現事項分級、矯正行動計畫與稽核報告。

The environment was built in two earlier projects: the private CA in [NS106](https://github.com/AlmostNeverDone/NS106), and the Apache HTTPS service and its packet analysis in [NS201](https://github.com/AlmostNeverDone/NS201). Their screenshots and packet captures serve as audit evidence, so every finding can be traced back to its source.

受稽環境來自先前兩個專題：[NS106](https://github.com/AlmostNeverDone/NS106) 建立的私有 CA，以及 [NS201](https://github.com/AlmostNeverDone/NS201) 部署的 Apache HTTPS 服務與封包分析。這兩個專題的截圖與封包擷取即為稽核證據，因此每一項發現事項都能追溯到原始出處。

The audit focuses on technical controls, using Annex A as reference criteria. Management system clauses 4 to 10 are planned for a follow-up audit of an ISMS implementation project.

本次稽核聚焦於技術控制，並以附錄 A 作為參考準則；管理系統條文 4 到 10 則規劃於後續 ISMS 導入專題的稽核中進行。

<br/>

---------

<h2>Key Learning Outcomes｜主要學習成果</h2>

* Plan an audit with a defined objective, scope, criteria and method following ISO 19011<br/>
依 ISO 19011 規劃稽核，界定目的、範圍、準則與方法

* Select Annex A controls that can be tested with available evidence<br/>
選擇能以現有證據檢驗的附錄 A 控制

* Judge each control on both operating effectiveness and documentation<br/>
從運作有效性與文件化兩個面向判斷每項控制

* Classify findings as major or minor nonconformities, observations or conforming<br/>
將發現事項分級為重大或輕微不符合、觀察事項或符合

* Rate risk severity separately for the lab as deployed and for a production environment, with the reason for each rating<br/>
分別評定實驗環境與正式環境的風險嚴重度，並說明每項評級的理由

* Support production severity ratings with related MITRE ATT&CK techniques<br/>
以相關的 MITRE ATT&CK 技術作為正式環境嚴重度評級的依據

* Record positive evidence as well as gaps<br/>
同時記錄正面證據與缺口

* Write a corrective action plan with root causes, owners, priorities and verification methods<br/>
撰寫含根本原因、負責人、優先順序與驗證方式的矯正行動計畫

* State the limits of an audit, including auditor independence and point-in-time evidence<br/>
說明稽核的限制，包括稽核員獨立性與時間點證據

<br/>

---------

<h2>Tools and Concepts Covered｜涵蓋工具與概念</h2>

| Category (分類) | Tools / Concepts (工具 / 概念) |
| --- | --- |
| Audit Documentation <br/>稽核文件 | Microsoft Excel, Markdown <br/>試算表軟體、Markdown |
| Audit Methodology <br/>稽核方法 | ISO 19011, Audit Plan, Audit Criteria <br/>ISO 19011、稽核計畫、稽核準則 |
| Control Framework <br/>控制框架 | ISO/IEC 27001:2022 Annex A <br/>ISO/IEC 27001:2022 附錄 A |
| Evidence Review <br/>證據審查 | Screenshots, Packet Captures, Operating Records <br/>截圖、封包擷取、操作紀錄 |
| Finding Classification <br/>發現事項分級 | Major and Minor Nonconformity, Observation <br/>重大與輕微不符合、觀察事項 |
| Risk Severity <br/>風險嚴重度 | Context-Based Rating, Exposure, Compensating Factors <br/>依情境評級、暴露程度、補償因素 |
| Threat Reference <br/>威脅參考 | MITRE ATT&CK <br/>攻擊技術框架 |
| Corrective Action <br/>矯正行動 | Root Cause, Corrective Action Plan, Verification <br/>根本原因、矯正行動計畫、驗證 |
| Auditee Environment <br/>受稽環境 | Apache 2.2.22, OpenSSL 1.0.1, Ubuntu 12.04, virtnet <br/>舊版網頁伺服器、密碼學函式庫與作業系統 |

<br/>

---------

<h2>Materials and Methods｜材料與方法</h2>

[Environment]

* Microsoft Excel<br/>
試算表軟體

* NS106 and NS201 operating records, screenshots and packet captures<br/>
NS106 與 NS201 的操作紀錄、截圖與封包擷取

* ISO/IEC 27001:2022 Annex A control titles<br/>
ISO/IEC 27001:2022 附錄 A 控制名稱

* ISO 19011 audit structure<br/>
ISO 19011 稽核架構

* MITRE ATT&CK techniques<br/>
攻擊技術

[Tasks]

* Define the Audit Plan and Criteria<br/>
訂定稽核計畫與準則

* Review Evidence with an Internal Audit Checklist<br/>
以內部稽核檢查表審查證據

* Rate Severity by Context and Summarise the Findings<br/>
依情境評定嚴重度並彙整發現事項

* Write the Corrective Action Plan<br/>
撰寫矯正行動計畫

* Report the Audit<br/>
撰寫稽核報告

<br/>

---------

<h2>Practice｜實踐</h2>

<p align="center">
<b>Task 1: Audit Criteria<br/> (稽核準則)</b><br/>
<img src="https://i.imgur.com/5Bst7x9.png" height="80%" width="80%" alt="Audit Criteria"/>
<br />
* Selected ten Annex A controls, each with an audit focus, an evidence source and the reason it was chosen.<br/>
選定 10 項附錄 A 控制，每項皆列出檢查重點、證據來源與選擇理由<br/>
<br />
* Chose only controls that available evidence could test, so that no finding rests on an assumption.<br/>
只選擇現有證據能夠檢驗的控制，避免任何發現事項建立在假設之上<br/>
<br />
<br />
<b>Task 2-1: Internal Audit Checklist, Controls 1-5<br/> (內部稽核檢查表：第 1 至 5 項)</b><br/>
<img src="https://i.imgur.com/9m3GmWE.png" height="80%" width="80%" alt="Internal Audit Checklist Controls 1-5"/>
<br />
* Linked every finding to a task in NS106 or NS201, and judged effectiveness and documentation separately.<br/>
每項發現事項皆連結至 NS106 或 NS201 的對應 Task，並分別判斷有效性與文件化<br/>
<br />
* Rated shared default credentials and unsupported components as major nonconformities, <br/>with severity recorded for both the lab and a production environment.<br/>
將預設共用帳密與已停止支援的元件評為重大不符合，<br/>並同時記錄實驗環境與正式環境的嚴重度<br/>
<br />
<br />
<b>Task 2-2: Internal Audit Checklist, Controls 6-10<br/> (內部稽核檢查表：第 6 至 10 項)</b><br/>
<img src="https://i.imgur.com/6KbY0k3.png" height="80%" width="80%" alt="Internal Audit Checklist Controls 6-10"/>
<br />
* Recorded positive evidence within nonconforming controls, such as forward secrecy from the DHE key exchange.<br/>
在不符合的控制中同時記錄正面證據，例如 DHE 金鑰交換提供的前向保密<br/>
<br />
* Rated the CA hosted on the web server and the deprecated TLS and SHA-1 settings as major nonconformities.<br/>
將 CA 架設於網頁伺服器，以及已棄用的 TLS 與 SHA-1 設定評為重大不符合<br/>
<br />
<br />
<b>Task 3-1: Severity by Context<br/> (依情境評定嚴重度)</b><br/>
<img src="https://i.imgur.com/4e6G9x3.png" height="80%" width="80%" alt="Severity by Context"/>
<br />
* Rated the severity of each finding against two standards, one for the lab as deployed and one for a production environment, <br/>and wrote the reason for every rating.<br/>
每項發現事項皆分別依實驗環境與正式環境的標準評定嚴重度，<br/>並寫下每項評級的理由<br/>
<br />
* Linked each production rating to related MITRE ATT&CK techniques, such as T1649 for forging certificates <br/>with a stolen CA key; version-level CVE analysis is planned for a future project.<br/>
以相關的 MITRE ATT&CK 技術支撐正式環境評級，例如以竊取的 CA 私鑰偽造憑證的 T1649；<br/>針對特定版本的 CVE 分析則規劃於未來專題進行<br/>
<br />
* Shared default credentials are a major nonconformity but low risk in the lab, because the nodes sit inside <br/>a student VM behind university authentication; in production the same gap is high risk.<br/>
預設共用帳密屬於重大不符合，但在實驗環境中風險低，因為節點位於有大學帳號驗證的學生 VM 內部；<br/>同樣的缺口在正式環境中則為高風險<br/>
<br />
<br />
<b>Task 3-2: Findings Summary<br/> (發現事項摘要)</b><br/>
<img src="https://i.imgur.com/MQ6gC6Y.png" height="80%" width="80%" alt="Findings Summary"/>
<br />
* Counted four major and three minor nonconformities, two observations and one conforming control.<br/>
共計四項重大不符合、三項輕微不符合、兩項觀察事項與一項符合<br/>
<br />
* Severity shifts from no High ratings in the lab to five High ratings in production.<br/>
嚴重度從實驗環境的零項高風險，轉為正式環境的五項高風險<br/>
<br />
<br />
<b>Task 4: Corrective Action Plan<br/> (矯正行動計畫)</b><br/>
<img src="https://i.imgur.com/u2TX5HO.png" height="80%" width="80%" alt="Corrective Action Plan"/>
<br />
* Wrote seven corrective actions, each with a root cause, owner role, priority, target and verification method; <br/>priorities follow the production rating, because the actions describe how the design should be built in practice.<br/>
撰寫七項矯正行動，每項皆包含根本原因、負責角色、優先順序、目標期限與驗證方式；<br/>優先順序依正式環境評級訂定，因為矯正行動描述的是此設計在實務上應有的做法<br/>
<br />
* Defined verification as observable evidence, such as a refused TLS 1.0 handshake, so that closure can be tested.<br/>
將驗證方式定義為可觀察的證據，例如 TLS 1.0 交握遭拒，使結案可以被檢驗<br/>
<br />
<br />
<b>Task 5: Audit Report<br/> (稽核報告)</b><br/>
<a href="Audit-Report.md">Audit-Report.md</a>
<br />
* Reported the objective, scope, criteria, method, findings, conclusion and limitations in a two-page report.<br/>
以兩頁篇幅報告稽核目的、範圍、準則、方法、發現事項、結論與限制<br/>
<br />
<br />
</p>

---------

<h2>Results｜專題結論</h2>

The HTTPS service works, but it does not adequately protect its root of trust. Four controls were rated major nonconformities: shared default credentials, unsupported components, a CA hosted on the exposed web server, and deprecated cryptographic settings.

HTTPS 服務可以運作，但未能妥善保護其信任根源。四項控制評為重大不符合：預設共用帳密、已停止支援的元件、架設於對外網頁伺服器上的 CA，以及已棄用的密碼學設定。

As deployed, the lab carries no high-severity risk, because it is isolated, used by one person and involves no sensitive data. The same practices in production would produce five high-severity findings, and their combination means that one compromise of the web server could expose the CA key and undermine every certificate it has issued. Five of the seven corrective actions are therefore Priority 1.

以實際部署情況而言，實驗環境沒有高嚴重度的風險，因為它處於隔離狀態、只有單一使用者，且不涉及敏感資料。但相同做法若用於正式環境，將產生五項高嚴重度發現事項；這些缺口組合起來，代表網頁伺服器只要遭入侵一次，CA 私鑰就可能外洩，所有已簽發的憑證都會失去可信度。因此七項矯正行動中有五項列為第一優先。

<br />
<br />

---------

<h2>Security Insight｜安全洞察</h2>

NS201 and this audit address different questions. NS201 examined whether HTTPS works and what an observer on the network can see; this audit examines whether the controls around the service are adequate. Seen through the CIA triad, NS201 confirmed confidentiality for data in transit, integrity through a verified certificate chain, and availability of the service to a remote client. This audit shows that the same three properties are weak one level down: the confidentiality of the CA key is not adequately protected, and if the key is exposed, the integrity of every certificate it has issued is lost with it; unsupported components and the absence of monitoring leave availability without a dependable basis.

NS201 與本次稽核探討的是不同的問題。NS201 檢視的是 HTTPS 能否運作，以及網路上的觀察者能看到什麼；本次稽核檢視的是服務周邊的控制是否足夠。從 CIA 三要素來看，NS201 證實了傳輸中資料的機密性、經驗證憑證鏈所確保的完整性，以及遠端用戶端存取服務的可用性。本次稽核則顯示，同樣的三項特性在更底層仍然薄弱：CA 私鑰的機密性未受妥善保護，一旦外洩，所有已簽發憑證的完整性也會隨之喪失；停止支援的元件與缺乏監控，則讓可用性失去可靠的基礎。

Finding type and risk severity measure different things. Finding type asks how far a control falls short of the criteria; severity asks how much that gap matters in its context, considering exposure, the value of the asset and any compensating factors. Shared default credentials are a major nonconformity in any setting, but their risk depends on who can reach the system. Rating severity for both the lab and production keeps the audit honest about the lab while still showing what the same design would mean in practice.

發現事項類型與風險嚴重度衡量的是不同的事。類型問的是控制未達準則的程度；嚴重度問的是這個缺口在特定情境中有多重要，需要考量暴露程度、資產價值與補償因素。預設共用帳密在任何環境都屬於重大不符合，但風險高低取決於誰能接觸到系統。同時評定實驗環境與正式環境的嚴重度，既能如實反映實驗環境的狀況，也能說明相同設計在實務中代表什麼。

The production rating reflects how such environments are usually managed. In my past work, the VM environment was registered with each VM's purpose and owner, managed by a designated administrator, protected by password requirements, and accessed through employees' own accounts. Measured against that baseline, this lab would not pass A.5.9 or A.8.5, which is why both are rated more severely in the production column.

正式環境的評級，反映的是這類環境在實務中通常如何管理。在過去的工作中，VM 環境會造冊列管，記錄每台 VM 的建立目的與負責人，由專人管理，設有密碼要求，並且使用員工自己的帳號登入。以這個基準衡量，本實驗環境無法通過 A.5.9 與 A.8.5，這也是兩者在正式環境欄位中評級較高的原因。

After building the environment in NS106 and NS201, this project revisits it from a governance, risk and compliance (GRC) perspective to examine the security issues that functional testing does not reveal.

在 NS106 與 NS201 完成環境建置之後，本專題改以治理、風險與合規 (GRC) 的視角重新檢視此環境，探討功能測試無法呈現的安全問題。

<br />
<br />

---------

<h2>Reference｜參考</h2>

* [ISO] [ISO/IEC 27001:2022 Information security management systems: Requirements](https://www.iso.org/standard/27001)<br/>
* [ISO] [ISO 19011:2018 Guidelines for auditing management systems](https://www.iso.org/standard/70017.html)<br/>
* [MITRE ATT&CK] [T1040: Network Sniffing](https://attack.mitre.org/techniques/T1040/)<br/>
* [MITRE ATT&CK] [T1078.001: Valid Accounts: Default Accounts](https://attack.mitre.org/techniques/T1078/001/)<br/>
* [MITRE ATT&CK] [T1190: Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/)<br/>
* [MITRE ATT&CK] [T1552.004: Unsecured Credentials: Private Keys](https://attack.mitre.org/techniques/T1552/004/)<br/>
* [MITRE ATT&CK] [T1557: Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/)<br/>
* [MITRE ATT&CK] [T1592.002: Gather Victim Host Information: Software](https://attack.mitre.org/techniques/T1592/002/)<br/>
* [MITRE ATT&CK] [T1649: Steal or Forge Authentication Certificates](https://attack.mitre.org/techniques/T1649/)<br/>
* [Related Project] [Creating a Certificate Authority for Web Server Security](https://github.com/AlmostNeverDone/NS106)<br/>
* [Related Project] [Implementing and Testing HTTPS with the Apache Web Server](https://github.com/AlmostNeverDone/NS201)<br/>
<br/>

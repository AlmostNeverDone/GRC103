# Internal Audit Report: <br/>Technical Controls of a Legacy HTTPS Lab Environment

內部稽核報告：舊版 HTTPS 實驗環境的技術控制

<br/>

---------

<h2>1. Audit Objective｜稽核目的</h2>

To determine whether the technical controls in the lab environment adequately protect the HTTPS service and its root of trust, the private Certificate Authority (CA).

判斷實驗環境的技術控制，是否足以保護 HTTPS 服務及其信任根源，也就是私有憑證授權中心 (CA)。

<br/>

<h2>2. Scope｜稽核範圍</h2>

* node1: Apache web server and private CA<br/>
node1：Apache 網頁伺服器與私有 CA

* node6: remote client<br/>
node6：遠端用戶端

* The routed network path between them, across three routers<br/>
兩者之間跨越三台路由器的網路路徑

* Configuration as deployed during the original assignment<br/>
原始作業執行當時的部署設定

The environment has not implemented an information security management system (ISMS), so the management system clauses 4 to 10 of ISO/IEC 27001:2022 are not included in the scope of this audit.

受稽環境並未導入資訊安全管理系統 (ISMS)，因此 ISO/IEC 27001:2022 管理系統條文 4 到 10 不列入本次稽核範圍。

<br/>

<h2>3. Audit Criteria｜稽核準則</h2>

Ten controls from ISO/IEC 27001:2022 Annex A were adopted as reference criteria: A.5.9, A.5.37, A.8.3, A.8.5, A.8.8, A.8.9, A.8.16, A.8.21, A.8.22 and A.8.24. The environment has not implemented an ISMS or a Statement of Applicability, so findings are stated against these adopted criteria.

本次採用 ISO/IEC 27001:2022 附錄 A 的 10 項控制作為參考準則。受稽環境並未導入 ISMS，亦未訂定適用性聲明，因此發現事項僅針對本次採用的準則。

<br/>

<h2>4. Method｜稽核方法</h2>

The audit followed the structure of ISO 19011: planning, document review, evidence review and reporting. Evidence came from the operating records, screenshots and packet captures of [NS106](https://github.com/AlmostNeverDone/NS106) and [NS201](https://github.com/AlmostNeverDone/NS201). Each control was judged on operating effectiveness and on documentation.

本次稽核依 ISO 19011 架構進行：規劃、文件審查、證據審查與報告。證據來自 [NS106](https://github.com/AlmostNeverDone/NS106) 與 [NS201](https://github.com/AlmostNeverDone/NS201) 的操作紀錄、截圖與封包擷取。每項控制皆從運作有效性與文件化兩個面向判斷。

Finding type and severity were rated separately. Finding type describes how far a control falls short of the criteria. Severity describes the risk, and was rated against two standards: one for the lab as deployed and one for a production environment. Production ratings are supported by related MITRE ATT&CK techniques; version-level CVE analysis is planned for a future project.

發現事項類型與嚴重度分開評定。類型描述控制未達準則的程度；嚴重度描述風險，並分別依實驗環境與正式環境的標準評定。正式環境評級以相關的 MITRE ATT&CK 技術作為依據；針對特定版本的 CVE 分析則規劃於未來專題進行。

<br/>

<h2>5. Summary of Findings｜發現事項摘要</h2>

| Finding Type <br/>發現事項類型 | Count <br/>數量 |
|---|---|
| Major Nonconformity <br/>重大不符合 | 4 |
| Minor Nonconformity <br/>輕微不符合 | 3 |
| Observation <br/>觀察事項 | 2 |
| Conforming <br/>符合 | 1 |

| Severity <br/>嚴重度 | Lab <br/>實驗環境 | Production <br/>正式環境 |
|---|---|---|
| High <br/>高 | 0 | 5 |
| Medium <br/>中 | 4 | 4 |
| Low <br/>低 | 5 | 0 |
| N/A <br/>不適用 | 1 | 1 |

[Major Nonconformities]

* A.8.5 Secure authentication: all nodes share the course's default account and password<br/>
安全鑑別：所有節點共用課程預設的帳號與密碼

* A.8.8 Management of technical vulnerabilities: the operating system, Apache and OpenSSL are past end of support<br/>
技術脆弱性管理：作業系統、Apache 與 OpenSSL 皆已停止支援

* A.8.22 Segregation of networks: the private CA runs on the same host as the exposed web server<br/>
網路之區隔：私有 CA 與對外網頁伺服器位於同一台主機

* A.8.24 Use of cryptography: the server accepts TLS 1.0 with a CBC cipher suite, and the certificate is signed with SHA-1<br/>
密碼技術之使用：伺服器接受 TLS 1.0 與 CBC 加密套件，憑證以 SHA-1 簽章

[Minor Nonconformities]

* A.8.3 Information access restriction: the server key is owner-only, but the CA key keeps default group-readable permissions<br/>
資訊存取限制：伺服器私鑰僅擁有者可存取，但 CA 私鑰維持預設的群組可讀權限

* A.8.9 Configuration management: no hardening baseline; the server header discloses its version, and the CA and server certificates share one Common Name<br/>
組態管理：沒有強化基準；回應標頭揭露版本，CA 與伺服器憑證共用通用名稱

* A.8.21 Security of network services: HTTP remains available in plaintext alongside HTTPS<br/>
網路服務之安全：HTTPS 啟用後，HTTP 仍以明文提供

[Observations]

* A.5.9: issued certificates are tracked in the CA database, but keys, algorithms and expiry dates are not inventoried<br/>
已簽發憑證記錄於 CA 資料庫，但金鑰、演算法與到期日未建立清冊

* A.8.16: only ad hoc packet captures exist; there is no evidence of log review or alerting<br/>
只有臨時封包擷取，沒有日誌審查或告警的證據

[Conforming]

* A.5.37: CA setup, certificate issue, deployment and testing are recorded step by step and can be repeated<br/>
CA 建置、憑證簽發、部署與測試皆有逐步紀錄，可以重現

Positive evidence was also recorded within nonconforming controls: the server key is restricted with `chmod 600`, keys are 2048-bit RSA, and the DHE key exchange provides forward secrecy.

在不符合的控制中，也記錄了正面證據：伺服器私鑰已以 `chmod 600` 限制、金鑰為 2048 位元 RSA，且 DHE 金鑰交換提供前向保密。

<br/>

<h2>6. Conclusion｜結論</h2>

As deployed, the lab carries no high-severity risk: the nodes are isolated inside a student VM behind university authentication, used by one person, and involve no sensitive data. The same practices in a production environment would produce five high-severity findings.

以實際部署情況而言，實驗環境沒有高嚴重度的風險：節點隔離在學生 VM 內部、外層有大學帳號驗證、只有單一使用者，且不涉及敏感資料。但相同做法若用於正式環境，將產生五項高嚴重度的發現事項。

The most significant production risk comes from the combination of findings: unsupported components, shared default credentials and a CA on the exposed web server together mean that one compromise could expose the CA key and undermine every certificate it has issued. Seven corrective actions are recorded; priorities follow the production rating, because the corrective actions describe how the design should be built in practice.

正式環境中最嚴重的風險來自發現事項的組合：停止支援的元件、預設共用帳密，以及架設於對外網頁伺服器上的 CA，代表只要一次入侵，CA 私鑰就可能外洩，所有已簽發的憑證都會失去可信度。本次共記錄七項矯正行動；優先順序依正式環境的評級訂定，因為矯正行動描述的是此設計在實務上應有的做法。

<br/>

<h2>7. Limitations｜稽核限制</h2>

* The auditor also built the environment, so the audit is not independent<br/>
稽核員同時是環境建置者，稽核缺乏獨立性

* Evidence is a point-in-time record from the original assignment and was not re-tested in a live system<br/>
證據為原始作業當時的時間點紀錄，未在運作中的系統重新測試

* The environment is a teaching lab provided by a university course; findings describe the deployed instance, not the course design<br/>
受稽環境為大學課程提供的教學實驗環境；發現事項描述的是實際部署的實例，而非課程設計

* Evidence for A.8.5 is described but not published, to avoid disclosing credentials<br/>
A.8.5 的證據僅以文字描述而不公開，以避免揭露帳密

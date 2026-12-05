# TUFF-CSE-Mail

> **Release status / 公開状況:** This public repository is a release-information placeholder. The official ZIP has not been completed or published yet. Do not treat this repository, development builds, CI artifacts, or test binaries as an official production release. / この公開リポジトリは正式リリース情報の準備用です。正式ZIPはまだ完成・公開されていません。本リポジトリ、開発ビルド、CI成果物、試験用バイナリを正式製品版として扱わないでください。

**Protecting information in the age of AI — without making the right to privacy a luxury.**

**AI時代の情報を守る。情報を守る権利を、経済力に左右されるものにしない。**

[English](#english) | [日本語](#japanese)

**Project status / 開発状況:** Under active development / 開発中  
**Target platforms / 対象環境:** Windows x64 · Linux x86_64  
**Implementation / 実装言語:** Rust  
**Distribution policy / 提供方針:** Free binary use and trusted-institution source review; separate government adoption negotiations / バイナリ無償利用・信用できる機関への無償ソース開示・政府採用は別途交渉  
**Document date / 更新日:** 2026-12-03

---

<a id="english"></a>

## English

### 1. What is TUFF-CSE-Mail?

TUFF-CSE-Mail is a standalone application for protecting sensitive information on existing operating systems. It brings together a proprietary CSE cryptographic architecture, physically separated key-retrieval information, protected execution, file encryption, and a resident service for transparent access to encrypted files. A mail-processing layer designed to comply with SMTP is also under consideration.

Despite its name, CSE-Mail is not limited to email. Its first practical use case is a confidential information storage server: existing server applications can access protected files using ordinary file I/O, while CSE stores their contents in encrypted form.

CSE-Mail is independent of TUFF-OS. The CSE core developed here is also intended for future integration into the OS-oriented CSE+TRUE project; the two products have different application boundaries and release schedules.

### 2. Why develop CSE?

Advances in AI-assisted mathematics and cryptanalysis have raised concerns about the long-term confidentiality of digital information. The purpose of CSE is not to amplify those concerns, nor to claim that established cryptographic standards have already been broken. It is to provide another way to protect information as computational and analytical capabilities advance.

The design objective is ambitious: **only the legitimate key material should enable recovery of the original information, and brute-force recovery should remain infeasible even with computational resources on a galactic scale.**

Rather than simply increasing key length, CSE combines several defenses:

- A large key-search space and a high computational cost for testing a candidate.
- A secret-key-dependent chain of different cryptographic constructions.
- Physical separation of the information required to retrieve the true keys.
- Key derivation bound to individual storage locations, to contain the consequences of local key exposure.
- Protected execution, so that secret keys are not exposed as ordinary application memory.

The project aims to reduce dependence on the continued security of any one mathematical construction. This is a design objective, not a theorem establishing security against every possible attack.

### 3. Cryptographic architecture

| Component | Design |
|---|---|
| Algorithm catalog | 256 algorithm IDs, including multiple primitives and constructions |
| Chain | Eight distinct algorithm IDs, selected deterministically from secret key material and context |
| Mandatory classes | At least one AES-class and one ECC-class construction |
| Organization AlgTable | Organization-specific mapping of algorithm IDs |
| Canonical Context | Fixed 256-byte representation |
| Layer key derivation | Domain-separated derivation using a 359-byte information structure |
| True keys | MK, TK and PK, each 256 bits, independently generated |
| Storage | Fixed 4096-byte reversible cryptographic units |
| Network | Fixed 1280-byte reversible cryptographic units |
| USB authentication | Auth1280, using the existing CSE architecture |

The catalog contains 256 algorithm IDs, not 256 independently proven security assumptions. The organization-specific AlgTable and the key-dependent chain serve different purposes. The 23-digit organization SEED is used for reproducible AlgTable generation; it is not the source of MK, TK or PK, and its 32-byte representation does not imply 256 bits of SEED entropy.

The chain is derived using the secret key, canonical context and AlgTable digest. Knowing the software, the catalog, the table and the public context does not, by itself, reveal which chain a particular secret key produces.

```text
Secret key material + Canonical Context + AlgTable digest
                            |
                     HKDF / chain selection
                            |
              Eight selected cryptographic layers
                            |
                   Per-layer key derivation
                            |
               Fixed-length reversible processing
```

The planned correction to the final chain ordering allows the required AES and ECC constructions to appear at any of the eight positions. The earlier reviewed implementation placed them in the first two positions. The correction is part of the development work, not a completed feature claimed by this document.

For a generic exhaustive-key-search model, the attacker must evaluate the candidate-dependent chain and associated key derivation instead of simply testing a candidate against one fixed AES operation. More efficient cryptanalytic strategies remain legitimate subjects of analysis.

### 4. Cryptographic strength assessment

An AI-assisted deep-research review, *TUFF-CSE-Mail Cryptographic Strength and Implementation Comprehensive Assessment*, Rev.2 (December 3, 2026), assessed the architecture using the consolidated implementation source and subsequent code-specific corrections.

The revised review withdrew five original P0 improvement demands derived from historical audit records and identified no newly established defects in the current code within its reviewed scope. It also corrected the model of secret-key-dependent chain selection and the physical placement of key-retrieval records. This is not a certification, an independent full-source audit, or evidence that the software contains no defects.

#### 4.1 Classical exhaustive search

For a uniformly distributed 256-bit key, the nominal candidate space is approximately **1.158 × 10⁷⁷**. A search without replacement would examine approximately **5.790 × 10⁷⁶** candidates on average.

| Complete candidate evaluations per second | Mean exhaustive-search time |
|---:|---:|
| 10¹² | 1.835 × 10⁵⁷ years |
| 10¹⁸ | 1.835 × 10⁵¹ years |
| 10²⁴ | 1.835 × 10⁴⁵ years |

These rates refer to complete candidate evaluations, not processor instructions or AES operations. The Rev.2 model estimates an additional candidate-evaluation workload of approximately 1,000–100,000 times a comparable AES-256 search. This multiplier is a model estimate, not a measured benchmark or a proven lower bound.

The 256-bit candidate-space calculation does not multiply the nominal lengths of MK, TK, PK, AlgTable permutations or the eight derived layer keys into a claimed effective security level.

#### 4.2 A galactic-scale energy illustration

The review considered an illustrative Landauer-limit model at 300 K, assuming 10⁷ irreversible bit erasures per candidate evaluation and a mean search of 2²⁵⁵ candidates.

| Quantity | Model result |
|---|---:|
| Total energy for the modeled search | 1.662 × 10⁶³ J |
| Equivalent energy output of one Sun | 1.376 × 10²⁹ years |
| Equivalent output of a hypothetical galaxy with 100 billion Sun-like stars | 1.376 × 10¹⁸ years |

The galaxy comparison is an additional conversion of the review's energy estimate, assuming complete collection of the stars' radiation. It corresponds to approximately 100 million times the present age of the universe.

This illustrates the intended scale of brute-force resistance. It is not a universal thermodynamic lower bound for every possible computation: the result depends on the specified temperature, erasure count, attack model and other assumptions, including the treatment of reversible computation.

#### 4.3 Quantum computation

Grover search offers a generic quadratic improvement in the number of candidate queries. The cost of a query, however, depends on the circuit required to evaluate a candidate. CSE's key-dependent chain selection and derived layer operations must be taken into account in a model of that circuit.

Rev.2 presented the following illustrative parallel-search model under a maximum depth budget of 2⁶⁴:

| Attack model | Estimated parallel quantum processors |
|---|---:|
| AES-256 reference | 2^149.3 |
| CSE, earlier simplified model | 2^175.3 |
| CSE, optimized attacker model | 2^179.3 |
| CSE, non-optimized attacker model | 2^183.3 |

In the optimized attacker model, this corresponds to approximately 2³⁰ (1.07 billion) times the parallel processor count and 2²⁹ (537 million) times the total T-gate count of the AES-256 reference model.

These are resource-model estimates under the review's assumptions, not synthesized full quantum circuits or measured quantum hardware results. The nominal 256-bit key space should not be confused with a proven 256-bit quantum security level.

#### 4.4 ECC without an externally published point

CSE's ECC-class constructions do not use ECC as a conventional public-key encryption or signature scheme. An internally derived scalar and elliptic-curve point are used as secret material for a SHAKE256-based Feistel construction. The reviewed `ecc_material_feistel` implementation uses 16 rounds.

The internal point is not published as a public key. Therefore, the ordinary public-point input to a direct Shor discrete-log attack is not provided by this construction. Even recovery of an internal derived scalar would not automatically establish recovery of the upper-level key material. This is a distinction between the CSE construction and conventional public-key ECC, not a proof that all possible quantum attacks are excluded.

### 5. Physical separation of key-retrieval information

The true keys MK, TK and PK total 96 bytes. Independently generated CK and RK are each 96 bytes. The Pure-XOR retrieval architecture separates the information needed for key recovery between the local system and the physical key USB.

| Local system | Key USB |
|---|---|
| Q (96 B) | RK and packed key information (192 B total) |
| Sealed AlgTable (1280 B) | Auth1280 (1280 B) |
| Local installation metadata | Sealed expected measurement and recovery information, as required by the installation design |

For the retrieval records **in isolation**, independent, uniformly distributed CK and RK yield the following information-theoretic result for the true key tuple K = (MK, TK, PK):

- I(K; Q) = 0.
- I(K; USB retrieval record) = 0.

Neither retrieval record alone reveals information about K. This property is independent of computing power. It does not extend automatically to all other data stored on the same medium, authentication records, hashes, recovery packages, or a complete running system. The full observation set must be evaluated separately.

CSE also uses the existing Auth1280 verification procedure before authorizing key use. A USB device's mere presence is not sufficient authentication. There is no developer master key or keyless recovery fallback in the design.

The recovery design requires the legitimate recovery information, including the organization SEED and recovery credentials. Users must retain the required recovery materials securely; CSE cannot promise recovery of information whose necessary key material has been lost.

### 6. Containing the impact of local key exposure

For Storage4096 operations, the existing core derives a 32-byte Effective MK using HKDF-SHA256, with TK as salt, PK as input key material, and a 119-byte binding that includes the logical block address (LBA) and organization-related information.

```text
TK (256 bits) + PK (256 bits)
              |
      HKDF + binding + LBA
              |
  Effective MK for each 4096-byte unit
```

A disclosed Effective MK does not directly disclose TK or PK. No practical method of recovering the upper keys from that derived value has been established by the review.

The file-container design calls for unique logical LBA allocation within the relevant organization/key lifecycle, not reuse of block number zero independently for every file. This is intended to contain exposure at the data-unit level. The complete allocator, context reconstruction and crash-safe generation management are still being integrated; the localization guarantee depends on their correct implementation.

### 7. Protected execution and key lifecycle

CSE-Mail is designed to keep the true keys, the AlgTable and derived key material inside a protected execution boundary rather than exporting them to PHP, mail applications or other ordinary processes.

The existing design includes:

- A 256 KiB logical secret region and A/B bank updates.
- Separately generated data-protection and wrapping keys, with a platform sealing boundary.
- Randomized re-encryption intervals of 180–420 seconds, without changing the original MK/TK/PK values.
- SHA-512 verification of the approved executable and separate measurement of loaded immutable code/data.
- Protected session/generation validation, measurement before protected operations and one-shot authorization.
- Secret zeroization, revocation and fail-closed behavior.

Windows x64 targets non-debug VBS Enclaves. Linux x86_64 strong-isolation designs target non-debug SGX or an appropriate AMD SEV-SNP/SVSM/VMPL0 configuration. These backends require their respective platform capabilities and physical acceptance tests. Memory locking or ordinary process memory is not an automatic substitute for strong isolation.

### 8. File encryption and the resident service (`-A`)

The CLI design includes the following commands. They describe the intended user interface, not a statement that the current development build is ready for production use.

```sh
cse-mail -e report.dat
cse-mail -d report.dat.cse
cse-mail -A
```

`-e` encrypts a file; `-d` explicitly decrypts a file. The resident `-A` service is designed for transparent READ and WRITE operations by authorized non-interactive server processes. The initial implementation targets a managed FUSE3 mount on Linux and a managed WinFsp volume on Windows, not interception of all paths throughout the OS.

For a requested logical path P:

| Physical P | Physical P.cse | Operation |
|---|---|---|
| Exists | Either | Ordinary I/O to P; P takes priority |
| Absent | Exists | Transparent CSE I/O for an authorized non-interactive requester |
| Absent | Absent | Ordinary file-not-found result or ordinary creation of a genuinely new file |

A file ending in `.cse` is not recursively mapped to `.cse.cse`. A genuinely new file is not automatically encrypted. Interactive login users and unidentified requesters cannot use the transparent decryption path. Normal OS access permissions still apply.

```text
Application requests READ/WRITE of report.dat
                        |
           -A resident service / managed mount
                        |
            Protected Storage4096 processing
                        |
              Physical report.dat.cse
```

READ uses an authenticated immutable ciphertext snapshot and decrypts the required blocks in memory. WRITE processes partial and full blocks, maintains the logical file length, and commits a new authenticated encrypted generation. The service does not create a physical plaintext copy of the protected file or a plaintext staging file. Ordinary application-generated copies, backups, caches and other application-side plaintext handling are outside this guarantee.

The first release excludes operation with the key USB left inserted. Startup requires the following sequence:

```text
Start -> Confirm unmount and physical absence -> Request insertion
      -> Fresh insertion -> Authenticate -> Initialize protected engine
      -> Unmount and confirm physical removal -> Resident operation
```

Only the authenticated resident daemon may continue transparent decryption without repeated USB authentication. An independent `-d` invocation must establish its own required authentication; it cannot borrow the daemon's session. On termination or revocation, the daemon's key-use authority is destroyed. Restart requires fresh authentication.

This enables an authorized server application to keep using an already protected information store while the key USB is physically absent. The application need not integrate a CSE cryptographic API, although it may need to use the managed mount path.

### 9. Mail implementation: SMTP-compatible logic under consideration

CSE-Mail is intended to extend confidential data protection to mail workflows. The project is considering an implementation based on SMTP-compliant transport logic, rather than inventing a replacement mail transport protocol.

The contemplated flow includes sender/recipient trust verification, a protected temporary-key delivery mechanism, in-memory decryption where necessary, CSE sealing for delivery, recipient-side processing, receipt signaling and final confirmation of the send operation.

The design also considers exchanges between different organization SEED environments. SMTP transport success and completion of the CSE-Mail security workflow are separate events. SMTP is the transport layer; CSE is responsible for the protected information and its cryptographic lifecycle.

The SMTP integration, key-delivery protocol, message representation, interoperability and delivery confirmation details remain under design. CSE-Mail is not currently presented as a completed SMTP client, server or interoperable mail product. Transport encryption and CSE content protection have distinct responsibilities.

### 10. Future refinement: Ops and cluster operation

The initial release focuses on a standalone protected information server with physical key USB authentication. A later refinement is planned to introduce:

- An Ops module for cluster-wide operation and coordinated key management.
- A local HTTP server for operational control.
- Replacement of the physical USB startup-authentication sequence by the Ops authorization sequence in the appropriate deployment mode.

Node negotiation, identity and capability verification, authorization, revocation, failure handling and the specific HTTP API require their own design. These features do not form part of the initial release acceptance criteria. The existing CSE core and protected execution boundary are intended to remain unchanged.

### 11. Development and release status

As of December 3, 2026, CSE-Mail is still in active development. The source includes the CSE core, key generation and retrieval, Auth1280, AlgTable sealing/restoration, installer persistence, expected-measurement storage, VBS integration code and transparent I/O groundwork. The 23-digit SEED conversion is also implemented in the current development source.

| Area | Status |
|---|---|
| Core cryptographic implementation and KAT infrastructure | Implemented; regression and known-answer tests reported |
| Two-media installer persistence and software authentication | Implemented; regression tests reported |
| Expected-measurement persistence and VBS snapshot construction | Implemented in source |
| End-to-end production installation, trusted sealing and protected activation | Integration and acceptance pending |
| Guest USB insertion/removal, Windows VBS/HVCI and physical backend validation | Acceptance pending |
| Authenticated file container, unique LBA allocation and `-A` OS integration | Under development; detailed design prepared |
| SMTP-compatible mail layer | Under consideration |
| Ops module, local HTTP and cluster operation | Future refinement |

A successful build or a passing software regression test is not equivalent to successful physical protected-execution acceptance. No production readiness or release certification is claimed here.

### 12. Distribution policy and message to users

TUFF-CSE-Mail is provided under a policy of free use and controlled free source disclosure, with separate negotiations sought for formal Japanese government adoption and public assurance. See [LICENSE.md](LICENSE.md).

- **Copyright:** the copyright in the creator-owned original implementation belongs to the creator personally (GitHub: `elementary-particles-Man`). Free use and disclosure do not transfer ownership.
- **Official executable binaries:** free of charge for use at the user's own responsibility, including personal, institutional, governmental and commercial use.
- **Source disclosure:** free of charge to institutions selected by the creator as trustworthy, such as government bodies and RIKEN, for authorized inspection and verification. This is not a public open-source release.
- **Government assurance and national-standard adoption:** the creator seeks public assurance by the Japanese government and adoption as a Japanese national cryptographic standard, subject to institutional evaluation. In connection with formal adoption and assurance, the creator requests separately negotiated remuneration from the Japanese government, targeting approximately JPY 1,000,000 per month in net take-home income. This is not a personal safety guarantee or a fee for using CSE.
- **Third-party components:** their respective copyrights, licenses and notices remain unchanged.

No government adoption agreement is required for ordinary use, including government and commercial use, authorized source examination or technical cooperation. Official assurance or standard adoption has not yet been obtained.

The creator intends to continue development through full implementation of the SMTP-compliant mail workflow regardless of whether a government adoption agreement is concluded. Remote technical cooperation is welcomed independently of any paid agreement. This commitment comes from care for the project itself, not from a requirement to pay for security.

The absence of a public source release is not itself a security claim. Cryptographic evaluation must not depend solely on keeping the algorithm secret. Technical evaluations and evidence suitable for public disclosure are important to the project.

**The purpose is not to sell security as a privilege. It is to give people a reason to believe that advances in technology can protect information as well as threaten it.**

AI-assisted cryptanalysis is advancing. Technologies designed to protect information are advancing too. TUFF-CSE-Mail is being developed as a contribution to that effort.

### 13. Basis of this document

- The project author's design requirements and release philosophy.
- *TUFF-CSE-Mail Cryptographic Strength and Implementation Comprehensive Assessment*, Rev.2, December 3, 2026 (AI-assisted deep-research assessment of the source consolidation based on `eb8f90901c01e4cafc0b20c4088b68c7fe5ef34d`, supplemented by code-specific review corrections).
- CSE-Mail USB authentication sequence design, Rev.4; Protected Execution Backend Specification; CSE-CPU basic and detailed designs; and the `-A` resident transparent I/O detailed design, Rev.2.
- Development source checked at `24d58e8` and the subsequent consolidation changes. The status summary distinguishes source-level tests from Windows/VBS/physical acceptance.

The external papers cited by the deep-research assessment have not been independently re-reviewed for this README. The galaxy conversion is an illustrative calculation added to the review's modeled energy estimate. All quantified strength claims retain their stated assumptions.

---

<a id="japanese"></a>

## 日本語

### 1. そもそもTUFF-CSE-Mailとは

TUFF-CSE-Mailは、既存OS上で機密情報を保護する独立アプリケーションです。独自のCSE暗号アーキテクチャ、鍵取得情報の物理分離、保護実行、ファイル暗号化、暗号化ファイルを透過的に読み書きする常駐サービスを一体化します。さらに、メール実装としてSMTPに準拠する処理ロジックを検討しています。

Mailという名称ですが、用途を電子メールだけに限定するものではありません。初回リリースの実用用途は、機密情報保存サーバです。既存のサーバーアプリケーションは通常のファイルI/Oを使用しながら、CSE管理下の機密情報を暗号化された状態でストレージへ保存できるようにします。

CSE-MailはTUFF-OSの完成に依存しません。本製品で開発したCSE暗号中核は、将来OS組み込み用CSE+TRUEへの導入も予定しています。両者の用途・実行境界・リリース工程は独立しています。

### 2. なぜCSEを開発するのか

AIによる数学・暗号解析の進展に伴い、既存暗号の将来的な安全性に対する不安が広がっています。CSEは不安を煽るためのものでも、既存暗号が既に破られたと主張するものでもありません。計算能力や解析能力が発展し続ける時代に、情報を守る新たな選択肢を提供するための開発です。

設計目標は、**正規の鍵素材を持つ者だけが原文を復元でき、銀河級の計算資源を投入しても、総当たりによる解読が成立しない暗号**を実現することです。

単に鍵長を増やすのではなく、複数の防御を組み合わせます。

- 巨大な鍵探索空間と、鍵候補一つを検証するための大きな計算負荷。
- 秘密鍵によって変化する異種暗号演算のChain。
- 真鍵取得に必要な情報の物理分離。
- データ位置に結合した鍵導出による、局所鍵漏洩時の被害局所化。
- 真鍵を通常アプリケーションメモリに公開しないProtected Execution。

特定の数学的困難性が未来永劫維持されることだけに依存しない設計を目指します。これは設計目標であり、あらゆる攻撃に対する絶対的な復号不能性が数学的に証明済みという宣言ではありません。

### 3. CSEの暗号アーキテクチャ

| 構成 | 設計内容 |
|---|---|
| Algorithm Catalog | 複数Primitive・Constructionを含む256個の暗号方式ID |
| Chain | 秘密鍵とContextから決定論的に選択する、重複のない8層 |
| 必須方式 | AES系・ECC系を各1方式以上含む |
| Organization AlgTable | 組織固有の暗号方式ID対応表 |
| Canonical Context | 固定256B |
| 層鍵導出 | 359Bの用途分離情報を使用 |
| 真鍵 | 独立生成するMK/TK/PK、各256bit |
| Storage | 4096B固定長可逆演算 |
| Network | 1280B固定長可逆演算 |
| USB認証 | 既存CSEによるAuth1280 |

256方式とは256個の暗号方式IDであり、独立した安全性証明が256個存在するという意味ではありません。組織固有AlgTableと秘密鍵依存Chainは、別々の役割を持ちます。23桁のOrganization SEEDはAlgTableの再現に用い、MK/TK/PKの生成には使用しません。SEEDを32Bに変換しても、SEED自体のエントロピーが256bitになるわけではありません。

Chainは秘密鍵、Canonical Context、AlgTable Digestを使用して導出します。仮に全ソースコード、全Catalog、AlgTable、公開Contextを攻撃者が把握しても、それらだけでは特定の秘密鍵が生成するChainを確定できません。

```text
秘密鍵素材 ＋ Canonical Context ＋ AlgTable Digest
                       │
                HKDF・Chain選択
                       │
                  異種8層暗号
                       │
                  各層の鍵導出
                       │
                 固定長可逆演算
```

AES/ECC必須方式は選出後の8層全体を決定論的に再シャッフルし、先頭2層へ固定しない実装へ統合しました。固定seed/contextでの配置回帰と、AES/ECC包含・重複なし・決定性をテストします。

一般的な総当たり探索モデルでは、攻撃者は固定された単一のAES演算だけでなく、鍵候補に依存するChainと層鍵導出を評価する必要があります。より効率的な暗号解析手法についても、検証対象として扱います。

### 4. 暗号強度・耐解読性の評価

AIを活用したDeep Researchによる「TUFF-CSE-Mail暗号強度・実装包括評価」リファイン版Rev.2（2026年12月3日）では、統合実装ソースとその後の実コードに基づく訂正情報を用いて、CSEの暗号アーキテクチャを評価しています。

Rev.2では、旧監査記録に由来する初版のP0改善要求5件が撤回され、レビュー範囲で現行コードから立証された新規不具合は0件と整理されました。また、秘密鍵依存Chainの評価と鍵取得レコードの物理配置が訂正されました。これは認証機関による認定、独立した全ソース監査、または不具合不存在の保証ではありません。

#### 4.1 古典計算機による鍵探索

一様な256bit鍵の名目上の候補数は、**約1.158 × 10⁷⁷**です。重複しない総当たり探索の平均候補数は、約5.790 × 10⁷⁶となります。

| 毎秒の完全な鍵候補検証数 | 平均探索年数 |
|---:|---:|
| 10¹²（1兆） | 1.835 × 10⁵⁷年 |
| 10¹⁸（100京） | 1.835 × 10⁵¹年 |
| 10²⁴ | 1.835 × 10⁴⁵年 |

毎秒の検証数とは、CPU命令数やAES演算数ではなく、鍵候補一つの完全な検証回数です。

Rev.2のモデル試算では、CSEの鍵候補検証負荷は比較対象となるAES-256探索に対して約1,000～100,000倍と見積もられています。これは実測ベンチマークや証明済みの計算量下界ではなく、演算構造に基づくモデル上の評価です。

MK/TK/PKの名目鍵長、AlgTableの順列数、8層の派生鍵長を単純に乗算して、実効安全性を水増しすることはしません。

#### 4.2 銀河級計算資源との比較

Rev.2ではLandauer限界を利用し、温度300K、鍵候補検証1回につき10⁷bitの不可逆情報消去、平均2²⁵⁵候補の探索を仮定したエネルギー試算を行っています。

| 比較対象 | 試算結果 |
|---|---:|
| 想定モデルの総探索エネルギー | 1.662 × 10⁶³ J |
| 太陽1個の総放射エネルギー換算 | 1.376 × 10²⁹年分 |
| 太陽相当の恒星1,000億個を持つ仮想銀河の総放射エネルギー換算 | 1.376 × 10¹⁸年分 |

銀河換算は、DRのエネルギー試算に、恒星の放射エネルギーを100%利用できると仮定して追加した比較です。現在の宇宙年齢の約1億倍に相当します。

総当たり耐性の設計目標がどのような規模にあるかを示すための比較であり、あらゆる計算方式に共通する絶対的な熱力学的下限ではありません。温度、不可逆情報消去量、攻撃モデル、可逆計算の扱い等の仮定に依存します。

#### 4.3 量子計算機に対する評価

Groverアルゴリズムは一般的な鍵探索の問い合わせ回数を二次的に削減します。しかし、1回の問い合わせに必要な量子回路の計算負荷は、対象となる暗号構造によって異なります。CSEでは秘密鍵依存Chainの選択と各層の鍵導出を評価に含める必要があります。

Rev.2の最大深さ（MAXDEPTH）2⁶⁴における並列探索モデルは以下のとおりです。

| 攻撃モデル | 必要な並列量子計算機数の試算 |
|---|---:|
| AES-256比較対象 | 2^149.3 |
| CSE・前回簡略モデル | 2^175.3 |
| CSE・最適化攻撃者モデル | 2^179.3 |
| CSE・非最適化攻撃者モデル | 2^183.3 |

最適化攻撃者モデルでは、AES-256比較対象に対して並列量子計算機数が約2³⁰倍（約10.7億倍）、総Tゲート数が約2²⁹倍（約5.37億倍）と試算されています。

これはDRの前提に基づく量子計算資源モデルであり、全量子回路の実合成・実機測定結果ではありません。256bitの名目鍵候補空間を、証明済みの256bit量子安全性と混同しません。

#### 4.4 ECCを使用しながら公開Pointを作らない

CSEのECC系Constructionは、通常のECC公開鍵暗号や電子署名とは用途が異なります。内部で派生したScalarと楕円曲線Pointを、SHAKE256を用いたFeistel構造の秘密素材として利用します。レビュー対象の`ecc_material_feistel`実装は16 Round構成です。

内部Pointは公開鍵として外部へ提示しません。従って、通常の公開Pointに対するShor離散対数攻撃の直接入力を、このConstructionは提供しません。仮に内部派生Scalarを取得できたとしても、それだけで上位鍵の取得が成立するわけではありません。

これはCSEと一般的な公開鍵ECCとの構造上の相違であり、あらゆる量子攻撃の不存在を証明したものではありません。

### 5. 鍵取得情報の物理分離

真鍵MK/TK/PKは合計96Bです。CKとRKは各96Bの独立乱数として生成します。Pure-XOR取得方式では、真鍵の取得に必要な情報をCSE本体側と物理鍵USB側へ分離します。

| CSE本体側 | 鍵USB側 |
|---|---|
| Q（96B） | RKとPacked鍵情報（合計192B） |
| 封緘済みAlgTable（1280B） | Auth1280（1280B） |
| 本体側の導入管理情報 | 導入設計に従う封印済み期待測定値・Recovery情報等 |

独立一様なCK/RKを前提とした場合、真鍵集合K = (MK, TK, PK)に対して、**取得レコード単独**では以下の情報理論的性質が成立します。

- I(K; Q) = 0。
- I(K; USB取得レコード) = 0。

一方の取得レコードだけからは、真鍵を絞り込む情報が得られません。計算能力の大きさには依存しない性質です。ただし、同じ媒体にある他の暗号文、認証情報、ハッシュ、Recovery Package、稼働中システム全体まで含めて情報量が0であると自動的に結論するものではありません。観測情報の集合全体は別途評価します。

鍵使用の認可には既存Auth1280照合を使用します。単にUSBが接続されているだけでは正規認証とはみなしません。開発者用マスターキー、裏鍵、鍵なしの救済経路は設けません。

復旧にはOrganization SEEDやRecovery資格情報を含む正規の復元情報が必要です。利用者には必要な復元情報を安全に保管していただく必要があります。失われた必要鍵素材をCSEが復元できるとは約束しません。

### 6. 局所鍵漏洩時の被害局所化

Storage4096では、既存CoreがHKDF-SHA256により32BのEffective MKを導出します。saltはTK、IKMはPK、導出情報にはLBAや組織情報等を含む119BのBindingを使用します。

```text
TK（256bit）＋PK（256bit）
            │
     HKDF＋Binding＋LBA
            │
  4096B単位のEffective MK
```

一つのEffective MKが取得されても、それだけでTKやPKが直接公開されるわけではありません。レビューでは、当該派生値から上位鍵を取得する実用的手法は確認されていません。

ファイルコンテナの設計では、各ファイルでLBAを0から使い回さず、組織・鍵ライフサイクル内で一意な論理LBAを払い出します。これによりデータ単位の被害局所化を図ります。LBA台帳・Context再構成・世代更新の耐障害性は現在の統合開発対象であり、局所化の保証はそれらの正しい実装を前提とします。

### 7. Protected Executionと秘密情報管理

CSE-Mailでは真鍵、AlgTable、派生鍵をProtected実行境界内に保持する設計としています。PHPやメールアプリケーション、その他の通常プロセスへ真鍵を返しません。

既存設計には次の防御があります。

- 256KiBの論理秘密領域とA/B Bank更新。
- 独立した格納用暗号鍵・ラップ鍵とプラットフォーム封印境界。
- 180～420秒のランダム周期での再暗号化。真鍵MK/TK/PKそのものは変更しない。
- 正規実行ファイルSHA-512照合と、ロード済み不変領域の独立した測定。
- Protected Session／Generationの照合、保護処理直前の測定、one-shot Permit。
- 秘密消去、認可失効、FailClosed。

Windows x64では非デバッグVBS Enclave、Linux x86_64の強隔離構成では非デバッグSGXまたは適切なAMD SEV-SNP/SVSM/VMPL0を対象とします。それぞれ対応環境と実機受入試験が必要です。メモリロックや通常プロセスメモリを、強隔離の無条件の代替にはしません。

### 8. ファイル暗号化と-A常駐透過I/O

CLIの設計上の操作は以下です。現時点の開発ビルドが本番利用可能であるとの宣言ではありません。

```sh
cse-mail -e report.dat
cse-mail -d report.dat.cse
cse-mail -A
```

`-e`はファイル暗号化、`-d`は明示的な復号です。`-A`は、認可された非対話ログインのサーバープロセスに対して、READ／WRITEを透過的に処理する常駐サービスです。初回リリースのOS接続はLinuxのFUSE3管理マウント、WindowsのWinFsp管理ボリュームを対象とし、OS全域の任意パスを捕捉する方式とは区別します。

要求された論理ファイル名をPとします。

| 物理P | 物理P.cse | 動作 |
|---|---|---|
| あり | 任意 | Pへの通常I/O。Pを優先 |
| なし | あり | 認可された非対話ログイン主体に対するCSE透過I/O |
| なし | なし | 通常の不存在、または真の新規ファイルの通常作成 |

`.cse`で終わるファイル名から`.cse.cse`を自動探索しません。真の新規ファイルは自動暗号化しません。対話ログインユーザーや要求主体不明の処理は透過復号の対象外です。別途OSの通常アクセス認可も必要です。

```text
既存アプリが report.dat を READ／WRITE
                      │
           -A 常駐デーモン・管理マウント
                      │
             Protected Storage4096
                      │
              物理 report.dat.cse
```

READでは認証済みの変更不能な暗号文Snapshotから必要ブロックをオンメモリで復号します。WRITEでは部分更新・全ブロック更新・論理ファイル長を処理し、新しい認証済み暗号文世代として確定します。CSE自身は暗号化対象の物理平文ファイルや平文作業ファイルを生成しません。アプリ自身の別名保存・バックアップ・キャッシュ等はこの保証とは別の境界です。

初回リリースでは鍵USBの挿しっぱなし運用を排除します。

```text
起動 → umount・物理不在確認 → 差し込み要求
     → 新規挿入 → 正規認証 → Protected Engine初期化
     → umount・物理抜去確認 → 常駐動作開始
```

正規認証を完了した-A常駐デーモンだけが、鍵USBの再挿入・再認証なしに透過復号を継続できます。独立した`-d`コマンドはデーモンの認証状態を流用できず、自身の正規認証を必要とします。常駐終了・失効時には鍵使用権限を消去し、再起動時には再認証を実施します。

これにより、鍵USBを物理的に抜去した状態で、既存のサーバーアプリケーションからCSE保護済み機密情報を継続利用できる構成を目指します。アプリケーションに専用暗号APIを組み込む必要はありませんが、管理マウントを参照するパス設定が必要になる場合があります。

### 9. Mail実装：SMTP準拠の処理ロジックを検討中

CSE-Mailは機密情報保存の仕組みを、将来メール送受信の処理にも展開する構想です。独自のメール配送プロトコルを新設するのではなく、SMTP準拠の配送ロジックを使用する実装を検討しています。

想定する処理には、送受信者の信頼リスト照合、仮鍵配送の保護、必要な場合のオンメモリ復号、配送用CSE封緘、受信処理、受領シグナル、送信済み確定を含みます。

異なるOrganization SEED間での処理も検討対象です。SMTP配送の成功と、CSE-Mailとしての送信完了は区別します。SMTPは配送層、CSEは情報そのものの保護と暗号ライフサイクルを担当します。

SMTP統合、仮鍵配送の具体方式、メッセージ表現、相互運用性、配送完了の確認方式は現在検討中です。完成したSMTPクライアント・サーバー・メール製品として公開済みという意味ではありません。通信路暗号化とCSEによる内容保護は別々の責務を持ちます。

### 10. 次回リファイン：Ops・クラスタ運用

初回リリースは、物理鍵USB認証を使用する独立型機密情報保存サーバの完成を優先します。その次のリファインでは以下を構想しています。

- クラスタとしてのOpsモジュールと包括的な鍵運用管理。
- 運用制御用のローカルHTTPサーバ。
- 対象運用モードで、物理鍵USBの起動認証シーケンスをOpsモジュールの認証・認可シーケンスへ置換。

ノード間ネゴシエーション、identity・能力確認、認可・失効、障害時の取り扱い、HTTP API等は独立した詳細設計を必要とします。これらは初回リリースの受入条件に含めません。既存のCSE暗号中核とProtected Executionを継承する構想です。

### 11. 現在の開発状況

2026年12月3日現在、CSE-Mailは開発中です。CSE暗号中核、鍵生成・取得、Auth1280、AlgTable封緘・復元、Installer永続化、期待測定値保存、VBS接続コード、透過I/O基礎部分が実装されています。23桁SEEDの32B変換も現行開発ソースへ実装されています。

| 項目 | 状態 |
|---|---|
| 暗号中核・KAT基盤 | 実装済み、回帰・既知解試験PASS報告あり |
| Installer二媒体永続化・ソフトウェア認証 | 実装済み、回帰PASS報告あり |
| 期待測定値の永続化・VBS Snapshot構築 | ソース実装済み |
| 本番Installer・信頼済み封印生成・Protected activation全経路 | 接続・受入待ち |
| Guest USB挿抜・Windows VBS/HVCI・物理保護backend | 受入待ち |
| 認証付きファイルコンテナ・一意LBA・-A OS接続 | 開発中、詳細設計作成済み |
| SMTP準拠メール実装 | 検討中 |
| Ops・ローカルHTTP・クラスタ運用 | 次回リファイン構想 |

ビルド成功やソフトウェア回帰PASSと、物理Protected Executionの受入成立は同じではありません。本書は本番運用可能との宣言やリリース認定ではありません。

### 12. 無償提供方針と皆様へ

TUFF-CSE-Mailは無償利用と信用できる機関への無償ソース開示を基本とし、日本政府による正式採用・公的信用保証については別途交渉を求めます。詳細は[LICENSE.md](LICENSE.md)を参照してください。

- **著作権：** 開発者本人（GitHub：`elementary-particles-Man`）が著作権を有する独自実装は本人に帰属し、無償利用や開示によって著作権は移転しません。
- **正式公開実行バイナリ：** 個人・法人・政府・行政・商用を問わず、自己責任による利用は一切無償です。
- **ソースコード開示：** 政府機関や理化学研究所等、開発者本人が信用できると判断した機関に対し、調査・検証等の許可された目的で無償開示します。オープンソースとしての一般公開ではありません。
- **政府による信用保証・日本国標準暗号への採用：** 日本政府および所管機関による技術評価・公的信用保証と、日本国標準暗号としての採用を目指します。正式採用・公的信用保証に伴う開発者への待遇として、日本政府に月額手取り100万円を目安とするライセンス使用料等を別途交渉によって求めます。著作権者個人が安全性保証を引き受ける対価でも、通常利用の対価でもありません。
- **第三者コンポーネント：** 既存の著作権、ライセンスおよび表示を維持します。

政府利用・商用利用を含む通常利用、許可されたソース検証、技術協力の条件として政府との採用契約を求めることはありません。現時点で公的保証や標準採用が成立しているわけではありません。

契約の有無にかかわらず、開発者はSMTP準拠のメール処理機能の完全実装まで開発を継続する意思を持っています。リモートでの技術協力も積極的に行います。それは政府との契約の対価ではなく、自ら生み出したプロジェクトに対する愛情に基づくものです。

ソース非公開そのものを暗号強度の根拠にはしません。暗号方式が知られないことだけに依存しない評価を重視し、公開可能な技術評価や検証証跡によって説明できる製品を目指します。

**情報を守る権利は、経済力を持つ人だけのものであってはならないと考えています。**

CSEの開発は、技術を誇示するためではありません。AIの発展によって情報の安全性が失われるのではないかと不安を感じる人々に、情報を守る側の技術もまた進化していると伝えるためのものです。

暗号を解析する技術だけが発展しているわけではありません。情報を守る技術も発展しています。

TUFF-CSE-Mailは、そのための開発です。

### 13. 本書の根拠と確認範囲

- 開発者が提示した設計要求および無償提供の理念。
- 「TUFF-CSE-Mail暗号強度・実装包括評価」リファイン版Rev.2（2026年12月3日）。`eb8f90901c01e4cafc0b20c4088b68c7fe5ef34d`を基準とする統合ソース資料と、現行コードに基づく追加訂正情報を利用したAIによるDeep Research評価。
- CSE-Mail USB鍵認証シーケンス詳細設計書Rev.4、Protected Execution Backend Specification、CSE-CPU基本・詳細設計書、CSE-Mail -A常駐透過I/O詳細設計書Rev.2。
- 開発ソース確認HEAD：統合後のRemote main。Windows/VBS/物理受入は未完了であり、ソフトウェア回帰PASSを実機受入PASSとは扱いません。

DRが引用する外部論文は、本README作成時に独立した全文再検証を行っていません。銀河換算はDRのエネルギー試算をもとに追加した比較です。暗号強度の定量値には、それぞれのモデルの前提条件が適用されます。

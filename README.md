# TUFF-CSE-Mail — Official Binary Releases

## English

**Protecting information in the age of AI — without making the right to privacy a luxury.**

[License](LICENSE.md) · [日本語](#日本語)

### About CSE-Mail and this repository

CSE-Mail is a standalone application designed to protect sensitive files on existing Windows and Linux systems, with physically separated key material, protected execution and transparent server file access. This is the official binary distribution repository. The user guide below comes first; the detailed design philosophy, cryptographic architecture, assessment and distribution policy follow it.

### Release status

**CSE-Mail 0.1.0 for Windows x64** (`CSE-Mail-0.1.0-windows-x64.zip`, `cse-mail.exe` from `c1e6d7f` / `cse-install.exe` from `4aca9a1`) and **Linux x86_64** (updated `CSE-Mail-0.1.0-linux-x86_64-4aca9a1.zip` from `4aca9a1`, plus the preserved original `v0.1.0-linux` `CSE-Mail-0.1.0-linux-x86_64.zip`) are published in this repository. Multi-host peer-to-peer hardware testing (`GA-07` / `GA-09`), large-file performance improvements, and COSM-GPGPU integration are managed as subsequent phases. Development source, secret keys, and test binaries are not distributed here.

### 1. Download and verify

| OS / architecture | Product version | ZIP | SHA-512 |
|---|---|---|---|
| Windows x64 | `0.1.0` (`c1e6d7f` / `4aca9a1`) | [`CSE-Mail-0.1.0-windows-x64.zip`](https://github.com/elementary-particles-Man/CSE-Mail-Release/releases/download/v0.1.0-windows/CSE-Mail-0.1.0-windows-x64.zip) (`3,166,527` bytes) | `fe5ff2c12bfcfccf3a74a60f92caf93f805263662b0975f4f7367b34b0e37a141eca44f86da3062f84ad1cdbebc9abe66d839e95436e90847b9547c242da8436` |
| Linux x86_64 (updated) | `0.1.0` (`4aca9a1`) | [`CSE-Mail-0.1.0-linux-x86_64-4aca9a1.zip`](https://github.com/elementary-particles-Man/CSE-Mail-Release/releases/download/v0.1.0-linux-4aca9a1/CSE-Mail-0.1.0-linux-x86_64-4aca9a1.zip) (`2,152,658` bytes) | `4ee8018c7696de453a3499572262dd7dec71bd2ed03378da824934c4d3b8ac6ab3b66deeb2a1d83f8ca482c7269d90fe8e51621bfc35a0adeb2db0307965c17d` |
| Linux x86_64 (original preserved) | `0.1.0` (`v0.1.0-linux`) | [`CSE-Mail-0.1.0-linux-x86_64.zip`](https://github.com/elementary-particles-Man/CSE-Mail-Release/releases/download/v0.1.0-linux/CSE-Mail-0.1.0-linux-x86_64.zip) (`2,197,363` bytes) | `55c8677ed82e8dc21027371a749d22fa39e5241e4217f38b9450caba85cd48ca636e6bfe1e403d0d8a8a357fdcb448fff2f9c763e7ee737cb7ec3a7b96b775fe` |

- **Windows x64 ZIP SHA3-512**: `708f2e84b5995c65ffa56cb00019000e0651530dc679d2a26e6e963165db07bf6a1fe72a4a0b5d90eb4df3ff00b9d9518827823b3448f348bd0663343abc024b`
- **Linux x86_64 (`4aca9a1`) ZIP SHA3-512**: `268e6fe6a309ccfc36aa0486fb9bec291d5c524d25508f36c0f3180635e31d913e849a129b5f6488d5cf1a9316131c3ef4aa13aecc4abaac61e2054c15a0dda0`
- **Linux x86_64 (`v0.1.0-linux`, preserved) ZIP SHA3-512**: `fd0eb4910eeed973c770df689429973f669bc179981795a19814d1588dd97a02befa3f0d741ca8841513676f4ab6f1ba274139bf132fcfdeeb0f1d3f061a31a2`

> **Windows execution, VBS signing, and verification status (observed results):** Windows x64 requires 64-bit Windows with VBS enabled and WinFsp installed for the managed-volume resident service (`TUFF-CSE-Mail`). Windows binaries (`cse-install.exe`, `cse-mail.exe`, and embedded `tuff_cse_vbs_enclave.dll`) are Authenticode-signed with the THP Labs certificate (`CN=THP Labs VBS Enclave Test 2026-12-06`, thumbprint `56E8EC228F501B926BC9ABF4D49DCC1CC2E299BC`), not a Microsoft commercial CA certificate; Windows hosts that do not explicitly trust this THP Labs root will show publisher warnings and restrict VBS enclave loading. Verified PASS on this release: `signtool verify /pa /all /ph /v` (0 warnings, 0 errors), `SHA512SUMS` / `SHA3-512SUMS`, fixed-root formal `CSEEXP02.bin` verification, WinFsp 100M READ/WRITE + 10,000 child-process RW stress tests (`8742901`), Installer unit tests (12/12), and isolated Installer GUI flow tests. **Observed limitation (not claimed as passed):** in live isolated VBS provisioning probe on the test host, `cse-mail.exe` (`c1e6d7f`) embeds the pre-`735485f` enclave DLL (`2,439,680` bytes) while `cse-install.exe` (`4aca9a1`) embeds the post-`735485f` enclave DLL (`2,489,232` bytes), and live `VBS provision_sealed_expected_measurement` / production key-USB service activation has not passed end-to-end on this binary pair.

Download the ZIP for your OS from this official repository. **Before opening or running anything, compare its SHA-512 with the corresponding value above.** CSE-Mail, a SEED and a key USB are not needed for this check.

Windows: open PowerShell, change to the download folder and run:

```powershell
Get-FileHash -Algorithm SHA512 -LiteralPath "YOUR-DOWNLOADED-FILE.zip"
```

Linux: open a terminal in the download folder and run:

```sh
sha512sum -- "YOUR-DOWNLOADED-FILE.zip"
```

Replace the example file name with the actual ZIP name. Compare all 128 hexadecimal characters (letter case does not matter). If any character differs, do not extract or run the ZIP. Download the official file again. The official release ZIP will also include SHA512SUMS and SHA3-512SUMS for independent verification of both executables; the Installer checks both automatically. A generic SHA3-512 tool can check the second list; you do not have to install such a tool to use CSE-Mail.

### 2. Before installation

Prepare an OS and hardware supported by the official release, an approved key USB, and a safe place to retain your organization's SEED and the required recovery information. No additional CSE-specific runtime or key-generation program is required. Read LICENSE.md.

### 3. Install for the first time

1. Extract the verified ZIP into a working folder.
2. **Windows (GUI Installer):** Double-click `cse-install.exe` from Explorer. If `SEED.txt` is absent (administrator first-time setup), the GUI displays a CSPRNG-generated 128-bit SEED, asks to confirm creation, then displays a red warning requiring the first 2 and last 2 hex characters before creating `SEED.txt` (retained for the administrator after installation). If `SEED.txt` is already present (general user or reinstall), the generation dialog is skipped and the working copy is overwritten and removed only after successful installation and SCM service verification.
3. **Linux (CLI Installer):** If `SEED.txt` is absent, `cse-install` prints a generated SEED and exits without installing. Save the SEED alone into `SEED.txt` (keeping a separate offline administrator original) and re-run `cse-install`.
4. Approve UAC on Windows when prompted to stage the verified `cse-mail.exe` and `CSEEXP02.bin` into `C:\Program Files\CSE-Mail\` and register/start `TUFF-CSE-Mail`.
5. Connect the USB drive you intend to use as your key, if it is not already connected. The Installer selects a single eligible drive automatically; if several are available, select the intended drive. It verifies the setup and safely unmounts the selected drive automatically. Wait for the installation success message. There is no need to unplug and reinsert the drive during installation.

**Never forget this SEED.** It is a 128-bit value shown as eight groups of four hexadecimal characters. The Installer ignores separators and accepts uppercase/lowercase hexadecimal; exactly 32 hexadecimal characters must remain. Do not add explanatory text to SEED.txt. The Installer removes the installation working copy after successful installation. The administrator's separate original must remain safe.

### 4. Add a computer or reinstall

For an existing group, use the administrator's original SEED.txt; do not generate another one. Reinstall with the same original and follow the approved key USB/recovery instructions. Preserve existing keys, recovery information and encrypted files. A SEED alone does not restore a lost endpoint key. There is no SEED recovery or reissue service. Use the same product version for computers that must communicate.

### 5. Everyday use

- **Encode**: encrypt a selected file. Copying or moving its encrypted file does not make it readable.
- **Decode**: authenticate with the key USB and physically remove it when requested. A separate Decode operation requires its own authentication.
- **Export / Send / Receive**: use the approved key USB authentication and an authorized CSE-Mail peer installed with the same SEED and product version. An encrypted file copied outside this path remains encrypted.
- **Resident service (-A)**: after successful key USB authentication, authorized non-interactive server processes can access managed encrypted files transparently, subject to OS permissions. Stop the service to revoke its session.

The actual command lines and supported OS/hardware list will be completed from the accepted release, not guessed from development builds.

### 6. If anything fails

If the ZIP or either executable fails its hash check, stop and obtain the official package again. If CSE-Mail refuses to start, do not bypass the check, change stored verification values, or delete the key USB or encrypted data. Ask your organization's administrator. Keep the original SEED, key USB and required recovery information safe. Reinstall only using the official package and the correct original information.

See [LICENSE.md](LICENSE.md) for the terms of use.

### How installation and communication protect your information

The initial ZIP verification is independent of CSE-Mail. The Installer must then verify both its own executable and CSE-Mail against the two published file hashes. During installation, the approved integrity values are authenticated and sealed. CSE-Mail must refuse startup if the expected and actual measurements disagree, and protected operations must fail closed if integrity or authorization is lost.

The SEED identifies an organization for reproducible installation. The product version also determines a common communication derivation input, which is combined with the group identity. Neither is the endpoint's independently generated true keys. Only matching group installations and matching product versions can complete the initial CSE connection; the protected session and authenticated peer key exchange are separate from ordinary copying of ciphertext files.

Installation and everyday authorization are distinct. The Installer accepts a connected key USB and completes after safe unmount. The current everyday authorization sequence is physical absence, request and fresh insertion, authentication and acquisition, eject wait, then confirmation of physical removal. Independent Decode and Export require their own authorized path; the authenticated resident service may continue its own authorized operations after the USB has been removed.

### Technical background and design objectives

### What is TUFF-CSE-Mail?

TUFF-CSE-Mail is a standalone application for protecting sensitive information on existing operating systems. It brings together a proprietary CSE cryptographic architecture, physically separated key-retrieval information, protected execution, file encryption, and a resident service for transparent access to encrypted files. A mail-processing layer designed to comply with SMTP is also under consideration.

Despite its name, CSE-Mail is not limited to email. Its first practical use case is a confidential information storage server: existing server applications can access protected files using ordinary file I/O, while CSE stores their contents in encrypted form.

CSE-Mail is independent of TUFF-OS. The CSE core developed here is also intended for future integration into the OS-oriented CSE+TRUE project; the two products have different application boundaries and release schedules.

### Why develop CSE?

Advances in AI-assisted mathematics and cryptanalysis have raised concerns about the long-term confidentiality of digital information. The purpose of CSE is not to amplify those concerns, nor to claim that established cryptographic standards have already been broken. It is to provide another way to protect information as computational and analytical capabilities advance.

The design objective is ambitious: **only the legitimate key material should enable recovery of the original information, and brute-force recovery should remain infeasible even with computational resources on a galactic scale.**

Rather than simply increasing key length, CSE combines several defenses:

- A large key-search space and a high computational cost for testing a candidate.
- A secret-key-dependent chain of different cryptographic constructions.
- Physical separation of the information required to retrieve the true keys.
- Key derivation bound to individual storage locations, to contain the consequences of local key exposure.
- Protected execution, so that secret keys are not exposed as ordinary application memory.

The project aims to reduce dependence on the continued security of any one mathematical construction. This is a design objective, not a theorem establishing security against every possible attack.

### Cryptographic architecture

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

The catalog contains 256 algorithm IDs, not 256 independently proven security assumptions. The organization-specific AlgTable and the key-dependent chain serve different purposes. The organization SEED is a 128-bit value represented by 32 hexadecimal characters. It is used to reproduce the organization-specific AlgTable and group identity at installation, not to generate MK, TK or PK. Its 32-byte internal OrganizationSeed representation does not increase its entropy.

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

The current chain-selection design applies a deterministic final shuffle to all eight layers, allowing the required AES and ECC constructions to appear at any position. The earlier reviewed implementation fixed them in the first two positions.

For a generic exhaustive-key-search model, the attacker must evaluate the candidate-dependent chain and associated key derivation instead of simply testing a candidate against one fixed AES operation. More efficient cryptanalytic strategies remain legitimate subjects of analysis.

### Cryptographic strength assessment

An AI-assisted deep-research review, *TUFF-CSE-Mail Cryptographic Strength and Implementation Comprehensive Assessment*, Rev.2 (December 3, 2026), assessed the architecture using the consolidated implementation source and subsequent code-specific corrections.

The revised review withdrew five original P0 improvement demands derived from historical audit records and identified no newly established defects in the current code within its reviewed scope. It also corrected the model of secret-key-dependent chain selection and the physical placement of key-retrieval records. This is not a certification, an independent full-source audit, or evidence that the software contains no defects.

#### Classical exhaustive search

For a uniformly distributed 256-bit key, the nominal candidate space is approximately **1.158 × 10⁷⁷**. A search without replacement would examine approximately **5.790 × 10⁷⁶** candidates on average.

| Complete candidate evaluations per second | Mean exhaustive-search time |
|---:|---:|
| 10¹² | 1.835 × 10⁵⁷ years |
| 10¹⁸ | 1.835 × 10⁵¹ years |
| 10²⁴ | 1.835 × 10⁴⁵ years |

These rates refer to complete candidate evaluations, not processor instructions or AES operations. The Rev.2 model estimates an additional candidate-evaluation workload of approximately 1,000–100,000 times a comparable AES-256 search. This multiplier is a model estimate, not a measured benchmark or a proven lower bound.

The 256-bit candidate-space calculation does not multiply the nominal lengths of MK, TK, PK, AlgTable permutations or the eight derived layer keys into a claimed effective security level.

#### A galactic-scale energy illustration

The review considered an illustrative Landauer-limit model at 300 K, assuming 10⁷ irreversible bit erasures per candidate evaluation and a mean search of 2²⁵⁵ candidates.

| Quantity | Model result |
|---|---:|
| Total energy for the modeled search | 1.662 × 10⁶³ J |
| Equivalent energy output of one Sun | 1.376 × 10²⁹ years |
| Equivalent output of a hypothetical galaxy with 100 billion Sun-like stars | 1.376 × 10¹⁸ years |

The galaxy comparison is an additional conversion of the review's energy estimate, assuming complete collection of the stars' radiation. It corresponds to approximately 100 million times the present age of the universe.

This illustrates the intended scale of brute-force resistance. It is not a universal thermodynamic lower bound for every possible computation: the result depends on the specified temperature, erasure count, attack model and other assumptions, including the treatment of reversible computation.

#### Quantum computation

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

#### ECC without an externally published point

CSE's ECC-class constructions do not use ECC as a conventional public-key encryption or signature scheme. An internally derived scalar and elliptic-curve point are used as secret material for a SHAKE256-based Feistel construction. The reviewed `ecc_material_feistel` implementation uses 16 rounds.

The internal point is not published as a public key. Therefore, the ordinary public-point input to a direct Shor discrete-log attack is not provided by this construction. Even recovery of an internal derived scalar would not automatically establish recovery of the upper-level key material. This is a distinction between the CSE construction and conventional public-key ECC, not a proof that all possible quantum attacks are excluded.

### Physical separation of key-retrieval information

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

### Containing the impact of local key exposure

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

### Protected execution and key lifecycle

CSE-Mail is designed to keep the true keys, the AlgTable and derived key material inside a protected execution boundary rather than exporting them to PHP, mail applications or other ordinary processes.

The existing design includes:

- A 256 KiB logical secret region and A/B bank updates.
- Separately generated data-protection and wrapping keys, with a platform sealing boundary.
- Randomized re-encryption intervals of 180–420 seconds, without changing the original MK/TK/PK values.
- The current integrity design requires SHA-512 and SHA3-512 checks of both distributed executables, CSE-sealed installation verification values and separate protected measurements of loaded immutable code/data. The first ZIP check uses a publicly listed SHA-512 and requires no CSE installation.
- Protected session/generation validation, measurement before protected operations and one-shot authorization.
- Secret zeroization, revocation and fail-closed behavior.

Windows x64 targets non-debug VBS Enclaves. Linux x86_64 strong-isolation designs target non-debug SGX or an appropriate AMD SEV-SNP/SVSM/VMPL0 configuration. These backends require their respective platform capabilities and physical acceptance tests. Memory locking or ordinary process memory is not an automatic substitute for strong isolation.

### File encryption and the resident service (`-A`)

The CLI design includes the following commands. They describe the intended user interface, not a statement that the current development build is ready for production use.

```sh
cse-mail -e report.dat
cse-mail -d report.dat.cse
cse-mail -A
```

`-e` encrypts a file; `-d` explicitly decrypts a file. The resident `-A` service is designed for transparent READ and WRITE operations by authorized non-interactive server processes. The service targets a managed file namespace, not interception of every path throughout the OS. The final OS-specific implementation must satisfy the standalone-executable contract without a separately installed CSE runtime or dependency.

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

### Mail implementation: SMTP-compatible logic under consideration

CSE-Mail is intended to extend confidential data protection to mail workflows. The project is considering an implementation based on SMTP-compliant transport logic, rather than inventing a replacement mail transport protocol.

The contemplated flow includes sender/recipient trust verification, a protected temporary-key delivery mechanism, in-memory decryption where necessary, CSE sealing for delivery, recipient-side processing, receipt signaling and final confirmation of the send operation.

The initial CSE-to-CSE file transfer design requires the same organization SEED and the same product version. Any future cross-organization SMTP workflow is outside this initial release. SMTP transport success and completion of the CSE-Mail security workflow are separate events. SMTP is the transport layer; CSE is responsible for the protected information and its cryptographic lifecycle.

The SMTP integration, key-delivery protocol, message representation, interoperability and delivery confirmation details remain under design. CSE-Mail is not currently presented as a completed SMTP client, server or interoperable mail product. Transport encryption and CSE content protection have distinct responsibilities.

### Future refinement: Ops and cluster operation

The initial release focuses on a standalone protected information server with physical key USB authentication. A later refinement is planned to introduce:

- An Ops module for cluster-wide operation and coordinated key management.
- A local HTTP server for operational control.
- Replacement of the physical USB startup-authentication sequence by the Ops authorization sequence in the appropriate deployment mode.

Node negotiation, identity and capability verification, authorization, revocation, failure handling and the specific HTTP API require their own design. These features do not form part of the initial release acceptance criteria. The existing CSE core and protected execution boundary are intended to remain unchanged.

### Distribution policy and message to users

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

### Basis and release limitations

The technical evaluation above is based on the AI-assisted assessment Rev.2 of December 3, 2026 and the subsequent design refinements. Its numerical models are not measured quantum circuits, formal security proofs or government certification. The current release design includes the 128-bit SEED, version-specific communication derivation, mandatory dual executable hashes and the physical USB authorization sequence. Product-wide implementation, platform acceptance and actual release checksums must be confirmed before official ZIP publication. The user guide will be finalized against the actual accepted binaries.

---

## 日本語

**AI時代の情報を守る。情報を守る権利を、経済力に左右されるものにしない。**

[ライセンス](LICENSE.md) · [English](#english)

### CSE-Mailと本リポジトリについて

CSE-MailはWindows／Linux上で機密ファイルを保護する独立アプリケーションです。鍵取得情報の物理分離、Protected Execution、サーバーからの透過的なファイル利用を一体化します。本リポジトリは正式実行バイナリの公開専用です。前半にユーザーズガイド、後半に開発理念・暗号技術・評価・提供方針を記載します。

### 公開状況

**CSE-Mail 0.1.0 Windows x64 版**（`CSE-Mail-0.1.0-windows-x64.zip`、`cse-mail.exe`: `c1e6d7f` / `cse-install.exe`: `4aca9a1`）および **Linux x86_64 版**（後続修正反映済みの `CSE-Mail-0.1.0-linux-x86_64-4aca9a1.zip`、ならびに既存の `v0.1.0-linux` `CSE-Mail-0.1.0-linux-x86_64.zip` を保全）を本リポジトリで公開しています。対向端末間の実機通信試験（`GA-07` / `GA-09`）、大容量ファイル性能改善、COSM-GPGPU連携は次回以降の工程です。開発ソース・秘密鍵・試験用バイナリは公開しません。

### 1. ダウンロードして確認する

| OS / アーキテクチャ | 製品バージョン | ZIP | SHA-512 |
|---|---|---|---|
| Windows x64 | `0.1.0`（`c1e6d7f` / `4aca9a1`） | [`CSE-Mail-0.1.0-windows-x64.zip`](https://github.com/elementary-particles-Man/CSE-Mail-Release/releases/download/v0.1.0-windows/CSE-Mail-0.1.0-windows-x64.zip)（`3,166,527` bytes） | `fe5ff2c12bfcfccf3a74a60f92caf93f805263662b0975f4f7367b34b0e37a141eca44f86da3062f84ad1cdbebc9abe66d839e95436e90847b9547c242da8436` |
| Linux x86_64（最新修正版） | `0.1.0`（`4aca9a1`） | [`CSE-Mail-0.1.0-linux-x86_64-4aca9a1.zip`](https://github.com/elementary-particles-Man/CSE-Mail-Release/releases/download/v0.1.0-linux-4aca9a1/CSE-Mail-0.1.0-linux-x86_64-4aca9a1.zip)（`2,152,658` bytes） | `4ee8018c7696de453a3499572262dd7dec71bd2ed03378da824934c4d3b8ac6ab3b66deeb2a1d83f8ca482c7269d90fe8e51621bfc35a0adeb2db0307965c17d` |
| Linux x86_64（既存公開版・保全） | `0.1.0`（`v0.1.0-linux`） | [`CSE-Mail-0.1.0-linux-x86_64.zip`](https://github.com/elementary-particles-Man/CSE-Mail-Release/releases/download/v0.1.0-linux/CSE-Mail-0.1.0-linux-x86_64.zip)（`2,197,363` bytes） | `55c8677ed82e8dc21027371a749d22fa39e5241e4217f38b9450caba85cd48ca636e6bfe1e403d0d8a8a357fdcb448fff2f9c763e7ee737cb7ec3a7b96b775fe` |

- **Windows x64 ZIP SHA3-512**: `708f2e84b5995c65ffa56cb00019000e0651530dc679d2a26e6e963165db07bf6a1fe72a4a0b5d90eb4df3ff00b9d9518827823b3448f348bd0663343abc024b`
- **Linux x86_64（`4aca9a1`）ZIP SHA3-512**: `268e6fe6a309ccfc36aa0486fb9bec291d5c524d25508f36c0f3180635e31d913e849a129b5f6488d5cf1a9316131c3ef4aa13aecc4abaac61e2054c15a0dda0`
- **Linux x86_64（`v0.1.0-linux`・既存保全）ZIP SHA3-512**: `fd0eb4910eeed973c770df689429973f669bc179981795a19814d1588dd97a02befa3f0d741ca8841513676f4ab6f1ba274139bf132fcfdeeb0f1d3f061a31a2`

> **Windows固有の実行条件・VBS署名条件・実測状況：** Windows x64 版は VBS 有効な 64bit Windows および WinFsp（管理ボリューム常駐サービス `TUFF-CSE-Mail` 用）が必要です。実行ファイル（`cse-install.exe`、`cse-mail.exe`、内蔵 `tuff_cse_vbs_enclave.dll`）は Microsoft 商用認証局ではなく THP Labs 証明書（`CN=THP Labs VBS Enclave Test 2026-12-06` / サムプリント `56E8EC228F501B926BC9ABF4D49DCC1CC2E299BC`）で署名しています。当該 THP Labs ルート証明書を信頼登録していない Windows 環境では発行元警告や VBS Enclave 読込制限が発生します。確認済みPASS項目：`signtool verify /pa /all /ph /v`（警告0・エラー0）、`SHA512SUMS`/`SHA3-512SUMS`、固定信頼根による正式 `CSEEXP02.bin` 独立照合、WinFsp 1億回READ/WRITEおよび実子プロセス10,000件負荷試験（`8742901`）、Installer単体試験（12/12）、隔離GUI遷移試験。**未成立事項（成立済みとは扱いません）：** 隔離実機プローブにおいて `cse-mail.exe`（`c1e6d7f`）内蔵の VBS Enclave DLL（`2,439,680` bytes、pre-`735485f`）と `cse-install.exe`（`4aca9a1`）内蔵の VBS Enclave DLL（`2,489,232` bytes、post-`735485f`）の差異等により実VBS `provision_sealed_expected_measurement` による128B封印・実鍵USB経由の本番常駐サービス起動は本ペアでは未成立です。

この正式リポジトリからご利用のOSに対応するZIPをダウンロードしてください。**展開・実行する前に、ZIPのSHA-512を上表と目視で照合してください。** CSE-Mail、SEED、鍵USBは不要です。

Windows：PowerShellを開き、ダウンロード先フォルダで次を実行します。

```powershell
Get-FileHash -Algorithm SHA512 -LiteralPath "YOUR-DOWNLOADED-FILE.zip"
```

Linux：ダウンロード先フォルダで端末を開き、次を実行します。

```sh
sha512sum -- "YOUR-DOWNLOADED-FILE.zip"
```

例のファイル名は実際にダウンロードしたZIP名へ変更してください。16進128文字の全桁を見比べます（英字の大文字・小文字は区別しません）。1文字でも違った場合は展開・実行せず、正式ZIPを取り直してください。正式ZIP内には両実行ファイルを独立検算できるSHA512SUMSとSHA3-512SUMSも収録する設計です。Installerが両方を自動検証します。SHA3-512の汎用計算ツールでも検算できますが、CSE-Mail利用のために追加導入する必要はありません。

### 2. インストール前に

正式版の対応OS・ハードウェア、正規の鍵USB、組織のSEEDと必要なRecovery情報を安全に保管できる場所を用意してください。CSE専用の追加ランタイムや鍵生成ソフトは不要です。LICENSE.mdもご確認ください。

### 3. 初めてインストールする

1. 照合済みZIPを作業フォルダに展開します。
2. **Windows（GUI Installer）**：Explorer から `cse-install.exe` をダブルクリックして起動します。`SEED.txt` がない初回導入（情シス・管理者端末）では、CSPRNG生成の128bit SEEDを確認表示したのち、赤色警告画面で先頭2文字・末尾2文字の一致確認を経て `SEED.txt` を作成します（導入後も管理者原本として保持されます）。起動時から `SEED.txt` がある一般利用者導入・再導入では生成画面をスキップし、導入およびSCM常駐サービス稼働確認の成功後に作業コピーを上書き削除します。
3. **Linux（CLI Installer）**：`SEED.txt` がない状態で `cse-install` を起動すると生成SEEDを表示して終了します。SEEDのみを `SEED.txt` に保存し（管理者原本を別途保管）、再度 `cse-install` を実行します。
4. Windows では UAC 昇格を許可し、検証済み `cse-mail.exe` と `CSEEXP02.bin` の `C:\Program Files\CSE-Mail\` への配備／更新および `TUFF-CSE-Mail` 常駐サービスの登録・起動を完了させます。
5. 鍵にするUSBメモリを接続してください。接続済みならそのままで構いません。候補が1台なら自動選択し、複数ある場合は鍵にするUSBを選んでください。導入内容の検証と安全な取り外し処理は自動で行われます。導入途中の抜き差しは不要です。正常完了の案内を確認してください。

**このSEEDを絶対に忘れないでください。** 128bit、16進4文字×8群で表示されます。区切り文字や大文字・小文字は気にしなくて構いません。16進文字は合計32文字です。SEED.txtに説明文は書かないでください。正常導入後、作業用SEED.txtは無効化されます。管理者保管の別原本は残してください。

### 4. 端末追加・再インストール

既存グループでは、情シス等の管理者が保管する原本SEED.txtを使用してください。新しいSEEDを生成しないでください。同じ原本と既定の鍵USB・Recovery手順で再導入します。既存鍵、Recovery情報、暗号化ファイルを保全してください。SEEDだけで失われた端末固有鍵を復元することはできません。SEEDの復元・再発行サービスはありません。通信する端末は同じ製品バージョンを使用してください。

### 5. 日常の使い方

- **Encode（暗号化）**：指定したファイルを暗号化します。暗号化されたファイルをコピー・移動しただけでは読めるようになりません。
- **Decode（復号）**：鍵USBを使って認証し、案内に従って物理的に抜去してください。独立したDecode操作にはその都度の認証が必要です。
- **Export／送受信**：正規鍵USB認証と、同じSEED・同じ製品バージョンで導入した許可済み相手CSE-Mailを使用します。通常のコピーでは暗号化状態のままです。
- **常駐サービス（-A）**：起動時の鍵USB認証後、OSで許可された非対話型サーバプロセスが管理対象ファイルを透過利用できます。停止すると認証sessionは失効します。

具体的なコマンド例・対応OS/ハードウェアは正式受入を通過した版の実操作に合わせて記載します。開発途中のコマンドを正式仕様として掲載しません。

### 6. 異常が起きた場合

ZIPや実行ファイルの照合に失敗したら作業を中止し、正式配布物を取り直してください。CSE-Mailが起動を拒否した場合は照合を迂回したり、期待値、鍵USB、暗号化データを削除したりせず、組織の管理者にご相談ください。原本SEED、鍵USB、必要なRecovery情報を保全し、正規情報と正式配布物だけで再導入してください。

利用条件は[LICENSE.md](LICENSE.md)をご確認ください。

### 導入と通信で情報を守る仕組み

初回のZIP確認にCSE-Mailは不要です。その後、Installerは自身とCSE-Mailの両実行ファイルを公開された二種類のハッシュ値で必ず照合します。導入時には承認済みの確認値を認証・封緘し、CSE-Mail起動時の期待値と実測値の不一致は起動拒否、稼働中の完全性や認可の喪失は保護処理の拒否につなげます。

SEEDは組織を識別し再導入時の組織情報を再現するためのものです。製品バージョンから決定論生成される共通通信材料を組織識別情報と組み合わせますが、端末固有の真鍵とは別系統です。初回のCSE間接続は同一SEED・同一製品バージョンに限られ、Protected内の接続鍵合意と正規相手鍵束交換を経ます。暗号文を単にコピーすることとは異なります。

導入と日常の鍵認証は別の手順です。Installerは接続済みの鍵USBを利用でき、安全なアンマウントで導入を完了します。現行の日常運用は物理未挿入確認、差し込み要求と新規挿入、照合と必要情報取得、イジェクト待ち、物理抜去確認の順序で認証します。独立DecodeとExportはそれぞれ正規認証を必要とし、認証済み常駐サービスは抜去後も認可された範囲で処理を継続できます。

### 技術的背景と設計目標

### そもそもTUFF-CSE-Mailとは

TUFF-CSE-Mailは、既存OS上で機密情報を保護する独立アプリケーションです。独自のCSE暗号アーキテクチャ、鍵取得情報の物理分離、保護実行、ファイル暗号化、暗号化ファイルを透過的に読み書きする常駐サービスを一体化します。さらに、メール実装としてSMTPに準拠する処理ロジックを検討しています。

Mailという名称ですが、用途を電子メールだけに限定するものではありません。初回リリースの実用用途は、機密情報保存サーバです。既存のサーバーアプリケーションは通常のファイルI/Oを使用しながら、CSE管理下の機密情報を暗号化された状態でストレージへ保存できるようにします。

CSE-MailはTUFF-OSの完成に依存しません。本製品で開発したCSE暗号中核は、将来OS組み込み用CSE+TRUEへの導入も予定しています。両者の用途・実行境界・リリース工程は独立しています。

### なぜCSEを開発するのか

AIによる数学・暗号解析の進展に伴い、既存暗号の将来的な安全性に対する不安が広がっています。CSEは不安を煽るためのものでも、既存暗号が既に破られたと主張するものでもありません。計算能力や解析能力が発展し続ける時代に、情報を守る新たな選択肢を提供するための開発です。

設計目標は、**正規の鍵素材を持つ者だけが原文を復元でき、銀河級の計算資源を投入しても、総当たりによる解読が成立しない暗号**を実現することです。

単に鍵長を増やすのではなく、複数の防御を組み合わせます。

- 巨大な鍵探索空間と、鍵候補一つを検証するための大きな計算負荷。
- 秘密鍵によって変化する異種暗号演算のChain。
- 真鍵取得に必要な情報の物理分離。
- データ位置に結合した鍵導出による、局所鍵漏洩時の被害局所化。
- 真鍵を通常アプリケーションメモリに公開しないProtected Execution。

特定の数学的困難性が未来永劫維持されることだけに依存しない設計を目指します。これは設計目標であり、あらゆる攻撃に対する絶対的な復号不能性が数学的に証明済みという宣言ではありません。

### CSEの暗号アーキテクチャ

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

256方式とは256個の暗号方式IDであり、独立した安全性証明が256個存在するという意味ではありません。組織固有AlgTableと秘密鍵依存Chainは、別々の役割を持ちます。Organization SEEDは128bitの値を16進32桁で表したものです。インストール時に組織固有のAlgTableとGroupIDを再現するために使用し、MK/TK/PKの生成には使用しません。内部のOrganizationSeedを32Bに変換しても、SEED自体のエントロピーが256bitになるわけではありません。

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

### 暗号強度・耐解読性の評価

AIを活用したDeep Researchによる「TUFF-CSE-Mail暗号強度・実装包括評価」リファイン版Rev.2（2026年12月3日）では、統合実装ソースとその後の実コードに基づく訂正情報を用いて、CSEの暗号アーキテクチャを評価しています。

Rev.2では、旧監査記録に由来する初版のP0改善要求5件が撤回され、レビュー範囲で現行コードから立証された新規不具合は0件と整理されました。また、秘密鍵依存Chainの評価と鍵取得レコードの物理配置が訂正されました。これは認証機関による認定、独立した全ソース監査、または不具合不存在の保証ではありません。

#### 古典計算機による鍵探索

一様な256bit鍵の名目上の候補数は、**約1.158 × 10⁷⁷**です。重複しない総当たり探索の平均候補数は、約5.790 × 10⁷⁶となります。

| 毎秒の完全な鍵候補検証数 | 平均探索年数 |
|---:|---:|
| 10¹²（1兆） | 1.835 × 10⁵⁷年 |
| 10¹⁸（100京） | 1.835 × 10⁵¹年 |
| 10²⁴ | 1.835 × 10⁴⁵年 |

毎秒の検証数とは、CPU命令数やAES演算数ではなく、鍵候補一つの完全な検証回数です。

Rev.2のモデル試算では、CSEの鍵候補検証負荷は比較対象となるAES-256探索に対して約1,000～100,000倍と見積もられています。これは実測ベンチマークや証明済みの計算量下界ではなく、演算構造に基づくモデル上の評価です。

MK/TK/PKの名目鍵長、AlgTableの順列数、8層の派生鍵長を単純に乗算して、実効安全性を水増しすることはしません。

#### 銀河級計算資源との比較

Rev.2ではLandauer限界を利用し、温度300K、鍵候補検証1回につき10⁷bitの不可逆情報消去、平均2²⁵⁵候補の探索を仮定したエネルギー試算を行っています。

| 比較対象 | 試算結果 |
|---|---:|
| 想定モデルの総探索エネルギー | 1.662 × 10⁶³ J |
| 太陽1個の総放射エネルギー換算 | 1.376 × 10²⁹年分 |
| 太陽相当の恒星1,000億個を持つ仮想銀河の総放射エネルギー換算 | 1.376 × 10¹⁸年分 |

銀河換算は、DRのエネルギー試算に、恒星の放射エネルギーを100%利用できると仮定して追加した比較です。現在の宇宙年齢の約1億倍に相当します。

総当たり耐性の設計目標がどのような規模にあるかを示すための比較であり、あらゆる計算方式に共通する絶対的な熱力学的下限ではありません。温度、不可逆情報消去量、攻撃モデル、可逆計算の扱い等の仮定に依存します。

#### 量子計算機に対する評価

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

#### ECCを使用しながら公開Pointを作らない

CSEのECC系Constructionは、通常のECC公開鍵暗号や電子署名とは用途が異なります。内部で派生したScalarと楕円曲線Pointを、SHAKE256を用いたFeistel構造の秘密素材として利用します。レビュー対象の`ecc_material_feistel`実装は16 Round構成です。

内部Pointは公開鍵として外部へ提示しません。従って、通常の公開Pointに対するShor離散対数攻撃の直接入力を、このConstructionは提供しません。仮に内部派生Scalarを取得できたとしても、それだけで上位鍵の取得が成立するわけではありません。

これはCSEと一般的な公開鍵ECCとの構造上の相違であり、あらゆる量子攻撃の不存在を証明したものではありません。

### 鍵取得情報の物理分離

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

### 局所鍵漏洩時の被害局所化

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

### Protected Executionと秘密情報管理

CSE-Mailでは真鍵、AlgTable、派生鍵をProtected実行境界内に保持する設計としています。PHPやメールアプリケーション、その他の通常プロセスへ真鍵を返しません。

既存設計には次の防御があります。

- 256KiBの論理秘密領域とA/B Bank更新。
- 独立した格納用暗号鍵・ラップ鍵とプラットフォーム封印境界。
- 180～420秒のランダム周期での再暗号化。真鍵MK/TK/PKそのものは変更しない。
- 現行完全性設計では配布する両実行ファイルのSHA-512・SHA3-512照合、導入時の確認値のCSE封緘、ロード済み不変領域の独立したProtected測定を必須とします。最初のZIP確認は公開SHA-512で行うため、CSEの事前導入は不要です。
- Protected Session／Generationの照合、保護処理直前の測定、one-shot Permit。
- 秘密消去、認可失効、FailClosed。

Windows x64では非デバッグVBS Enclave、Linux x86_64の強隔離構成では非デバッグSGXまたは適切なAMD SEV-SNP/SVSM/VMPL0を対象とします。それぞれ対応環境と実機受入試験が必要です。メモリロックや通常プロセスメモリを、強隔離の無条件の代替にはしません。

### ファイル暗号化と-A常駐透過I/O

CLIの設計上の操作は以下です。現時点の開発ビルドが本番利用可能であるとの宣言ではありません。

```sh
cse-mail -e report.dat
cse-mail -d report.dat.cse
cse-mail -A
```

`-e`はファイル暗号化、`-d`は明示的な復号です。`-A`は、認可された非対話ログインのサーバープロセスに対して、READ／WRITEを透過的に処理する常駐サービスです。管理対象名前空間を使用し、OS全域の任意パスを捕捉する方式とは区別します。OS別の最終実装は、追加のCSE専用ランタイムや別途依存ソフトを要求しない単体実行契約を満たす必要があります。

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

### Mail実装：SMTP準拠の処理ロジックを検討中

CSE-Mailは機密情報保存の仕組みを、将来メール送受信の処理にも展開する構想です。独自のメール配送プロトコルを新設するのではなく、SMTP準拠の配送ロジックを使用する実装を検討しています。

想定する処理には、送受信者の信頼リスト照合、仮鍵配送の保護、必要な場合のオンメモリ復号、配送用CSE封緘、受信処理、受領シグナル、送信済み確定を含みます。

初回のCSE間ファイル送受信は同一Organization SEED・同一製品バージョンが必須です。将来の組織間SMTP処理は初回リリース範囲とは区別します。SMTP配送の成功と、CSE-Mailとしての送信完了は区別します。SMTPは配送層、CSEは情報そのものの保護と暗号ライフサイクルを担当します。

SMTP統合、仮鍵配送の具体方式、メッセージ表現、相互運用性、配送完了の確認方式は現在検討中です。完成したSMTPクライアント・サーバー・メール製品として公開済みという意味ではありません。通信路暗号化とCSEによる内容保護は別々の責務を持ちます。

### 次回リファイン：Ops・クラスタ運用

初回リリースは、物理鍵USB認証を使用する独立型機密情報保存サーバの完成を優先します。その次のリファインでは以下を構想しています。

- クラスタとしてのOpsモジュールと包括的な鍵運用管理。
- 運用制御用のローカルHTTPサーバ。
- 対象運用モードで、物理鍵USBの起動認証シーケンスをOpsモジュールの認証・認可シーケンスへ置換。

ノード間ネゴシエーション、identity・能力確認、認可・失効、障害時の取り扱い、HTTP API等は独立した詳細設計を必要とします。これらは初回リリースの受入条件に含めません。既存のCSE暗号中核とProtected Executionを継承する構想です。

### 無償提供方針と皆様へ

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

### 評価の根拠と正式公開までの状態

上記技術評価は2026年12月3日のAI活用評価Rev.2とその後の設計リファインに基づきます。数値モデルは量子回路の実測、形式的安全性証明、政府認定を意味しません。現行設計はSEED128、製品バージョン別通信鍵導出、実行ファイルの二重ハッシュ必須照合、鍵USB物理認証を含みます。製品全体の実装・対象OS実機受入・正式ZIPの実測ハッシュ値確定後に公開し、ユーザーズガイドを実操作に合わせて最終化します。

---

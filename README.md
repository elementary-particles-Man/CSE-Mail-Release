# CSE-Mail — Official Binary Releases

## English

**Protecting information in the age of AI — without making the right to privacy a luxury.**

### Release status

No production ZIP has been published yet. This repository is reserved for official CSE-Mail binary releases, this README and the license. Development source and test binaries are not distributed here. Do not use an unverified development build for important data. The instructions below describe the planned official release; they are not an announcement of current feature availability.

### 1. Download and verify

The following table will contain the **exact file name and SHA-512 checksum of each official ZIP** when that release is approved. A checksum is a digital fingerprint of a file.

| OS / architecture | Product version | ZIP | SHA-512 |
|---|---|---|---|
| Windows x64 | Not released | — | — |
| Linux x86_64 | Not released | — | — |

Download the ZIP for your OS from this official repository. **Before opening or running anything, compare its SHA-512 with the corresponding value above.** CSE-Mail, a SEED and a key USB are not needed for this check.

Windows: open PowerShell, change to the download folder and run:

```powershell
Get-FileHash -Algorithm SHA512 -LiteralPath "YOUR-DOWNLOADED-FILE.zip"
```

Linux: open a terminal in the download folder and run:

```sh
sha512sum -- "YOUR-DOWNLOADED-FILE.zip"
```

Replace the example file name with the actual ZIP name. Compare all 128 hexadecimal characters (letter case does not matter). If any character differs, do not extract or run the ZIP. Download the official file again. The ZIP also includes SHA512SUMS and SHA3-512SUMS for independent verification of both executables; the Installer checks both automatically. A generic SHA3-512 tool can check the second list; you do not have to install such a tool to use CSE-Mail.

### 2. Before installation

Prepare an OS and hardware supported by the official release, an approved key USB, and a safe place to retain your organization's SEED and the required recovery information. No additional CSE-specific runtime or key-generation program is required. Read LICENSE.md.

### 3. Install for the first time

1. Extract the verified ZIP into a working folder.
2. If you are creating a new organization/group, start the Installer with no SEED.txt. It displays a randomly generated SEED and exits without installing.
3. Save the displayed SEED alone into SEED.txt in the installation working folder. Keep a separate original in a secure location under the organization's administrator's control.
4. Start the Installer again. Compare the displayed SEED with the original and explicitly approve it only when identical.
5. Follow the key USB instructions: start with the USB disconnected, insert it when asked, allow authentication and setup, eject it when asked, then physically remove it. Wait for successful completion before using CSE-Mail.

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

Official binaries are free to use under LICENSE.md, including commercial use. The source is not publicly licensed. The license governs use; no government approval is claimed.

---

## 日本語

**AI時代の情報を守る。情報を守る権利を、経済力に左右されるものにしない。**

### 公開状況

現時点では正式版ZIPは未公開です。本リポジトリは正式実行バイナリ、README、ライセンスの公開専用です。開発ソースや試験用バイナリは公開しません。未検証の開発版を重要データに使用しないでください。以下は正式版に向けた操作案内であり、現在の機能提供を宣言するものではありません。

### 1. ダウンロードして確認する

正式公開時に、以下へ**各ZIPの正確なファイル名とSHA-512**を掲載します。SHA-512はファイルの指紋に相当する確認値です。

| OS / アーキテクチャ | 製品バージョン | ZIP | SHA-512 |
|---|---|---|---|
| Windows x64 | 未公開 | — | — |
| Linux x86_64 | 未公開 | — | — |

この正式リポジトリからご利用のOSに対応するZIPをダウンロードしてください。**展開・実行する前に、ZIPのSHA-512を上表と目視で照合してください。** CSE-Mail、SEED、鍵USBは不要です。

Windows：PowerShellを開き、ダウンロード先フォルダで次を実行します。

```powershell
Get-FileHash -Algorithm SHA512 -LiteralPath "YOUR-DOWNLOADED-FILE.zip"
```

Linux：ダウンロード先フォルダで端末を開き、次を実行します。

```sh
sha512sum -- "YOUR-DOWNLOADED-FILE.zip"
```

例のファイル名は実際にダウンロードしたZIP名へ変更してください。16進128文字の全桁を見比べます（英字の大文字・小文字は区別しません）。1文字でも違った場合は展開・実行せず、正式ZIPを取り直してください。ZIP内には両実行ファイルを独立検算できるSHA512SUMSとSHA3-512SUMSもあります。Installerが両方を自動検証します。SHA3-512の汎用計算ツールでも検算できますが、CSE-Mail利用のために追加導入する必要はありません。

### 2. インストール前に

正式版の対応OS・ハードウェア、正規の鍵USB、組織のSEEDと必要なRecovery情報を安全に保管できる場所を用意してください。CSE専用の追加ランタイムや鍵生成ソフトは不要です。LICENSE.mdもご確認ください。

### 3. 初めてインストールする

1. 照合済みZIPを作業フォルダに展開します。
2. 新しい組織・グループを作る場合は、SEED.txtがない状態でInstallerを一度起動します。ランダムなSEEDが表示され、インストールせず終了します。
3. 表示されたSEEDだけを作業フォルダのSEED.txtにそのまま保存します。組織管理者が安全に保管する別の原本も必ず用意してください。
4. Installerをもう一度起動します。表示されたSEEDを原本と照合し、正しい場合だけ明示承認してください。
5. 鍵USBの案内に従います。未挿入から開始し、要求後に挿入、照合・必要情報取得、イジェクト要求、物理抜去確認の順です。正常完了を確認してからCSE-Mailを使います。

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

正式実行バイナリはLICENSE.mdに従い商用を含め無償で利用できます。独自ソースは一般公開されません。利用条件はライセンスに従います。政府による認定・保証が成立したとの表示は行いません。

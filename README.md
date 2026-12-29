# kanata NTWEWY mod loader

[English](#english) · [日本語](#japanese)

<a id="english"></a>

## English

An unofficial Windows mod loader and manager for *NEO: The World Ends with You*.

kanata makes mods easier to use and gives mod creators a way to distribute their work as signed, encrypted `.kanataN` packages.

### 1. Why we built kanata

We love *NEO: The World Ends with You* and want to see more community creations for the game.

kanata brings mod importing, installation, updates, and library management into one place, reducing the need to replace files by hand. It also provides signing and encryption tools to help protect creators' work against unauthorized extraction, tampering, and distribution under someone else's name.

The loader verifies each `.kanataN` package's signature, decrypts its contents, and loads the mod. Encryption offers a layer of protection, but it cannot make content on a player's computer impossible to reverse engineer. It does not replace permission from the creator.

### 2. How to use kanata

#### Installation and setup

1. Download the latest installer from this repository's **Releases** page, or download the portable version and extract the entire archive.
2. After installation, launch **kanata NTWEWY mod loader** from the desktop shortcut. For the portable version, run `kanata_NTWEWY_mod_loader.exe`.
3. Click **Browse** next to **Game directory** and select the game's executable, `NEO The World Ends with You.exe`.

You will need a legally obtained copy of the Windows PC version of the game. Check the notes for the release you download for compatibility details.

#### Importing and applying mods

1. Obtain a `.kanataN` file from the mod's creator and read the accompanying instructions.
2. Click **Import** to add the package to your mod library.
3. Close the game, right-click the mod you want to use, and choose **Apply**.
4. Once the mod has been applied, click **Launch Game** or start the game as you normally would.

**A fresh installation starts with an empty mod library. No game mods are included. Importing a mod only adds it to the library; you must apply it separately.**

#### Updating and removing mods

| Action | What it does |
| --- | --- |
| **Apply** | Applies the selected mod to the game. Launch the game afterward to load it. |
| **Cancel application** | Removes the mod from the game while keeping its copy in your library. Close the game before using this option. |
| **Refresh** | Replace the package at its original import path with the creator's updated version, then right-click the mod and choose **Refresh**. The loader checks that the Mod ID matches, updates the library copy, and reapplies the mod. Close the game first. |
| **Delete** | Deletes the mod from your library. If the mod is currently applied, the loader must successfully remove it from the game before deleting the library copy. |

Keep the package at its original import path so you can use **Refresh** for future updates. Selecting multiple mods is supported only for deletion; applying, cancelling application, and refreshing are single-mod operations.

#### Packaging mods for creators

1. Open **Package Mod** and select the folder containing your mod's files.
2. Enter a name, author, and description. You can also add a cover image.
3. Click **Package .kanataN** to save a signed, encrypted package for distribution.
4. Share the resulting `.kanataN` file with players, who can import and apply it in kanata.

The packager supports native x64 mod DLLs that implement the loader's interface, as well as game resource files. Native DLLs must export `NTWEWY_ModTick`. Packaging a mod does not automatically import or apply it.

The first time you create a package, kanata generates a persistent creator signing key and prompts you to save it. Later packages use the same creator identity. **Back up your private key and keep it secret. Anyone who has it can impersonate you as a creator.** Never upload private keys, encryption keys, or local creator identity files to GitHub or include them with a mod.

After reinstalling kanata or moving to another computer, click **Restore signing key** on the packaging page and paste your previously saved RSA-2048 private key in complete `RSAKeyValue` XML format. Once validated, the key will be used for future packages, preserving your creator identity. Restoring a key replaces the local identity used for future packaging; existing mods are not rewritten. Public keys, malformed keys, and damaged keys are rejected.

### 3. Credits and acknowledgements

Thank you to everyone who has helped bring this project to life and make it better:

- **sawamikanata**
- **everscape**
- **The development and publishing teams behind *NEO: The World Ends with You*** — thank you for creating the game and its distinctive world.
- **The creators and players who make mods, test builds, report issues, and share their work with the community** — thank you for your time, creativity, and support.

The game, its characters, music, artwork, and other original assets belong to their respective rights holders. Original content created for community mods belongs to its creators. Please preserve creator credits and follow their licensing and permission requirements.

This is an unofficial community tool. It is not affiliated with or officially authorized by the game's developers or publisher.

### 4. Prohibited uses

- **Plagiarism and impersonation:** Do not remove or alter creator credits, claim someone else's work as your own, or forge creator identities or signatures.
- **Unauthorized circumvention or extraction:** Do not bypass protection mechanisms to decrypt, extract, or publicly share another creator's protected mod content without permission.
- **Unauthorized redistribution, repackaging, or resale:** Follow the applicable creator's distribution and permission requirements when sharing this tool or anyone else's mods.
- **Sharing private keys or identity files:** Do not publish, sell, or misuse another person's private signing keys, encryption keys, or local creator identity data.
- **Malicious use:** Do not use this tool or mods to distribute malicious code, steal data, damage users' files, or otherwise harm users.
- **Misrepresenting the project as official or distributing pirated content:** Do not present this project as an official game product or use it to distribute pirated games, cracks, or original game assets without authorization.

Each mod's creator determines how their work may be used, modified, and shared. This README does not grant permission to redistribute original game assets or third-party mods.

---

<a id="japanese"></a>

## 日本語

『新すばらしきこのせかい』向けの、Windows用非公式Modローダー・管理ツールです。

プレイヤーが手軽にModを利用でき、制作者が自分の作品を署名・暗号化済みの `.kanataN` 形式で配布できる環境を目指しています。

### 1. 開発のきっかけ

私たちは『新すばらしきこのせかい』が大好きです。このゲームで、コミュニティの皆さんによる作品がもっと生まれてほしいと考えています。

kanataは、Modのインポート・適用・更新・管理をひとつのアプリにまとめ、手作業でファイルを差し替える手間を減らすために開発しました。また、制作者向けに署名と暗号化の機能を用意し、作品の無断抽出や改変、作者を偽った配布のリスクを抑えることで、創作に込められた時間と労力を尊重したいと考えています。

`.kanataN` パッケージは、ローダーが署名を検証し、復号して読み込みます。暗号化は保護のための手段ですが、利用者のPC上にあるコンテンツのリバースエンジニアリングを完全に防ぐものではありません。また、暗号化の有無にかかわらず、作品の利用には作者の許諾が必要です。

### 2. 使い方

#### インストールと初期設定

1. このリポジトリの **Releases** ページから最新のインストーラーをダウンロードしてください。ポータブル版を使う場合は、ZIPファイルをすべて展開してください。
2. インストール後、デスクトップのショートカットから **kanata NTWEWY mod loader** を起動します。ポータブル版では `kanata_NTWEWY_mod_loader.exe` を実行してください。
3. **ゲームフォルダー** の **参照** をクリックし、ゲームの実行ファイル `NEO The World Ends with You.exe` を選択します。

正規に入手したWindows PC版のゲーム本体を別途ご用意ください。対応環境や互換性については、ご利用のバージョンのリリース案内をご確認ください。

#### Modのインポートと適用

1. Modの作者から `.kanataN` ファイルを入手し、付属の説明をお読みください。
2. **インポート** をクリックして、Modをライブラリに追加します。
3. ゲームを終了し、使いたいModを右クリックして **適用** を選択します。
4. 適用が完了したら、**ゲームを起動** をクリックするか、普段どおりの方法でゲームを起動してください。

**新規インストール時のModライブラリは空です。ゲーム用Modは同梱されていません。インポートしただけではライブラリへの追加にとどまり、ゲームには適用されません。**

#### Modの更新と削除

| 操作 | 内容 |
| --- | --- |
| **適用** | 選択したModをゲームに適用します。その後ゲームを起動すると、Modが読み込まれます。 |
| **適用を解除** | ゲームへの適用を解除し、ライブラリ内のコピーは残します。操作前にゲームを終了してください。 |
| **更新** | 最初にインポートした場所のファイルを作者が配布する新版に置き換え、Modを右クリックして **更新** を選択します。ローダーがMod IDの一致を確認し、ライブラリ内のコピーを更新して再適用します。操作前にゲームを終了してください。 |
| **削除** | Modをライブラリから削除します。適用中の場合は、ゲームへの適用が正常に解除されてから、ライブラリ内のコピーが削除されます。 |

今後の更新に使うため、インポート元のファイルは同じ場所に保管してください。複数選択で行えるのは削除のみです。適用・適用の解除・更新は、Modを1件ずつ選択して行ってください。

#### 制作者向け：Modのパッケージ作成

1. **Modパッケージ** ページを開き、自作Modのファイルが入ったフォルダーを選択します。
2. 名前・作者・説明を入力します。必要に応じてカバー画像も設定できます。
3. **.kanataNをパッケージ** をクリックし、署名・暗号化済みの配布用ファイルを保存します。
4. 生成された `.kanataN` ファイルをプレイヤーに配布してください。プレイヤーはkanataでインポートし、適用できます。

パッケージ作成機能は、ローダーのインターフェースに対応したネイティブx64 Mod DLLと、ゲームのリソースファイルに対応しています。ネイティブDLLには `NTWEWY_ModTick` のエクスポートが必要です。パッケージを作成しても、Modのインポートや適用は自動では行われません。

初回のパッケージ作成時に、以後も使い続ける制作者の署名鍵が生成され、保存を促す案内が表示されます。2回目以降も同じ制作者IDを使用します。**秘密鍵は必ずバックアップし、他人に知られないよう大切に保管してください。秘密鍵を入手した人は、あなたの制作者IDになりすまして署名できます。** 秘密鍵・暗号鍵・ローカルの制作者IDファイルをGitHubにアップロードしたり、Modに同梱したりしないでください。

再インストールや別のPCへの移行後は、パッケージ作成ページの **署名鍵を復元** をクリックし、以前保存したRSA-2048秘密鍵を完全な `RSAKeyValue` XML形式で貼り付けてください。検証に成功すると、以後のパッケージ作成でも元の制作者IDを引き続き使用できます。復元すると、このPCで今後のパッケージ作成に使う署名IDが置き換わります。既存のModは書き換えられません。公開鍵や、形式が正しくない鍵、破損した鍵は使用できません。

### 3. クレジット・謝辞

このプロジェクトの誕生と、その後の改善に関わってくださったすべての皆さまに感謝します。

- **sawamikanata**
- **everscape**
- **『新すばらしきこのせかい』の開発・販売に携わった皆さま** — この作品と、唯一無二の世界を生み出してくださり、ありがとうございます。
- **Modの制作・テスト・不具合報告・コミュニティでの共有に参加してくださる制作者とプレイヤーの皆さま** — 皆さまの時間、アイデア、そしてご支援に感謝します。

ゲーム本体、キャラクター、音楽、美術、その他の原作素材に関する権利は、それぞれの権利者に帰属します。コミュニティModのオリジナルコンテンツに関する権利は、各制作者に帰属します。作者のクレジットを保持し、各作品のライセンスや利用条件をお守りください。

本プロジェクトはコミュニティによる非公式ツールです。ゲームの開発元・販売元とは関係がなく、公式の許諾を受けたものではありません。

### 4. 禁止事項

- **盗用・作者の詐称：** 作者のクレジットを削除・改変すること、他人の作品を自作と偽ること、制作者IDや署名を偽造することを禁止します。
- **無断での保護回避・抽出：** 保護機構を回避し、他の制作者が保護しているModの内容を、許可なく復号・抽出・公開することを禁止します。
- **無断転載・再パッケージ化・有償転売：** 本ツールや他の制作者のModを共有する際は、それぞれの作者が定める配布条件・許諾条件をお守りください。
- **秘密鍵・IDファイルの流出や不正利用：** 他人の署名用秘密鍵、暗号鍵、ローカルの制作者IDデータを公開・販売・不正利用することを禁止します。
- **悪意ある利用：** 本ツールやModを使ったマルウェアの配布、データの窃取、利用者のファイルの破壊、その他利用者に被害を与える行為を禁止します。
- **公式製品を装う行為・海賊版の配布：** 本プロジェクトをゲームの公式製品と称することや、本プロジェクトを利用して海賊版ゲーム、クラック、許諾のない原作素材を配布することを禁止します。

各Modの利用・改変・再配布の範囲は、それぞれの作者が定める条件に従ってください。このREADMEは、原作素材や第三者のModの再配布を許可するものではありません。

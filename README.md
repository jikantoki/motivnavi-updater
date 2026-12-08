# Motivnavi Updater

Motivnavi OS にプリインストールされたアプリを、GUI でアップデートするツールです。

製作: **エノキ電気 ENOKI ELECTRONICS** — https://enoki.xyz

## できること

- アップデートがあるかを確認（`git fetch` → 未適用のコミット数を表示）
- **現在入っているコミットの日時** と **リモートの最新コミットの日時** を並べて比較（「◯日新しい」も表示）
- 「変更内容」ボタンで、未適用のコミット一覧（日時・ハッシュ・メッセージ・作者）を表示
- **すべてアップデート**（アップデートがあるものだけ）と、アプリごとの **個別アップデート**
- `git pull` は `sudo` で実行。パスワードが必要なときだけ GUI のパスワードダイアログを表示
- アップデート後の後処理を自動実行
  - `/motivnavi/mediablue` … `scripts/build-deb.sh` で .deb をビルド → `apt install ./dist/mediablue.deb`
  - `/motivnavi/linuxauto` … `build-deb.sh` で .deb をビルド → `apt install ./dist/linux-auto.deb`
  - `/motivnavi/motivnavi-welcome`（Welcome to Motivnavi）… `build-deb.sh` → `apt install ./dist/motivnavi.deb`
  - `/motivnavi/motivnavi-screentweaks`（Motivnavi Screentweaks）… `build-deb.sh` → `apt install ./dist/motivnavi-screentweaks.deb`
  - `/motivnavi/fcitx5-osk-ja`（Fcitx 5 Osk JA）… `./install.sh --install`（ビルドからインストールまで）
  - `/motivnavi/castify`（Castify）… `build.sh` で .deb をビルド → `apt install ./dist/castify.deb`
  - `/motivnavi/surface-driver-installer`（Surface Driver Installer）… `build.sh` で .deb をビルド → `apt install ./dist/surface-driver-installer.deb`
  - `/motivnavi/motivnavi-cast`（Motivnavi Cast）… `build.sh` で .deb をビルド → `apt install ./dist/motivnavi-cast.deb`
  - `/motivnavi/linux-radar`（Linux Radar）… `build.sh` で .deb をビルド → `apt install ./dist/linux-radar.deb`
  - `/motivnavi/motivnavi-chromium-settings`（Motivnavi Chromium Settings）… `chromium-defaults-setup.sh` で Chromium の初期設定（日本語・Google 検索・ブックマーク）を適用
  - `/motivnavi/kde6-touch-start`（KDE6 Touch Start）… `build-deb.sh` で .deb をビルド → `apt install ./dist/kde6-touch-start.deb`（反映はログインし直した後）
  - `/motivnavi/updater` … このアップデーター自身。最新の .deb をビルドしてインストールし、新しい版で再起動
- `/motivnavi` にまだ無いアプリは「未インストール」と表示され、**インストール** ボタンで
  GitHub のリポジトリから `git clone` → インストール処理 まで行えます（「すべてアップデート」でもまとめてインストール）
- 実行ログを画面下部に表示（アップデート時は自動で開きます）
- タッチ操作しやすい大きめのボタン

## インストール

### /motivnavi/updater に置いて入れる（おすすめ・自己アップデート対応）

このリポジトリを `/motivnavi/updater` に clone し、そこから .deb をビルドしてインストールします。
以後はアプリの「Motivnavi Updater」カードの **アップデート** ボタン 1 回で、
`git pull` → 最新 .deb のビルド → インストール → 再起動 まで自動で行います。

```bash
sudo git clone <このリポジトリのURL> /motivnavi/updater
cd /motivnavi/updater
sudo bash build-deb.sh --install
```

### .deb パッケージを作って入れる

```bash
./build-deb.sh
sudo apt install ./dist/motivnavi-updater_1.0.0_all.deb
```

### スクリプトで入れる

```bash
sudo ./install.sh
```

`build-deb.sh` の版番号は「`APP_VERSION` + git のコミット日時とハッシュ」
（例: `1.0.0+git20261123174200.abc1234`）になるので、git pull するたびに apt で正しく上書き更新されます。
`--install` を付けると一時フォルダでビルドしてそのままインストールします（リポジトリ内に dist/ は作りません）。

アンインストールは `sudo ./uninstall.sh`（設定も消す場合は `--purge`）、
.deb の場合は `sudo apt remove motivnavi-updater` です。

インストール後は、アプリメニューの「Motivnavi Updater」か、`motivnavi-updater` コマンドで起動します。

### 必要なもの

- Python 3 と PyQt6（無ければ PyQt5）… Kubuntu では `python3-pyqt6`
- git、sudo（sudo-rs でも可）
- 各アプリの .deb のビルドに必要なもの（Mediablue は Rust / Tauri のビルド環境。
  `scripts/build-deb.sh` が不足分を自動で用意します）

## 仕組み

| ファイル | 役割 |
|---|---|
| `/usr/bin/motivnavi-updater` | 起動コマンド |
| `/usr/lib/motivnavi-updater/motivnavi_updater.py` | GUI 本体（一般ユーザーで動く） |
| `/usr/lib/motivnavi-updater/motivnavi-updater-helper` | sudo 経由で呼ばれる特権ヘルパー |
| `/etc/motivnavi-updater/targets.json` | アップデート対象の設定 |

- GUI は一般ユーザーのまま動き、`git pull`・`git fetch`・root 用の後処理だけを
  `sudo /usr/lib/motivnavi-updater/motivnavi-updater-helper ...` で実行します。
- ヘルパーは **設定ファイルに書かれた対象・後処理しか実行しません**（任意のコマンドは受け付けない）。
- パスワードは最初に必要になったときに 1 回だけ聞き、アプリを閉じるまでメモリ上にだけ保持します。
  パスワード不要の sudo が設定されている場合はダイアログを出しません。
- `git pull` は安全のため `--ff-only`（早送りのみ）で実行します。手元の変更がリモートの更新とぶつかったときは、
  何も変更せずに止まるので、ログを確認して手動で解決してください。
- リモート側で履歴が作り直された（force push された）などで、手元の履歴がリモートとつながっていないときだけ、
  `git reset --hard` でリモートの内容に合わせ直します。
  - 元の状態はブランチ `motivnavi-backup/<日時>` に残し、コミットしていない変更は `git stash` に退避します。
  - 元に戻すときは、ログに出る `sudo git -C <フォルダ> reset --hard motivnavi-backup/<日時>` を実行します。
  - リモートに接続できないときは、合わせ直しを行いません。
- アップデーター自身は「すべてアップデート」でも必ず最後に更新し、終わったら新しい版で再起動するか確認します。
  インストール時、`/etc/motivnavi-updater/targets.json` を手で編集していなければ新しい設定に置き換わり、
  編集していれば編集した内容が残ります。
- `/motivnavi` 以下は root 所有（編集には sudo が必要）という前提で、`git pull`・.deb のビルド・
  `apt-get install --reinstall ./dist/*.deb` をすべて sudo 経由（root）で実行します。
  `.git` の中に root 所有と一般ユーザー所有のファイルが混ざっていても失敗しません。
- `/motivnavi` 以下が一般ユーザーから読めない・入れない設定でも動くよう、「更新を確認」も
  ヘルパー（`motivnavi-updater-helper info`）が root で `git fetch` と状態の確認を行います。
  起動直後の自動確認（パスワードなし）で読めないアプリは「未確認」と表示されます。
- git は `core.fileMode=false` で実行するので、`chmod` で権限を変えても「手元で変更あり」と判定されず、
  `git pull` が止まりません。
- `git pull` で書き換わるファイルの権限は、リポジトリのフォルダの権限に合わせます
  （例: フォルダが `750` なら、ファイルは `750` / `640` で書き出され、他ユーザーは読み書き・実行できません）。
  .deb のファイル名は毎回同じで版が変わらないこともあるため、`--reinstall` で必ず入れ直します。
- Mediablue のビルドは root で行うため、Rust は `/root/.cargo` に入ります。初回は時間がかかります。
- このアプリは `sudo` を付けずに起動してください（`"as": "user"` の後処理は起動したユーザーで実行するため）。

### 起動直後の自動確認について

起動直後は、パスワードを聞かずに確認します。リポジトリに書き込み権限が無い場合は `git ls-remote` で
最新コミットのハッシュだけを調べるため、「リモートの最新」の日時が「不明」になることがあります。
その場合は「更新を確認」を押すと、管理者権限で `git fetch` して日時・件数・変更内容を表示します。

### 日付について

git にはプッシュされた日時が記録されないため、「リモートの最新」はリモートの最新コミットの
**コミット日時**（committer date）を表示しています。

## 対象を追加・変更する

`/etc/motivnavi-updater/targets.json` を編集します（root 権限が必要）。

```json
{
  "id": "castify",
  "name": "Castify",
  "description": "AzuraCast ラジオプレイヤー",
  "path": "/motivnavi/castify",
  "repo": "https://github.com/jikantoki/castify",
  "branch": "main",
  "post_update": [
    { "label": "後処理の説明", "command": ["./build.sh"], "as": "user" }
  ]
}
```

- `repo` は未インストールのときに `git clone` する取得元（省略するとインストールボタンは出ません）
- `branch` は省略可（省略時は現在のブランチの追跡先）
- `as` は `"root"`（sudo で root として実行）、`"owner"`（sudo 経由でリポジトリの所有者として実行）、
  `"user"`（アプリを起動したユーザーで実行）のどれか

## パスワード入力を省略したい場合（任意）

キーボードの無いタブレットで毎回パスワードを入れたくない場合は、ヘルパーだけをパスワード無しで
実行できるようにできます（セキュリティ上の判断はご自身で行ってください）。

```bash
echo "%sudo ALL=(root) NOPASSWD: /usr/lib/motivnavi-updater/motivnavi-updater-helper" | \
  sudo tee /etc/sudoers.d/motivnavi-updater
sudo chmod 440 /etc/sudoers.d/motivnavi-updater
```

この場合でも、ヘルパーが実行するのは `/etc/motivnavi-updater/targets.json`（root しか編集できない）
に書かれた処理だけです。

## Windows から push する場合

Windows 上で commit すると .sh の実行権限が付かないことがあります（後処理は実行権限が無くても
`bash` で実行するので動きますが）、付けておく場合は次のようにします。

```bash
git update-index --chmod=+x build-deb.sh install.sh uninstall.sh src/motivnavi-updater-helper data/motivnavi-updater
```

## 開発中の動作確認

インストールせずに `src/` から直接起動できます（`src/targets.json` を使います）。

```bash
python3 src/motivnavi_updater.py
```

---

© エノキ電気 ENOKI ELECTRONICS — https://enoki.xyz

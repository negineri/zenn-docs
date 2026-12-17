---
title: "Ubuntu で Antigravity（tar.gz 版）をインストールしてアプリ一覧に登録する"
emoji: "🐧"
type: "tech"
topics: ["antigravity", "googleantigravity", "ubuntu", "linux", "gnome"]
published: true
---

<!-- cspell:ignore asar elif EPIPE gio googleantigravity mktemp pathlib pgrep readlink rmdir setuid startswith xdg XXXXXX xzf -->

## はじめに

Antigravity の Linux x64 版は `tar.gz` で配布されており、展開したディレクトリにはアイコン画像や `.desktop` ファイルが含まれていません。
この記事では、Antigravity をユーザー専用のディレクトリ（`~/.local/opt/Antigravity-x64`）に展開し、Ubuntu のアプリ一覧からクリックで起動できるようにする手順と、バージョンアップ手順をまとめます。

![デスクトップのスクリーンショット](/images/antigravity-ubuntu-install/ubuntu-desktop-capture.jpg)

確認した環境と前提は次のとおりです。

- OS: Ubuntu 26.04.1 LTS（x86_64）
- Antigravity: 2.35.1（Linux x64 版）
- 必要なコマンド: `python3`、`desktop-file-validate`、`update-desktop-database`（後者 2 つは `desktop-file-utils` パッケージに含まれる）
- サンドボックスのエラー回避に Google Chrome のヘルパーを使う場合は、Google Chrome がインストール済みであること（`/opt/google/chrome/chrome-sandbox` が存在する環境）

前提のコマンドがそろっていれば、手順はすべて `sudo` を使わず一般ユーザーの権限で実行できます。

## 1. アーカイブを展開する

[Antigravity 公式ダウンロードページ](https://antigravity.google/download)から「Antigravity App」の「Linux x64」をダウンロードし、`~/Downloads/Antigravity.tar.gz` に保存します。

端末を開き、`~/.local/opt` に展開します。既存の展開先がある場合はスキップします。

```bash
mkdir -p "$HOME/.local/opt"
if [ ! -e "$HOME/.local/opt/Antigravity-x64" ]; then
  tar -xzf "$HOME/Downloads/Antigravity.tar.gz" -C "$HOME/.local/opt"
fi
```

展開すると `~/.local/opt/Antigravity-x64/antigravity` が作成されます。

## 2. 端末から起動を確認する

```bash
"$HOME/.local/opt/Antigravity-x64/antigravity"
```

ウィンドウが開いたらアプリを終了し、手順 3 に進みます。

### SUID サンドボックスのエラーが出る場合

端末に次のエラーが表示されて起動できないことがあります。

```text
The SUID sandbox helper binary was found, but is not configured correctly
```

今回の環境では、`sudo` を使わずに解決する方法として、インストール済みの Google Chrome に付属する `/opt/google/chrome/chrome-sandbox` へのシンボリックリンクに差し替えることで起動できました。

Chrome 側のヘルパーが `root` 所有かつ実行権限と setuid ビット付きであることを確認し、条件を満たせば同梱の `chrome-sandbox` を `chrome-sandbox.bundled` に退避してリンクを作成します。

```bash
app="$HOME/.local/opt/Antigravity-x64"
helper=/opt/google/chrome/chrome-sandbox
if [ -L "$app/chrome-sandbox" ] && [ "$(readlink "$app/chrome-sandbox")" = "$helper" ]; then
  echo "リンクは設定済みです"
elif [ -x "$helper" ] && [ -u "$helper" ] && [ "$(stat -c %u "$helper")" = 0 ] &&
     [ -f "$app/chrome-sandbox" ] && [ ! -e "$app/chrome-sandbox.bundled" ]; then
  mv "$app/chrome-sandbox" "$app/chrome-sandbox.bundled" &&
    { ln -s "$helper" "$app/chrome-sandbox" || mv "$app/chrome-sandbox.bundled" "$app/chrome-sandbox"; }
else
  echo "設定を中止しました。Chrome のヘルパーと既存のバックアップを確認してください。"
fi
```

設定後、もう一度 `"$HOME/.local/opt/Antigravity-x64/antigravity"` を実行してウィンドウが開くことを確かめます。

なお、この方法は Google Chrome のヘルパーに依存するため、Chrome をアンインストールするとリンクが切れます。元に戻す場合はシンボリックリンクを削除し、`chrome-sandbox.bundled` を `chrome-sandbox` にリネームしてください。

## 3. アプリ同梱のアイコンを取り出す

アイコン画像は `resources/app.asar` の中に `icon.png` として格納されています。
Python 3 の標準ライブラリで `icon.png` を取り出し、ユーザー用のアイコンディレクトリに保存します。

```bash
python3 - <<'PY'
from pathlib import Path
import json
import struct

home = Path.home()
archive = home / ".local/opt/Antigravity-x64/resources/app.asar"
with archive.open("rb") as source:
    _, header_size, _, json_size = struct.unpack("<4I", source.read(16))
    files = json.loads(source.read(json_size))["files"]
    icon = files["icon.png"]
    source.seek(8 + header_size + int(icon["offset"]))
    png = source.read(icon["size"])
    if len(png) != icon["size"] or not png.startswith(b"\x89PNG\r\n\x1a\n"):
        raise ValueError("アイコンを読み出せませんでした")

target = home / ".local/share/icons/antigravity-app.png"
target.parent.mkdir(parents=True, exist_ok=True)
target.write_bytes(png)
print(target)
PY
```

成功すると、保存先のパス（`/home/<ユーザー名>/.local/share/icons/antigravity-app.png`）が表示されます。

## 4. アプリ一覧に登録する

`~/.local/share/applications/antigravity.desktop` を作成し、構文を検証してデータベースを更新します。`desktop-file-validate` や `update-desktop-database` が見つからない場合は、事前に `sudo apt install desktop-file-utils` で導入してください。

```bash
apps="$HOME/.local/share/applications"
mkdir -p "$apps"
cat > "$apps/antigravity.desktop" <<EOF
[Desktop Entry]
Type=Application
Name=Antigravity
Exec=sh -c "exec '$HOME/.local/opt/Antigravity-x64/antigravity' >/dev/null 2>&1"
Icon=$HOME/.local/share/icons/antigravity-app.png
Terminal=false
Categories=Development;
EOF
desktop-file-validate "$apps/antigravity.desktop" &&
  update-desktop-database "$apps"
```

`Exec` で標準出力と標準エラー出力を `/dev/null` へリダイレクトしているのは、起動後に `Error: write EPIPE` のダイアログが出るのを防ぐためです。出力先のパイプが閉じた状態で `electron-log` が `console.warn` を呼び出すと、未処理例外（`Uncaught Exception`）としてこのエラーが発生します。

エラーが出ずに終了したら、Super キー（Windows ロゴのキー）を押して `Antigravity` と入力します。アイコンが表示され、クリックしてウィンドウが開けば登録完了です。

## 5. デスクトップにもショートカットを置く（任意）

デスクトップ上にもアイコンを置きたい場合は、作成した `.desktop` ファイルをデスクトップディレクトリにコピーし、信頼済み属性を設定します。

```bash
desktop_dir="$(xdg-user-dir DESKTOP)"
shortcut="$desktop_dir/Antigravity.desktop"
install -m 755 "$HOME/.local/share/applications/antigravity.desktop" "$shortcut" &&
  gio set "$shortcut" metadata::trusted true
```

デスクトップの **Antigravity** をダブルクリックして起動を確かめます。「信頼されていない」と表示された場合は、アイコンを右クリックして **「起動を許可」** を選んでください。

## バージョンアップする

新しいバージョンが公開されたら、既存の展開先ディレクトリ（`~/.local/opt/Antigravity-x64`）を新しいアーカイブの中身と入れ替えます。

設定や会話履歴などのユーザーデータは `~/.config/Antigravity` や `~/.gemini/antigravity` など展開先の外に保存されるため、ディレクトリを入れ替えても消えません。`.desktop` ファイルも固定パスを参照しているため、通常は作り直す必要はありません。

### 1. Antigravity を終了する

起動中のままファイルを差し替えないよう、Antigravity を終了します。端末で次のコマンドを実行し、何も出力されないこと（終了コード `1`）を確認してください。

```bash
pgrep -f "$HOME/.local/opt/Antigravity-x64/"
```

Antigravity は本体の `antigravity` のほかに `resources/bin/language_server` などのプロセスも起動するため、展開先ディレクトリ全体を対象にプロセスを探します。

バックグラウンド常駐を有効にしている場合は、ウィンドウを閉じてもプロセスが残ります。システムトレイのアイコンなどからアプリを終了してから次に進んでください。

### 2. 新しいアーカイブを展開して入れ替える

[Antigravity 公式ダウンロードページ](https://antigravity.google/download)から新しい `Antigravity.tar.gz` をダウンロードし、`~/Downloads/Antigravity.tar.gz` に保存します。同名の古いファイルが残っているとブラウザが別名（`Antigravity (1).tar.gz` など）で保存する場合があるため、事前に古いアーカイブを削除するか、以下のコマンドのファイル名を保存先に合わせてください。

既存のディレクトリへ直接上書き展開すると旧バージョン固有のファイルが残るため、`~/.local/opt` 配下の一時ディレクトリに展開してから入れ替えます。現在の `~/.local/opt/Antigravity-x64` は `~/.local/opt/Antigravity-x64.bak` に退避され、以前のバックアップがすでにある場合は削除して上書きします。

```bash
opt="$HOME/.local/opt"
tmp="$(mktemp -d "$opt/Antigravity-x64.new.XXXXXX")"
if tar -xzf "$HOME/Downloads/Antigravity.tar.gz" -C "$tmp" &&
   [ -x "$tmp/Antigravity-x64/antigravity" ]; then
  rm -rf "$opt/Antigravity-x64.bak" &&
    mv "$opt/Antigravity-x64" "$opt/Antigravity-x64.bak" &&
    mv "$tmp/Antigravity-x64" "$opt/Antigravity-x64" &&
    rmdir "$tmp"
else
  rm -rf "$tmp"
  echo "展開に失敗したため、既存のディレクトリを変更せずに中止しました。"
fi
```

### 3. サンドボックス設定とアイコンを再適用する（必要な場合）

インストール時に「SUID サンドボックスのエラーが出る場合」の手順で `chrome-sandbox` をシンボリックリンクに差し替えていた場合、その設定は展開先ディレクトリ内にあるため引き継がれません。同じ手順のシンボリックリンク作成コマンドをもう一度実行してください。

アプリアイコンが更新されたバージョンでは、インストール時の「3. アプリ同梱のアイコンを取り出す」の Python スクリプトを再実行します。`~/.local/share/icons/antigravity-app.png` が新しいアイコンで上書きされます。

### 4. バージョンと起動を確認してバックアップを削除する

展開したアプリのバージョンは、`resources/app.asar` 内の `package.json` から確認できます。

```bash
python3 - <<'PY'
from pathlib import Path
import json
import struct

archive = Path.home() / ".local/opt/Antigravity-x64/resources/app.asar"
with archive.open("rb") as source:
    _, header_size, _, json_size = struct.unpack("<4I", source.read(16))
    files = json.loads(source.read(json_size))["files"]
    pkg = files["package.json"]
    source.seek(8 + header_size + int(pkg["offset"]))
    print(json.loads(source.read(pkg["size"]))["version"])
PY
```

想定したバージョン番号が表示されたら、アプリ一覧または端末から Antigravity を起動してウィンドウが開くことを確かめます。問題がなければ、退避した旧バージョンを削除します。

```bash
rm -rf "$HOME/.local/opt/Antigravity-x64.bak"
```

新しいバージョンで起動できないなどの問題が出た場合は、アプリを終了したうえで次のコマンドを実行すると退避した旧バージョンへ戻せます。

```bash
if [ -d "$HOME/.local/opt/Antigravity-x64.bak" ]; then
  rm -rf "$HOME/.local/opt/Antigravity-x64" &&
    mv "$HOME/.local/opt/Antigravity-x64.bak" "$HOME/.local/opt/Antigravity-x64"
fi
```

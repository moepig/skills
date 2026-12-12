# _tools

このディレクトリには、公開済みのスキルを `npx skills` でインストールするスクリプトと、ローカルリポジトリ内のスキルをリンクまたはコピーするスクリプトがある。以下のコマンドはリポジトリのルートで実行する。

## スクリプト

| 方式 | 環境 | スクリプト | コマンド |
| --- | --- | --- | --- |
| `npx skills` | Linux、macOS、WSL | `install-npx.sh` | `./_tools/install-npx.sh [SKILLS_ADD_OPTION...]` |
| `npx skills` | Windows | `install-npx.ps1` | `.\_tools\install-npx.ps1 [SKILLS_ADD_OPTION...]` |
| ローカル | Linux、macOS、WSL | `install.sh` | `./_tools/install.sh [OPTIONS] [SKILL...]` |
| ローカル | Windows | `install.ps1` | `.\_tools\install.ps1 [OPTIONS] [SKILL...]` |

## `npx skills` 方式

Node.js 22.20.0 以降、`npx`、Git が必要である。

### 引数を省略した場合

スクリプトは次のコマンドを実行し、Claude Code と Codex の両方にすべてのスキルをユーザー単位でインストールする。

```sh
npx --yes skills add moepig/skills \
  --global \
  --skill '*' \
  --agent claude-code \
  --agent codex \
  --yes
```

最初の `--yes` で `npx` がパッケージをインストールするときの確認を省き、末尾の `--yes` で `skills` がスキルをインストールするときの確認を省く。

### 引数を指定した場合

引数を 1 つでも指定すると、スクリプトは指定された引数をそのまま `npx --yes skills add moepig/skills` に渡す。既定の `--global`、`--skill`、`--agent`、末尾の `--yes` は追加されない。必要なオプションはすべて明示する。

### Linux、macOS、WSL での使用例

```sh
# Claude Code と Codex の両方にすべてのスキルをユーザー単位でインストールする
./_tools/install-npx.sh

# インストール可能なスキルを一覧表示する
./_tools/install-npx.sh --list

# Claude Code にだけ code-comment-edit をユーザー単位でインストールする
./_tools/install-npx.sh --global --skill code-comment-edit --agent claude-code --yes

# 現在のプロジェクトにすべてのスキルを Cursor 用にインストールする
./_tools/install-npx.sh --skill '*' --agent cursor --yes
```

### Windows での使用例

```powershell
# Claude Code と Codex の両方にすべてのスキルをユーザー単位でインストールする
.\_tools\install-npx.ps1

# インストール可能なスキルを一覧表示する
.\_tools\install-npx.ps1 --list

# Claude Code にだけ code-comment-edit をユーザー単位でインストールする
.\_tools\install-npx.ps1 --global --skill code-comment-edit --agent claude-code --yes

# 現在のプロジェクトにすべてのスキルを Cursor 用にインストールする
.\_tools\install-npx.ps1 --skill '*' --agent cursor --yes
```

## ローカル方式

既定では、インストール先にローカルリポジトリ内の各スキルへのリンクを作成する。`--copy` (`-Copy`) を指定すると、スキルのディレクトリをコピーする。スキル名を省略すると、リポジトリ内のすべてのスキルが対象になる。

> [!IMPORTANT]
> Windows では、PowerShell の実行ポリシーでスクリプトの実行が許可されている必要がある。実行ポリシーが `Restricted` の場合は `powershell -ExecutionPolicy Bypass -File .\_tools\install.ps1` として起動する。

### オプション

| install.sh | install.ps1 | 説明 |
| --- | --- | --- |
| `--copy` | `-Copy` | スキルのディレクトリをコピーする |
| `--force`, `-f` | `-Force`, `-f` | 同名のファイルやディレクトリを上書きする。削除時は対象の範囲が広がる |
| `--dry-run`, `-n` | `-DryRun`, `-n` | 実行予定の操作だけを表示する |
| `--uninstall` | `-Uninstall` | インストール済みのスキルを削除する |
| `--target DIR` | `-Target DIR` | インストール先ディレクトリを指定する |
| `--list`, `-l` | `-List`, `-l` | インストール可能なスキルを一覧表示する |
| `--help`, `-h` | `-Help`, `-h` | ヘルプを表示する |

### インストール先

インストール先は次の順に決まる。最初に指定が見つかった時点で、そのディレクトリを使う。

1. コマンドラインの `--target` (`-Target`) で指定したディレクトリ
2. 環境変数 `CLAUDE_SKILLS_DIR` で指定したディレクトリ
3. スクリプトの既定値 (`install.sh` では `~/.claude/skills`、`install.ps1` では `%USERPROFILE%\.claude\skills`)

### リンクの形式

`install.sh` はシンボリックリンクを作成する。`install.ps1` はシンボリックリンクの作成を試み、失敗するとジャンクションを作成する。どちらの形式でも、リポジトリ内のスキルを編集すると変更がすぐに反映される。

Windows でシンボリックリンクを作成するには、管理者権限または開発者モードが必要である。Windows PowerShell 5.1 では、開発者モードでも管理者権限が必要になる。

### 削除

`--uninstall` (`-Uninstall`) を指定すると、インストール先にあるリンクのうち、このリポジトリ内を指すものだけを削除する。リンク先のファイルは残る。

`--force` (`-Force`) を併用すると、指定したスキルと同名のファイル、ディレクトリ、他の場所を指すリンクも削除する。ディレクトリの場合は中身も削除する。事前に `--dry-run` (`-DryRun`) で削除対象を確認できる。

### 出力

スクリプトはスキルごとに処理内容を表示する。

| 表記 | 意味 |
| --- | --- |
| `install` | スキルを新規にインストールする |
| `replace` | インストール先の同名の項目を削除してからインストールする |
| `remove` | スキルを削除する |
| `ok` | 同じリンクがすでにあるため、変更しない |
| `skip` | 削除対象が見つからないため、何もしない |
| `warning` | 上書きや削除ができない場合などに、標準エラー出力に理由を表示する |

`install.ps1` でリンクを作成すると、続けてリンクの形式 (`symlink` または `junction`)、作成場所、リンク先が表示される。

最後に、インストール先と、処理した件数、スキップした件数、失敗した件数が表示される。

### 終了ステータス

| 値 | 条件 |
| --- | --- |
| `0` | 失敗件数が 0 |
| `1` | 失敗件数が 1 以上、または引数が不正 |

### Linux、macOS、WSL での使用例

```sh
# 全スキルをインストールする
./_tools/install.sh

# スキルの一覧と実行予定の操作を確認する
./_tools/install.sh --list
./_tools/install.sh --dry-run

# code-comment-edit だけを上書きインストールする
./_tools/install.sh --force code-comment-edit

# すべてのスキルを別のディレクトリにコピーする
./_tools/install.sh --copy --target ./dist/skills

# このリポジトリ内のスキルへのリンクを削除する
./_tools/install.sh --uninstall
```

### Windows での使用例

```powershell
# 全スキルをインストールする
.\_tools\install.ps1

# スキルの一覧と実行予定の操作を確認する
.\_tools\install.ps1 -List
.\_tools\install.ps1 -DryRun

# code-comment-edit だけを上書きインストールする
.\_tools\install.ps1 -Force code-comment-edit

# すべてのスキルを別のディレクトリにコピーする
.\_tools\install.ps1 -Copy -Target .\dist\skills

# このリポジトリ内のスキルへのリンクを削除する
.\_tools\install.ps1 -Uninstall
```

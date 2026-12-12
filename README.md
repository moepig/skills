# skills

Claude Code と Codex で共用できるスキル集。日本語の文章、技術文書、ソースコードのコメントを作成したり、見直したりするときに使う。

## 収録スキル

| スキル | 用途 |
| --- | --- |
| [code-comment-edit](code-comment-edit/SKILL.md) | ソースコードのコメントに何をどこまで書くかを決め、書式を整える |
| [document-markdown-edit](document-markdown-edit/SKILL.md) | Markdown 文書の構成やファイルの分け方を決め、文章と書式を整える |
| [ja-techdoc-format](ja-techdoc-format/SKILL.md) | 日本語の技術文書で語り手と文体を統一し、見出し、図表の導入文、参照、補足を整える |
| [ja-writing](ja-writing/SKILL.md) | 日本語の文章で用語を選び、意図が正確に伝わるかを確認する |

## インストール方法の選び方

公開済みのスキルを Claude Code と Codex で使う場合は、`npx skills` でインストールする。手元でスキルを編集し、変更をすぐに反映したい場合は、ローカルリポジトリへのリンクを作成する。指定したディレクトリにスキルをコピーすることもできる。

以下のコマンドはリポジトリのルートで実行する。スキルやエージェントの指定方法などは、[インストールスクリプトの使い方](_tools/README.md) を参照。

### `npx skills` でインストールする

Node.js 22.20.0 以降、`npx`、Git が必要である。引数を省略すると、Claude Code と Codex の両方に、すべてのスキルをユーザー単位でインストールする。

| 環境 | コマンド |
| --- | --- |
| Linux、macOS、WSL | `./_tools/install-npx.sh` |
| Windows | `.\_tools\install-npx.ps1` |

### ローカルリポジトリからインストールする

引数を省略すると、Claude Code のスキルディレクトリに、リポジトリ内の各スキルへのリンクを作成する。

| 環境 | コマンド | 既定のインストール先 |
| --- | --- | --- |
| Linux、macOS、WSL | `./_tools/install.sh` | `~/.claude/skills/` |
| Windows | `.\_tools\install.ps1` | `%USERPROFILE%\.claude\skills\` |

## リポジトリ構成

```
.
├── <skill-name>/
│   └── SKILL.md          スキル名、説明、規約本文
└── _tools/
    ├── install-npx.*     npx skills でインストールするスクリプト
    └── install.*         ローカルのスキルへのリンクを作成するか、スキルをコピーするスクリプト
```

## スキルを追加する

1. リポジトリ直下に、スキル名と同じ名前のディレクトリを作成する。
2. その中に `SKILL.md` を作成する。冒頭の YAML フロントマターで、`name` にディレクトリ名を、`description` にスキルの対象と使用する場面を書く。エージェントは `description` を読んで、スキルを使うかどうかを判断する。
3. フロントマターの後に規約の本文を書く。
4. 新しいスキルをインストールする。`npx skills` を使う場合は、変更を公開してからスクリプトを再実行する。ローカルリポジトリを使う場合は、新しいスキル名を引数に指定してスクリプトを実行し、リンクを作成するか、スキルをコピーする。

すでにリンクを作成したスキルは、本文を編集するたびに再インストールする必要はない。

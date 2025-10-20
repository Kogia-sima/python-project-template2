# Claude Codeテンプレート

[![Copier](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/copier-org/copier/master/img/badge/badge-black.json)](https://github.com/copier-org/copier)

[Copier](https://copier.readthedocs.io/) を利用した、シンプルでモダンなPythonプロジェクトテンプレートです。

## 🌠 特徴

- 🚀 **モダンなPython**: Python 3.10-3.13 をサポート
- 📦 **uv パッケージマネージャー**: [uv](https://github.com/astral-sh/uv) による高速で信頼性の高いパッケージ管理
- 📦 **Devcontainer サポート**: 一貫した開発環境のための VS Code devcontainer
- ✨ **AIエージェントのサポート**: Claude Codeにプロジェクトのコンテキストを正確に伝えるための CLAUDE.md を同梱
- 📝 **型ヒント**: モダンなPythonの機能による完全な型アノテーションサポート
- 🔍 **コード品質**: 設定済みのRuffによるリンティングとフォーマット
- 🧪 **テスト**: サンプルテストを含む pytest のセットアップ
- 🔧 **Pre-commit フック**: `git commit` 時にRuffによるチェックとフォーマットを自動実行
- 🏗️ **CI対応**: GitHub Actions ワークフローを同梱

## 🚀 クイックスタート

### 前提条件

- [uv](https://docs.astral.sh/uv/): 高速なPythonパッケージインストーラー
- Claude Code (任意)
- Docker (任意)

### 新規プロジェクトの生成

次のコマンドを実行すると、対話型のプロンプトが開始されます。your-project-name の部分を、作成したいプロジェクトのフォルダ名に置き換えてください。

```bash
uvx copier copy gh:analytics-jp/claude-code-python-template your-project-name
```

対話型のプロンプトに従ってプロジェクトを設定します:

- **Project name**: プロジェクト名
- **Python version**: 3.10, 3.11, 3.12, 3.13 から選択
- **Package name**: パッケージをインポートする際に使用する名前 (例: `import package_name`)
- **Description**: プロジェクトの簡単な説明
- **Author name**: あなたの名前
- **Author email**: あなたのメールアドレス

コマンドの実行が完了すると、git, uv, pre-commit フックが自動的にセットアップされます。

### テンプレートの更新

テンプレートの更新を自身のプロジェクトに反映したい場合は、下記のコマンドを利用します。

```bash
cd your-project-name
uvx copier update -A
```

### VS Code Devcontainerを使用したセットアップ

VS Code でプロジェクトを開き、「Reopen in Container」 (コンテナーで再度開く) コマンドを使用すると、完全に設定された開発環境を利用できます。
Devcontainer は自動的に uv, Claude Code, および pre-commit フックをインストールします。

## 🔨 開発

### 主要な開発コマンド

開発環境（Devcontainerまたはローカル）がセットアップされたら、以下のコマンドを使用して開発を進めます。

```bash
# パッケージの追加
uv add <package-name>

# 開発用パッケージの追加 (例: pytest-cov)
uv add --dev <package-name>

# 依存関係の同期 (pyproject.toml に基づく)
uv sync

# テストの実行
uv run pytest

# リンター (Ruff) の実行
uv run ruff check .

# フォーマッター (Ruff) の実行
uv run ruff format .
```

### AIの活用方法

このテンプレートは、AI、特にClaudeを活用した開発を効率化するために `CLAUDE.md` を同梱しています。

#### `CLAUDE.md` とは？

このファイルには、使用している主要ライブラリ、ツール、コーディング規約の内容など、**プロジェクトや開発の進め方に関する仕様がMarkdown形式で記述されています**。

#### 活用ステップ

1.  `CLAUDE.md` ファイルを開きます。
2.  （オプション）プロジェクトの仕様変更やライブラリの追加に合わせて、`CLAUDE.md` の内容を更新します。
3.  Claude CodeなどのAIエージェントにタスクを依頼する際、`CLAUDE.md` の内容が自動的に読み込まれます。

**プロンプト例:**

```text
src/my_awesome_app/api.pyに、FastAPI を使用した `/health` エンドポイントを追加してください。
```

このようにコンテキストを提供することで、AIはプロジェクトの仕様を深く理解した、精度の高いコードを生成できます。

### プロジェクト構造

生成されるプロジェクトの主要なファイル構造です。

```text
your-project/
├── .devcontainer/
│   └── devcontainer.json    # Devcontainer設定（自動インストールなど）
├── .github/
│   └── workflows/
│       └── ci.yml           # GitHub Actions ワークフロー (Ruff, Pytest)
├── src/
│   └── {package_name}/      # メインのPythonパッケージ
│       └── __init__.py
├── tests/
│   └── test_example.py      # サンプルテストファイル
├── .gitignore
├── .pre-commit-config.yaml  # pre-commitフックの設定
├── .copier-answers.yml      # Copierが使用するファイル (削除しないでください)
├── CLAUDE.md                # AIに提供するプロジェクトのコンテキスト
├── pyproject.toml           # プロジェクト設定と依存関係 (uv, Ruff, Pytest)
└── README.md                # あなたが編集するプロジェクトのREADME
```
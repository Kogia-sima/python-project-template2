# {{project_name}}

{{description}}

## 開発セットアップ

プロジェクトを生成した後：

```bash
cd your-project-name

# 依存関係をインストール
uv sync

# pre-commitフックをインストール
uv run pre-commit install

# テストを実行
uv run pytest

# フォーマットとリンティングを実行（コミット時に自動的に実行されます）
uv run ruff format .
uv run ruff check .
# 自動修正
uv run ruff check . --fix
```

### VS Code Devcontainer

プロジェクトをVS Codeで開き、「Reopen in Container」コマンドを使用すると、完全に設定済みの開発環境が利用できます。

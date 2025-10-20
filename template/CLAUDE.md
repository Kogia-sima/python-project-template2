# 開発ガイドライン

このドキュメントには、このコードベースで作業するための重要な情報が含まれています。
これらのガイドラインに正確に従ってください。

## ルール

1.  パッケージ管理
    - **uvのみ**を使用し、pipは**絶対に使用しないでください**
    - インストール: `uv add package`
    - ツールの実行: `uv run tool`
    - アップグレード: `uv add --dev package --upgrade-package package`
    - 禁止事項: `uv pip install`、`@latest`構文

2.  コード品質
    - すべての関数の引数と返り値に型ヒントが**必須**です。
    - 公開関数にはdocstringが**必須**です。
    - インデントは必ずスペース4つを使用してください。タブ文字は使用しないでください。
    - コードの各ロジックに対して、日本語のコメントを追加してください。
    - 関数は単一の役割に集中し、小さく保つ必要があります。
    - 既存コードのパターンに忠実に従ってください。
    - docstringにはGoogleスタイルを使用してください。
    - 行の長さ: 最大100文字

3. 命名規則
    - 変数名、関数名、メソッド名: snake_case (例: `my_variable`, `my_function`)
    - クラス名: PascalCase (例: `MyClass`)
    - 定数名: UPPER_SNAKE_CASE (例: `MY_CONSTANT`)
    - クラス名・関数名・定数名には、一般的すぎて理解の妨げとなる単語は使用しない　(例: `compute`の代わりに、`estimate_temperature`を使用してください)。

4.  Git
    - コミットメッセージはConventional Commitsスタイルに従ってください。

## コードのフォーマットとリンティング

1.  Ruff
    - フォーマット: `uv run --frozen ruff format .`
    - チェック: `uv run --frozen ruff check .`
    - 修正: `uv run --frozen ruff check . --fix`
2. pyright
    - 型チェック: `uv run --frozen pyright`
3.  Pre-commit
    - 設定ファイル: `.pre-commit-config.yaml`
    - 実行タイミング: git commit時
    - ツール: Ruff (Python)
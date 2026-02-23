# Claude Code Plugins Repository

Claude Code プラグインを開発・管理するモノレポ。新規プラグインの作成、テスト、配布を効率化する。

## ディレクトリ構成

- `plugins/` - 全プラグイン格納先（各プラグインがサブディレクトリ）
- `_template/` - 新規プラグイン雛形
- `.claude/commands/` - リポジトリ管理用スラッシュコマンド

## プラグイン一覧

- `plugins/context-engineering/` - コンテキスト構造の設計・構築・レビュー

## ルール

### 命名規則
- プラグインディレクトリ名は **kebab-case**（例: `my-awesome-plugin`）

### 必須ファイル
各プラグインには以下が必須:
- `.claude-plugin/plugin.json` - プラグインメタデータ
- `README.md` - プラグインの説明

### plugin.json テンプレート
```json
{
  "name": "plugin-name",
  "description": "プラグインの説明",
  "version": "0.1.0",
  "author": {
    "name": "Tomoki Ishimine"
  }
}
```

### 作成・テスト手順
README.md の「Usage」セクションを参照。

### README.md 更新ルール
プラグインを追加・削除した場合:
1. ルートの `README.md` のプラグイン一覧テーブルを更新
2. この CLAUDE.md の「プラグイン一覧」セクションも更新

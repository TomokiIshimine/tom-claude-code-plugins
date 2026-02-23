# Claude Code Plugins Repository

このリポジトリは Claude Code プラグインの開発・管理用モノレポです。

## ディレクトリ構成

- `plugins/` - 全プラグイン格納先（各プラグインがサブディレクトリ）
- `_template/` - 新規プラグインの雛形

## ルール

### 命名規則
- プラグインディレクトリ名は **kebab-case** を使用する（例: `my-awesome-plugin`）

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

### 新規プラグイン作成手順
1. `_template/` を `plugins/<plugin-name>/` にコピーする
2. `plugin.json` の `PLUGIN_NAME` と `PLUGIN_DESCRIPTION` を書き換える
3. `README.md` の `PLUGIN_NAME` と `PLUGIN_DESCRIPTION` を書き換える
4. 必要なコンポーネント（commands, agents, skills, hooks）を実装する
5. ルートの `README.md` のプラグイン一覧テーブルに追記する

### テスト方法
```bash
claude --plugin-dir ./plugins/<plugin-name>
```

### README.md 更新ルール
プラグインを追加・削除した場合、ルートの `README.md` にあるプラグイン一覧テーブルを必ず更新すること。

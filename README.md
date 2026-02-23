# tom-claude-code-plugins

Claude Code プラグインの開発・管理用リポジトリ。

## Plugins

| Name | Description | Version |
|------|-------------|---------|
| [context-engineering](plugins/context-engineering) | コンテキスト構造の設計・構築・レビュー | 0.1.0 |

## Usage

### テスト

```bash
claude --plugin-dir ./plugins/<plugin-name>
```

### 新規プラグイン作成

```bash
cp -r _template plugins/<plugin-name>
```

コピー後:
1. `plugin.json` の name と description を書き換える
2. `README.md` の PLUGIN_NAME と PLUGIN_DESCRIPTION を書き換える
3. 必要なコンポーネント（commands, agents, skills, hooks）を実装する
4. ルートの `README.md` のプラグイン一覧テーブルに追記する
5. `CLAUDE.md` の「プラグイン一覧」セクションに追記する

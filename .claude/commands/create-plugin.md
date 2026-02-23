以下のユーザーの要望に基づいて新しいプラグインを作成する。

## ユーザーの要望
$ARGUMENTS

## 手順
1. ユーザーの要望からプラグイン名（kebab-case）と説明を決定する。不明な場合はユーザーに確認する
2. `_template/` を `plugins/<plugin-name>/` にコピーする
3. `plugins/<plugin-name>/.claude-plugin/plugin.json` を編集する
   - name をプラグイン名に設定
   - description を説明に設定
4. `plugins/<plugin-name>/README.md` を編集する
   - タイトルをプラグイン名に設定
   - 説明を記載する
5. ルートの `README.md` のプラグイン一覧テーブルに追記する
6. ルートの `CLAUDE.md` の「プラグイン一覧」セクションに追記する

## 確認事項
- プラグイン名や説明が要望から明確に読み取れない場合はユーザーに確認すること
- 必要なコンポーネント（commands, agents, skills, hooks）をユーザーに確認すること

# context-engineering

Claude Codeプロジェクトのコンテキスト構造（CLAUDE.md、エージェント、スキル、ドキュメント、スラッシュコマンド）を設計・構築・レビューするスキル。

## Components

- `skills/context-engineering/` - コンテキストエンジニアリングスキル本体

## 使い方

プロジェクトの初期設計時やコンテキスト構造の見直し時に使用します。

### 構築モード
新規・既存プロジェクトのコンテキスト構造を設計・生成します。

### レビューモード
既存プロジェクトのコンテキスト構造が設計原則に沿っているかを監査し、改善提案を行います。

## Testing

```bash
claude --plugin-dir ./plugins/context-engineering
```

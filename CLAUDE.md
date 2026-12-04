# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Claude Code / Claude.ai 向けのカスタムスキルコレクション。各スキルは `skills/<skill-name>/` をプラグインのルートとし、その中の `skills/` ディレクトリに SKILL.md（YAML frontmatter + Markdown）とオプションのヘルパースクリプトで構成される。

## Architecture

```
skills/<skill-name>/           # プラグインのルート（marketplace.json の source が指す）
├── skills/
│   ├── SKILL.md          # スキル本体（必須）。YAML frontmatter に name, description を持つ
│   ├── scripts/          # ヘルパースクリプト（任意）
│   └── references/       # 参考ドキュメント（任意）
└── evals/                # 評価用データ（任意）
.claude-plugin/
└── marketplace.json      # Plugin Marketplace 用のスキル登録情報
```

- **SKILL.md**: スキルのトリガー条件（description 内のキーワード）と実行手順を定義。500行以内が目安。
- **scripts/**: 標準ライブラリのみで動作するスクリプトを推奨。外部依存がある場合は SKILL.md の前提条件に明記。
- **marketplace.json**: 新スキル追加時に `plugins` 配列へのエントリ追加が必要。

## Adding a New Skill

1. `skills/<name>/skills/` にディレクトリを作成
2. `skills/<name>/skills/SKILL.md` を作成（frontmatter に `name` と `description` を必須で含める）
3. `.claude-plugin/marketplace.json` の `plugins` に追加（`source` は `./skills/<name>`）
4. `README.md` のスキル一覧テーブルを更新

## Validation

```bash
# Python スクリプトの構文チェック
python3 -m py_compile skills/*/skills/scripts/*.py
```

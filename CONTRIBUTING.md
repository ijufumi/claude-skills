# コントリビューションガイド

新しいスキルの追加や既存スキルの改善を歓迎します。

## 新しいスキルを追加する場合

1. `skills/<your-skill-name>/skills/` ディレクトリを作成する
2. 既存スキル（例: `skills/create-pr/skills/SKILL.md`）を参考に `skills/<your-skill-name>/skills/SKILL.md` を作成する
3. スクリプトがある場合は `skills/<your-skill-name>/skills/scripts/` に配置する
4. `.claude-plugin/marketplace.json` の `plugins` 配列にエントリを追加する（`source` は `./skills/<your-skill-name>`）
5. ルートの `README.md` のスキル一覧テーブルを更新する
6. Pull Request を作成する

## ディレクトリ構成

```
skills/your-skill-name/       # プラグインのルート（marketplace.json の source が指す）
├── skills/
│   ├── SKILL.md          # 必須: スキル本体
│   ├── scripts/          # 任意: ヘルパースクリプト
│   │   └── helper.py
│   └── references/       # 任意: 参考ドキュメント
│       └── guide.md
└── evals/                # 任意: 評価用データ
```

## SKILL.md のルール

- YAML frontmatter に `name` と `description` を必ず含める
- `description` はスキルのトリガーとなるキーワードを豊富に含める
- SKILL.md 本体は 500 行以内を目安にする
- 長くなる場合は `references/` に分割してポインタを記載する

## スクリプトのルール

- 可能な限り標準ライブラリのみで動作するようにする
- 外部依存が必要な場合は SKILL.md の前提条件に明記する
- `python3 -m py_compile` で構文チェックが通ること

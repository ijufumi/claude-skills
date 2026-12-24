# claude-skills

Claude Code / Claude.ai 向けのカスタムスキルコレクション。

## スキル一覧

| スキル名 | 説明 | エコシステム |
|----------|------|-------------|
| [dependabot-alerts](./skills/dependabot-alerts/) | GitHub Dependabot alerts の調査・分析・修正方針の策定 | GitHub |
| [clean-architecture-check](./skills/clean-architecture-check/) | クリーンアーキテクチャに沿ったパッケージ構成の検証・改善提案 | 全言語対応 |
| [unit-test](./skills/unit-test/) | ユニットテストの作成・修正支援（正常系・異常系、DB統合テスト・モックテスト） | 全言語対応 |
| [e2e-test](./skills/e2e-test/) | E2Eテストの作成・修正支援（エンドポイント網羅、正常系・異常系、実DBテスト・モックテスト） | 全言語対応 |
| [code-review](./skills/code-review/) | GitHub PR / ローカル差分のコードレビュー＋動作確認（ビルド/テスト/lint/型チェック）を subagent で並行実施し、さらに別 subagent でレビュー結果を評価（誤検知排除・重要度見直し・漏れ補完）。MUST/SHOULD/NICE TO HAVE 分類、動作確認の実施可否はユーザー確認、MCP 優先・gh フォールバック | GitHub |
| [project-review](./skills/project-review/) | リポジトリ全体（または指定スコープ）のプロジェクトレビュー。差分ベースの code-review と異なり現在のコードベース全体を対象とし、ファイル/モジュール単位の指摘・アーキテクチャレベルの所見・横断的傾向分析を行う。既定の通常モードは 1 subagent が 11 観点（コード正確性 / 規約 / パフォーマンス / テスト / セキュリティ / エラーハンドリング / 可読性 / シンプル化 / アーキテクチャ / リポジトリ共通観点 / 重点観点）を横断レビュー＋1 subagent でメタレビュー、「詳細に」等のキーワードで観点別の並列レビューに切替。出力先はコンソール / Markdown ファイル / 両方をユーザー確認 | 全言語対応 |
| [create-pr](./skills/create-pr/) | カレントブランチのコミット内容を要約し、マージ先ブランチ（未指定時は main / master を自動検出）に対する Pull Request を作成。ベースブランチ上で実行した場合は作業ブランチを `.claude/worktrees/` 配下の git worktree として作成（`.git/info/exclude` に自動で追記して Git 管理対象外にする）、マージ先・PR タイトル/本文・push 可否をユーザー確認、PR 作成後は内容を説明するレポートを GitHub の Pull request artifacts として公開し、CI の結果を確認し失敗時は原因調査・修正（承認制）まで対応、MCP 優先・gh フォールバック | GitHub |
| [git-sync-cleanup](./skills/git-sync-cleanup/) | ローカル最新化＆不要ブランチ削除。main / master を自動検出して切り替え、`git pull --prune` で origin から最新化し、リモートで削除済みのローカルブランチ（upstream が gone）を一括削除。未コミット時は中断、削除対象は一括承認、未マージは保護してリスト報告 | Git |

> 今後もスキルを追加予定です。

## インストール方法

### Claude Code（Plugin Marketplace 経由）

```bash
# このリポジトリを marketplace として登録
/plugin marketplace add ijufumi/claude-skills

# 個別スキルをインストール
/plugin install dependabot-alerts@ijufumi-claude-skills
```

### Claude Code（手動インストール）

```bash
# 全スキルを個人用ディレクトリに配置
git clone https://github.com/ijufumi/claude-skills.git
mkdir -p ~/.claude/skills
for dir in claude-skills/skills/*/skills; do
  name=$(basename "$(dirname "$dir")")
  [ -f "$dir/SKILL.md" ] && cp -r "$dir" ~/.claude/skills/"$name"
done

# または特定のスキルだけ（SKILL.md は skills/<name>/skills/ 配下にある）
cp -r claude-skills/skills/dependabot-alerts/skills ~/.claude/skills/dependabot-alerts
```

### プロジェクト固有（チーム共有）

```bash
# プロジェクトルートに配置して Git 管理
mkdir -p .claude/skills
cp -r /path/to/claude-skills/skills/dependabot-alerts/skills .claude/skills/dependabot-alerts
git add .claude/skills/
git commit -m "Add dependabot-alerts skill"
```

### Claude.ai（Web UI）

1. [Releases](../../releases) から `.skill` ファイルをダウンロード
2. Claude.ai の **Settings > Capabilities** で Code execution を有効化
3. **Customize > Skills** で `.skill` ファイルをアップロード

## スキルの使い方

インストール後は自然言語で依頼するだけで自動的にスキルが発動します。

```
このリポジトリの Dependabot alerts を調べて、修正計画を立ててください
```

スラッシュコマンドでも呼び出せます:

```
/dependabot-alerts
```

## 前提条件

各スキルの前提条件は個別の SKILL.md に記載しています。共通して必要なもの:

- Claude Code または Claude.ai（Pro / Max / Team / Enterprise プラン）
- Code execution が有効化されていること

## コントリビューション

Issue や Pull Request を歓迎します。新しいスキルを追加する場合は `skills/` 配下にディレクトリを作成し、[テンプレート](./template/) を参考にしてください。

## ライセンス

MIT License

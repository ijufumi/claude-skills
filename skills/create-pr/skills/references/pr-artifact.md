# PR の内容を説明する Pull request artifact の公開手順

create-pr スキルの Step 11 の詳細。Step 番号は SKILL.md のものを指す。

ここでの Artifact は、GitHub の [Pull request artifacts](https://docs.github.com/ja/pull-requests/reference/pull-request-artifacts)（PR に添付され、PR の **Artifacts** タブに表示される Markdown / HTML ドキュメント）を指す。claude.ai の Artifact や、GitHub Actions の workflow artifact（`actions/upload-artifact`）とは別物であり、これらで代用しない。

レビュアーが diff を読む前に変更の全体像をつかめるようにするのが目的。PR 本文の転載ではなく、本文では伝えにくい「変更前後の違い」「処理の流れ」「読む順番」を補うものにする。

> Pull request artifacts はパブリックプレビュー中で、仕様が変わる可能性がある。コマンドが失敗した場合は `gh pr-artifact publish --help` と上記ドキュメントで最新の仕様を確認する。

## 11-1. 公開手段の確認

以下の順で使えるものを採用する。

1. **GitHub MCP**: `mcp__github__pull_request_artifact_write` が使える場合。GitHub MCP Server v2.3.0 以降で `pull_request_artifacts` 機能を有効にしている必要がある（既定ではオフ）。
2. **`gh` CLI の拡張機能**: `gh extension list` に `github/gh-pr-artifact` がある場合。PR 作成に MCP を使っていても、MCP に上記ツールが無ければ Artifact の公開に限り `gh` を併用してよい。
3. **どちらも無いが `gh` は認証済み**: 拡張機能のインストール可否をユーザーに確認し、承認後に実行する。勝手にインストールしない。

   ```bash
   gh extension install github/gh-pr-artifact
   ```

以下のいずれかに当てはまる場合は公開せず、理由を 1 行で伝えて Step 12 へ進む。

- 公開手段が無い、または拡張機能のインストールをユーザーが断った（PR コメントなど別の場所に投稿して代用しない）
- ユーザーが Artifact は不要と伝えている
- 差分に機密らしき値が含まれている

Artifact は PR に添付され、レビュアーが閲覧できる。Step 7 で公開することを伝えて承認を得ていれば、追加の確認は取らずに公開してよい。

## 11-2. レポートの作成

Step 4 の要約と実際の差分をもとに Markdown ファイル `pr-overview.md` を作る。PR に混入しないよう、**リポジトリの外**（セッション用の一時ディレクトリや `mktemp -d` の出力先）に保存する。

形式は Markdown を既定とする。Markdown では表現しにくい図やレイアウトが必要で、`gh` 拡張機能を使える場合のみ HTML にする。スクリーンショットや動画を添付できるのは Markdown のみ。

含める内容（該当しない項目は省く）:

1. **結論**: この PR で何がどう変わるかを 1〜2 文で
2. **背景**: なぜ変更したか
3. **変更前 / 変更後**: 挙動・構造・処理の流れの違いを対比で示す。UI の変更で実際に撮影したスクリーンショットがあれば添付する
4. **主要な変更**: 変更の塊ごとに、対象ファイル・内容・設計判断の理由。コードは理解に必要な短い抜粋のみ載せる
5. **影響範囲 / 注意点**: 破壊的変更・マイグレーション・設定追加・依存パッケージの変更
6. **レビューの進め方**: 読む順番と、特に見てほしい箇所
7. **動作確認**: 実施済みの内容と未確認の内容を区別して書く

作成時の注意:

- 分量は変更の規模に合わせる。数行の修正なら数行の説明でよく、無理に図や節を増やさない。
- 差分・コミット・PR 本文から確認できることだけを書く。背景などが読み取れない場合は推測で埋めず、省くか「未確認」とする。
- シークレット・個人情報・内部ホスト名などは載せない。
- CI の結果は変化するためレポートには書かず、Step 13 で報告する。
- 言語は PR 本文に揃える。

## 11-3. 公開・更新と報告

Artifact 名は `pr-overview` に固定する。同じ名前で公開すると、自分の既存の Artifact が新しい版に更新される（重複して作られない）。

### MCP の場合

`mcp__github__pull_request_artifact_write` を `method: upsert` で呼び出す。

- `owner`, `repo`, `pull_number`: 対象の PR
- `name`: `pr-overview`
- `body`: レポートの Markdown 全文
- `commit_oid`: PR の HEAD コミットの完全な SHA

### gh CLI の場合

```bash
# Markdown
gh pr-artifact publish "${PR_URL}" --name pr-overview --body-file "${REPORT_DIR}/pr-overview.md"

# スクリーンショット等を添付する場合（レポート内で参照しているファイルごとに --attach を指定）
gh pr-artifact publish "${PR_URL}" --name pr-overview --body-file "${REPORT_DIR}/pr-overview.md" \
  --attach "${REPORT_DIR}/before.png" --attach "${REPORT_DIR}/after.png"

# HTML
gh pr-artifact publish "${PR_URL}" --name pr-overview "${REPORT_DIR}/pr-overview.html"

# 公開結果の確認
gh pr-artifact list "${PR_URL}" --json number,name,commitOid,url
```

既定で PR の現在の HEAD コミットに関連付けられる。形式（Markdown / HTML）は後から変更できないため、更新時も最初と同じ形式を使う。

### 公開後

公開できたことを確認し、1 行で報告する。

```
📄 PR に Artifact「pr-overview」を公開しました（PR の Artifacts タブで確認できます）: <Artifact の URL>
```

URL が取得できない場合は PR の URL を示す。Artifacts タブが表示されない場合は、GitHub 右上のプロフィール画像 → **Feature preview** → **Pull Request Artifacts** を有効にするよう案内する。

- **push 後の更新**: 既存 PR への push や Step 12 の修正コミットで HEAD が変わったら、同じ名前で公開し直す。Artifact はコミットに関連付けられ、古いコミットに紐づいたままだと最新 HEAD の一覧に出なくなるため、説明内容が変わらない軽微な修正でも行う。内容が変わる場合はレポートも直す。
- **他人の Artifact**: 他のユーザーやツールが公開した Artifact は編集・削除しない。
- **失敗時**: 公開に失敗しても PR 作成は完了しているため中断しない。エラー内容をそのまま報告して（プレビュー機能が未有効、書き込み権限不足など）Step 12 へ進み、Step 13 にも未公開と記載する。

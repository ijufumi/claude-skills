---
name: create-pr
description: GitHub の Pull Request を作成するスキル。カレントブランチのコミット内容を要約し、マージ先ブランチ（未指定時は main / master を自動検出）に対する PR を作成してリンクを返す。実行前にマージ先ブランチ・PR タイトル・本文をユーザーに提示して確認を取り、承認後に PR を作成する。PR 作成後は、変更内容を説明するレポートを GitHub の Pull request artifacts として PR の Artifacts タブに公開する。GitHub 操作は MCP（`mcp__github__create_pull_request` など）が使える場合は MCP を優先し、使えない場合は `gh` CLI にフォールバックする。ユーザーが「PR 作成」「PR を作って」「プルリクエスト作成」「create PR」「open a PR」「プルリク出して」「PR にして」「MR 作成」「この変更で PR」「現在のブランチで PR」などに言及した場合にこのスキルを使うこと。ブランチをプッシュしていない場合は先にプッシュ可否をユーザーに確認してから push も含めて行う。Draft PR / Ready PR の選択やテンプレート（.github/PULL_REQUEST_TEMPLATE.md）の有無も考慮する。PR 作成後は CI（GitHub Actions 等のチェック）の完了を待って結果を確認し、失敗した場合はログから原因を調査して修正方針を提示、ユーザー承認後に修正コミットの push や再実行まで対応する。
---

# PR 作成スキル

GitHub 上に Pull Request を作成するためのスキル。カレントブランチの差分・コミット履歴を要約し、マージ先ブランチに対する PR を作成してリンクを返し、PR の内容を説明する Artifact の公開、さらに CI の結果確認と失敗時の対応までを一貫して行う。

## 前提条件

- カレントディレクトリが Git リポジトリであり、リモート（origin 等）に GitHub を指していること
- カレントブランチにベースブランチから分岐したコミットが 1 件以上あること（差分が無ければ PR は作れないためユーザーに通知して中断）
- 以下のいずれかが利用可能であること:
  - **推奨**: GitHub MCP サーバー（`mcp__github__create_pull_request`, `mcp__github__get_file_contents`, `mcp__github__list_pull_requests` など）
  - **フォールバック**: `gh` CLI（`gh auth login` 済み、`repo` スコープ以上）
- （任意）Pull request artifacts の公開手段: GitHub MCP の `mcp__github__pull_request_artifact_write`、または `gh` CLI の拡張機能 `github/gh-pr-artifact`。無い場合は Step 11 のみスキップし、PR 作成と CI 確認は通常どおり行う

> GitHub MCP が使える場合は必ず MCP を優先すること。同じセッション内で MCP と `gh` を混在させるのは避け、原則どちらか一方に統一する。

---

## ワークフロー概要

```
[Step 1: 実行環境の確認（MCP or gh）]
  → [Step 2: リポジトリ / ブランチ情報の収集]
  → [Step 3: マージ先ブランチの確定]
  → [Step 4: 差分・コミットの収集と要約]
  → [Step 5: 既存 PR の確認（重複防止）]
  → [Step 6: PR テンプレートの読み込み（あれば）]
  → [Step 7: PR タイトル・本文のドラフト生成と確認]
  → [Step 8: リモートへの push 確認]
  → [Step 9: PR の作成]
  → [Step 10: 結果（PR URL）の報告]
  → [Step 11: PR の内容を説明する Artifact の公開]
  → [Step 12: CI の結果確認と対応]
  → [Step 13: 最終報告]
```

**重要**: Step 3（マージ先ブランチ）、Step 7（PR タイトル・本文）、Step 8（push 実行可否）の 3 点はユーザーに提示して承認を得てから進める。加えて Step 12 で CI 失敗に対する修正コミット・push・ジョブ再実行を行う場合も、その都度ユーザーの承認を得る。ユーザーが最初のリクエスト内で明示している項目は、その意図を 1 行で復唱するに留め、往復の確認は省略してよい（例: 「main に PR を作って」→ マージ先は main として即進行）。

---

## Step 1: 実行環境の確認

GitHub 操作に使えるツールを確認し、以下の順で優先する。

1. **GitHub MCP が利用可能か**: 現在のセッションで `mcp__github__create_pull_request`（または同等の PR 作成ツール）が登録されているかを確認する。PR 作成・既存 PR 一覧取得・リポジトリ情報取得ができれば MCP を採用する。
2. **`gh` CLI が利用可能か**: `gh auth status` で認証済みかを確認する。MCP が使えず `gh` が使えればフォールバックとして `gh` を使う。
3. どちらも使えない場合は、`gh auth login` または MCP サーバー設定の案内を出して中断する。

ユーザーへの最初のテキスト出力で、「どちらを使って PR を作成するか」を 1 行で明示すること（例: `GitHub MCP を使って PR を作成します`）。

## Step 2: リポジトリ / ブランチ情報の収集

最初に、ブランチの状態にかかわらず下記「4-1. `.git/info/exclude` への追記」を実行して `.claude/worktrees/` を Git の管理対象外にしておく（冪等なので毎回実行してよい）。

続いて以下の情報を収集する。

```bash
# リポジトリ（owner/repo）の特定
gh repo view --json nameWithOwner -q '.nameWithOwner'
# もしくは
git remote get-url origin

# カレントブランチ名 / HEAD SHA
git branch --show-current
git rev-parse HEAD

# リモート追跡ブランチの状況（push 済みかの判断に使う）
git rev-parse --abbrev-ref --symbolic-full-name '@{u}' 2>/dev/null || echo "(no upstream)"
git status -sb
```

MCP の場合は `mcp__github__get_me` でアクセス可能なユーザーを確認したり、リモート URL から `owner/repo` を推定する。

以下をメモしておく:

- `REPO`（例: `ijufumi/claude-skills`）
- `HEAD_BRANCH`（カレントブランチ名）
- `HEAD_SHA`
- `HAS_UPSTREAM`（リモート追跡ブランチがあるか）
- `AHEAD / BEHIND`（リモートとの差分コミット数。upstream がある場合のみ）

ブランチが `main` / `master` などのベースブランチそのものだった場合は、そのままでは PR を作れない（head と base が同じになるため）。中断せず、以下の手順で自動的に作業ブランチを切り出してから以降の Step を続行する。

1. **変更内容の要約**: `git status --porcelain` と `git diff` / `git diff --cached` を読み、ステージ / 未ステージ / 未追跡ファイルをまとめて「何を変えたか」を 3〜5 語程度の短い英語スラッグに要約する（例: `add-create-pr-skill`, `fix-login-validation`, `update-readme-install`）。
2. **ブランチ名の生成**: リポジトリの既存 PR / 直近ブランチ名の命名規則を `git log --all --pretty='%D' | head -50` や `gh pr list --state all --limit 20 --json headRefName -q '.[].headRefName'` で確認し、プレフィックス（`feat/` / `fix/` / `docs/` / `chore/` 等）を揃える。規則が判別できない場合は `work/` + スラッグを既定とする。
3. **ユーザーへの提示**: 生成したブランチ名を 1 行で提示して承認を取る（例: `作業ブランチとして 'feat/add-create-pr-skill' を作成して続行してよいですか？`）。ユーザーから別名の指示があればそれを採用する。
4. **ブランチ作成（worktree）**: `git switch -c` でカレントを切り替えるのではなく、**`git worktree` で `.claude/worktrees/` 配下に新しい作業ツリーを作成し、そちらに切り替える**。メインの作業ツリーはベースブランチのまま残す。手順は下記「worktree によるブランチ作成」を参照。
5. **コミット可否の確認**: この時点でまだ未コミットの変更がある場合、Step 7 の本文ドラフト提示の直前でユーザーに「この内容でコミットしてから PR 作成してよいですか？」と確認する。勝手に `git commit` しない。承認後にコミットメッセージ案も合わせて提示してから実行する。

### worktree によるブランチ作成

#### 4-1. `.git/info/exclude` への追記（Step 2 の冒頭で毎回実行）

`.claude/worktrees/` が Git の管理対象（未追跡ファイル）として現れないよう、worktree を作る前に `.git/info/exclude` へ追記する。ファイルが存在しなければ作成してから追記する。既に同じ行があれば何もしない（冪等）。

```bash
REPO_ROOT="$(git rev-parse --show-toplevel)"
# .git がファイル（既存 worktree 内など）の場合も正しい exclude を指すよう --git-path で解決する
EXCLUDE_FILE="$(git rev-parse --path-format=absolute --git-path info/exclude)"
mkdir -p "$(dirname "${EXCLUDE_FILE}")"
touch "${EXCLUDE_FILE}"
grep -qxF '.claude/worktrees/' "${EXCLUDE_FILE}" || {
  # 末尾が改行で終わっていない場合に行が連結されないよう改行を補う
  [ -s "${EXCLUDE_FILE}" ] && [ "$(tail -c1 "${EXCLUDE_FILE}")" != "" ] && echo >> "${EXCLUDE_FILE}"
  echo '.claude/worktrees/' >> "${EXCLUDE_FILE}"
}
```

- `.git/info/exclude` はローカル専用の除外設定であり、`.gitignore` と違ってコミットされない。**`.gitignore` には追記しない**。
- この追記はユーザー確認なしで実行してよい（ローカル設定のみで、追記済みなら変化しない）。
- 次の 4-2 の `git stash -u` は ignore / exclude 対象を含めないため、**必ず 4-2 より前に実行する**（`.claude/worktrees/` 配下が stash に巻き込まれるのを防ぐ）。

#### 4-2. worktree の作成と未コミット変更の移動

worktree のディレクトリ名はブランチ名の `/` を `-` に置き換えたもの（例: `feat/add-create-pr-skill` → `.claude/worktrees/feat-add-create-pr-skill`）とする。同名ディレクトリが既に存在する場合は作成せず、ユーザーに別名を確認する。

```bash
BRANCH_NAME="feat/add-create-pr-skill"
WORKTREE_DIR="${REPO_ROOT}/.claude/worktrees/${BRANCH_NAME//\//-}"

# 未コミット変更（未追跡ファイル含む）がある場合のみ stash して worktree 側へ移す
HAS_CHANGES=0
[ -n "$(git status --porcelain)" ] && HAS_CHANGES=1
[ "${HAS_CHANGES}" = 1 ] && git stash push -u -m "create-pr: move to ${BRANCH_NAME}"

# 現在の HEAD を起点に新ブランチ付きの worktree を作成
git worktree add -b "${BRANCH_NAME}" "${WORKTREE_DIR}" HEAD

# worktree 側で stash を復元（ステージ状態も復元する）
[ "${HAS_CHANGES}" = 1 ] && git -C "${WORKTREE_DIR}" stash pop --index
```

- worktree は通常のブランチ切り替えと異なり未コミット変更を引き継がないため、上記のように `stash` → `worktree add` → worktree 側で `stash pop` して変更を移す。結果としてメインの作業ツリー（`main` / `master`）はクリーンな状態に戻る。
- `stash pop` が失敗した場合（コンフリクト等）は stash を削除せずに残したまま中断し、`git stash list` の該当エントリと worktree のパスをユーザーに報告して判断を仰ぐ。
- `git worktree add` が失敗した場合（同名ブランチが既に存在する等）は、stash 済みであればメイン作業ツリーで `git stash pop --index` して元の状態に戻してから、エラー内容をユーザーに報告する。

#### 4-3. 以降の Step の作業ディレクトリ

worktree 作成後は、**以降のすべての Step（コミット・push・PR 作成・CI 対応の修正コミット等）を `WORKTREE_DIR` で実行する**。`cd "${WORKTREE_DIR}"` するか、各 git コマンドに `git -C "${WORKTREE_DIR}"` を付ける。`HEAD_BRANCH` / `HEAD_SHA` は worktree 側の値で更新しておく。

- worktree はスキル終了後も削除しない（CI 修正やレビュー対応で引き続き使うため）。Step 13 の最終報告で worktree のパスと、不要になったときの削除コマンド `git worktree remove "<WORKTREE_DIR>"` を案内する。

> ベースブランチ上に他人の未 push コミットがある可能性は低いが、念のため新ブランチ作成前に `git log origin/${BASE_BRANCH}..HEAD --oneline` で差分コミットの有無を確認しておくとよい。差分があればユーザーに「main にローカル先行コミットが N 件あります。ブランチに移してよいですか？」と 1 行確認する。

## Step 3: マージ先ブランチの確定

ユーザーが明示的にマージ先を指定している場合はそれを採用する（例: 「develop に PR」「base=release/v2」）。指定がない場合は以下の順で自動検出する。

```bash
# リポジトリのデフォルトブランチを取得
gh repo view --json defaultBranchRef -q '.defaultBranchRef.name'

# または origin/HEAD から
git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@'
```

検出ロジック:

1. `gh repo view` / MCP からデフォルトブランチが取れればそれを採用する。
2. 取れなければローカルで `main` → `master` の順にリモート（`origin/<name>`）が存在するかを確認し、最初に見つかったものを採用する。
3. どれも見つからなければユーザーにベースブランチ名を尋ねる。

検出したマージ先を `BASE_BRANCH` として保持する。自動検出した場合は、ユーザーに「マージ先は `main` で進めます。変更する場合は教えてください」と 1 行で伝えてから次に進む（明示指定があった場合は復唱のみでよい）。

`BASE_BRANCH` と `HEAD_BRANCH` が同じ場合は中断する。

## Step 4: 差分・コミットの収集と要約

マージ先との差分を取得し、PR 本文で使う要約を作る。

```bash
# マージベースを計算
MERGE_BASE=$(git merge-base "origin/${BASE_BRANCH}" HEAD)

# コミット一覧（件名 + 本文の1行目）
git log "${MERGE_BASE}..HEAD" --pretty='%h %s' --no-merges

# 変更ファイル一覧（追加/変更/削除）
git diff --name-status "${MERGE_BASE}...HEAD"

# 差分統計（行数・ファイル数）
git diff --stat "${MERGE_BASE}...HEAD"

# 必要に応じて実際のパッチ
git diff "${MERGE_BASE}...HEAD" > /tmp/create_pr_diff.patch
```

以下の観点で要約を作る:

- **何を変えたか**: 機能追加 / バグ修正 / リファクタ / ドキュメント / テスト / CI など分類と、対象モジュール・ファイル群。
- **なぜ変えたか**: コミットメッセージに書かれている動機・背景。推測で補足しすぎない（書かれていなければ「（コミットメッセージから読み取れる範囲で）」と留保する）。
- **どう変えたか**: 実装方針・採用したアプローチ。細かい実装詳細までは書かず、重要な設計判断を中心に。
- **影響範囲**: 破壊的変更、マイグレーション要否、設定追加、依存パッケージ変更の有無。
- **動作確認**: コミットメッセージや差分から読み取れるテスト追加・手動確認の痕跡。やっていないことは書かない。

要約の粒度:

- コミットが 1 件だけ: そのコミットメッセージを基に 1〜3 行で要約。
- コミットが複数ある場合: 「変更の塊」ごとにまとめる。コミット単位で列挙するのではなく、PR としての意図が伝わる構造にする。
- 非常に大きな PR（例: 30 コミット / 50 ファイル超）: 詳細はコミット履歴へのリンクに委ね、PR 本文では主要な変更のみを挙げる。

## Step 5: 既存 PR の確認（重複防止）

同じ `HEAD_BRANCH` → `BASE_BRANCH` の open 中 PR が既に存在する場合、新規作成ではなく既存 PR の更新（ブランチ push のみ）で足りるケースが多い。重複作成を避けるため事前に確認する。

```bash
gh pr list --repo "${REPO}" --state open --head "${HEAD_BRANCH}" --base "${BASE_BRANCH}" \
  --json number,url,title,isDraft
```

MCP の場合は `mcp__github__list_pull_requests` で `head=OWNER:HEAD_BRANCH` / `base=BASE_BRANCH` / `state=open` で検索する。

- 既存 PR が見つかった場合: ユーザーに「既に PR #N が存在します: URL。新規作成せず、このブランチの push だけ行いますか？」と確認する。ユーザーが「はい」なら Step 8 の push のみ行い、Step 9 をスキップして Step 10 で既存 PR のリンクを返す。「新規で作りたい」と言われた場合でも、基本的には同一 head/base の open PR がある間は新規作成できない点を案内する（どうしても新規が必要なら既存 PR を close してから、とユーザーに判断してもらう）。
- 見つからなかった場合: そのまま次に進む。

## Step 6: PR テンプレートの読み込み（あれば）

リポジトリに PR テンプレートがあれば、それを下敷きに本文を組み立てる。優先順位:

1. `.github/PULL_REQUEST_TEMPLATE.md`
2. `.github/pull_request_template.md`
3. `docs/PULL_REQUEST_TEMPLATE.md`
4. `PULL_REQUEST_TEMPLATE.md`

```bash
for f in .github/PULL_REQUEST_TEMPLATE.md .github/pull_request_template.md \
         docs/PULL_REQUEST_TEMPLATE.md PULL_REQUEST_TEMPLATE.md; do
  [ -f "$f" ] && echo "FOUND: $f" && break
done
```

存在する場合は `Read` でテンプレートを読み込み、テンプレートのセクション構成（## Summary / ## Test plan など）に合わせて Step 4 の要約を流し込む。テンプレートの項目で情報が無いものは `(未確認)` や `(該当なし)` と記載する。勝手に埋めない。

存在しない場合は以下の既定テンプレートを使う:

```markdown
## 概要

<Step 4 の要約を 2〜4 行で>

## 変更内容

- <主要な変更 1>
- <主要な変更 2>
- <主要な変更 3>

## 影響範囲 / 注意点

<破壊的変更・マイグレーション・設定追加があれば記載。無ければ「特になし」>

## 動作確認

<コミットから読み取れる範囲で。未確認なら「未実施」>
```

## Step 7: PR タイトル・本文のドラフト生成と確認

PR タイトルのルール:

- 70 文字以内に収める（GitHub UI での視認性優先）。
- リポジトリの既存 PR が Conventional Commits 風（`feat:` / `fix:` / `docs:` 等）を採用していればそれに揃える。直近の PR / コミットタイトルを `git log` で確認してから決める。
- コミットが 1 件だけなら、そのコミットメッセージのサブジェクトを流用してよい。
- 複数コミットなら、PR としての主題を 1 行で表す（コミットの羅列ではなく要約）。

タイトル + 本文のドラフトをユーザーに提示して承認を得る。提示フォーマット（例）:

```
以下の内容で PR を作成します。修正したい箇所があれば指示してください（そのまま OK なら「OK」などと返してください）。
PR 作成後に、内容を説明する Artifact「pr-overview」も PR の Artifacts タブに公開します（PR の閲覧者が見られます）。不要なら教えてください。

マージ先: main ← feat/create-pr-skill
タイトル: feat: PR 作成 skill を追加

本文:
---
## 概要
...
---
```

Artifact の行は、公開手段が無い場合やユーザーが既に不要と伝えている場合は省く。ユーザーが修正を依頼した場合はタイトル・本文を差し替えて再提示する。承認が取れたら次に進む。

## Step 8: リモートへの push 確認

PR を作成するにはリモートにブランチが push されている必要がある。状態ごとに以下のように扱う。

- **upstream なし（未 push）**: `git push -u origin <HEAD_BRANCH>` の実行可否をユーザーに確認してから実行する。
- **upstream あり・ahead > 0（ローカル先行）**: `git push` の実行可否をユーザーに確認してから実行する。
- **upstream あり・ahead = 0・behind = 0**: そのまま Step 9 に進む。
- **upstream あり・behind > 0**: ローカルが遅れている可能性がある。ユーザーに「リモートのほうが先行しています。`git pull --rebase` してから push し直しますか？」と確認する。勝手に `pull` / `rebase` は実行しない。

force push（`--force` / `--force-with-lease`）は**明示的にユーザーが依頼した場合のみ**実行する。既定では通常の push のみ。

push コマンド例:

```bash
# 初回
git push -u origin "${HEAD_BRANCH}"

# 2 回目以降
git push
```

push が失敗した場合はエラー内容をそのまま報告し、ユーザーに対応を委ねる（勝手に force push には切り替えない）。

## Step 9: PR の作成

### MCP の場合（推奨）

`mcp__github__create_pull_request` を呼び出す。主要パラメータ:

- `owner`, `repo`: Step 2 で取得したもの
- `head`: `HEAD_BRANCH`（fork 越しの場合は `OWNER:HEAD_BRANCH` 形式）
- `base`: `BASE_BRANCH`
- `title`: Step 7 で確定したタイトル
- `body`: Step 7 で確定した本文
- `draft`: ユーザーから Draft 指定があれば `true`、既定は `false`
- `maintainer_can_modify`: 既定 `true`（fork からの PR でメンテナが編集可）

### gh CLI の場合（フォールバック）

HEREDOC で本文を渡して改行・特殊文字を安全に扱う。

```bash
gh pr create \
  --repo "${REPO}" \
  --base "${BASE_BRANCH}" \
  --head "${HEAD_BRANCH}" \
  --title "${PR_TITLE}" \
  --body "$(cat <<'EOF'
<Step 7 で確定した本文>
EOF
)"
```

Draft にする場合は `--draft` を付ける。

### 失敗時の扱い

- 既存 PR と head/base が衝突して失敗: Step 5 の確認漏れ。既存 PR のリンクを返す。
- ブランチ未 push で失敗: Step 8 を案内して再実行する。
- 権限エラー: `gh auth refresh` / MCP サーバー設定の見直しを案内する。

失敗内容はユーザーに生のエラーメッセージと合わせて報告する（原因を勝手に推測せず、エラーの事実を伝える）。

## Step 10: 結果（PR URL）の報告

作成した PR の URL をターミナルに明示的に出力し、簡潔なサマリを添える。

出力例:

```
✅ PR を作成しました

- タイトル: feat: PR 作成 skill を追加
- マージ先: main ← feat/create-pr-skill
- URL: https://github.com/ijufumi/claude-skills/pull/42
- 状態: Ready for review
```

Draft で作成した場合は `- 状態: Draft` と記載する。既存 PR が存在したため新規作成をスキップした場合は `(既存 PR を更新しました)` と明示する。

PR URL はこの時点ですぐに報告し、続けて Step 11 の Artifact 公開、Step 12 の CI 確認に進む（Artifact の公開や CI の完了まで URL の報告を遅らせない）。

## Step 11: PR の内容を説明する Artifact の公開

変更の全体像（背景・変更前後の違い・主要な変更・影響範囲・レビューの進め方）を説明するレポートを作り、GitHub の [Pull request artifacts](https://docs.github.com/ja/pull-requests/reference/pull-request-artifacts) として PR の **Artifacts** タブに公開する（claude.ai の Artifact や Actions の workflow artifact ではない）。**実施前に必ず [references/pr-artifact.md](references/pr-artifact.md) を読み、その手順に従う**。公開手段が無い・ユーザーが不要と伝えている・機密らしき値を含む場合は公開せず、理由を 1 行で伝えて Step 12 へ進む。

## Step 12: CI の結果確認と対応

PR 作成（または既存 PR への push）をトリガーに走る CI（GitHub Actions / 外部 CI の status check）の結果を確認し、失敗していれば原因調査と対応を行う。

### 12-1. CI の有無を確認

```bash
# PR に紐づくチェック一覧
gh pr checks "${PR_NUMBER}" --repo "${REPO}"

# ワークフロー定義の有無（参考）
ls .github/workflows/ 2>/dev/null
```

MCP の場合は `mcp__github__pull_request_read`（`method: get_status` / `get_check_runs` 等）で HEAD コミットのチェック状況を取得する。

- チェックが 1 件も無く、`.github/workflows/` も無い: 「この PR には CI が設定されていません」と報告して Step 13 へ進む。
- ワークフローはあるがチェックがまだ登録されていない: push 直後はチェックの登録に数十秒かかることがあるため、少し待ってから再確認する（数回確認しても出てこなければ、トリガー条件（`on:` の branches / paths 等）で対象外の可能性として報告し Step 13 へ）。

### 12-2. CI の完了を待つ

すべてのチェックが完了（success / failure / cancelled / skipped 等）するまで待機する。

```bash
# 完了まで待機（失敗があれば非 0 で終了）
gh pr checks "${PR_NUMBER}" --repo "${REPO}" --watch --interval 30
```

- 長時間かかる CI に備え、Bash の `timeout` を十分に取るか、バックグラウンド実行 + 完了通知で待つ。ポーリング間隔は 30 秒以上とし、短い間隔で何度も問い合わせない。
- 待機の目安は 30 分。超えても終わらない場合は、実行中のチェック名と経過時間を報告し、「引き続き待ちますか？」とユーザーに確認する。
- 待機中に新しいコミットが push された場合は、最新の HEAD SHA のチェックを対象にする。

### 12-3. 結果の判定

| 結果 | 対応 |
|------|------|
| すべて success（skipped / neutral 含む） | Step 13 へ |
| failure / timed_out / action_required あり | 12-4 で原因調査 |
| cancelled のみ | 新しい push による自動キャンセル等の可能性。最新 SHA のチェックを再確認し、最新でもキャンセルされていれば状況を報告してユーザーに判断を仰ぐ |
| pending のまま（承認待ちのワークフロー等） | fork からの PR などでワークフロー実行に承認が必要なケース。勝手に承認せず、状況を報告する |

### 12-4. 失敗原因の調査

失敗したチェックごとに、ログから原因を特定する。

```bash
# 失敗した run の特定
gh run list --repo "${REPO}" --branch "${HEAD_BRANCH}" --limit 10 \
  --json databaseId,name,status,conclusion,headSha

# 失敗したジョブのステップのログのみ取得
gh run view "${RUN_ID}" --repo "${REPO}" --log-failed
```

MCP の場合は `mcp__github__get_job_logs`（`failed_only: true`）等、Actions 系ツールが使えればそれを使う。MCP に Actions ログ取得ツールが無い場合に限り、ログ取得のみ `gh` を併用してよい（その旨を 1 行で伝える）。

ログが長い場合はエラー行（`error`, `FAIL`, `Error:`, `exit code` 等）の前後を中心に読む。外部 CI（CircleCI 等）でログが取得できない場合は、チェックの詳細 URL をユーザーに提示して確認を依頼する。

失敗を以下に分類する:

- **PR の変更に起因する失敗**: テスト失敗・lint / format 違反・型エラー・ビルドエラーなど、今回の差分が原因と判断できるもの。
- **既存の失敗 / PR と無関係な失敗**: ベースブランチでも同じジョブが失敗している（`gh run list --branch "${BASE_BRANCH}"` で確認）、差分と無関係な箇所の失敗。
- **一時的な失敗（flaky / インフラ起因）**: ネットワークエラー・レート制限・ランナーの異常終了・タイムアウトなど、再実行で解消しうるもの。
- **設定・権限の問題**: シークレット未設定、権限不足、fork PR でのシークレット非公開など。

可能であれば、失敗したコマンド（テスト・lint 等）をローカルで再現して原因を確かめる。

### 12-5. 対応方針の提示と実行

調査結果をユーザーに提示し、対応の承認を得てから実行する。提示フォーマット（例）:

```
❌ CI が失敗しました（2 件中 1 件失敗）

- lint (failure): src/foo.ts:12 で未使用変数 'bar'（ESLint no-unused-vars）
  分類: PR の変更に起因
  対応案: 'bar' を削除して修正コミットを push する

この対応で進めてよいですか？
```

分類ごとの対応:

- **PR の変更に起因**: 修正を実装し、ローカルで該当コマンド（テスト / lint 等）が通ることを確認したうえで、コミットメッセージ案を提示してから commit → 通常の `git push`（force push はしない）。push 後は、`references/pr-artifact.md` の 11-3 に従って Artifact も最新の HEAD に更新し、12-2 に戻って再度 CI を待つ。
- **一時的な失敗**: 失敗ジョブのみの再実行を提案する（`gh run rerun "${RUN_ID}" --repo "${REPO}" --failed`）。承認後に実行し、12-2 に戻る。
- **既存の失敗 / PR と無関係**: 修正はせず、その根拠（ベースブランチでも失敗している等）と合わせて報告する。PR 内で直すかどうかはユーザーに判断を委ねる。
- **設定・権限の問題**: コードでは解決できないため、必要な設定（シークレット登録等）を案内して報告に留める。

修正 → push → CI 再確認のループは**最大 3 回**までとする。3 回で解消しない場合は、試した内容と残っている失敗を報告してユーザーに判断を仰ぐ。

## Step 13: 最終報告

CI の結果を含めて最終サマリを出力する。

出力例:

```
✅ PR を作成し、CI はすべて成功しました

- URL: https://github.com/ijufumi/claude-skills/pull/42
- Artifact: pr-overview（PR の Artifacts タブ）
- CI: 3 件成功（lint / test / build）
- CI 対応: lint エラーを修正して 1 コミット追加（abc1234）
```

Step 2 で worktree を作成した場合は `- worktree: .claude/worktrees/<dir>（不要になったら git worktree remove で削除）` の行を追加する。

Artifact を公開しなかった場合は `- Artifact: なし（<理由>）` と記載する。CI が設定されていない場合は `- CI: 設定なし`、未解決の失敗が残っている場合は失敗チェック名・原因・未対応の理由を明記する。

この出力をもってスキルを終了する。レビュー依頼・マージ・追加のコメント投稿までは行わない（必要ならユーザーが別途依頼する）。

---

## セキュリティ / 運用上の注意

- **3 点の確認は必ず実行する**: Step 3（マージ先ブランチ）、Step 7（タイトル・本文）、Step 8（push 可否）。初回リクエストで明示されている項目のみ 1 行の復唱で省略してよい。
- **CI 対応も承認制**: Step 12 での修正コミット・push・ジョブ再実行は、都度ユーザーの承認を得てから行う。テストを削除・スキップしたり lint ルールを無効化したりして CI を通すような修正は、ユーザーの明示指示がない限り行わない。
- **force push は勝手にやらない**: 既定は通常 push。`--force` / `--force-with-lease` はユーザーの明示指示がある場合のみ。
- **勝手なブランチ操作をしない**: `git pull` / `git rebase` / `git reset` / ベースブランチの `git merge` などはユーザー承認なしに実行しない。behind の場合は状況を報告して判断を仰ぐ。
- **Artifact は PR の閲覧者に見える**: Step 7 で公開を伝えて承認を得てから公開する。`gh` 拡張機能のインストールもユーザーの承認を得てから行う。
- **PR 本文・Artifact に機密を書かない**: 差分に API キー・パスワード・トークンらしき文字列が含まれていた場合は、本文にも Artifact にも転記せず、ユーザーに「機密らしき値が差分に含まれています。PR 作成前に履歴から除去を推奨します」と警告する。
- **存在しない事実を書かない**: 動作確認・テスト追加など、コミット・差分から読み取れない内容は PR 本文にも Artifact にも書かない。「未確認」「該当なし」と素直に記載する。
- **言語**: リポジトリの既存 PR の言語（英語 / 日本語）に揃える。直近の PR を数件参照して判断する。明確でなければユーザーの対話言語に合わせる。
- **MCP と gh の混在回避**: 同じセッション内では原則どちらか一方に統一する（例外: MCP に CI ログ取得手段が無い場合の Step 12 のログ取得、MCP に Artifact の公開手段が無い場合の Step 11 の公開のみ）。

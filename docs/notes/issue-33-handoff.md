# 引き継ぎ: #33 文書の版と違う版の XSD で検証しないようにする

- 書いた日: 2026-11-30（JST）
- 対象の Issue: [shuji-bonji/s1000d-stack#33](https://github.com/shuji-bonji/s1000d-stack/issues/33)
- 状態: 実装しました（2026-11-30 17:40 JST）。ローカルにコミット済みで、push と npm の公開はまだです。実装の内容と残りは「9. 実装の記録」にあります。

> [!NOTE]
> 1〜8 は、実装の前（2026-11-30 17:10 JST）に書いた内容のままです。「未決定」と書いた項目は、9 で決まっています。

## 1. 決まったこと

> [!IMPORTANT]
> 案 B で進めます。文書の版と違う版の XSD しか無いときは、検証せずに `schema-not-found` を返します。
> あわせて、足りない版の配布物の入手を利用者に促す仕組みを作ります。

決めた理由は次のとおりです。

- Issue 4.0 の文書が従うのは Issue 4.0 の XSD です。Issue 7 の XSD に通っても、Issue 4.0 に沿っていることは分かりません。
- 今は、この場合に `status: "valid"` が返ります。`verification.target.issue`（`4.0`）と `verification.schema.issue`（`7`）を見比べない限り、別の版で検証したことに気付けません。
- 案 A（選び方は変えず、注記を足す）は、`status` が `valid` のまま残ります。`status` だけを見る利用者や Skill は「検証済み」と受け取るので、採りません。
- 利用者の指摘: Issue 7 の配布物だけを置いて Issue 4.x の文書を扱うのは、参照するべき基準を使っていない状態です。ツールは、その状態を「検証できていない」と返し、必要な版を伝えるべきです。

## 2. 今の動き（確かめた内容）

対象のコードは `lib/s1000d-core/src/verify/schemas.ts` の `locateXsd`（227 行目から）です。

| `xml_schema_flat/` の候補 | 今の動き |
|---|---|
| 0 個 | `no-schema-dir` で断ります |
| 1 個 | 版を比べずに、その候補を使います。関数のコメントは「候補が 1 つなら版が読めなくてもそれを使う（版の食い違いは結果に `issue` として返すだけ）」です |
| 複数 | `schemaLocation` の版と `brex.xsd` から読んだ版が一致する候補を使います。一致する候補が無ければ `issue-mismatch` で断ります |

- この動きは `lib/s1000d-core/src/verify/verify.test.ts` 96 行目のテスト「候補が 1 つなら版が合わなくてもそれを使う。XSD や schemaLocation が無ければ理由を返す」で固定されています。
- `locateXsd` を呼んでいるのは、core の `src/verify/verify.ts` と、verify-mcp の `src/tools/handlers.ts` です。
- `docs/design/verify-mcp.md` の検証状態の表は、「版が合う XSD が無い」を `schema-not-found` に挙げています。候補が 1 個のときの今の動きは、この表と合っていません。
- writer-mcp の注記（`src/tools/handlers.ts` の `issueNotes`）は、版を指定して組み立てる 3 か所（288・470・1324 行目）だけにあります。`edit_data_module`・`start_revision`・`add_reason_for_update`・`release_issue`・`apply_fixes` には注記がありません。

## 3. 実装で行うこと

### 3.1 core（`lib/s1000d-core`）

1. `locateXsd` を変えます。候補が 1 個でも、文書の版（`options.issue ?? loc.issue`）と候補の版（`SchemaDir.issue`）の両方が読めて、値が違うときは `issue-mismatch` で断ります。
2. 断るときのメッセージに、文書の版・見つかった XSD の版・足りない版を書きます。
3. `verify.test.ts` 96 行目のテストを書き換えます。
4. CHANGELOG に書きます。既存の結果が変わるので、版は `0.24.0` を想定しています。

> [!WARNING]
> 候補が 1 個で、候補の版が読めない（`SchemaDir.issue` が `undefined`）ときと、文書の版が読めないときの扱いは、まだ決めていません。
> 今のコメントは「版が読めなくても使う」と書いています。この場合は使い続けて注記を返す、という形が候補です。実装の前に利用者へ確かめてください。

### 3.2 足りない版の入手を促す仕組み

利用者の要望です。形はまだ決めていません。次の材料から設計してください。

- `schema-not-found` の応答に、何が足りないかを機械で読める形で入れます。例: `{ needed: "4.0", found: ["7"] }`。
- 利用者が次に行う操作を文で案内します。配布物をどこに置くか（`S1000D_SPEC_ROOT` などの指定のしかた）と、verify-mcp の `list_schemas` で今見えている版を確かめる方法です。
- 配布物の入手先の書き方は、公式の配布元を一次資料で確かめてから決めてください。推測で URL を書かないでください。
- Skill（`s1000d-publish`・`s1000d-review`・`experience-to-s1000d`）は、`schema-not-found` で理由が版の食い違いのときに作業を止め、足りない版を利用者に伝える手順にします。

### 3.3 verify-mcp・writer-mcp・Skill

| リポジトリ | 今の版 | core への依存 | 行うこと |
|---|---|---|---|
| `mcp/s1000d-verify-mcp` | 0.12.0 | `^0.20.0` | 依存を上げます。`validate_schema`・`verify_data_module`・`verify_csdb`・`suggest_fixes` の応答とテストを直します |
| `mcp/s1000d-writer-mcp` | 0.13.0 | `^0.23.0` | 依存を上げます。下の「書き込みの扱い」を決めて直します |
| `mcp/s1000d-reader-mcp` | 0.18.0 | `^0.21.0` | 検証を返さないなら変更は不要です。確かめてください |
| Skill 3 つ | — | — | 3.2 の手順を足します |

**書き込みの扱い（未決定）**: `release_issue` は XSD のエラーがあれば `schema-invalid` で書きません（D-44 の RL-7）。`schema-not-found` のときに書くかどうかは、今のコードを読んで確かめていません。writer-mcp の説明文は「`schema-not-found` と `not-run` は `valid` ではない」と書いています。発行は取り消しにくい操作なので、版の食い違いによる `schema-not-found` のときは書かない、という案を利用者に示して決めてください。

### 3.4 文書とサイト

- `docs/design/verify-mcp.md` の検証状態の表を、実装に合わせて確かめます。
- `docs/DECISIONS.md` に決定を足します（次の番号は D-45）。
- サイト（`site/src/content/docs/{ja/,}mcp/verify-mcp.md` など）と Stack リファレンスを直します。
- #33 の本文を B に書き直すか、決定のコメント（2026-11-30 に記入済み）で足りるとするかを決めます。

## 4. #33 とは分けるもの

- **BREX の同じ形の食い違い**: Issue 4.0 の文書を、`brexDmRef` をたどった先の Issue 7 の既定 BREX で照合して `passed` と返します。同じ理由で「照合していない」と返すのが筋ですが、BREX は文書の `brexDmRef` で決まるので、XSD とは仕組みが違います。別の Issue に起票する提案をしました。利用者の返事はまだです。
- **評価フォルダー**: `/Users/bonji/s1000d-stack-eval/work/RELEASE-2/` は、Issue 7 の配布物だけで Issue 4.0 の文書を確かめた写しです。B の実装後は、Issue 4.0 の配布物を指定してやり直します。

## 5. リポジトリの状態（2026-11-30 17:10 JST）

| リポジトリ | 状態 |
|---|---|
| hub（s1000d-stack） | `8263311`。この引き継ぎ文書のコミットを除いて、origin/main と同じです |
| `lib/s1000d-core` | 0.23.0。`b5a4eed`（Issue 4.x の配布物つきのテスト）が未 push です |
| `mcp/s1000d-writer-mcp` | 0.13.0。origin/main と同じです |
| `mcp/s1000d-verify-mcp` | 0.12.0。origin/main と同じです |
| `mcp/s1000d-reader-mcp` | 0.18.0。origin/main と同じです |
| `skill/s1000d-publish-skill` | 0.6.0。origin/main と同じです |

Issue の状態: #29・#30・#31・#32 は閉じました。#15 は一覧として開いたままです（1 件目にチェック済み）。#33 が開いています。

## 6. ほかに残っていること

- **push**: core の `b5a4eed` と、hub のこの文書のコミット。push は利用者が Mac で行います。
- **Project「S1000D Stack」の文書が古い**: `docs/DECISIONS.md`（D-44 が無い）、`docs/design/core-release-issue.md`（「実装の記録」以降が無い）、`docs/ROADMAP.md`、`docs/design/core-revision.md`。`DECISIONS.md` は 25,000 トークンを超えていて、チャットからは `project_write` で書き込めませんでした。利用者が Project の画面から差し替えるか、ファイルを分ける必要があります。
- **未着手**: `buildDataModule` の `issuePolicy` が Issue 4.x でも `999` の次を `1000` と書くこと、英語の訳の採点、#15 の残り 9 件。

## 7. 作業のしかた（次のチャット向け）

- `device_bash` は Mac 上の Linux VM です。接続フォルダーは `$HOME/mnt/s1000d-stack`・`$HOME/mnt/shuji-bonji`・`$HOME/mnt/s1000d-stack-eval` です。
- Mac の `node_modules` を VM で使いません。`/var/tmp/vmroot-$(id -u)/<repo>` に rsync して `npm ci` します。`TMPDIR=/var/tmp/t-$(id -u)`、`npm_config_cache=/var/tmp/npm-cache-$(id -u)` を指定します（`$HOME` のディスクは満杯です）。
- VM は呼び出しの間に作り直されることがあります。コマンドの先頭に `set -e` と `mkdir -p` を置きます。バックグラウンドのプロセスは呼び出しの終了で止まるので、テストは前面で `timeout` を付けて実行します。
- 4 つの Issue の配布物を使うテストは、`S1000D_SPEC_ROOT` を指定して実行します。core は 491 件が通る状態です（スキップなし）。
- コミットは署名なし（`git -c commit.gpgsign=false commit`）で行い、作者は `git log -1` の名前とメールを環境変数で渡します。コミットの直前に `device_request_delete_permission` で `/Users/bonji/workspace/shuji-bonji/s1000d-stack` の削除の許可を取ります。許可が無いと `.git` に `.lock` が残ります。
- GitHub の Issue は、クラウド側の `gh api`（REST）で `shuji-bonji/s1000d-stack` に作成・更新できます。
- push と npm の公開は、利用者が Mac で行います。公開の順は core → verify-mcp・writer-mcp → claude-plugins → Skill → hub（`generate-stack.mjs`・`generate-reference.mjs`）です。
- S1000D の判断は推測せず、MCP・Skill や一次資料で確かめます。仕様書の文章は写しません（D-03）。
- `docs/` は、ローカルと Project の両方に同じ内容を置きます。

## 8. 関連する文書

- `docs/design/verify-mcp.md` — 検証状態の表
- `docs/design/core-release-issue.md` — 発行の操作の設計（RL-7）
- `docs/notes/issue-4.0-4.1-survey.md`・`docs/notes/issue-4.2-survey.md` — 版ごとの違いの調査
- `docs/notes/u08-xsd-validation.md` — XSD の検証の調査

## 9. 実装の記録（2026-11-30 17:40 JST）

### 決まったこと

実装の前に、利用者が次の 3 つを決めました。決定は `docs/DECISIONS.md` の D-45 にあります。

| 未決定だった項目 | 決定 |
|---|---|
| 候補が 1 個で、文書の版か XSD の版が読めないとき（3.1） | その XSD で検証し、`schema.issueNotCompared`（`document` / `schema` / `both`）と注記を返します。断りません |
| 版の食い違いによる `schema-not-found` のときの書き込み（3.3） | writer-mcp のすべてのツールが書きません。`writeSkipped.reason` は `schema-issue-mismatch` で、`allowInvalid` でも書きません。XSD が 1 つも無い環境（`no-schema-dir`）は、これまでどおり書きます |
| BREX の同じ形の食い違い（4） | [#34](https://github.com/shuji-bonji/s1000d-stack/issues/34) に起票しました。実装はしていません |

### 変えたもの

| リポジトリ | 版 | 変えたこと |
|---|---|---|
| `lib/s1000d-core` | 0.23.0 → 0.25.0（0.24.0 は公開していません。手で 0.24.0 に上げたあとに `npm version minor` が重なりました） | `locateXsd` は、候補が 1 個でも版が違えば `issue-mismatch` で断り、`missingIssue`（`{ needed, found }`）を返します。`VerificationStatus.schema` に `missingIssue` と `issueNotCompared` を足しました。注記の文を作る `schemaIssueNotes`・`missingIssueHowTo` と、入手先の `S1000D_DOWNLOADS_URL` を足しました |
| `mcp/s1000d-verify-mcp` | 0.12.0 → 0.13.0（CHANGELOG のみ。`npm version` はまだ） | `_notes` に、足りない版と配布物を置くまでの操作を書きます。`verify_csdb` に `missingSchemaIssues` と `totals.schemaIssueMismatch` を足しました。`list_schemas` の `example` は、見つかった先頭の版を例にします |
| `mcp/s1000d-writer-mcp` | 0.13.0 → 0.14.0（同上） | 版の食い違いのときは、どのツールも書きません。`convert_manual` は原本もコピーしません。注記は `src/server.ts` の `responseText` で足します。古い注記（`issueNotes`）は無くしました |
| `mcp/s1000d-reader-mcp` | 0.18.0 → 0.19.0（同上） | reader も `verification` を返すので、依存を上げ、同じ注記を足しました |
| Skill 4 つ | publish 0.7.0、experience-to-s1000d 0.1.6、review 0.1.3、translate 0.1.3 | `schema.missingIssue` があれば作業を止め、足りない版と操作を伝える手順を足しました。引き継ぎでは 3 つでしたが、`s1000d-translate` も `apply_segments` で書き込むので、同じ手順を足しました |
| hub | — | D-45、`docs/design/{verify,writer,reader}-mcp.md`、サイトの MCP 3 ページと Skill 4 ページ（ja・en） |

入手先は、`https://s1000d.org/` の「S1000D Downloads」のリンク先（`https://users.s1000d.org/`）を、2026-11-30 に確かめて書きました。

### 確かめたこと

- core: 配布物つき（`S1000D_SPEC_TESTS=1`、`S1000D_SPEC_ROOT`、`S1000D_SPEC_DIR=…/issue-7`）で 496 件が通りました（スキップなし。実装の前は 491 件）。
- verify-mcp 52 件、writer-mcp 88 件、reader-mcp 45 件（どれも配布物つき、スキップなし）。型検査・eslint・prettier も通りました。
- 評価フォルダーの `work/RELEASE-2/` の DM（Issue 4.0）は、Issue 7 の配布物だけを指すと `schema-not-found`（`missingIssue: { needed: "4.0", found: ["7"] }`）、`specs/s1000d` の全体を指すと Issue 4.0 の XSD で `valid` になりました。

### 残っていること

- **公開の順**: core は 0.25.0 として公開済みです（2026-11-30 18:05 JST）。verify・writer・reader の依存は `^0.25.0` にしました → `npm version minor` → 公開 → claude-plugins → Skill → hub の `generate-stack.mjs`・`generate-reference.mjs`（ツールの説明文が変わったので、Stack リファレンスの `.md` が変わります）。
- **#33 を閉じる**: 公開の後に閉じます。実装の内容を #33 にコメントするかは、利用者が決めます。
- **評価フォルダー**: `work/RELEASE-2/` を、Issue 4.0 の配布物を指定してやり直します。
- **Project の文書**: この文書と `docs/design/verify-mcp.md` は Project に書きました。`docs/DECISIONS.md`（D-45）は大きさの上限で書けていません。`docs/design/writer-mcp.md`・`reader-mcp.md` は 1 文ずつの変更で、Project には書いていません。
- **#34**（BREX）: 条件の確認から始めます。


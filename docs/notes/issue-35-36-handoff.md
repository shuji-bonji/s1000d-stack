# 引き継ぎ: #35 新しく作るときの S1000D の Issue の設定、#36 英字の付いたパッチの版の読み取り

- 書いた日: 2026-11-30 23:58（JST）
- 対象の Issue: [shuji-bonji/s1000d-stack#35](https://github.com/shuji-bonji/s1000d-stack/issues/35)、[#36](https://github.com/shuji-bonji/s1000d-stack/issues/36)
- 状態: 方針を決め、Issue を起票しました。実装は始めていません。

次のチャットは、この文書と #35・#36、`docs/DECISIONS.md` の D-45・D-46 を読めば作業を始められます。

> [!NOTE]
> この文書では、仕様書と XSD の版を「S1000D の Issue」、データモジュール自身の版を「発行番号」「発行情報」（`issueInfo` の `issueNumber` と `inWork`）と書き分けます。2 つは互いに独立しています。

## 1. 決まったこと（D-46）

> [!IMPORTANT]
> CSDB は、S1000D の Issue の違うオブジェクトが同居し得るものとして扱います。別の Issue への書き換えは、当面想定しません。

| 項目 | 決定 |
|---|---|
| CSDB の前提 | S1000D の Issue の違うオブジェクトが同居し得る。Issue は CSDB オブジェクト 1 件ごとに読み、検証もその単位で行う |
| 既存のオブジェクト | そのままの Issue で読み、検証し、編集する。プロジェクトが使う Issue と照らして編集や発行を断ることはしない |
| 別の Issue への書き換え | 作らない。S1000D Stack の中では起きない事象として扱う。意識するのは、CSDB に接続する IETM / IETP Editor の段階から |
| 新しく作るとき | 設定で既定の Issue を決められるようにする。引数 `issue` を省いたときに設定の値で作る。設定が無ければ、今と同じ Issue 7（#35） |
| パッチの版 | `4.0`・`4.0.1`・`4.0.2` は、それぞれ別の Issue として扱う。英字の付いたパッチ（`4.1.A`）も区別して読めるように直す（#36） |

採らなかった案（理由は D-46 にあります）:

- プロジェクトが使う Issue を宣言し、違う Issue への書き込みを既定で断る案。
- CSDB の設定の変更に合わせて、全体を別の Issue に変換する案。

## 2. 進め方

#35 と #36 は、どちらも core の Issue の読み取りに関わります。**1 回の core の版上げにまとめて実装します**（版上げのたびに、MCP 3 つの依存の更新と公開が付いてくるためです）。

順番は、#36 の調査 → #36 の実装 → #35 の実装 → MCP → Skill → 文書、を提案します。#36 は既存の結果が変わるので、先に調べます。

## 3. #36 英字の付いたパッチの版

### 今の動き（確かめた内容）

| 入力 | 今の読み方 | 読んでいる場所 |
|---|---|---|
| 文書の `xsi:noNamespaceSchemaLocation` の `S1000D_4-1-A` | `4.1` | `lib/s1000d-core/src/schema-location.ts` の `parseSchemaLocation`（正規表現 `S1000D_(\d+(?:-\d+)*)`） |
| `brex.xsd` の URL の `S1000D_4-1-A` | `4.1` | `lib/s1000d-core/src/verify/schemas.ts` の `readIssueFromXsd`（`S1000D_([0-9]+(?:-[0-9]+)*)`） |
| `S1000D_4-0-2`（数字のパッチ） | `4.0.2` | 同上。区別できています |

- `isIssueString` は `^\d+(\.\d+)*$` で、`4.1.A` を版として受け付けません。`compareIssues`・`buildSchemaLocation` も数字だけを前提にしています。
- `readIssueFromXsd` は、本文の `Issue number: 4.0` と URL の `S1000D_4-0-2` が食い違うとき、URL のほうが細かければ URL を使います（Patch 4.0.2 のための処理）。Patch 4.1.A の `brex.xsd` は、本文が `Issue number: 4.1`、URL が `S1000D_4-1-A` です。

### 配布物で確かめたこと（2026-11-30）

`specs/s1000d/` の下の `xml_schema_flat/`（`brex.xsd` があるもの）:

| 配布物 | フォルダー | `Issue number:` | URL の版 |
|---|---|---|---|
| Issue 4.0 | `patches/4.0.1/S1000D_4-0-1_20090417/` | 4.0.1 | `4-0-1` |
| | `patches/4.0.2/S1000D_4-0-2_20130913/` | 4.0 | `4-0-2` |
| | `xml-schema-package/Schemas/`、`data-dictionary/…/Files/` | 4.0 | `4-0` |
| Issue 4.1 | `patches/Patch 4.1.A/` | 4.1 | `4-1-A` |
| | `data-dictionary/Files/` | 4.1 | `4-1` |
| Issue 4.2 | `xml-schema-package/`、`data-dictionary/…/Files/` | 4.2 | `4-2` |

パッチの版を宣言している文書は、既定 BREX のデータモジュールだけでした（7 件）。

| 宣言 | ファイル |
|---|---|
| `S1000D_4-0-1` | `issue-4.0/patches/4.0.1/DMC-S1000D-A-04-10-0301-00A-022A-D_005-00_EN-US.XML`、`issue-4.0/bike-data-set/` の同名 |
| `S1000D_4-0-2` | `issue-4.0/patches/4.0.2/DMC-S1000D-D-04-10-0301-00A-022A-D_006-00_EN-US.XML` |
| `S1000D_4-1-A` | `issue-4.1/patches/` の `Patch 4.1.A`（`_010-00`）、`Patch 4.1.B`（`_011-00`）、`Patch 4.1.C`（`_012-00`）、`Patch 4.1.E`（`_013-00`）。DMC は `DMC-S1000D-E-04-10-0301-00A-022A-D` |

仕様書（Issue 7）の Chap 7.3.1.4 Para 2 は、パッチを版の番号の 2 番目の位置に付く英字で表すと書いています（例は Issue 6.A）。s1000d.org の「S1000D Downloads」のページは、Issue 4.1 より前のパッチは 3 番目の位置の数字で表していた、と書いています。

### 実装の前に確かめること

- Patch 4.1.B・4.1.C・4.1.E の既定 BREX が `S1000D_4-1-A` を宣言している理由。XSD を変えていないパッチで、XSD は Patch 4.1.A のものを使い続ける、という読みが候補です。配布物の中の説明の文書で確かめてください。
- `4.1` と `4.1.A` の前後の比べ方（`compareIssues`）。`4.1` < `4.1.A` < `4.2` とするのが候補です。
- 版ごとの条件の表（`src/issue-rules.ts` の `issueRulesFor`）が、`4.1.A` を `4.1` と同じ条件で扱うこと。
- Issue 4.1 の配布物に、XML Schema Package の `xml_schema_flat/` が見当たらなかった理由（上の表は `brex.xsd` を `find` で探した結果で、中身が同じ写しをまとめる前のものです。`list_schemas` の結果と照らしてください）。
- Issue 5.0・6 の配布物は手元にありません（`specs/s1000d/archives` に zip があるかは未確認です）。

### 影響

既存の結果が変わります。Issue 4.1 の配布物を置いた環境で、`4.1.A` を宣言した既定 BREX の検証に使う XSD が、Patch 4.1.A のものになります。`4.1` を宣言した文書は、Patch 4.1.A の XSD を使わなくなります。同じ版で中身の違う XSD のフォルダーを選ぶ仕組み（`S1000D_SCHEMA_DIR`、verify-mcp 0.12.0、#25）との関係も確かめてください。

## 4. #35 新しく作るときの S1000D の Issue の設定

### 今の動き

- `build_data_module`・`convert_manual`・`create_comment` は、引数 `issue` を省くと Issue 7 で作ります。既定値は core の `DEFAULT_BUILD_ISSUE`（`src/schema-location.ts`）です。
- writer-mcp は、引数を `src/tools/handlers.ts` の `issueArg` で読みます。
- 設定は core の `resolveStackConfig`（`src/stack-config.ts`）が決めます。今あるのは `specDir`・`csdbDirs`・`schemaDirs` です。読む順番は、環境変数、次に設定ファイル（`~/.config/s1000d-stack/config.json`）です。`schemaDirs` を足したときの形（core 0.19.0〜0.20.0）が手本になります。

### 行うこと

- 設定に、新しく作るときの既定の Issue を足します。名前は実装のときに決めます（案: 設定ファイルの `"defaultIssue": "4.2"`、環境変数 `S1000D_DEFAULT_ISSUE`）。
- `issue` を省いたときは、設定の値で作ります。設定が無ければ Issue 7 です。引数を渡したときは、引数が優先します。
- 応答の `_notes` に、どの Issue で作ったかと、それが引数・設定・既定のどれで決まったかを書きます。

### 例外

| 場合 | 扱い |
|---|---|
| 設定の値が Issue として読めない | 設定の誤りとして注記し、使わない（Issue 7 で作る） |
| 設定した Issue の配布物が置かれていない | 作るが、XSD の検証は `schema-not-found`（`missingIssue`）になり、書き込まない（#33、D-45） |
| 設定した Issue では置けないものを下書きが含む | 今と同じく、組み立てずに入力の誤りを返す（D-43） |

### 行わないこと

- 既存のオブジェクトの Issue と設定を照らして、編集や発行を断ること。
- CSDB を別の Issue に変換すること。

### 影響する場所

| 場所 | 内容 |
|---|---|
| core | `resolveStackConfig`、作る側（`buildDataModule`・`buildComment`）の既定値 |
| writer-mcp | 上の 3 つのツールと `_notes`、設定の注記（`configNotes`） |
| verify-mcp・reader-mcp | 作る処理が無いので、依存を上げるだけの見込みです。確かめてください |
| Skill | `s1000d-publish`・`experience-to-s1000d`・`s1000d-review`（comment DM）の手順。「CSDB にある Issue を確かめる」と「設定があればそれで作られる」を書きます |
| 文書 | `docs/design/writer-mcp.md`、サイトの writer-mcp のページ（ja・en）、Stack リファレンス |

## 5. 仕様書で確かめたこと（Issue 7）

| 場所 | 内容 |
|---|---|
| Chap 2.5.1 Para 2.1.3（BRDP-S1-00003） | 使う S1000D の Issue を決めるのはプロジェクト。文面は、1 つでも複数でも選べる書き方。統一は S1000D の決まりではない |
| Chap 2.5.1 Para 2.1.2 | 決定の例。組織の例は「Issue 4.0 以上で作る」、プロジェクトの例は、基礎にする Issue と別の Issue から採る決まりを組み合わせるもの |
| Chap 7.4.3 Para 2.2 | 前の Issue で作ったパブリケーションは「S1000D のレガシー」。PM から `externalPubRef` で参照できるが、望ましいのは現在の基準に合わせて作り直すこと。IETP に含めるには、表示するソフトウェアがそれを読めることが条件 |
| Chap 7.3.1.4 | 前の Issue との非互換をまとめ、既存の CSDB を変換する影響を見積もるための章。パッチは 2 番目の位置の英字で表す |
| Chap 4.10.3 への参照がある箇所 | 既定 BREX とビジネスルールのひな形の DMC は、Issue ごとにシステム差異コードが違う。配布物では Issue 4.0 が `A`・`D`、Issue 4.1 が `E`、Issue 7 が `J` |

確かめていないこと:

- 「PM の Issue が、指す先の DM の Issue を決める」という決まりは、本文の語句の検索では見つかりませんでした。Chap 4.9 と Chap 7.4.1 は通読していません。
- 適用性の表（ACT・CCT・PCT）の Issue ごとの違い。
- Issue だけを変えて技術的な内容を変えない書き直しで、発行番号を上げる必要があるか。

仕様書の本文は、`pdftotext -layout "specs/s1000d/issue-7/S1000D Issue 7.pdf"` で文字にして検索しました（VM の `/var/tmp/t-$(id -u)/s7.txt`。VM が作り直されると無くなります）。BRDP の一覧は `specs/s1000d/issue-7/business-rules-decision-point-index/` の xlsx です。

## 6. リポジトリの状態（2026-11-30 23:58 JST）

| リポジトリ | 版 | 状態 |
|---|---|---|
| `lib/s1000d-core` | 0.25.0（0.24.0 は公開していません） | origin/main と同じ |
| `mcp/s1000d-verify-mcp` | 0.13.0 | origin/main と同じ |
| `mcp/s1000d-writer-mcp` | 0.14.0 | origin/main と同じ |
| `mcp/s1000d-reader-mcp` | 0.19.0 | origin/main と同じ |
| `mcp/s1000d-brex-mcp` | 0.9.1 | 今日は触っていません |
| Skill 4 つ | publish 0.7.0、experience-to-s1000d 0.1.6、review 0.1.3、translate 0.1.3 | origin/main と同じ |
| hub（s1000d-stack） | — | D-46 のコミットと、この文書のコミットが未署名・未 push です |

Issue の状態: #33 は閉じました。開いているのは #34（BREX の版）、#35、#36 と、以前からの #11・#13・#15〜#18・#22 です。

## 7. ほかに残っていること

- **#34**（BREX）: 文書の S1000D の Issue と違う Issue の既定 BREX で照合した結果が `passed` として返ります。条件の確認から始めます。既定 BREX の DMC が Issue ごとに違うこと（5 の表）が材料になります。
- **評価フォルダー**: `/Users/bonji/s1000d-stack-eval/work/RELEASE-2/` を、Issue 4.0 の配布物を指定してやり直します。
- **Project の文書**: `docs/DECISIONS.md`（D-45・D-46）は、大きさの上限でチャットからは書けません。利用者が Project の画面から差し替えるか、ファイルを分ける必要があります。`docs/design/writer-mcp.md`・`reader-mcp.md`（#33 での 1 文ずつの変更）も未反映です。
- **以前からの未着手**: `buildDataModule` の `issuePolicy` が Issue 4.x でも `999` の次を `1000` と書くこと、英語の訳の採点、#15 の残り 9 件。

## 8. 作業のしかた（次のチャット向け）

- `device_bash` は Mac 上の Linux VM です。接続フォルダーは `$HOME/mnt/s1000d-stack`・`$HOME/mnt/shuji-bonji`・`$HOME/mnt/s1000d-stack-eval` です。
- Mac の `node_modules` を VM で使いません。`/var/tmp/vmroot-$(id -u)/<repo>` に rsync して `npm ci` します。`TMPDIR=/var/tmp/t-$(id -u)`、`npm_config_cache=/var/tmp/npm-cache-$(id -u)` を指定します（`$HOME` のディスクは満杯です）。
- **VM は呼び出しの間に作り直されます**（今日は 1 回、`/var/tmp/vmroot-…` が無くなりました）。コマンドの先頭に `set -e` と `mkdir -p` を置き、無ければ rsync と `npm ci` からやり直します。テストは前面で `timeout` を付けて実行します。
- 配布物を使うテストは、`S1000D_SPEC_TESTS=1`、`S1000D_SPEC_ROOT=$HOME/mnt/s1000d-stack/specs/s1000d`、`S1000D_SPEC_DIR=$HOME/mnt/s1000d-stack/specs/s1000d/issue-7` の 3 つを指定します。`S1000D_SPEC_DIR` を省くと、Bike Samples を使うテストが 0 件を読んで落ちます。今の件数は、core 496、verify-mcp 52、writer-mcp 88、reader-mcp 45 です（スキップなし）。
- core を変えたあと、公開の前に MCP で試すときは、VM で core を `npx tsc` して `npm pack` し、MCP の `node_modules/@shuji-bonji/s1000d-core` に展開します。
- **`package.json` の版は、core も MCP も手で上げません。** CHANGELOG の見出しだけを書き、版上げは利用者の `npm version` に任せます（今日、core を手で 0.24.0 に上げたところへ `npm version minor` が重なり、0.25.0 として公開されました）。Skill は `.claude-plugin/plugin.json` を手で上げます。
- MCP の依存は、`package.json` を `^0.x.0` に書き換えます。0.x の `^` は次のマイナーを受け付けないので、core の版が決まってから書きます。`package-lock.json` は、core の 4 行（依存の指定・版・`resolved`・`integrity`）だけを書き換えます。VM の npm（10 系）で `npm install` すると、Mac の npm が書いた `libc` の項目が消えるので、VM で作り直した lock はコミットしません。
- コミットは署名なし（`git -c commit.gpgsign=false commit`）で行い、作者は `git log -1` の名前とメールを環境変数で渡します。**コミットの直前に、毎回 `device_request_delete_permission` で `/Users/bonji/workspace/shuji-bonji/s1000d-stack` の削除の許可を取ります**（「セッションの間有効」と返りますが、今日は途中で切れました）。許可が無いと `.git` に `.lock` が残り、Mac の git が失敗します。残ったら、許可を取り直して消します。
- GitHub の Issue は、クラウド側の `gh api`（REST）で作成・更新できます。最初に `add_repo`（`shuji-bonji/s1000d-stack`、`access: "push"`）が要ります。Issue の作成・コメント・クローズは、利用者の指示を受けてから行います。
- push と npm の公開は、利用者が Mac で行います。公開の順は core → verify-mcp・writer-mcp・reader-mcp（`npm version minor`、`mcp-publisher publish`）→ claude-plugins → Skill → hub（`generate-stack.mjs --readme`、`generate-reference.mjs collect` と `render`）です。
- S1000D の判断は推測せず、MCP・Skill や一次資料で確かめます。仕様書の文章は写しません（D-03）。
- `docs/` は、ローカルと Project の両方に同じ内容を置きます。

## 9. 関連する文書

- `docs/DECISIONS.md` — D-45（#33）、D-46（この引き継ぎの決定）、D-41〜D-43（Issue 4.x への対応）
- `docs/notes/issue-33-handoff.md` — #33 の実装の記録
- `docs/design/verify-mcp.md` — 検証状態の表と、XSD の選び方
- `docs/design/writer-mcp.md` — 書き込みの条件
- `docs/notes/issue-4.0-4.1-survey.md`・`docs/notes/issue-4.2-survey.md` — Issue ごとの違いの調査

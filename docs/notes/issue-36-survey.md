# 調査: #36 英字の付いたパッチの版の読み取り

- 書いた日: 2026-12-01 00:40（JST）
- 対象の Issue: [shuji-bonji/s1000d-stack#36](https://github.com/shuji-bonji/s1000d-stack/issues/36)
- 前提: `docs/notes/issue-35-36-handoff.md` の「3. #36」、`docs/DECISIONS.md` の D-46
- 状態: 調査と実装を終え、公開しました（2026-12-01）。core 0.26.0、verify-mcp 0.14.0、writer-mcp 0.15.0、reader-mcp 0.20.0。#35 と同じ版にまとめています（7）。

> [!NOTE]
> この文書では、仕様書と XSD の版を「S1000D の Issue」または「版」、データモジュール自身の版を「発行番号」と書き分けます。配布物の文書の文章は写していません（D-03）。

## 1. 結論

| 確かめること（引き継ぎの 3） | 結果 |
|---|---|
| Patch 4.1.B・C・E の既定 BREX が `S1000D_4-1-A` を宣言している理由 | XSD を含むパッチが Patch 4.1.A だけだからです。B・C・E は XSD を変えておらず、XSD は Patch 4.1.A のものが使われ続けます（2） |
| `4.1` と `4.1.A` の前後 | `4.1` < `4.1.A` < `4.1.B` < `4.2` にしました。先に数字の部分を比べ、同じなら英字で比べます（4） |
| `issueRulesFor` が `4.1.A` を `4.1` と同じ条件で扱うこと | `isIssueString` が `4.1.A` を受け付ければ、条件の表のコードは変えずに同じ条件になります。受け付けないままだと、Issue 7 の条件が返ります（4） |
| Issue 4.1 の配布物に XML Schema Package の XSD が見当たらなかった理由 | あります。フォルダー名が `xml_schema_flat` ではなく、`xml-schema-flat/` と `xml-schema-package/Schemas/` でした。この 2 つは版が同じ（4.1）で中身が違います（3） |
| Issue 5.0・6 の配布物 | `specs/s1000d/archives` に zip があります。パッチはありますが、URL の版に英字を使っているものはありませんでした（2） |
| `S1000D_SCHEMA_DIR`（#25）との関係 | 選んだフォルダーは、版の合う候補の中での順番だけを変えます。Patch 4.1.A のフォルダーを選んでも、`4.1` を宣言した文書には使われなくなります（5） |

## 2. 配布物で確かめたこと

### URL の版に英字を使っているのは Patch 4.1.A だけ

`specs/s1000d/issue-4.0`・`issue-4.1`・`issue-4.2`・`issue-7` と、`archives` の Issue 5.0・6 の zip（XML Schema Package・Default BREX・Patches）の XML と XSD から、`s1000d.org/S1000D_<版>/` を数えました。

| URL の版 | 件数 | ある場所 |
|---|---|---|
| `4-0`・`4-0-1`・`4-0-2` | 346・52・51 | Issue 4.0 と、その数字のパッチ |
| `4-1` | 252 | Issue 4.1 |
| `4-1-A` | 34 | Patch 4.1.A の XSD（30 件）と、Patch 4.1.A・B・C・E の既定 BREX（4 件） |
| `4-2`・`5-0`・`6`・`7` | 328・116・47・242 | それぞれの Issue。パッチの既定 BREX も、元の版の URL のまま |

Issue 4.2・5.0・6 のパッチは、次のとおり XSD の URL を変えていません。

| パッチ | 中身 | 既定 BREX の宣言 |
|---|---|---|
| Patch 4.2.A | 章の PDF だけ | — |
| Patch 4.2.B | 既定 BREX（発行番号 002）、Bike Data Set | `S1000D_4-2` |
| Patch 5.0.A | 章の PDF だけ | — |
| Patch 5.0.B | データ辞書（XSD の写しは絶対 URL で import するので、`findSchemaDirs` は除きます。`brex.xsd` は `Issue number: 5.0`・`S1000D_5-0`） | — |
| Patch 5.0.C | 既定 BREX（002）、Bike Data Set | `S1000D_5-0` |
| Patch 6.0.A（フォルダー名。中の BREX のフォルダーは `S1000D_6.A_ BREX`） | 既定 BREX（002）、データ辞書 | `S1000D_6` |

> [!NOTE]
> 仕様書（Issue 7）の Chap 7.3.1.4 は、パッチを 2 番目の位置の英字で表すと書いています（例は Issue 6.A）。配布物の名前には `6.0.A` と `6.A` の両方があります。URL に現れるのは `4-1-A` だけです。

### Patch 4.1.A〜E の中身

| パッチ | 中身 | XSD |
|---|---|---|
| 4.1.A（BREX の発行日 2014-05-09、XSD は 2014-11-07） | XSD 一式（`xml_schema_flat/`）、既定 BREX（010）、説明の文書 | あり。`Issue number: 4.1`、`Release number: 4.1.A`、URL は `S1000D_4-1-A` |
| 4.1.B（2017-06-30） | 既定 BREX（011）だけ。説明の文書は無い | なし |
| 4.1.C（2020-05-11） | 既定 BREX（012）、Chap 8.4.1・8.4.2 の PDF、説明の文書 | なし |
| 4.1.D | 説明の文書だけ（Bike Samples から Flash のファイルを除いた、という内容） | なし |
| 4.1.E（2025-10-26） | 既定 BREX（013）、説明の文書 | なし |

- Patch 4.1.A の説明の文書によると、XSD の変更は 2 点です。crew のスキーマで `pmRef` を書けるようにしたこと（CPF 2013-022EPWG）と、IPD の `figureNumber` に英字を許したこと（CPF 2014-011EPWG）。同じ文書に、このパッチから、パッチの順番を数字ではなく英字で表すことにした、という注記があります。
- B・C・E は既定 BREX（と章の文）の変更で、XSD を含みません。したがって、B・C・E の既定 BREX が `S1000D_4-1-A` を宣言しているのは、その時点でいちばん新しい XSD が Patch 4.1.A のものだからです。`4.1.B`・`4.1.C`・`4.1.E` という版の XSD は存在しません。
- Patch 4.1.E の説明の文書は、中身のファイル名を `DMC-S1000D-F-…_002-00` と書いていますが、実際に入っているのは `DMC-S1000D-E-…_013-00` です（`F` は Issue 4.2 のシステム差異コード）。配布物の側の食い違いです。
- XSD の冒頭には `Issue number:` のほかに `Release number:` があります（Issue 4.0〜4.2。Issue 7 には無い）。Patch 4.0.2 は `4.0`／`4.0.2`、Patch 4.1.A は `4.1`／`4.1.A` で、URL の版と一致します。

## 3. Issue 4.1 の XSD は 3 組ある

`findSchemaDirs` は、フォルダー名ではなく `brex.xsd` のあるフォルダーを探すので、3 組とも見つけます。

| フォルダー | 変更の前の `issue` | 変更の後の `issue` | 備考 |
|---|---|---|---|
| `patches/Patch 4.1.A/xml_schema_flat/` | 4.1 | **4.1.A** | 30 件すべてが、ほかの 2 組と違う（冒頭の版と日付が違うため） |
| `xml-schema-flat/` | 4.1 | 4.1 | `brex.xsd` と `process.xsd` が、下の組と違う |
| `xml-schema-package/Schemas/` | 4.1 | 4.1 | `data-dictionary/Files/xml_schema_flat/` は中身が同じ写し（`alsoAt`） |

- `xml-schema-flat/` と `xml-schema-package/Schemas/` の違いは 2 ファイルです。`xml-schema-flat/` の `brex.xsd` には `crewDrill` などの定義が 455 行多く、`process.xsd` は 793 行違います。どちらが正しい Issue 4.1 の XSD かは、確かめていません。これは #25 の「同じ版で中身の違う XSD」で、#36 の後も残ります。
- 実際の文書で結果が変わるかを、3 組それぞれで検証して確かめました。Issue 4.1 の Bike Samples 103 件、既定 BREX（009）、Patch 4.1.A・B・C・E の既定 BREX（010〜013）は、3 組のどれでも valid でした。差が出るのは、crew で `pmRef` を使う文書と、IPD の `figureNumber` に英字を使う文書（Patch 4.1.A の変更点）に限られる見込みです。

## 4. 実装（core）

| 関数 | 変更 |
|---|---|
| `parseSchemaLocation` | `S1000D_4-1-A` を `4.1.A` と読む。英字は 1 字だけで、区画がそこで終わるときだけ読む（`S1000D_4-1-D_Bike-Samples` の `-D` は読まない）。大文字にそろえる |
| `readIssueFromXsd` | URL の `S1000D_4-1-A` を `4.1.A` と読む。「URL のほうが細かければ URL を使う」という Patch 4.0.2 のための決まりが、そのまま当てはまる |
| `isIssueString` | `^\d+(\.\d+)*(\.[A-Z])?$`。`4.1.A`・`6.A` を受け付け、`4.1.a`・`4.1.AB` は受け付けない |
| `compareIssues` | 先に数字の部分、同じなら英字（無い版が前）。`4.1` < `4.1.A` < `4.2`、`6.A` は `6.0.A` と同じで `6.1` より前 |
| `buildSchemaLocation` | 変更なし。`4.1.A` を渡すと `S1000D_4-1-A` の URL を返す |
| `baseIssueOfPatch`（追加） | `4.1.A` → `4.1`、`4.0.2` → `4.0` |
| `missingIssueHowTo` | 足りない版がパッチのとき、XSD が元の版の配布物の「Patches」にあることを書く |

`compareIssues` を呼ぶ箇所（`issueRulesFor`、`reasonForUpdateOnIssue001`、`build.ts`、`comment/build.ts`、`write/content/common.ts`・`process.ts`、要素の表）は、境目が `4.0`・`4.1`・`4.2` だけです。`4.1.A` は `4.1` と `4.2` の間に入るので、どの箇所でも `4.1` と同じ結果になります。コードは変えていません。

> [!WARNING]
> `isIssueString` を直さずに `parseSchemaLocation` だけを直すと、`issueRulesFor("4.1.A")` は Issue 7 の条件（`status` の版にも変更の印を許す、発行番号は 5 桁まで）を返します。2 つは必ず同時に直します。

テストは、自作のテストに 5 件を足し、配布物を使うテストの期待値を 1 か所直しました。core は 501 件すべて通ります（`S1000D_SPEC_TESTS=1`。変更の前は 496 件）。

## 5. 変わる結果

Issue 4.1 の配布物を置いた環境だけが対象です。

| 文書の宣言 | 変更の前 | 変更の後 |
|---|---|---|
| `S1000D_4-1-A`（配布物では既定 BREX の 010〜013 の 4 件） | `target.issue` は `4.1`。候補は 3 組で、名前の順の先頭（手元では Patch 4.1.A）を使う | `target.issue` は `4.1.A`。Patch 4.1.A の XSD だけを使う。置いていなければ `schema-not-found`（`missingIssue.needed: "4.1.A"`） |
| `S1000D_4-1` | 候補は 3 組。手元では Patch 4.1.A の XSD を使い、ほか 2 組を `otherCandidates` で知らせる | 候補は 2 組。手元では `xml-schema-flat/` を使い、`xml-schema-package/Schemas/` を `otherCandidates` で知らせる |
| `list_schemas`（verify-mcp） | Patch 4.1.A のフォルダーが `4.1` | `4.1.A` |

- `S1000D_SCHEMA_DIR`（`schemaDirs`）で Patch 4.1.A のフォルダーを選んでいても、`4.1` を宣言した文書には使われなくなります。選んだフォルダーは、版の合う候補の中で先頭に移るだけだからです。`4.1` の文書を Patch 4.1.A の XSD で確かめたいときは、verify-mcp の引数 `issue: "4.1.A"` を渡します（この場合は、今と同じく「宣言と違う版で検証した」という注記が付きます）。
- 新しく作るとき（`build_data_module` などの `issue`）に `4.1.A` を渡せるようになります。作った文書は `S1000D_4-1-A` を宣言し、Patch 4.1.A の XSD で検証します。

## 6. 残っていること

- **#34（BREX の版）**: 既定 BREX を版で選ぶときに、`4.1.A` を宣言した文書に Issue 4.1 の既定 BREX（システム差異コード `E`）を当てる対応が要ります。`baseIssueOfPatch` が使えます。
- **#25**: Issue 4.1 の `xml-schema-flat/` と `xml-schema-package/Schemas/` のどちらを使うべきか（3）。
- **文書**: `docs/design/verify-mcp.md` の XSD の選び方に、パッチの版の扱いを書いていません。サイトの verify-mcp のページ（ja・en）には書きました。
- **未確認**: Issue 5.0・6 の配布物は zip の中身を見ただけで、`specs/s1000d/` には展開していません。`issueRulesFor` の `checked` は、Issue 5.0・6 では今も `false` です。#36 の本文は、このチャットからは読めませんでした（GitHub の API への接続が許可されませんでした）。引き継ぎの内容をもとに進めています。

## 7. 公開したもの（2026-12-01）

#36 と #35（新しく作るときの既定の Issue の設定）を、1 回の core の版にまとめました。

| リポジトリ | 版 | #36 に関わる内容 |
|---|---|---|
| `lib/s1000d-core` | 0.26.0 | 4 の表の変更 |
| `mcp/s1000d-verify-mcp` | 0.14.0 | 依存の更新、引数 `issue` の説明にパッチの版の書き方を追加 |
| `mcp/s1000d-writer-mcp` | 0.15.0 | 依存の更新、引数 `issue` の入力スキーマが `4.1.A` を受け付ける（#35 の実装も同じ版） |
| `mcp/s1000d-reader-mcp` | 0.20.0 | 依存の更新だけ |
| Skill | publish 0.8.0、experience-to-s1000d 0.1.7、review 0.1.4 | パッチの版は英字まで書くこと（#35 の手順と同じ版）。この文書を書いた時点では、コミット済みで未 push |
| hub | — | サイトの verify-mcp・writer-mcp のページ（ja・en）、Stack リファレンス。同じく未 push |

brex-mcp（core `^0.20.0`）は変えていません。

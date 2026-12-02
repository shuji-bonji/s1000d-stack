# Issue #39 の調査: IMF の `brexDmRef` と、DM・PM・comment 以外の BREX の照合

2026-12-03 に、[#39](https://github.com/shuji-bonji/s1000d-stack/issues/39) の「確かめていないこと」4 点を、配布物のサンプルと仕様書で確かめた結果です。使ったのは s1000d-core 0.28.0、s1000d-verify-mcp 0.16.0、s1000d-brex-mcp 0.11.0 です。

> [!IMPORTANT]
> 調査の途中で、#39 の前提と違うことが分かりました。`brexDmRef` を**持っている** IMF も、BREX に照合されていません。DML・DDN・UPF も同じです。core が `brexDmRef` を読む状態部が、`dmStatus`・`pmStatus`・`commentStatus` の 3 つだけだからです（2 節）。#39 の「`brexDmRef` の無い IMF をどう扱うか」は、この問題を直した後に残る、小さい方の問題です。

## 1. 配布物のサンプルが `brexDmRef` を持っているか

`<brexDmRef` を含むファイルを数えました。

| 配布物 | DML | DDN | UPF | IMF | PM |
|---|---|---|---|---|---|
| Issue 7 の Bike サンプル | 1 / 1 | 1 / 1 | 1 / 1 | 1 / 3 | 4 / 4 |
| Issue 4.2 の Bike サンプル | 1 / 1 | 1 / 1 | 1 / 1 | 1 / 1 | 4 / 4 |
| Issue 4.1 の配布物 | 1 / 1 | 1 / 1 | 1 / 1 | （IMF は無い） | 4 / 4 |
| Issue 4.0 の配布物 | — | 0 / 2 | — | （IMF は無い） | — |

（「持っている数 / ファイルの数」）

`brexDmRef` を持たない IMF は、Issue 7 の次の 2 本です。

- `IMF-C0419-S1000D0392-002-01_001-00.XML`
- `IMF-C0419-S1000D0406-001-01_001-00.XML`

Issue 4.0 の DDN 2 本に `brexDmRef` が無いのは、Issue 4.0 系の XSD では `ddnStatus` に `brexDmRef` を置けないためです（#39 の本文の表のとおり）。

## 2. いま何が返るか

Issue 7 と Issue 4.2 の Bike サンプルの DML・DDN・UPF・IMF の 10 本を、`verify_data_module` と `check_against_brex` に渡しました。`brexDmRef` を持つ 8 本と、持たない 2 本で、結果は同じでした。

| ツール | 返ったもの |
|---|---|
| `verify_data_module` | `schema.state` は `valid`。`brex.state` は `not-run`、`brex.reason` は `no brexDmRef in the document and no BREX layer was given` |
| `check_against_brex` | `passed: true`、`layers: []`、`defaultBrexReached: false`。照合した層が無いことを知らせる `_notes` は無い |
| `verify_csdb`（`include: ["imf"]`、Issue 7 の 3 本） | `totals.verified` は 3、`schemaValid` は 3、`brexPassed`・`brexViolations`・`brexIncomplete` はどれも 0 |

問題は 2 つあります。

1. **`brexDmRef` を持つ文書に、「`brexDmRef` が無い」と返している。** 原因は、core の `readBrexDmRefOf`（`lib/s1000d-core/src/data-module.ts` の `STATUS_PATHS`）が、`identAndStatusSection/dmStatus`・`pmStatus`・`commentStatus` の 3 つしか見ないことです。XSD で `brexDmRef` を置ける状態部は、ほかに次の 5 つがあります。

   | ルート要素 | 状態部までの経路 | Issue 7 の XSD |
   |---|---|---|
   | `dml` | `identAndStatusSection/dmlStatus` | `dml.xsd` |
   | `ddn` | `identAndStatusSection/ddnStatus` | `ddn.xsd` |
   | `dataUpdateFile` | `updateIdentAndStatusSection/updateStatus` | `update.xsd` |
   | `icnMetadataFile` | `imfIdentAndStatusSection/imfStatus` | `icnmetadata.xsd` |
   | `scormContentPackage` | `identAndStatusSection/scormContentPackageStatus` | `scormcontentpackage.xsd` |

   既定 BREX（Issue 7）は、`dml.xsd`・`ddn.xsd`・`update.xsd`・`icnmetadata.xsd`・`pm.xsd`・`comment.xsd` を `rulesContext` に持つルールの組を 1 つずつ持っています。照合するルールはあるのに、照合していません。

2. **`check_against_brex` が、何にも照合していないのに `passed: true` を返している。** verify-mcp は同じ場面を `not-run` にしています（core の `verify.ts` に「何にも照合していないので passed とは言わず、not-run にする」とあります）。brex-mcp の応答には、`not-run` に当たるものがありません。

## 3. 状態部を読めた場合の結果（目安）

`brexDmRef` を正規表現で取り出し、core の `resolveBrexChain` と `checkAgainstBrexLayers` で連鎖に照合しました。`brexDmRef` を持つ 11 本（Issue 7・4.2・4.1）の結果です。

- 10 本は、プロジェクトの BREX（`S1000DBIKE-AAA-D00-00-00-00AA-022A-D`）と既定 BREX の 2 層に照合でき、違反は 0 件でした。
- Issue 4.1 の UPF（`UPF-S1000DLIGHTING-AAA-D00-00-00-00AA-00GA-D_001-00_EN-US.XML`）は、プロジェクトの BREX の層で違反が 2 件出ました。

> [!NOTE]
> この実測は、Issue の違う配布物を 1 つのフォルダーの下に並べたまま行いました。`brexDmRef` に発行番号が無い文書は、別の Issue の配布物にある BREX（発行番号のいちばん大きいもの）に照合されています。D-47 の Issue の比較もしていません。件数は目安です。実装した後に、配布物ごとに測り直します。

## 4. 仕様書の記述（Issue 7）

- IMF の状態部の説明（Chap 3.9.2.7 の Para 2.1.2）は、`imfStatus` の子要素の 1 つとして `brexDmRef` を挙げ、説明は Chap 3.9.5.1 を参照させています。
- Chap 3.9.5.1 の Para 2.2.12 は、`brexDmRef` を、そのデータモジュールに適用する BREX データモジュールを指すものと説明し、詳しくは Chap 4.10 を参照させています。
- `brexDmRef` を持たない IMF がどの BREX に従うかを書いた箇所は、仕様書の本文を `imfStatus`・`brexDmRef`・`ICN metadata file` で検索した範囲では見つかりませんでした。Chap 4.10 と Chap 3.9.2.7 は通読していません。

## 5. 決めること

| 番号 | 決めること | 提案 |
|---|---|---|
| Q1 | `dmlStatus`・`ddnStatus`・`updateStatus`・`imfStatus`・`scormContentPackageStatus` の `brexDmRef` を読み、DM と同じように連鎖をたどって照合するか | 読む。`brexDmRef` があるのに「無い」と返すのは誤りで、既定 BREX にはこれらのスキーマ向けのルールがある |
| Q2 | `brexDmRef` の無い IMF を、`not-run` のままにするか、既定 BREX に照合するか | `not-run` のままにする。どの BREX に従うかはプロジェクトの決定で（D-47 の注記）、仕様書にも根拠が見つかっていない |
| Q3 | Q2 で `not-run` にする場合、理由の文を IMF 用に分けるか | 分ける。「IMF は `brexDmRef` を省ける。この IMF には無いので、BREX には照合していない」という文にし、`brexDmRef` が必須の文書で無いとき（XSD 違反）と区別する |
| Q4 | `check_against_brex` が、照合した層が 0 のときに何を返すか | `passed` を `false` にし、`_notes` に「BREX には照合していない」と理由を書く。verify-mcp の `not-run` と意味をそろえる。既存の結果が変わる（`brexDmRef` の無い文書で `passed: true` だったものが `false` になる） |

> [!NOTE]
> 2026-12-03 00:52 に、利用者が Q1〜Q4 を提案どおりと決めました（DECISIONS の D-50）。実装は core 0.29.0・brex-mcp 0.12.0 です。実装のときに、Issue 4.0 系の DM 以外の文書（XSD に `brexDmRef` を置く場所が無い）を、IMF とは別の区分（`not-in-schema`）として足しました。実装後の実測は D-50 に書いています。

## 6. 既存の結果への影響（Q1 を実装した場合）

- DML・DDN・UPF・IMF で `brexDmRef` を持つ文書は、`brex.state` が `not-run` から `passed`・`violations`・`incomplete` のどれかに変わります。
- `verify_csdb` の `totals.brexPassed` などに、これらの文書が数えられるようになります。
- writer-mcp も `readBrexDmRefOf` を使っています（`src/services/pipeline.ts`）。書き出す対象は DM・PM・comment なので、影響は無い見込みですが、実装のときに確かめます。

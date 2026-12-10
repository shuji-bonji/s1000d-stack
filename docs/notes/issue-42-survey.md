# Issue #42 の調査: `read_data_module` にデータモジュール以外の文書を渡したときの応答

2026-12-04 に、[#42](https://github.com/shuji-bonji/s1000d-stack/issues/42) の「確かめていないこと」3 点を、Issue 7 の XSD と Bike サンプルで確かめた結果です。使ったのは s1000d-core 0.30.0、s1000d-reader-mcp 0.24.0 です。コードは変えていません。

> [!IMPORTANT]
> #42 に書いたこと（DML・UPF で `no applic in dmStatus` が返る）のほかに、事実と違う応答が 2 つ見つかりました。
>
> 1. **パブリケーションモジュールの適用性を読んでいません。** `pmStatus` に `applic` があっても、`read_data_module` は `applicable`・`no applic in dmStatus` を返します。`read_publication_module` は、PM 全体の適用性を返しません（2 節）。
> 2. **IMF の機密区分を読んでいません。** `imfStatus` に `security` があっても、`read_data_module` は「状態部に securityClassification の宣言が無い」と返します（3 節）。

## 1. 状態部に `applic` と `security` を置けるか（XSD）

Issue 7 の `xml_schema_flat/` の XSD で、状態部の子要素を取り出しました。

| ルート要素 | 状態部 | `applic`（または `applicRef`） | `security` |
|---|---|---|---|
| `dmodule` | `identAndStatusSection/dmStatus` | 必須 | 必須 |
| `pm` | `identAndStatusSection/pmStatus` | 必須 | 必須 |
| `scormContentPackage` | `identAndStatusSection/scormContentPackageStatus` | 必須 | 必須 |
| `comment` | `identAndStatusSection/commentStatus` | 置けない | 必須 |
| `dml` | `identAndStatusSection/dmlStatus` | 置けない | 必須 |
| `ddn` | `identAndStatusSection/ddnStatus` | 置けない | 必須 |
| `icnMetadataFile`（IMF） | `imfIdentAndStatusSection/imfStatus` | 置けない | 必須 |
| `dataUpdateFile`（UPF） | `updateIdentAndStatusSection/updateStatus` | 置けない | **置けない** |

適用性を持つのは、`dmStatus`・`pmStatus`・`scormContentPackageStatus` の 3 つです。Issue 4.0・4.1・4.2 の XSD では確かめていません。

## 2. 適用性: いま何が返るか

`ApplicEvaluator`（`lib/s1000d-core/src/applic/`）は、親が `dmStatus` の `applic` だけを「文書全体の適用性」として扱います（`read.ts` の `isDmLevel`）。見つからなければ、`dmLevel()` が `{ state: "applicable", reason: "no applic in dmStatus" }` を返します。`read_data_module` は、ルート要素を確かめずにこれを `identAndStatus.applicability` に入れます。

| 渡した文書 | `identAndStatus.applicability` | 実際 |
|---|---|---|
| `DML-S1000DBIKE-B6865-S-2026-00001_001-00.XML` | `applicable`・`no applic in dmStatus` | `dmlStatus` に `applic` は置けない |
| `IMF-C0419-S1000D0360-001-01_003-00.XML` | 同じ | `imfStatus` に `applic` は置けない |
| `UPF-S1000DLIGHTING-…_004-00_EN-US.XML` | 同じ | `updateStatus` に `applic` は置けない |
| `PMC-S1000DBIKE-B6865-EPWG1-00_006-00_EN-US.XML` | 同じ | **`pmStatus` に `applic` がある**（表示文は「Mountain bicycle and (Mountain storm Mk1 or Brook trekker Mk9)」。`evaluate` の式を持つ） |

PM では、書かれている適用性を読まずに「`applic` が無い」と返しています。

- `read_publication_module` の実装（`readPublicationModule`）には、適用性を読む処理がありません。PM 全体の適用性は、どのツールからも返りません。
- `ApplicEvaluator.forElement` は、要素の適用性を「文書全体の適用性」と and で結びます。PM では文書全体の適用性が読まれないので、`pmStatus` の `applic` は、PM の中の要素の判定に入りません。`read_publication_module` が `pmEntry` ごとの適用性を返しているかは、確かめていません。
- Issue 4.0 のサンプルの SCORM コンテンツパッケージ（`SMC-S1000DBIKE-06RT9-00001-00.xml`）の状態部に、`applic` はありませんでした。

## 3. 機密区分: いま何が返るか

`read_data_module` は、`dmodule` 以外の文書の機密区分を、XPath `/*/identAndStatusSection/*/security/@securityClassification` で読みます。IMF の状態部は `imfIdentAndStatusSection` の下にあるので、この経路に当たりません。

| 渡した文書 | `securityClassification` | 実際 |
|---|---|---|
| DML・PM | `dataModule: "01"` | 合っている |
| `IMF-C0419-S1000D0360-001-01_003-00.XML` | `dataModule` は無し。`note` は「The document declares no securityClassification in its status section.」 | **`imfStatus` に `<security securityClassification="01" commercialClassification="cc51"/>` がある** |
| UPF | 同じ `note` | `updateStatus` に `security` は置けない（XSD）。「宣言が無い」は合っているが、「この種類の文書は持てない」とは分からない |

`securityClassification` は、エージェントが本文を引用する前に見る項目です（design/agent-platform.md）。IMF で「宣言が無い」と返すのは、区分のある文書を区分の無い文書として扱わせるおそれがあります。`read_icn_metadata` は、`imfStatus` の項目を一覧で返すので、そちらでは `security` が読めます（今回は応答を確かめていません）。

## 4. 本文: いま何が返るか

`section: "all"`（DML）と `section: "outline"`（IMF）で確かめました。

- `content` は `{ kind: "other", structured: false, blocks: [] }`（`outline` では `outline: []`）で、`_notes` に「Content of schema "dml" is not structured yet; only the identification and status section is read.」が付きます。
- 「識別・状態部だけを読む」と書いていますが、`identAndStatus` に入るのは 2 節の `applicability` だけです。題名・発行日・`brexDmRef` などは入りません。
- DML では、`references.unresolved` に、`dmlEntry` の `dmRef` が 100 件以上並びました（CSDB を渡していないため、どれも `not-found`）。DML の項目を「本文の参照」として返しています。
- `target` と `verification.target` には、D-51 で足したコードと発行番号が入っています。

comment は、配布物にサンプルが無く、確かめていません。reader-mcp のコードには、`commentStatus` の `security` を読む注記があります。

## 5. 決めること

| 番号 | 決めること | 提案 |
|---|---|---|
| Q1 | `read_data_module` が `dmodule` 以外の文書を受け取ったときに、断るか | 断らない。`pm` と `comment` は、いまも読む対象で、`verify: "full"` で検証状態を得る使い方もある。応答を事実に合わせる（Q2〜Q5） |
| Q2 | 状態部に `applic` を置けない文書（comment・DML・DDN・IMF・UPF）の `identAndStatus.applicability` | 返さない。代わりに `_notes` に、この種類の文書は適用性を持たないこと（XSD に置く場所が無い）を書く |
| Q3 | PM と SCORM コンテンツパッケージの、文書全体の適用性 | core の `isDmLevel` を、`pmStatus`・`scormContentPackageStatus` の `applic` にも広げる。`read_data_module` と `read_publication_module` が、PM 全体の適用性を返す。`reason` の `no applic in dmStatus` は、実際の状態部の名前にする。**既存の結果が変わる**（製品を渡したとき、PM 全体の適用性が、要素の判定に and で入る） |
| Q4 | IMF の機密区分 | `read_data_module` の XPath を、`imfIdentAndStatusSection/imfStatus` にも当たるようにする。UPF では、`note` を「`updateStatus` には `security` を置けない」と分かる文にする |
| Q5 | `dmodule` 以外で、`identAndStatus` に題名などが入らないこと | `_notes` に、この種類の文書の識別・状態部は構造で返していないことと、読めるツール（IMF は `read_icn_metadata`、PM は `read_publication_module`、DML・DDN は `list_data_modules` と verify-mcp の `reconcile_dml`）を書く。いまの「only the identification and status section is read」の文は直す |
| Q6 | DML の `dmlEntry` が `references` に並ぶこと | 今回は変えない。参照の解決としては正しく、DML の照合は `reconcile_dml` の役目。Q5 の `_notes` で案内する |
| Q7 | DML・DDN・UPF の状態部を構造で読むこと（#42 の案 3） | 今回はしない。#15 の「5 種以外の本文の読み書き」と一緒に、要望が出たときに決める |

Q3 は、ほかと比べて影響が大きい変更です。Q3 だけを別の Issue に分け、先に Q1・Q2・Q4・Q5 を直す進め方もあります。

## 6. 既存の結果への影響（提案どおりにした場合）

- comment・DML・DDN・IMF・UPF を `read_data_module` に渡したとき、`identAndStatus.applicability` が無くなり、`_notes` に文が増えます。
- IMF の `securityClassification.dataModule` に値が入ります。
- Q3: `pmStatus` に `applic` を持つ PM で、`applicability` が `applicable`（理由は `no applic in dmStatus`）から、式の評価の結果（製品を渡さなければ `undetermined`）に変わります。Bike サンプルの PM が当たります。

# Issue #41 の調査: `target` に DML・DDN・IMF・UPF の識別を入れる

2026-12-03 に、[#41](https://github.com/shuji-bonji/s1000d-stack/issues/41) の「確かめること」を、配布物の XSD とサンプル、s1000d-core 0.29.0、s1000d-brex-mcp 0.12.0、s1000d-verify-mcp 0.17.0、s1000d-reader-mcp 0.23.0 で確かめた結果です。コードは変えていません。

> [!IMPORTANT]
> 識別が入らないのは `check_against_brex` だけではありません。`verify_data_module` と `read_data_module` の `target`（`verification.target`）にも、DML・DDN・IMF・UPF のコードと発行番号が入りません。3 つの MCP とも、core の `readNonDmIdent` が返したものを `target` に写しており、`readNonDmIdent` がルート `pm` と `comment` しか読まないことが原因です（3 節）。直す場所は core の 1 か所と、各 MCP の整形です。

## 1. 識別を書く要素（XSD）

`xml_schema_flat/` の XSD から、ルート要素の下の識別の要素と属性を取り出しました。属性はどれも `use="required"` です。

| ルート要素 | XSD | コードの要素までの経路 | コードの属性 | `issueInfo` | `language` |
|---|---|---|---|---|---|
| `dml` | `dml.xsd` | `identAndStatusSection/dmlAddress/dmlIdent/dmlCode` | `modelIdentCode`・`senderIdent`・`dmlType`・`yearOfDataIssue`・`seqNumber` | ある（`dmlIdent/issueInfo`） | 無い |
| `ddn` | `ddn.xsd` | `identAndStatusSection/ddnAddress/ddnIdent/ddnCode` | `modelIdentCode`・`senderIdent`・`receiverIdent`・`yearOfDataIssue`・`seqNumber` | **無い** | 無い |
| `dataUpdateFile`（UPF） | `update.xsd` | `updateIdentAndStatusSection/updateAddress/updateIdent/updateCode` | `objectIdentCode` と、`dmCode` と同じ 11 個（`modelIdentCode`〜`itemLocationCode`） | ある（`updateIdent/issueInfo`） | ある |
| `icnMetadataFile`（IMF） | `icnmetadata.xsd` | `imfIdentAndStatusSection/imfAddress/imfIdent/imfCode` | `imfIdentIcn`（`xs:string`。ICN を 1 つの文字列で書く） | ある（`imfIdent/issueInfo`） | 無い |
| `scormContentPackage` | `scormcontentpackage.xsd` | `identAndStatusSection/scormContentPackageAddress/scormContentPackageIdent/scormContentPackageCode` | `modelIdentCode`・`scormContentPackageIssuer`・`scormContentPackageNumber`・`scormContentPackageVolume` | ある | ある |

- `updateIdent` と `scormContentPackageIdent` は、コードの前に `identExtension`（省略できる）を置けます。
- `updateCode/@objectIdentCode` は列挙型です（`DDN`・`DMC`・`DME`・`ICN`・`DML`・`PMC`・`SMC` など）。サンプルの UPF の値は 3 本とも `UPF` です。

### Issue による違い

上の経路と属性は、XSD がある Issue の間で同じでした（Issue 7 の結果と `diff` で比べました）。違うのは、XSD があるかどうかだけです。

| XSD | Issue 4.0（4.0・4.0.2） | Issue 4.1（2 組とも） | Issue 4.2 | Issue 7 |
|---|---|---|---|---|
| `dml.xsd`・`ddn.xsd`・`scormcontentpackage.xsd` | ある | ある | ある | ある |
| `update.xsd` | 無い | ある | ある | ある |
| `icnmetadata.xsd` | 無い | 無い | ある | ある |

Issue 4.0 の `dml` の項目の要素名（`dmEntry`）は Issue 4.1 以降（`dmlEntry`）と違いますが、識別の部分は同じです。

## 2. サンプルの値

| ファイル | コードの値 | `issueInfo` |
|---|---|---|
| Issue 7 `DML-S1000DBIKE-B6865-S-2026-00001_001-00.XML` | `S1000DBIKE` / `B6865` / `s` / `2026` / `00001` | `001`-`00` |
| Issue 7 `DDN-S1000DBIKE-B6865-B6865-2026-00001.XML` | `S1000DBIKE` / `B6865` / `B6865` / `2026` / `00001` | （要素が無い） |
| Issue 7 `UPF-S1000DLIGHTING-AAA-D00-00-00-00AA-00GA-D_004-00_EN-US.XML` | `UPF` + `S1000DLIGHTING-AAA-D00-00-00-00AA-00GA-D`、`language` は `en`-`US` | `004`-`00` |
| Issue 7 `IMF-C0419-S1000D0360-001-01_003-00.XML` | `imfIdentIcn="C0419-S1000D0360-001-01"` | `003`-`00` |
| Issue 4.0 `scpm/SMC-S1000DBIKE-06RT9-00001-00.xml` | `S1000DBIKE` / `06RT9` / `00001` / `00`、`language` は `en`-`US` | `001`-`00` |

Issue 4.0・4.1・4.2・7 の DML 3 本、DDN 5 本、UPF 3 本、IMF 4 本、SCORM 1 本（`Patch 4.2.B` の重複を除く）で、コードの要素は 1 節の経路にあり、属性は欠けていませんでした。

> [!NOTE]
> ファイル名からは識別を決められないものがあります。Issue 4.0 の DDN は、ファイル名（`DDN-S1000DBIKE-06RT9-U8025-00001.xml`）に年が無く、XML の `ddnCode` には `yearOfDataIssue="2011"` があります。Issue 4.2 の DDN は、ファイル名の年と連番の間が `_` です（`2016_00001`）。`target` の識別は、ファイル名ではなく XML から読むのが確実です。

## 3. いま何が返るか

Issue 7 の Bike サンプルを、開発版の MCP に `path` で渡しました。

| ツール | 文書 | `target` |
|---|---|---|
| `check_against_brex` | IMF・DML・DDN・UPF の 4 本 | `schema` と `schemaLocation` だけ |
| `verify_data_module` | IMF・DML | `verification.target` は `path`・`schemaName`・`issue`。`brex.target` は `schemaLocation`・`schemaName` |
| `read_data_module` | UPF・DML | `target` と `verification.target` は `path`・`schemaName`・`issue` |

照合そのものは行われています（4 本とも 2 層に照合し、違反 0 件）。欠けているのは識別だけです。`verify_data_module` と `read_data_module` は `path` が残るので、`path` で渡したときは区別できます。`xml` で渡したときは `path` も無く、3 つのツールとも、どの文書の結果かを応答から読み取れません。

### 原因

- `lib/s1000d-core/src/data-module.ts` の `readNonDmIdent` は、ルートが `pm` なら `pmCode` と `issueInfo`、`comment` なら `commentCode` を返し、それ以外は `{}` を返します。
- `checkAgainstBrexChain`（`src/brex/chain.ts`）と `verifyDataModule`（`src/verify/verify.ts`）が、その結果を `target` に写します。型は `BrexCheckReport.target`（`src/brex/types.ts`）と `VerificationStatus.target`（`src/verify/types.ts`）で、どちらも `dmCode`・`pmCode`・`commentCode` しか持ちません。
- brex-mcp の `trimReport`（`src/tools/handlers.ts`）は、コードを文字列に直して `dmc`・`pmc`・`commentCode` として返します。verify-mcp と reader-mcp は、`VerificationStatus.target` を属性のオブジェクトのまま返します。

### すでにあるもの

- `src/dml/read.ts` に、`dmlCode` と `ddnCode` の要素を読む関数（`readDmlCodeElement`・`readDdnCodeElement`。外には出していない）と、型 `DmlCode`・`DdnCode`、文字列にする `formatDmlCode`・`formatDdnCode` があります。
- ICN の文字列は `parseIcn`（`src/icn.ts`）で分解できます。reader-mcp の `read_icn_metadata` は `//imfIdent/imfCode/@imfIdentIcn` を自分で読んでいます。
- `updateCode` は `dmCode` と同じ 11 個の属性を持つので、`DmCode` の読み取りと `formatDmc` を使えます。
- `scormContentPackageCode` を読む関数と型は、ありません。

## 4. 調査の途中で見つけた、#41 の外のこと

| 番号 | 見つけたこと |
|---|---|
| A | `check_references`（verify-mcp）の `target` は `dmCode`・`schemaName`・`issue`・`path` で、`readNonDmIdent` を呼んでいません。PM と comment でもコードが入りません |
| B | `read_data_module` に DML や UPF を渡すと、`identAndStatus.applicability.reason` が `no applic in dmStatus` になります。DML にも UPF にも `dmStatus` はありません。UPF の `securityClassification.note` は「状態部に securityClassification の宣言が無い」でした。サンプルの UPF の `updateStatus` に `security` 要素は無いので、この文は合っています |
| C | `BrexCheckReport.target` には `issueInfo` がありません（DM・PM でも入りません）。`VerificationStatus.target` にはあります |

## 5. 決めること

| 番号 | 決めること | 提案 |
|---|---|---|
| Q1 | core の `readNonDmIdent` を、`dml`・`ddn`・`dataUpdateFile`・`icnMetadataFile`・`scormContentPackage` に広げるか | 広げる。3 つの MCP が同じ関数の結果を使っているので、1 か所で直る |
| Q2 | core の `target` の形を、種類ごとの欄にするか、汎用の `code` と `kind` にするか | 種類ごとの欄にする（`dmlCode`・`ddnCode`・`updateCode`・`imfCode`・`scormContentPackageCode`）。いまの `dmCode`・`pmCode`・`commentCode` と同じ形で、既存の応答を変えずに足せる。欄の名前は XSD の要素名にそろえる |
| Q3 | `imfCode` の値 | `imfIdentIcn` の文字列をそのまま返す。XSD の型は `xs:string` で、ICN として分解できる保証が無い |
| Q4 | `updateCode` の値 | `objectIdentCode` と、`DmCode` と同じ形の残りを返す。brex-mcp では `UPF-<DMC の形>` の文字列にする |
| Q5 | `issueInfo` を入れるか | 入れる。DML・UPF・IMF・SCORM は `issueInfo` を持ち、同じコードで発行番号だけ違う文書があり得る（`IMF-C0419-S1000D0360-001-01` は、Issue 4.2 の配布物では `001-00`、Issue 7 の配布物では `003-00`）。`VerificationStatus.target.issueInfo` はすでにあるので、そこに入れる。`BrexCheckReport.target` にも `issueInfo` を足す（4 節の C。DM・PM にも入る） |
| Q6 | brex-mcp の応答の欄 | `dmc`・`pmc`・`commentCode` と同じく文字列で、`dmlCode`・`ddnCode`・`updateCode`・`imfCode`・`scormContentPackageCode` と `issue`（`issueNumber`-`inWork`）を足す |
| Q7 | コードの要素が無い、または属性が欠けている文書 | 欄を付けない（`pm`・`comment` のいまの扱いと同じ）。XSD 違反なので、XSD の検証で分かる。`target` に理由は書かない |
| Q8 | `language`（UPF・SCORM）と `identExtension` を入れるか | 今回は入れない。DM の `target` にも入っていない。入れるなら DM と一緒に別の Issue で決める |
| Q9 | 4 節の A（`check_references` の `target`）を一緒に直すか | 一緒に直す。`readNonDmIdent` を呼ぶだけで、広げた分も入る |

4 節の B は、`read_data_module` が DM 以外の文書をどこまで読むかの話で、#41 とは別に扱うのがよいと考えます。

> [!NOTE]
> 2026-12-03 10:48 に、利用者が Q1〜Q9 を提案どおりと決めました（DECISIONS の D-51）。実装は core 0.30.0・brex-mcp 0.13.0・verify-mcp 0.18.0・reader-mcp 0.24.0 です。実装のときに、core の `checkAgainstBrexLayers`（`check_against_brex` の `followChain: false` が使う）の `target` も `dmCode` だけだったことが分かり、同じ識別を返すようにしました。4 節の B は、別の Issue（[#42](https://github.com/shuji-bonji/s1000d-stack/issues/42)）にしました。実装後の実測は D-51 に書いています。

## 6. 既存の結果への影響（提案どおりにした場合）

- 欄が増えるだけで、いまある欄の値は変わりません。DML・DDN・UPF・IMF・SCORM の `target` に、コードと発行番号が加わります。
- Q5 で、`check_against_brex` の DM・PM の `target` にも `issue` が加わります。
- core の公開の型（`BrexCheckReport`・`VerificationStatus`）に、省略できる欄が増えます。writer-mcp は `target` のコードを読んでいないので（`src/` を `pmCode`・`commentCode` で検索した範囲）、影響は無い見込みです。

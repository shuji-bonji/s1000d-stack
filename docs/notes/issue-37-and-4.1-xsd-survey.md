# #37（`brexDmRef` の発行番号）と Issue 4.1 の XSD の調査

2026-12-01（JST）に調べた結果です。どちらも直し方は決めていません。決めるための材料と提案を書きます。

> [!NOTE]
> この文書では、仕様書と XSD の版を「S1000D の Issue」、データモジュール自身の版を「発行番号」（`issueInfo` の `issueNumber` と `inWork`）と書き分けます（D-46 と同じ）。

## 1. #37 `brexDmRef` が指す発行番号

### いまの動き

- `src/csdb.ts` の `createBrexResolver` は、`brexDmRef` の DMC だけで BREX を探し、同じ DMC が複数あれば発行番号のいちばん大きいものを返します。`brexDmRef` の `issueInfo` は見ていません。
- 本文の `dmRef` を解決する `src/refs/resolve.ts` の `pickByIssue` は、`issueInfo` があれば一致する版を先に選び、無ければ先頭を返して `mismatch: true` を付けます。BREX の解決だけが、これと違う動きです。

### 仕様書で確かめたこと（Issue 7）

- `brexDmRef` の子は `dmRef` だけで、属性はありません（Chap 3.9.5.1 Para 2.2.12）。BREX の参照だけに当てはまる発行番号の決まりは、この項にはありません。
- `dmRefIdent` の `issueInfo` は省略できます。参照に発行番号を書くと、参照先が改版されたときに影響が出ることを、プロジェクトが理解しておくよう求めています（Chap 3.9.5.2.1.2 Para 2.2.1）。
- Chap 4.10.2 の BREX の例は、`brexDmRef` に `issueInfo`（`003`-`00`）を書いています。
- 「`brexDmRef` に発行番号を書いたら、その版の BREX で照合しなければならない」と書いた箇所も、「最新の版を使う」と書いた箇所も、語句の検索では見つかりませんでした（Chap 4.10 は通読していません）。

### 配布物での実測

`brexDmRef` を持つ DM・PM を数え、`issueInfo` が指す版の BREX が同じ配布物にあるかを調べました。

| 配布物 | `brexDmRef` を持つ文書 | `issueInfo` あり | 指す版がいちばん新しい | 指す版はあるが、もっと新しい版もある | 指す版が無い |
|---|---|---|---|---|---|
| Issue 4.0 | 194 | 194 | 118 | 75 | 1 |
| Issue 4.1 | 103 | 6 | 1 | 4 | 1 |
| Issue 4.2 | 201 | 11 | 1 | 1 | 1（BREX 自体が無い） |
| Issue 7 | 123 | 2 | 2 | 0 | 0 |

- 「指す版はあるが、もっと新しい版もある」の文書は、いまの実装では、書かれた版ではなく新しい版の BREX で照合されています（Issue 4.0 で 75 件）。
- Issue 4.1・4.2・7 は、集計に使ったスクリプトが `brexDmRef` の `dmCode` を読めなかった文書が 4〜8 件あり、その分は分類していません（表の右 3 列の合計が `issueInfo` ありの数に足りないのはそのためです）。
- Issue 4.0 の配布物には、既定 BREX の版の違うファイルが並んでいます（`004-00`・`005-00` など）。版が違えばルールも違うので、どの版で照合したかは結果に影響します。

### 案

| 案 | 動き | 長所 | 短所 |
|---|---|---|---|
| 1（提案） | `issueInfo` があり、その版の BREX があれば、その版で照合する。その版が無ければ、いちばん新しい版で照合し、`_notes` と応答の項目で「書かれた版と違う版で照合した」と知らせる。`issueInfo` が無ければ今と同じ | 本文の `dmRef` の解決（`pickByIssue`）と同じ動きになる。文書が名指しした版に照合する | Issue 4.0 のサンプルで 75 件の照合結果が変わり得る |
| 2 | 動きは変えず、書かれた版と違う版で照合したことだけを知らせる | 既存の結果が変わらない | 文書が名指しした版と違う BREX に `passed` を返す。D-45・D-47 で採らなかった「知らせるだけ」と同じ弱点 |
| 3 | その版が無ければ照合せず `incomplete` にする | D-45・D-47 と同じ厳しさ | 作業中の版（`004-01` など）を指したまま発行された文書が、すべて `incomplete` になる。仕様書に根拠が見つかっていない |

提案は案 1 です。版が無いときに止めない理由は、仕様書に「その版でなければならない」という記述を見つけていないことと、D-41 で決めた「発行番号のいちばん大きいものを使う」を、`issueInfo` が無い場合の動きとして残せることです。

### 決めること

- Q1: 案 1・2・3 のどれにするか。
- Q2: 案 1 のとき、`findDefaultBrex`（`brex` を省いたときの既定 BREX の選び方。D-41）は変えないでよいか。提案は「変えない」です。`brexDmRef` が無い場面なので、名指しされた版がありません。
- Q3: 連鎖の 2 層目以降（BREX が持つ `brexDmRef`）にも同じ決まりを当てるか。提案は「当てる」です。

## 2. Issue 4.1 の XSD が 2 組あること

### 分かったこと

`archives/S1000D Issue 4.1.zip` の中に、Issue 4.1（Release number 4.1、Release date 2012-12-25）の XSD が 2 組あります。手元の `xml-schema-flat/` と `xml-schema-package/Schemas/` は、どちらも zip にそのまま入っているもので、展開のときに混ざったものではありません。

| 手元のフォルダー | zip の中の場所 | `brex.xsd` | `process.xsd` |
|---|---|---|---|
| `xml-schema-flat/` | `Issue 4.1/xml_schema_flat/` | 272,150 バイト | 375,496 バイト |
| `xml-schema-package/Schemas/` | `Issue 4.1/XML Schema package/Schemas/` | 251,830 バイト | 356,177 バイト |
| `data-dictionary/Files/xml_schema_flat/` | `Issue 4.1/Data Dictionary/Files/xml_schema_flat/` | 上と同じ | 上と同じ |
| `patches/Patch 4.1.A/xml_schema_flat/` | `Issue 4.1/Patches/Patch 4.1.A/xml_schema_flat/` | 251,838 バイト（Release 4.1.A） | 356,185 バイト |

- 違うファイルは `brex.xsd` と `process.xsd` の 2 つだけです。ほかの XSD は 2 組で同じです。
- 違いの中身: `xml-schema-flat/` の 2 つのファイルでは、段落の中に置ける要素のグループ `normalParaElemGroup` に、乗員の手順の要素（`crewDrill`・`if`・`case`・`challengeAndResponse`・`endMatter`・`thumbTabText` など 17 個）が入っています。`xml-schema-package/Schemas/` には入っていません。つまり `xml-schema-flat/` は、BREX の DM とプロセス DM の段落に、乗員の手順の要素を置くことを許します。
- Patch 4.1.A と Issue 4.2 の `brex.xsd` には、`crewDrill` がありません。`xml-schema-package/Schemas/` の側と同じです。
- XSD のヘッダー（Issue number・Release number・Release date）は 2 組で同じで、どちらが正しいかはヘッダーからは分かりません。
- Bike Samples 103 件と既定 BREX は、どちらの組でも valid です（2026-11-28 の実測）。

### 考えられること

`xml-schema-flat/` の 2 つのファイルは、乗員の DM の定義が混ざった状態で作られたものに見えます。根拠は、パッケージ版・データ辞書版・後のパッチ・次の Issue の 4 つが一致し、`xml-schema-flat/` だけが違うことです。ただし、配布元の説明は見つけていないので、推測です。

### 案

| 案 | 動き |
|---|---|
| A（提案） | コードは変えない。D-42 の決まり（中身の違う XSD は利用者が `S1000D_SCHEMA_DIR` か `"schemaDirs"` で選ぶ）のままにし、サイトと README の Issue 4.1 の説明に「`XML Schema package/Schemas/` を勧める。`xml_schema_flat/` は `brex.xsd` と `process.xsd` が緩い」と理由付きで書く |
| B | 同じ Issue・同じ Release の候補が複数あるとき、core が「より多くの候補と中身が一致する組」を先に選ぶ | 
| C | 何もしない |

提案は案 A です。案 B は、配布物の構成に合わせた推測を core に持たせることになり、D-42 の「どれを使うかは利用者が選ぶ」と合いません。

### 確かめていないこと

- 2 組があるとき、いまの core がどちらを先に選ぶか（手元の設定は `specDir` が `issue-7` だけなので、`list_schemas` では確かめられませんでした）。
- Issue 4.1 の仕様書で、BREX の DM とプロセス DM の段落に乗員の手順の要素を置けると書いているか。

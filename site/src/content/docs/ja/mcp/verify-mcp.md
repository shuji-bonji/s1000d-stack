---
title: s1000d-verify-mcp
description: XSD 検証・BREX 照合・参照の解決を行い、結果を 1 つの検証状態にまとめて返す MCP サーバーの設定とツールを説明します。
---

`s1000d-verify-mcp` は、データモジュールを XML スキーマ（XSD）で検証し、BREX の連鎖に照合し、参照（`dmRef`・`pmRef`・ICN・`internalRef`・`applicRefId`）が解決できるかを確かめて、結果を 1 つの**検証状態**（`verification`）にまとめて返す MCP サーバーです。違反ごとに直し方の候補を返す修正提案（`suggest_fixes`）と、データ管理リスト・納入票を CSDB と照合する `reconcile_dml` も持ち、ツールは 7 つです。検証状態は `s1000d-reader-mcp` が本文の応答に埋め込むものと同じ形で、どちらも共有ライブラリ `s1000d-core` の同じ関数で作ります。

[GitHub](https://github.com/shuji-bonji/s1000d-verify-mcp) / [npm](https://www.npmjs.com/package/@shuji-bonji/s1000d-verify-mcp)

## できること

| ツール | 内容 |
| --- | --- |
| [`verify_data_module`](/s1000d-stack/ja/reference/stack/verify/verify-data-module/) | データモジュール 1 件を、整形式 → XSD → BREX の連鎖 → 参照の順に検証し、`verification` と各工程の詳細（XSD 違反の行番号、BREX 違反の箇所、未解決の参照と理由）を返します。`skip` で工程を省けます |
| [`validate_schema`](/s1000d-stack/ja/reference/stack/verify/validate-schema/) | XSD 検証だけを行います。使う XSD は `xsi:noNamespaceSchemaLocation` のファイル名で決め、`S1000D_SPEC_DIR` の下の `xml_schema_flat/` から探します。版は `brex.xsd` 冒頭の `Issue number:` から読みます |
| [`check_references`](/s1000d-stack/ja/reference/stack/verify/check-references/) | 参照を 5 種類集め、参照先の有無を理由付き（`not-found` / `no-entity-declaration` / `file-not-found` / `no-such-id` / `no-csdb`）で返します。仕様書の章への `dmRef`（モデル識別コード `S1000D`）は参照切れではないので別枠にします |
| [`verify_csdb`](/s1000d-stack/ja/reference/stack/verify/verify-csdb/) | フォルダーの中の CSDB オブジェクト（既定は DMC と PMC）をまとめて検証し、1 件ごとの検証状態と件数の集計を返します。`offset` と `limit` で分けて読み、`reportPath` で詳細を JSON に書き出せます |
| [`suggest_fixes`](/s1000d-stack/ja/reference/stack/verify/suggest-fixes/) | `verify_data_module` と同じ検証を行い、違反ごとに直し方の候補を返します。候補はサーバーが決め、候補の出どころと確からしさ（`exact` / `several` / `none`）を付けます。`product` を渡すと、製品の値が足りず判定できない適用性にも、与える値の候補を付けます。修正を文書に当てることはしません |
| [`reconcile_dml`](/s1000d-stack/ja/reference/stack/verify/reconcile-dml/) | データ管理リスト（DML）か納入票（DDN）を CSDB と照合し、行ごとに `found` / `issue-mismatch`（対象はあるが指定の版が無い）/ `not-found` / `not-checked` と、CSDB にあるのに DML に載っていない DM・PM（`notListed`。行ごとにそのファイルの版の `issueInfo` が付きます）を返します。`path` も `xml` も省くと CSDB の DML・DDN をすべて照合します。`dmlType` などの値は解釈しません |
| [`list_schemas`](/s1000d-stack/ja/reference/stack/verify/list-schemas/) | `S1000D_SPEC_DIR` の下で見つかった `xml_schema_flat/` の一覧（版、XSD の数、スキーマ名）を返します。`schema-not-found` の原因を調べるのに使います |

## 検証状態の読み方

```mermaid
flowchart LR
  IN["データモジュール"] --> W["整形式"] --> X["XSD<br/>valid / invalid /<br/>schema-not-found / not-run"]
  X --> B["BREX の連鎖<br/>passed / violations /<br/>incomplete / not-run"]
  B --> R["参照<br/>resolved / unresolved / not-run"]
  R --> V["verification"]
```

| 項目 | 値 | 意味 |
| --- | --- | --- |
| `schema.state` | `valid` | XSD を見つけて検証し、違反が 0 |
| | `invalid` | 違反あり。`errorCount` と、行番号付きの libxml2 の文章 |
| | `schema-not-found` | 文書の版の XSD が見つからず、検証していない。`reason` に理由（`S1000D_SPEC_DIR` 未設定、`xml_schema_flat/` 無し、文書の版と違う版の XSD しか無い、など）。版が違うときは `missingIssue` に足りない版 |
| | `not-run` | `skip` で省いた、または整形式でない |
| `brex.state` | `passed` | すべての層で違反 0、評価できなかったルール 0、未解決の BREX 0 |
| | `violations` | 違反あり |
| | `incomplete` | 違反は 0 だが、連鎖の途中の BREX が無いか、評価できないルールがあるか、文書と違う版の既定 BREX に照合しなかった（`brex.missingIssue`）。検査されていない部分がある |
| `references.state` | `resolved` / `unresolved` | 未解決の参照が 0 か 1 以上か。仕様書（モデル識別コード `S1000D`）への `dmRef` は数えず、その件数を `references.specificationReferences` に返す |

:::caution[`schema-not-found` は `valid` ではありません]
XSD が見つからなかったときは検証が行われていないだけで、文書が正しいことを意味しません。`list_schemas` で配布物の置き方を確かめてください。XSD に違反した文書では要素の位置が仕様と違う可能性があるため、BREX の違反が誤って出たり隠れたりします。`schema.state` が `invalid` のときは BREX の結果を参考程度に読んでください（応答の `_notes` にも書きます）。
:::

### 文書の版と違う版の XSD では検証しません

検証に使う XSD は、文書の版（`xsi:noNamespaceSchemaLocation` の `S1000D_<版>`）と同じ版のものだけです。Issue 4.0 の文書に対して Issue 7 の配布物しか置かれていないときは、検証せずに `schema-not-found` を返し、`schema.missingIssue` で足りない版を伝えます。Issue 4.0 の文書が Issue 7 の XSD に通っても、Issue 4.0 に沿っていることは分からないためです。

```json
{
  "verification": {
    "target": { "issue": "4.0" },
    "schema": {
      "state": "schema-not-found",
      "reason": "issue-mismatch: The document follows S1000D Issue 4.0, but only XSD for Issue 7 was found. …",
      "missingIssue": { "needed": "4.0", "found": ["7"] }
    }
  }
}
```

`missingIssue.needed` の版の配布物を置くと、検証できます。同じ手順を、応答の `_notes` にも書きます。

1. [S1000D Downloads](https://users.s1000d.org/)（[s1000d.org](https://s1000d.org/) からリンクされています）で、その版の配布物を入手します。
2. 配布物の中の「XML Schema Package」の zip を、`S1000D_SPEC_DIR` の下のフォルダーに展開します。複数の版を並べて置けます。版はフォルダー名ではなく `brex.xsd` から読みます。
3. `list_schemas` で、その版が一覧に出ることを確かめます。
4. もう一度検証します。

`verify_csdb` は、足りない版ごとの文書の数を `missingSchemaIssues`（例: `[{ "needed": "4.0", "objects": 12 }]`）と `totals.schemaIssueMismatch` で返します。

:::note[版を比べられないとき]
文書の版か XSD の版が読めず、比べられないときは、1 つだけある XSD で検証し、`schema.issueNotCompared`（`document` / `schema` / `both`）を付けます。使った XSD が文書の版のものかどうかは、確かめられていません。
:::

### パッチの版は、元の版と別の版として扱います

S1000D の配布物には、XSD を差し替えるパッチがあります。パッチの XSD は、URL の版が元の版と違います。

| 文書の宣言 | 読み取る版 | 使う XSD |
| --- | --- | --- |
| `S1000D_4-0` | `4.0` | Issue 4.0 の XML Schema Package |
| `S1000D_4-0-1`・`S1000D_4-0-2` | `4.0.1`・`4.0.2` | Issue 4.0 の配布物の「Patches」の中の、それぞれのパッチ |
| `S1000D_4-1` | `4.1` | Issue 4.1 の XML Schema Package |
| `S1000D_4-1-A` | `4.1.A` | Issue 4.1 の配布物の「Patches」の中の Patch 4.1.A |

- `4.1` と `4.1.A` は別の版です。`S1000D_4-1` を宣言した文書を Patch 4.1.A の XSD で検証することも、その逆も行いません。片方の XSD しか置いていなければ、もう片方の版の文書は `schema-not-found`（`missingIssue`）になります。
- パッチは、Issue 4.0 までは 3 番目の数字（`4.0.1`）、Issue 4.1 からは英字（`4.1.A`）で表されています。英字の付いた版を区別するのは 0.14.0 からです。それより前は、`S1000D_4-1-A` を `4.1` と読んでいました。
- 配布物の中で、URL の版に英字を使っているのは Patch 4.1.A だけです。Patch 4.1.B・C・E は XSD を含まず、その既定 BREX も `S1000D_4-1-A` を宣言しています。Issue 4.2・5.0・6 のパッチは、元の版の URL のままです。
- 引数 `issue` に `"4.1.A"` を渡すと、文書の宣言と違っても Patch 4.1.A の XSD で検証します。この場合の結果は、文書が宣言した版に沿っているかどうかを表しません。

### 既定 BREX は、文書の版のものだけに照合します

既定 BREX は、その版の仕様書の決まりを書いたデータモジュールで、版ごとに DMC が違います（システム差異コード。Issue 7 は `S1000D-J-04-10-0301-00A-022A-D`、Issue 4.2 は `S1000D-F-…`）。違う版の既定 BREX に通っても、文書の版の決まりに沿っていることは分かりません。そのため、次のように扱います（0.15.0 から）。

| 場合 | `brex` の結果 |
| --- | --- |
| 文書か、連鎖の中の BREX が、文書と違う版の既定 BREX を `brexDmRef` で指している | その既定 BREX には照合しません。`state` は `incomplete`（ほかの層に違反があれば `violations`）で、`missingIssue` と `mismatchedDefaultBrex` が付きます |
| 連鎖が、既定 BREX に届かずに終わる（自分自身を参照する自作の BREX で終わる、など） | 連鎖の層には照合します。`state` は `passed` のままで、`defaultBrexReached` が `false` になります |
| 連鎖が、文書の版の既定 BREX で終わる | これまでどおり照合します。`defaultBrexReached` は `true` です |

```json
{
  "brex": {
    "state": "incomplete",
    "layers": 1,
    "violationCount": 0,
    "unresolved": [],
    "defaultBrexReached": false,
    "reason": "issue-mismatch: The document follows S1000D Issue 4.2, but its BREX chain leads to the default BREX of Issue 7 (S1000D-J-04-10-0301-00A-022A-D). …",
    "missingIssue": { "needed": "4.2", "found": ["7"] },
    "mismatchedDefaultBrex": "S1000D-J-04-10-0301-00A-022A-D"
  }
}
```

- `missingIssue.needed` は文書の版、`found` は連鎖がつながっていた既定 BREX の版です。どちらの場合も、`_notes` に同じ内容の文を書きます。
- 版は、パッチを外した元の版で比べます。`S1000D_4-1` を宣言した文書と、`S1000D_4-1-A` を宣言する既定 BREX は、同じ版として照合します。Issue 4.0 の配布物には `S1000D_4-0` を宣言する既定 BREX が無く、Issue 4.1 の最新の既定 BREX は `S1000D_4-1-A` を宣言しているためです。XSD は、パッチの単位まで比べます（上の節）。
- 比べるのは既定 BREX だけです。プロジェクトの BREX が、文書と違う版のスキーマで書かれていても、照合します。
- `verify_csdb` は、件数を `totals.brexIssueMismatch` と `totals.brexWithoutDefaultBrex` で返します。

:::note[どの BREX に従うかは、プロジェクトが決めます]
`missingIssue` が付いたときに直すのは、環境ではなくデータです。文書か、連鎖の中の BREX の `brexDmRef` が、別の版の既定 BREX を名指ししています。どの BREX に従うかはプロジェクトの決定なので、サーバーは `brexDmRef` を書き換える候補を出しません。
:::

### `brexDmRef` に発行番号があれば、その発行番号の BREX に照合します

ここでの発行番号は、BREX のデータモジュール自身の版（`issueInfo` の `issueNumber` と `inWork`）です。S1000D の版（Issue）とは別のものです。CSDB には、同じ DMC の BREX が `004-00`・`005-00` のように並ぶことがあります。0.16.0 から、次のように選びます。

| `brexDmRef` の書き方 | 照合に使う BREX |
| --- | --- |
| 発行番号があり、その発行番号の BREX が CSDB にある | その発行番号の BREX |
| 発行番号があるが、その発行番号の BREX が無い | 発行番号のいちばん大きい BREX。`requestedNotFound` が付きます |
| 発行番号が無い | 発行番号のいちばん大きい BREX（0.15.0 までと同じ） |

どの発行番号を使ったかは、`brex.layerIssues` に、文書に近い層から順に返します。連鎖の 2 層目以降（BREX が持つ `brexDmRef`）も、同じ決まりで選びます。

```json
{
  "brex": {
    "state": "passed",
    "layers": 2,
    "layerIssues": [
      { "brex": "KENBAIKI-A-00-00-00-00A-022A-D", "requested": "003-00", "used": "003-00", "newerIssue": "004-00" },
      { "brex": "S1000D-J-04-10-0301-00A-022A-D", "used": "001-00" }
    ]
  }
}
```

| 項目 | 意味 |
| --- | --- |
| `requested` | `brexDmRef` に書かれていた発行番号。書かれていなければ付きません |
| `used` | 照合に使った BREX の発行番号 |
| `requestedNotFound` | `requested` の BREX が無く、別の発行番号で照合しました。`state` は、`used` の BREX に照合した結果です |
| `newerIssue` | `used` より新しい発行番号の BREX が CSDB にあります。新しい版の決まりに沿っているかは、この結果からは分かりません |
| `inWork` | 作業中の版（`inWork` が `00` でない）の BREX で照合しました。決まりは発行前で、変わることがあります |

- `requestedNotFound`・`newerIssue`・`inWork` が付いても、`state` は変わりません。それぞれ `_notes` にも書きます。
- 発行番号は数として比べます（`004` と `4` は同じです）。
- `verify_csdb` は、当てはまる層を持つ文書の数を `totals.brexRequestedIssueNotFound`・`totals.brexNewerIssueAvailable`・`totals.brexInWork` で返します。

:::caution[0.15.0 までと結果が変わることがあります]
`brexDmRef` が、いちばん新しい版でない BREX の発行番号を指している文書は、これまで新しい版の BREX に照合していました。0.16.0 からは、書かれた発行番号の BREX に照合するので、違反の数が変わることがあります。
:::

## 修正提案の読み方

`suggest_fixes` の応答は、検証状態（`verification`）と修正提案の一覧（`fixes`）です。修正提案 1 件は次の項目を持ちます。

| 項目 | 内容 |
| --- | --- |
| `kind` | 何に対する提案か（`schema` / `brex-value` / `brex-forbidden` / `brex-missing` / `brex-notation` / `reference` / `applicability`） |
| `location` | 違反の場所（XPath と行番号） |
| `problem` | 何が問題か（元の結果の文章） |
| `candidates` | 直し方の候補。`action`（`replace` / `remove` / `add` / `retarget` / `provide`）、`value`、`target`（直す対象）、`description` |
| `confidence` | `exact` = 候補が 1 つで値も決まる、`several` = 複数の候補から選ぶ、または範囲・正規表現に合う値を選ぶ、`none` = 候補を決められない |
| `source` | 候補の出どころ（BREX のルール ID、XSD の定義の名前、CSDB、文書の中の id、ACT・CCT・PCT） |
| `note` | 候補を決められない理由や、選ぶときの注意 |

候補はすべてサーバーが決めます。BREX の値の違反ならそのルールの許可値と説明文、XSD の違反なら libxml2 の文章か XSD の定義にある列挙値・正規表現・要素名、参照切れなら CSDB にある近いデータモジュールコードや拡張子だけ違うファイル、というように、出どころのはっきりした値だけを候補にします。LLM には候補の中から選んで説明させ、候補の外の値を考え出させない使い方を想定しています。このことは MCP の `instructions` にも書いてあります。

- `confidence` が `none` のときは、利用者に聞いてください。
- `valueForm` が `range` か `pattern` の候補は、値ではなく制約です。それに合う具体的な値は利用者に決めてもらいます。
- `action` が `provide` の候補は、文書の変更ではなく、適用性の判定に使う製品の値です。
- 仕様書の章への `dmRef`（モデル識別コード `S1000D`）は誤りではないので、既定では一覧に出さず件数だけを `omitted.specificationReferences` に返します。
- 修正を当てた後は、もう一度検証してください。

## 答えたサーバーの版（`_server`）

すべてのツールの応答は、最後の項目に `_server` を持ちます。答えたサーバーのパッケージ名（`name`）と版（`version`）、実際に読み込んでいる s1000d-core の版（`core`）です。成功の応答にも、`{"error": …}` の応答にも付きます。

```json
"_server": { "name": "@shuji-bonji/s1000d-verify-mcp", "version": "<版>", "core": "<core の版>" }
```

この版は、ディスクに入っているパッケージではなく、いま答えているプロセスのものです。新しい版が公開された後もホストが起動したままだと、古い版のプロセスが答え続けます。`_server` の版が期待と違うときは、ホストを起動し直してください。

## できないこと

- **S1000D への準拠は判定しません。** `valid` と `passed` は「XSD と、機械で検査できる BREX のルールに誤りが無かった」ことだけを意味します。`nonContextRules`（文章で書かれた取り決め）は `manualChecks` として返し、判断は人が行います。プロジェクトのビジネスルール文書はどのツールの対象でもありません。
- BREX のルールの説明や値の意味は返しません。それは [`s1000d-brex-mcp`](/s1000d-stack/ja/mcp/brex-mcp/) の `explain_brex` / `lookup_value` の仕事です。重大度コード（`brsl01`〜`brsl99`）はそのまま返します。
- 適用性（どの製品に当てはまるか）は判定しません。`check_references` は `applicRefId` の参照先があるかだけを見ます。判定は [`s1000d-reader-mcp`](/s1000d-stack/ja/mcp/reader-mcp/) が行います。例外は `product` を渡した `suggest_fixes` で、製品の値が足りず判定できない適用性だけを報告します。
- 修正を文書に当てることはしません。`suggest_fixes` は候補を返すだけです。

## 設定

| 環境変数 | 内容 |
| --- | --- |
| `S1000D_SPEC_DIR` | S1000D の配布物を展開したフォルダー。XSD（`xml_schema_flat/`。内側の「XML Schema Package」の zip を展開しておく）と既定 BREX をこの下から探します |
| `S1000D_CSDB_DIR` | プロジェクトのデータモジュールが置かれたフォルダー。`:`（Windows は `;`）区切りで複数指定できます。参照先の DM・PM・ICN ファイルと、連鎖の途中の BREX をここから探します |

```json
{
  "mcpServers": {
    "s1000d-verify": {
      "command": "npx",
      "args": ["-y", "@shuji-bonji/s1000d-verify-mcp"],
      "env": {
        "S1000D_SPEC_DIR": "/path/to/s1000d/issue-7",
        "S1000D_CSDB_DIR": "/path/to/project/csdb"
      }
    }
  }
}
```

環境変数が無いときは、設定ファイル `~/.config/s1000d-stack/config.json`（`XDG_CONFIG_HOME` があればその下、`S1000D_CONFIG` で場所を変更可）の `specDir` と `csdbDirs` を読みます。Claude Desktop に plugin で入れたときのように、環境変数がサーバーに渡らない場合に使います。書き方は[はじめに](/s1000d-stack/ja/guide/getting-started/)にあります。CSDB の外のファイルをツールに読ませるには、入力の置き場所（同じファイルの `inputDirs` か `S1000D_INPUT_DIRS`。読むだけ）を設定します。パスの引数は CSDB か入力の置き場所の中に限り（外は `outside-locations`）、どちらも設定していなければ断ります（`locations-not-set`）。[はじめに](/s1000d-stack/ja/guide/getting-started/)を見てください。

CSDB は起動時の設定だけで決まります。ツールの引数 `csdbDirs` は廃止しました（reader 0.26.0・verify 0.20.0）。渡すと `argument-removed` を返します。存在しないフォルダーは使わず、応答の `_notes` に書きます。

引数を直せば済む誤りは、ツールの失敗（`isError`）ではなく、s1000d-writer-mcp と同じ `error: { code, path, detail }` で返します。`code` は `file-not-found`（ファイルが無い）・`no-csdb`（CSDB のフォルダーが無い）・`input-error`（引数の形が違う、必要な引数が無い） のどれかで、`path` は直す引数（`/path`、`/fromPath` など）です。使えないパスの引数は `locations-not-set`・`outside-locations`・`ambiguous-path` で返します。

既定は stdio です。`--http` を付けると Streamable HTTP（既定 `http://127.0.0.1:3000/mcp`。`--host` / `--port` / `--path` で変更）で起動し、CSDB 製品のサーバーや Web アプリから HTTP で呼べます。loopback に束縛したときは `Host` と `Origin` を localhost 系に限ります。それ以外のアドレスでは、環境変数 `S1000D_HTTP_TOKEN`（16 文字以上）が無いと起動せず、`Authorization: Bearer <トークン>` の無い要求には 401 を返します（`/healthz` はトークン不要）。トークンを設定したときは、loopback でもトークンが要ります。利用者ごとの権限とマルチテナントはサーバーでは持ちません（[CSDB 製品への組み込みの設計](https://github.com/shuji-bonji/s1000d-stack/blob/main/docs/design/agent-platform.md)の境界）。

## XSD の探し方

配布物の中には `brex.xsd` を含む `xml_schema_flat/` が 2 つあります。XML Schema Package のものと、データ辞書（`data_dictionary_7/Files/`）の中の写しです。写しの方は `xs:import` が `http://www.w3.org/2001/xml.xsd` のような絶対 URL で、libxml2 がネットワークに出ようとして失敗するため、使いません。XML Schema Package 側の XSD は `xml.xsd` のように相対パスで import しているので、同じフォルダーの XSD をまとめて登録すれば解決します。

XSD 検証は `libxml2-wasm`（libxml2 の WebAssembly 版）で行い、XSD ごとに 1 回コンパイルして使い回します。Issue 7 の Bike Samples 106 件を 0.5 秒以内で検証できます。採用の経緯（`xmllint-wasm` との比較）は hub リポジトリの `docs/DECISIONS-archive.md` の D-15 にあります。

## 公式サンプルで分かること

Bike Samples の DMC 106 件と PMC 4 件は、すべて Issue 7 の XSD に適合します。一方、`dmRef` 1,843 件のうち 954 件はモデル識別コード `S1000D` の DMC、つまり仕様書の章への参照で、CSDB には無いので未解決になります（ほぼすべてビジネスルール文書 `…-024A-D` の中）。`check_references` はこれを `specificationReferences` として別枠で返し、`unresolved` には入れません。検証状態の `references.unresolvedCount` と `references.state` も同じ数え方で、未解決が仕様書への参照だけの DM は `resolved` になります。また、DOCTYPE で `.PNG` と宣言された ICN の実ファイルが `.SVG` という不整合が 1 件あり、`file-not-found` として報告されます。拡張子の違いを許す寛容な解決は入れていません。宣言どおりに置かれていないことは、納品の検査で見つけたい事実だからです。そのかわり `suggest_fixes` は、この参照に「同じ名前で拡張子が `.SVG` のファイル」を候補として返し、宣言の `NDATA` も合わせて直す必要があることを説明に添えます。


---
title: s1000d-reader-mcp
description: データモジュールを XML ではなく構造として読み、適用性を判定し、検証状態を添えて返す MCP サーバーの設定とツールを説明します。
---

`s1000d-reader-mcp` は、データモジュールとパブリケーションモジュールを LLM が**構造として**読むための MCP サーバーです。見出しの階層、番号付きの手順、警告・注意・注記、図（ICN）、表、参照先の題名を保ったまま返し、どの製品に当てはまるか（[適用性](/s1000d-stack/ja/guide/applicability/)）はサーバーが判定して結果だけを渡します。すべての応答に「どこまで検証済みか」（`verification`）が付きます。7 つのツールを持ちます。

[GitHub](https://github.com/shuji-bonji/s1000d-reader-mcp) / [npm](https://www.npmjs.com/package/@shuji-bonji/s1000d-reader-mcp)

## できること

| ツール | 内容 |
| --- | --- |
| [`list_data_modules`](/s1000d-stack/ja/reference/stack/reader/list-data-modules/) | CSDB の中のデータモジュール（指定すれば PM・DML・DDN・IMF・UPF も）を、DMC・題名・版・言語・スキーマ名・適用性の表示文付きで一覧にします。モデル識別コード・システムコード・情報コード・スキーマ名・題名の文字で絞れます。DML・DDN の行には、コードと行数（納入物の件数）、CSDB との照合の集計（`found` / `issue-mismatch` / `not-found` / `not-checked`。DML の行には、CSDB にあって DML に載っていない件数の `notListedCount` も）が付きます。行ごとの結果は `s1000d-verify-mcp` の `reconcile_dml` が返します |
| [`read_data_module`](/s1000d-stack/ja/reference/stack/reader/read-data-module/) | データモジュール 1 件を構造で読みます。識別・状態部、本文の木、参照（題名付き）、検証状態。`product` を渡すとブロックごとに `applicable` / `notApplicable` / `undetermined` を付けます。`includeLocation: true` を渡すと、各節点に `location`（`path`・`line`・`column`）が付きます |
| [`read_publication_module`](/s1000d-stack/ja/reference/stack/reader/read-publication-module/) | パブリケーションモジュールを目次として読みます。`pmEntry` の木と、各 `dmRef` / `pmRef` の解決先（ファイル・題名・版） |
| [`resolve_reference`](/s1000d-stack/ja/reference/stack/reader/resolve-reference/) | DMC・PMC・ICN を CSDB のファイルに解決します。ICN は参照元の DOCTYPE 宣言（ファイル名と NOTATION）も返します |
| [`describe_applicability`](/s1000d-stack/ja/reference/stack/reader/describe-applicability/) | 適用性の語彙を返します。ACT の製品属性、CCT の条件、PCT の製品、文書の `applic` 文（id と表示文）、PCT が値を割り当てていない属性。ここでは何も判定しません |
| [`read_icn_metadata`](/s1000d-stack/ja/reference/stack/reader/read-icn-metadata/) | ICN メタデータファイル（IMF）を読みます。ICN・版・題名・キーワード・機密区分と、状態部の項目の一覧 |
| [`list_inputs`](/s1000d-stack/ja/reference/stack/reader/list-inputs/) | 入力の置き場所（`S1000D_INPUT_DIRS`。読むだけ）のファイルを、引数に渡す値付きで一覧します。サブフォルダー・拡張子・名前で絞れ、深さと件数に上限があります。ドットで始まる名前・`node_modules`・シンボリックリンクは除きます |

## 本文の形

内容部の XML はそのまま返さず、データモジュールの種類ごとの読み取り部分が共通の形（節点の木）に揃えます。

```mermaid
flowchart LR
  D["descript<br/>説明"] --> T
  P["proced<br/>手順"] --> T
  PR["process<br/>プロセス（分岐）"] --> T
  F["fault<br/>故障探求"] --> T
  PM["pm<br/>目次"] --> T["共通の形<br/>section / para / list / table / figure / admonition<br/>step（番号 1、1.1）/ requirements / sequence / if / dialog / entry"]
  O["それ以外の種類"] --> U["structured: false<br/>識別・状態部だけ"]
```

- 手順には `1`、`1.1` のような番号を組み立てて付けます。
- 段落の中の参照は `[→ DMC 題名]` の形で文に埋め込み、`refs` にも集めます。参照先の題名は CSDB から読みます。LLM が DMC だけを見て中身を推測しないためです。
- 要件（`preliminaryRqmts` / `closeRqmts`）は「conditions: … / persons: … / support equipment: …」の 1 文に要約します。
- 故障探求の問いと答えは `question` と `choices`（答えごとの次の手順の id）にします。
- 読み取り部分が知らない要素は捨てず、`kind: "unknown"` として文だけを残し、`content.unknownElements` に名前と数を返します。読み取り部分を広げる材料になります。Issue 7 の Bike Samples では、本文を構造化している 5 種のどれにも未知の要素はありません（s1000d-core 0.12.0 以降）。

### 節点の場所（`includeLocation`）

`read_data_module` に `includeLocation: true` を渡すと、本文と概要（`section: "outline"`）の各節点に、`location`（`path`・`line`・`column`）が付きます。`path` は、その節点の元になった要素の、いまの文書での場所です（例: `/dmodule/content/procedure/mainProcedure/proceduralStep[2]`）。既定は `false` で、`location` は付きません。

[s1000d-writer-mcp](/s1000d-stack/ja/mcp/writer-mcp/) の `edit_data_module` は、編集する場所をこの `location.path` で受け取ります。値はそのまま写し、自分で組み立てないでください。

親の節点の `text` として返る段落には、節点が無いので `location` もありません。手順（`proceduralStep`）の直下にある、子を持たない段落は、手順の節点の `text` にまとめて返すので、これに当たります。0.13.0 から、`includeLocation: true` で本文を読むとき（`section` が `content`・`all`）は、手順の節点に `textLocations`（まとめた段落ごとの `location`。並びの順）が付きます。概要（`section: "outline"`）の節点には付きません。その段落だけを取り除く・移すときは、`textLocations` の `path` を使ってください。リストの項目（段落が 1 つで、その段落が `text` になるもの）には `textLocations` が付かないので、項目そのものを対象にします。

### 更新の理由と変更の印

0.13.0 から、`read_data_module` は、データモジュールに書かれている更新の理由と変更の印を返します。値は書かれたまま返し、何が変わったかや、印の付け方が仕様に合っているかは判定しません。

| 項目 | 内容 |
| --- | --- |
| `identAndStatus.reasonForUpdates` | 識別・状態部の `reasonForUpdate` を、並びの順に返します（`id`・`updateReasonType`・`updateHighlight`・`applicRefId`・`paragraphs`）。1 つも無ければ、項目そのものがありません |
| 節点と参照の `change` | その要素に書かれている `changeType`・`changeMark`・`reasonForUpdateRefIds` です |
| `content.changeMarks` | 3 つの属性のどれかを持つ要素と `changeInline` を、文書の順にすべて返します（`element`・`path`・`line`・`column` と 3 つの属性）。節点にならない要素（`title`、表の `row` など）と、本文を構造化して読まない種類のデータモジュールの要素も入ります |

[s1000d-writer-mcp](/s1000d-stack/ja/mcp/writer-mcp/) の `edit_data_module` で、同じ理由による 2 回目からの編集に変更の印を付けるときは、`identAndStatus.reasonForUpdates[].id` を `marking.reasonRefId` に渡します。

## 適用性と検証状態

`product` を渡さないときは、式（`assert`・`evaluate`）のある適用性は `undetermined` で、`displayText`（人が読む適用範囲の文）だけを返します。式が無く表示文だけの適用性は、判定するものが無いので、`product` が無くても `applicable`（`reason` は `no expression (display text only)`）です。`assert` の式はどんなときも返しません。適用性の仕組み（ACT・CCT・PCT、式の評価）は [適用性のページ](/s1000d-stack/ja/guide/applicability/)に書いています。

### 3 値の読み方

| 状態 | 意味 | LLM の読み方 |
| --- | --- | --- |
| `applicable` | 渡した製品に当てはまる | そのまま使う |
| `notApplicable` | 当てはまらない | 答えに混ぜない。`omitNotApplicable` で本文から省ける |
| `undetermined` | 判定できない。`reason` に「製品に `type` の値が無い」「`product` が渡されていない」「適用性リポジトリに無い」などの理由 | 「当てはまらない」と読まない。足りない値を利用者に聞く |

`and` / `or` が確定した枝で足りなかった値は理由に含めません。

### 製品の値をどう決めるか

`describe_applicability` が、対象データモジュールの ACT・CCT・PCT を CSDB から探して、使える属性と値、PCT に登録された製品、文書の中の `applic` 文の一覧を返します。LLM はこれを見て利用者に「どの機種ですか」と聞き、答えを `product` として `read_data_module` に渡します。

PCT に登録された製品をそのまま渡すこともできますが、PCT が値を割り当てていない属性があると、その属性を使う文は `undetermined` のままになります。`describe_applicability` はそのような属性を `propertiesNotAssignedInPct` として一覧にするので、不足分を補ってください。

### 別のデータモジュールにある適用性文

`referencedApplicGroupRef/applicRef` が `applicIdentValue` で指す `applic` 文は、`S1000D_CSDB_DIR` の中から `applic/@applicIdentValue` を持つデータモジュール（適用性リポジトリ）を集めて解決します。見つからなければ「リポジトリに無い」理由で `undetermined` になります。

### 検証状態

検証は既定で XSD だけを行います（`verify: "schema"`）。`verify: "full"` で BREX の連鎖への照合と参照の解決も行い、`verify: "none"` で省きます。省いた工程は `not-run`、XSD が見つからなければ `schema-not-found` と明記され、どちらも `valid` ではありません。XSD に違反した文書は要素の位置が仕様と違う可能性があるため、本文の読み取りも疑ってください。検証に使う XSD は、文書の版と同じ版のものだけです。別の版の XSD しか無いときは、文書を読んだうえで `schema-not-found` を返し、`verification.schema.missingIssue` で足りない版を伝えます（[s1000d-verify-mcp の説明](/s1000d-stack/ja/mcp/verify-mcp/)）。

```mermaid
flowchart LR
  Q["LLM の問い"] --> L["list_data_modules<br/>題名・版・スキーマ名で一覧"]
  L --> DA["describe_applicability<br/>属性と値、PCT の製品"]
  DA --> RD["read_data_module（product 付き）<br/>本文の木 ＋ 判定 ＋ verification"]
  RD --> RR["resolve_reference<br/>DMC・PMC・ICN → ファイル"]
  PM["read_publication_module<br/>目次"] --> RD
```

## 答えたサーバーの版（`_server`）

すべてのツールの応答は、最後の項目に `_server` を持ちます。答えたサーバーのパッケージ名（`name`）と版（`version`）、実際に読み込んでいる s1000d-core の版（`core`）です。成功の応答にも、`{"error": …}` の応答にも付きます。

```json
"_server": { "name": "@shuji-bonji/s1000d-reader-mcp", "version": "<版>", "core": "<core の版>" }
```

この版は、ディスクに入っているパッケージではなく、いま答えているプロセスのものです。新しい版が公開された後もホストが起動したままだと、古い版のプロセスが答え続けます。`_server` の版が期待と違うときは、ホストを起動し直してください。

## できないこと

- **要約・翻訳はしません。** 要約に要る材料（見出し、手順の番号、警告の種類、参照先）を落とさずに返すのが仕事です。
- **S1000D への準拠は判定しません。** XSD・BREX の違反の中身は [`s1000d-verify-mcp`](/s1000d-stack/ja/mcp/verify-mcp/)、BREX のルールの説明は [`s1000d-brex-mcp`](/s1000d-stack/ja/mcp/brex-mcp/) で読んでください。
- 本文を構造化しているのは `descript` / `proced` / `process` / `fault` / `pm` の 5 種です。他の種類は `content.structured: false` で、識別・状態部だけを返します。

## 設定

| 環境変数 | 内容 |
| --- | --- |
| `S1000D_SPEC_DIR` | S1000D の配布物を展開したフォルダー。XSD と既定 BREX をこの下から探します |
| `S1000D_CSDB_DIR` | プロジェクトのデータモジュールが置かれたフォルダー。`:`（Windows は `;`）区切りで複数指定できます。DMC での読み取り、参照先、ACT・CCT・PCT、適用性リポジトリをここから探します |

```json
{
  "mcpServers": {
    "s1000d-reader": {
      "command": "npx",
      "args": ["-y", "@shuji-bonji/s1000d-reader-mcp"],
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

引数を直せば済む誤りは、ツールの失敗（`isError`）ではなく、s1000d-writer-mcp と同じ `error: { code, path, detail }` で返します。`code` は `file-not-found`（ファイルが無い）・`no-csdb`（CSDB のフォルダーが無い）・`not-found`（DMC・PMC・ICN が CSDB に無い）・`input-error`（引数の形が違う、必要な引数が無い） のどれかで、`path` は直す引数（`/path`、`/fromPath` など）です。使えないパスの引数は `locations-not-set`・`outside-locations`・`ambiguous-path` で返します。

既定は stdio です。`--http` を付けると Streamable HTTP（既定 `http://127.0.0.1:3000/mcp`。`--host` / `--port` / `--path` で変更）で起動し、CSDB 製品のサーバーや Web アプリから HTTP で呼べます。loopback に束縛したときは `Host` と `Origin` を localhost 系に限ります。それ以外のアドレスでは、環境変数 `S1000D_HTTP_TOKEN`（16 文字以上）が無いと起動せず、`Authorization: Bearer <トークン>` の無い要求には 401 を返します（`/healthz` はトークン不要）。トークンを設定したときは、loopback でもトークンが要ります。利用者ごとの権限とマルチテナントはサーバーでは持ちません（[CSDB 製品への組み込みの設計](https://github.com/shuji-bonji/s1000d-stack/blob/main/docs/design/agent-platform.md)の境界）。

## 応答の例

`read_data_module` の手順 1 件は次の形です（Bike Samples の手順データモジュールを、PCT の製品に `type` を補って読んだもの）。

```json
{
  "kind": "step",
  "element": "proceduralStep",
  "number": "1",
  "text": "Open the light circuit breaker located on the handlebar",
  "applicRefId": "app-0001",
  "applicability": {
    "state": "applicable",
    "displayText": "Mountain storm Mk1",
    "applicId": "app-0001"
  },
  "children": []
}
```


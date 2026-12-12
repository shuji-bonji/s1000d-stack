---
title: 導入手順
description: s1000d-stack を使い始めるために用意するものと、MCP サーバーの登録から最初の操作までを説明します。
---

`s1000d-stack` を使い始めるために用意するものと、最初の操作を説明します。この道具が何をするものかは [S1000D Stack とは](/s1000d-stack/ja/guide/overview/) をご覧ください。

## 用意するもの

```mermaid
flowchart LR
  A["s1000d.org で配布物を入手<br/>（利用条件に同意）"] --> B["フォルダーに展開<br/>内側の Default BREX と<br/>XML Schema Package の zip も展開する"]
  B --> C["S1000D_SPEC_DIR にそのフォルダーを指定"]
  D["自分のデータモジュールと BREX<br/>（CSDB のフォルダー）"] --> E["S1000D_CSDB_DIR に指定"]
  C --> F["s1000d-brex-mcp を MCP クライアントに登録"]
  E --> F
```

1. **S1000D の配布物**。[s1000d.org](https://s1000d.org/) のダウンロードページから、データモジュールと同じ版の zip を入手し、1 つのフォルダーに展開します。ここでは Issue 7（`S1000D Issue 7.zip`）を例にします。展開すると、仕様書の PDF と、内側の zip が 10 本出てきます。MCP サーバーが読むのは、そのうち次の 2 本の中身です。

   | 内側の zip | 中身 | 展開 |
   | --- | --- | --- |
   | `S1000D Issue 7 Default BREX.zip` | 既定 BREX（`DMC-S1000D-*-04-10-0301-00A-022A-D_*.XML`） | 必要 |
   | `S1000D Issue 7 XML Schema Package.zip` | XML スキーマ（`xml_schema_flat/` の XSD） | 必要 |
   | `S1000D Issue 7 Bike Samples.zip` | 自転車のサンプル CSDB | 試しに読むときだけ |

   ほかの 7 本（Data Dictionary、Example SNS など）は、MCP サーバーは読みません。展開しなくてもかまいません。内側の zip は展開後も元の zip ファイルが残りますが、MCP サーバーは zip を開かないので、残したままで問題ありません。展開先のフォルダー名は自由です（サーバーは `S1000D_SPEC_DIR` の下を探して、既定 BREX のファイル名と `brex.xsd` のある `xml_schema_flat/` を見つけます）。

   Issue 4.2・4.1・4.0 系のデータモジュールを扱うときは、その版の配布物を同じように展開し、`S1000D_SPEC_DIR` にはその版のフォルダーを指定します。内側の zip とフォルダーの名前は、版によって違います。Issue 4.1 と Issue 4.0 の配布物には、同じ版の XSD のフォルダーが複数入っています（元のものと、パッチのもの）。どれを使うかは、環境変数 `S1000D_SCHEMA_DIR` で選べます。Issue 4.1 では、パッチを除いても中身の違う XSD が 2 組あります（`xml_schema_flat/` と `XML Schema package/Schemas/`）。違うのは `brex.xsd` と `process.xsd` で、`xml_schema_flat/` の側だけが、段落の中に乗員の手順の要素（`crewDrill` など）を置くことを許します。`XML Schema package/Schemas/` は、データ辞書に入っている XSD、Patch 4.1.A、Issue 4.2 と同じ内容なので、Issue 4.1 の文書にはこちらを `S1000D_SCHEMA_DIR` に指定することを勧めます。版ごとに確かめた範囲は、[全体構成の「対象とする版」](/s1000d-stack/ja/guide/architecture/#対象とする版)にあります。
2. **Node.js 22 以上**。MCP サーバーは `npx` で起動できます。
3. **MCP クライアント**。Claude Desktop や Claude Code など、MCP サーバーを登録できるものです。

:::caution[配布物は再配布できません]
S1000D の仕様書・XML スキーマ・既定 BREX・公式サンプルの利用条件は、非独占的な利用を許諾するだけで、再配布の権利を与えていません。このプロジェクトのパッケージにはそれらを含めず、利用者ご自身で入手したものを環境変数 `S1000D_SPEC_DIR` で指定する方式にしています。詳しくは[仕様書の扱いと商標](/s1000d-stack/ja/guide/license/)をご覧ください。
:::

## 最初の一歩

Claude Desktop の設定ファイル（`claude_desktop_config.json`）に次を足して再起動します。

```json
{
  "mcpServers": {
    "s1000d-brex": {
      "command": "npx",
      "args": ["-y", "@shuji-bonji/s1000d-brex-mcp"],
      "env": {
        "S1000D_SPEC_DIR": "/path/to/s1000d/issue-7",
        "S1000D_CSDB_DIR": "/path/to/your/csdb"
      }
    }
  }
}
```

登録できたら、次のように頼んでみてください。

- 「既定 BREX のうち、descript（説明データモジュール）に関わるルールを 20 件、分かりやすく説明して」 → `explain_brex`
- 「このデータモジュール（パス）を BREX に照合して、違反を一覧にして」 → `check_against_brex`
- 「`securityClassification` の `01` はこの BREX では何を意味する？」 → `lookup_value`

`s1000d-verify-mcp`・`s1000d-reader-mcp`・`s1000d-writer-mcp` も、名前と `args` のパッケージ名（`@shuji-bonji/s1000d-verify-mcp` など）を変えるだけで、同じ形で登録できます。`s1000d-writer-mcp` はファイルを書き込めるので、書き込み先にするフォルダーを `S1000D_CSDB_DIR` の先頭に指定してください。詳しくは [s1000d-writer-mcp](/s1000d-stack/ja/mcp/writer-mcp/) のページを参照してください。

:::tip[Claude Code では plugin からも入れられます]
4 つの MCP サーバーは MCP Registry（`io.github.shuji-bonji/s1000d-brex-mcp` など）と、個人の marketplace [shuji-bonji/claude-plugins](https://github.com/shuji-bonji/claude-plugins)（category `s1000d`）に載せています。Claude Code では `claude plugin marketplace add shuji-bonji/claude-plugins` の後に `claude plugin install s1000d-brex-mcp@shuji-bonji` で入ります。plugin は環境変数を設定しません。Claude Code では、`S1000D_SPEC_DIR` と `S1000D_CSDB_DIR` を設定したシェルから起動すれば、その値が渡ります。
:::

### 環境変数が渡らないとき（設定ファイル）

Claude Desktop は、plugin で入れたサーバーに環境変数を渡しません。このような場合は、設定ファイル `~/.config/s1000d-stack/config.json` に配布物と CSDB の場所を書いてください。環境変数が無いとき、4 つのサーバーはこのファイルを読みます（brex・verify・reader は 0.3.0 以降、writer は最初の版から）。

```json
{
  "specDir": "/path/to/s1000d/issue-7",
  "csdbDirs": ["/path/to/your/csdb"]
}
```

- 環境変数があれば、そちらが優先します。
- `~/` で始まるパスと、設定ファイルのあるフォルダーからの相対パスも使えます。
- 場所は `XDG_CONFIG_HOME` に従い、`S1000D_CONFIG` で別のファイルを指せます。
- 設定ファイルは呼び出しのたびに読み直すので、書き換えたあとにサーバーを再起動する必要はありません。

#### 読み書きする場所（`csdbDirs`・`inputDirs`・`reportDir`）

サーバーは、ここで決めた場所だけを、目的ごとに読み書きします（reader 0.26.0・writer 0.21.0・verify 0.20.0・brex 0.15.0 以降）。フォルダーを渡すツールの引数はありません。

```json
{
  "specDir": "/path/to/s1000d/issue-7",
  "csdbDirs": ["/path/to/your/csdb"],
  "inputDirs": ["/path/to/your/input"],
  "reportDir": "/path/to/your/reports"
}
```

| 場所 | 設定ファイル | 環境変数 | 使い道 |
|---|---|---|---|
| CSDB | `csdbDirs` | `S1000D_CSDB_DIR` | 読み書き。1 件目が writer の書き込み先 |
| 入力の置き場所 | `inputDirs` | `S1000D_INPUT_DIRS` | 読むだけ。CSDB の外に置いた下書き・マニュアル・素材・DM の写しなど |
| レポートの出力先 | `reportDir` | `S1000D_REPORT_DIR` | verify の `verify_csdb` のレポート（`reportFile` はこの中のファイル名） |

- パスの引数（`path`・`manualPath` など）は、絶対パスか、入力の置き場所・CSDB を基準にした相対パス（例 `dm/DMC-….XML`）で渡します。その外は `outside-locations` で断ります。シンボリックリンクは解いてから確かめます。
- CSDB も入力の置き場所も設定していないときは、パスを伴う呼び出しをすべて `locations-not-set` で断り、起動時と instructions で知らせます。`xml` で渡す呼び出しは動きます。
- writer は入力の置き場所へ書き戻しません。そこにある `path` は、`writeSkipped.reason` を `read-only-location` にして返します。
- 入力の置き場所のファイルは、s1000d-reader-mcp（0.27.0 以降）の `list_inputs` で一覧できます（ドットで始まる名前・`node_modules`・シンボリックリンクは除き、深さと件数に上限があります）。ファイルのパスを LLM に伝えるか、マニュアルに書かれたパスを使わせることもできます。
- 以前の版の `allowedDirs` / `S1000D_ALLOWED_DIRS` は読みません。消して上の場所を設定し、クライアントを起動し直してください。
- Claude Desktop の plugin には環境変数が渡らないので、場所はこのファイルに書いてください。

## 次に読むもの

- S1000D を初めて触る方は [IETM と S1000D](/s1000d-stack/ja/guide/ietm-and-s1000d/) から
- この道具の全体像は [S1000D Stack とは](/s1000d-stack/ja/guide/overview/) と [ユースケース](/s1000d-stack/ja/use-cases/) へ
- BREX を渡された方は [BREX（ビジネスルール交換）](/s1000d-stack/ja/guide/brex/) と [s1000d-brex-mcp](/s1000d-stack/ja/mcp/brex-mcp/) へ
- 概念を体系的に学びたい方は Zenn Book [IETM入門 — 概念から S1000D まで](https://zenn.dev/shuji_bonji/books/ietm-overview) へ

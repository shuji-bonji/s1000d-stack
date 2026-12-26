# S1000D Stack の部品の役割と関係

S1000D Stack を開発・保守する人が、「この処理はどの部品に置くか」「この問いにはどのツールが答えるか」を決めるときに読む文書です。s1000d-spec-mcp の目的と役割を定め、s1000d-core、4 つの MCP サーバー、4 つの Skill、体験型マニュアルの部品との関係を 1 か所にまとめます。

- 作成日: 2026-12-27（JST）
- 出発点: [Discussion #46「S1000D シリーズの役割」](https://github.com/shuji-bonji/s1000d-stack/discussions/46)（2026-12-23）。#46 の時点で s1000d-spec-mcp は構想でした。その後に実装されたので、この文書で書き直します（「Discussion #46 から変わった点」）
- 確かめた版（各リポジトリの `main` の `package.json`・`plugin.json`・`src/tools/definitions.ts`、2026-12-27）: core 0.33.0、brex-mcp 0.15.0、verify-mcp 0.20.0、reader-mcp 0.27.0、writer-mcp 0.21.0、spec-mcp 0.1.0、experiential-manual-model 0.4.0、experience-to-s1000d 0.1.10、s1000d-publish 0.12.0、s1000d-review 0.1.8、s1000d-translate 0.1.6
- 関連する文書: s1000d-spec-mcp の設計と実測は [spec-mcp.md](./spec-mcp.md)、作ると決めた経緯は [DECISIONS.md の D-52](../DECISIONS.md)、利用者向けの説明はサイトの「全体構成」（`site/src/content/docs/ja/guide/architecture.md`）

> [!NOTE]
> s1000d-spec-mcp のリポジトリは非公開で、npm にも公開していません（D-52）。そのため、README の構成表、`stack.json`、サイトには載せていません。この文書は開発用の記録として、未公開の部品も含めて書きます。

## s1000d-spec-mcp の目的

LLM が S1000D の仕様書の原文を、章番号（Chap）と段落番号（Para）で正確に引けるようにすることです（利用者の方針、2026-12-23）。

ほかの部品が読める S1000D の配布物は、XML として読めるもの（XSD と既定 BREX）だけです。既定 BREX のルールは、根拠を「Chap 3.9.5.1, Para 2.1.2」のような番号で書いています。Issue 7 の既定 BREX では、274 のルールすべてが章の番号を持ち、そのうち 190 は Para の番号も持ちます（2026-12-23 に数えた）。brex-mcp と verify-mcp はこの番号を文字列のまま返しますが、番号が指す本文を返す部品はありませんでした。

s1000d-spec-mcp は、この番号から本文までの 1 段を受け持ちます。章番号と Para から PDF のページと本文の範囲を決める処理を、LLM の手順ではなくサーバーのコードで行います。LLM が PDF を検索して場所を決める方法では、`Chap 7.9` という文字列の検索が複数の箇所に当たり、別の章を読む誤りが起きるためです（D-52）。

## s1000d-spec-mcp の役割

利用者が入手して `S1000D_SPEC_DIR` に置いた仕様書の PDF を読み、求められた章・Para の本文と、引用に使う表記（`citation`）を返します。ツールは 3 つで、どれも読み取りだけです（`readOnlyHint: true`）。

### できること

| ツール | 返すもの |
|---|---|
| `get_structure` | 引数なしでは、フォルダーにある仕様書の版・ファイル・ページ数。`issue` を渡すと章の一覧（章番号・題名・最初のページ）。`issue` と `chapter` を渡すと、その章の Para の一覧と、見出しのあるページ |
| `get_section` | 章、または章の中の Para の本文。PDF のページ、ページが変わる位置（`pageBreaks`）、`citation`（例: `S1000D Issue 7, Chap 7.9, Para 2.1, p.3246`）を添える。長い本文は 25,000 文字ずつ返す |
| `search_spec` | 語句が現れる場所（章・直前の Para・PDF のページ・前後の抜粋）。大文字と小文字を区別しない文字列の一致 |

### できないこと

| できないこと | 代わりに行う部品・人 |
|---|---|
| データモジュールを検査しない。S1000D への準拠を判定しない | XSD・参照は verify-mcp、BREX への照合は brex-mcp と verify-mcp。準拠の判定は、どの部品も行わない |
| 仕様書を解釈しない。要約しない。訳さない | LLM と利用者。MCP が要約や訳を返すと、原文との区別がつかなくなる |
| 仕様書を同梱しない。入手しない。ファイルのパスや URL を引数で受け取らない | 利用者が s1000d.org から入手し、フォルダーに置く |
| 本文や索引をファイルに保存しない | 開いた仕様書は、プロセスのメモリーの中にだけ持つ |
| ほかの MCP を呼ばない | brex-mcp などが返した番号を、LLM か Skill が渡す |
| 表と図を再現しない | 表は行ごとのセルの文字で返る。図は含まれない |
| 見出しが見つからなかった Para を、番号で返さない | `get_structure` の `unresolvedParas` に入れ、位置は推測しない |

> [!IMPORTANT]
> `search_spec` が 0 件を返しても、仕様書に定めが無いことにはなりません。その文字列が、応答の `searched` に書かれたページに無いというだけです。

### 対応している版

`main`（0.1.0）で Para の位置がすべて決まることを確かめたのは、Issue 7 と Issue 4.2 です。Issue 4.1 は一部の Para が決まらず、Issue 4.0 は仕様書として認識しません。小見出しの参照、Issue 4.1・4.0 への対応、調べる PDF の件数の上限の見直しは、[s1000d-spec-mcp の PR 2](https://github.com/shuji-bonji/s1000d-spec-mcp/pull/2)（0.2.0、2026-12-27 の時点で未マージ）にあります。

## 部品ごとの役割

| 部品 | 受け持つこと | 受け持たないこと | ツール |
|---|---|---|---|
| s1000d-core | S1000D の処理のすべて。DMC などの識別、本文の読み取り、XSD の検証、BREX への照合、参照の解決、適用性の評価、修正候補の決定、DM の組み立て・編集・改版、配布物と CSDB の場所の設定 | MCP のツールの定義。PDF の読み取り | — |
| s1000d-brex-mcp | BREX のルールと値の意味を説明する。文書を BREX の連鎖に照合する | XSD の検証。nonContextRules（文章で書かれた取り決め）の判断。照合できないので `manualChecks` として返す | 5 |
| s1000d-verify-mcp | DM 1 件と CSDB 全体を、整形式・XSD・BREX・参照の順に確かめる。修正候補を返す。DML と照合する | 修正の適用。DM の書き換え。書き込むのは、`verify_csdb` に `reportFile` を渡したときの報告ファイルだけ | 7 |
| s1000d-reader-mcp | DM・PM・適用性・ICN のメタデータを、XML ではなく構造として返す。応答に検証状態を付ける | 書き込み。すべてのツールが読み取りだけ | 7 |
| s1000d-writer-mcp | 下書きから DM を組み立てて検証する。修正の適用、編集、改版、発行、comment DM、翻訳用の文の取り出しと差し戻し、体験型マニュアルからの変換 | LLM が書いた XML の受け取り。`write: true` を渡さない限り、何も書き込まない | 10 |
| s1000d-spec-mcp | 仕様書の PDF から、章・Para の本文と `citation` を返す | 検査、解釈、要約、翻訳（上の「できないこと」） | 3 |
| Skill 4 つ | MCP を呼ぶ順番、利用者に選んでもらう箇所、報告の形を LLM に伝える | 処理。コードを持たない。XML を書かず、準拠を判定しない | — |
| experiential-manual-model | 体験型マニュアルの JSON の型と検査 | S1000D の概念。S1000D への変換は writer-mcp の `convert_manual` だけにある | — |
| Experiential Manual Editor・Player | 体験型マニュアルを作る画面と、表示する部品 | S1000D のコード | — |

ツールの名前は次のとおりです。

| MCP | ツール |
|---|---|
| brex | `explain_brex`、`lookup_sns`、`lookup_value`、`list_notations`、`check_against_brex` |
| verify | `verify_data_module`、`validate_schema`、`check_references`、`verify_csdb`、`suggest_fixes`、`reconcile_dml`、`list_schemas` |
| reader | `list_data_modules`、`read_data_module`、`read_publication_module`、`resolve_reference`、`describe_applicability`、`read_icn_metadata`、`list_inputs` |
| writer | `build_data_module`、`convert_manual`、`apply_fixes`、`edit_data_module`、`start_revision`、`add_reason_for_update`、`release_issue`、`create_comment`、`extract_segments`、`apply_segments` |
| spec | `get_structure`、`get_section`、`search_spec` |

## 部品が読むもの

役割の違いは、何を読むかで見分けられます。仕様書の PDF を読むのは s1000d-spec-mcp だけで、s1000d-spec-mcp は CSDB の文書を読みません。

| 読むもの | brex | verify | reader | writer | spec |
|---|---|---|---|---|---|
| CSDB の文書（DM・PM・DML など）の XML | ○ | ○ | ○ | ○ | — |
| BREX（プロジェクトの BREX と既定 BREX） | ○ | ○ | ○ | ○ | — |
| XSD | — | ○ | ○ | ○ | — |
| 仕様書の PDF | — | — | — | — | ○ |
| 体験型マニュアルの JSON | — | — | — | ○ | — |

- XSD を読む 3 つは `libxml2-wasm` に依存し、core のサブパス `@shuji-bonji/s1000d-core/xsd-libxml2` を使います。brex-mcp と spec-mcp は `libxml2-wasm` に依存しません。
- PDF を読む `pdfjs-dist` に依存するのは spec-mcp だけです。core に入れると、PDF を読まない 4 つのサーバーにも入るので、PDF の読み取りは spec-mcp の中に置きます（D-52 の SP-5）。
- XSD、既定 BREX、仕様書の PDF は、どれも利用者が入手した配布物で、同じ `S1000D_SPEC_DIR`（または `~/.config/s1000d-stack/config.json` の `specDir`）から探します。

## 部品の関係

```mermaid
flowchart TB
  U(["利用者"]) --> LLM(["LLM"])
  SK["Skill 4 つ<br/>experience-to-s1000d・s1000d-publish<br/>s1000d-review・s1000d-translate"] -. 手順を伝える .-> LLM
  LLM -->|ツールを呼ぶ| MCP
  subgraph MCP["MCP サーバー（互いに呼び合わない）"]
    B["brex 5 ツール"]
    V["verify 7 ツール"]
    R["reader 7 ツール"]
    W["writer 10 ツール"]
    S["spec 3 ツール"]
  end
  CORE["s1000d-core<br/>S1000D の処理"]
  MODEL["experiential-manual-model"]
  ED["Experiential Manual Editor・Player"]
  B & V & R & W -->|検査・読み取り・組み立て| CORE
  S -. 設定と版の比較だけ .-> CORE
  W --> MODEL
  ED --> MODEL
  subgraph DIST["S1000D_SPEC_DIR（利用者が入手した配布物）"]
    X["XSD・既定 BREX"]
    P["仕様書の PDF"]
  end
  CORE --> X
  S --> P
  CSDB[("CSDB")]
  CORE --> CSDB
```

- **S1000D の処理は core の 1 か所にあります。** verify・reader・writer は同じ `verifyDataModule` を呼び、brex は `checkAgainstBrexChain` を呼びます。MCP の中に、独自の検査はありません。
- **spec-mcp が core から使うのは、検査ではない部分だけです。** `S1000D_SPEC_DIR` の読み取り（`resolveStackConfig`）、未設定のときの案内文（`specDirHowTo`）、版の文字列の検査と比較（`isIssueString`・`compareIssues`）、HTTP の認証（`resolveHttpAuth`・`bearerAuthResponse`）、応答の `_server` に載せる core の版（`CORE_INFO`）です。
- **MCP は互いに呼び合いません。** ある MCP の応答を別の MCP に渡すのは、LLM か Skill です。
- **応答の形は 5 つの MCP で揃えています。** 使えない入力は `{"error": {"code", "path", "detail"}}` で返し、すべての応答の最後に `_server`（サーバーの名前と版、core の版）を載せます。

## 仕様書の根拠を引く流れ

brex-mcp や verify-mcp が返した番号から、s1000d-spec-mcp で本文を引くまでの流れです。s1000d-review（0.1.8）と s1000d-publish（0.12.0）の `references/spec.md` が、この手順を書いています。

```mermaid
sequenceDiagram
  participant L as LLM（Skill の手順に従う）
  participant V as verify-mcp / brex-mcp
  participant S as spec-mcp
  L->>V: suggest_fixes / explain_brex / check_against_brex
  V-->>L: 指摘と、根拠の番号（例: Chap 3.9.5.1, Para 2.1.2）<br/>対象の DM の版（verification.target.issue）
  L->>S: get_section（issue・chapter・para）
  S-->>L: 本文、citation、ページ
  L->>L: 本文を読み、指摘の理由を説明する
```

- 番号は、MCP の応答にある文字列（`fixes[].problem`、`explain_brex` のルールの説明、`manualChecks[].text`）から取ります。番号の無い指摘について、章を推測して引きません。
- `issue` には、対象の DM の版を渡します。章番号、Para、文面は版によって違うためです。
- この手順は任意です。s1000d-spec-mcp が接続されていないとき、Skill は手順を飛ばし、報告に「仕様書の原文は未確認（ツール未接続）」と書きます。

## Skill と MCP の対応

各 Skill の `SKILL.md` には、使う MCP を「必須」と「任意」に分けた表があります。`plugin.json` の `dependencies` に書かれているのは、必須の MCP だけです。

| Skill | 必須の MCP（`dependencies`） | 任意の MCP（`SKILL.md` の表） |
|---|---|---|
| experience-to-s1000d | writer、verify | brex（`list_notations`・`lookup_value`）、reader（`read_data_module`） |
| s1000d-publish | writer、verify | brex（`explain_brex`・`lookup_value`）、reader（`read_data_module`。`edit_data_module` の手順では必要）、spec（`get_section`） |
| s1000d-review | reader、verify | brex（`check_against_brex`・`explain_brex`）、writer（`create_comment`）、spec（`get_section`） |
| s1000d-translate | writer | reader（`read_data_module`）、S1000D Stack の外の xcomet-mcp-server と DeepL の MCP |

spec を使う手順は、s1000d-publish と s1000d-review にあり、どちらも任意です。

## 問いと、答える部品

| 問い | 答える部品 | ツール |
|---|---|---|
| この BREX は何を求めているか | brex | `explain_brex` |
| この属性値・SNS は何を意味するか | brex | `lookup_value`・`lookup_sns` |
| この文書は BREX に従っているか | brex（BREX だけ）、verify（ほかの検査とまとめて） | `check_against_brex`、`verify_data_module` |
| この文書は XSD に通るか | verify | `validate_schema` |
| 参照先は CSDB にあるか | verify | `check_references` |
| 違反をどう直せばよいか | verify | `suggest_fixes` |
| この DM には何が書いてあるか | reader | `read_data_module` |
| この DM はどの製品に当てはまるか | reader | `describe_applicability` |
| DM を作る・直す・改版する・発行する | writer | `build_data_module`、`apply_fixes`、`edit_data_module`、`start_revision`、`release_issue` |
| 仕様書のこの章・Para には何と書いてあるか | spec | `get_section` |
| 仕様書のどこにこの語が出てくるか | spec | `search_spec` |
| 仕様書の本文は何を求めているか（解釈） | どの部品も答えない | LLM が本文を読んで説明し、利用者が判断する |
| nonContextRules を満たしているか | どの部品も答えない | brex が `manualChecks` として返し、s1000d-review が観点の 1 つとして扱う |
| S1000D に準拠しているか | どの部品も答えない | — |

### 役割が近い部品との違い

| 比べる相手 | 違い |
|---|---|
| brex-mcp | brex-mcp は BREX（XML）に書かれたルールを説明する。spec-mcp は、そのルールが根拠に挙げる仕様書の本文を返す |
| reader-mcp | reader-mcp は CSDB の文書を読む。spec-mcp は仕様書を読み、CSDB の文書は読まない |
| pdf-reader-mcp（PDF Agent Stack） | pdf-reader-mcp はどの PDF も読めるが、S1000D の章・Para の形を知らない（利用者の指示で、持たせない）。spec-mcp は S1000D の仕様書だけを、章番号と Para で引く |
| サイトの S1000D リファレンス | リファレンスは、自分の言葉で書いた説明。spec-mcp が返すのは原文で、サイトには写さない |

PDF Agent Stack との対応（pdf-spec-mcp に当たる位置に s1000d-spec-mcp が入ること）は、[spec-mcp.md の「PDF Agent Stack との対応」](./spec-mcp.md#pdf-agent-stack-との対応) に表があります。

## Discussion #46 から変わった点

| 項目 | #46（2026-12-23） | いま（2026-12-27） |
|---|---|---|
| s1000d-spec-mcp | 構想。pdf-reader-mcp と Skill で足りるかを先に確かめる方針だった | 利用者が作ると決め（D-52）、0.1.0 が `main` にある。ツールは 3 つ |
| MCP の数 | 4 つ | 5 つ（spec は未公開） |
| Skill から spec を使う手順 | 無い | s1000d-review 0.1.8 と s1000d-publish 0.12.0 にある（任意） |
| `src/http.ts`・`src/utils/logger.ts` の写し | 4 つで同じ | 5 つで同じ（spec にも同じファイルがある） |
| Skill の `dependencies` に無い MCP が手順に出てくる点 | 食い違いとして挙げ、任意の手順かどうかは未確認だった | 食い違いではない。`SKILL.md` の表が任意の MCP として挙げている（「Skill と MCP の対応」） |
| core・brex・verify・reader・writer の版と役割 | — | 変わっていない |

## 残っている食い違い

役割を確かめる途中で見つけた点です。どれも、この文書では直していません。

| 箇所 | 内容 |
|---|---|
| 5 つの MCP の `src/http.ts`・`src/utils/logger.ts` | 中身が全く同じ。core のサブパスへ移すかは決めていない |
| Experiential Manual Editor・Player の model への依存 | `^0.2.0`。model の最新は 0.4.0 で、writer-mcp は `^0.4.0` |
| `scripts/generate-stack.mjs` の `REGISTRY` の説明文 | reader-mcp を「6 tools」、writer-mcp を「9 tools」と書いている。実際は 7 と 10（`list_inputs`、`release_issue` が入っていない） |

## 公開の扱い

s1000d-spec-mcp を npm・MCP Registry・claude-plugins に公開するのは、ASD への確認が済んでからです（D-52 の SP-7）。公開するまで、README の構成表、`stack.json`、サイトの「全体構成」には足しません。公開するときは、この文書の表をもとに、それらへ s1000d-spec-mcp を足します。

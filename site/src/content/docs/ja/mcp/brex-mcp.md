---
title: s1000d-brex-mcp
description: BREX を LLM が読み、データモジュールを BREX に照合する MCP サーバーの設定とツールを説明します。
---

`s1000d-brex-mcp` は、BREX データモジュールを人が読める形にし、データモジュールを BREX の連鎖に照合する MCP サーバーです。5 つのツールを持ち、Claude Desktop や Claude Code から使えます。

[GitHub](https://github.com/shuji-bonji/s1000d-brex-mcp) / [npm](https://www.npmjs.com/package/@shuji-bonji/s1000d-brex-mcp)

## できること

| ツール | 内容 |
| --- | --- |
| [`explain_brex`](/s1000d-stack/ja/reference/stack/brex/explain-brex/) | BREX のルールを一覧にします。対象（XPath）、使用可否、許可する値とその意味、重大度、適用されるスキーマを返します。`kind`（structure / notation / nonContext）、`context`（スキーマ名）、`search`（文字列）で絞り、`offset` と `limit` で分けて読めます。ヘッダーの `commonInfo` は `limit` と関係なく全文が入るので、続きのページを読むときは `includeCommonInfo: false` で文字数（`commonInfoLength`）だけにできます |
| [`lookup_sns`](/s1000d-stack/ja/reference/stack/brex/lookup-sns/) | DMC またはコードから、システム番号（SNS）が何を指すかを返します。途中までしか一致しないときは `exact: false` |
| [`lookup_value`](/s1000d-stack/ja/reference/stack/brex/lookup-value/) | 要素・属性の値がプロジェクトで何を意味するか、どの値が許可されているかを返します。`value` を渡すと許可の判定も返します |
| [`list_notations`](/s1000d-stack/ja/reference/stack/brex/list-notations/) | 使ってよい図・マルチメディアの形式を、基本セット（`baseSet`）、基本セットからの除外（`baseExcluded`）、スキーマ別の再定義と除外（`perContext`）に分けて返します。`context` にスキーマ名を渡すと、そのスキーマでの扱いを `effectiveFor.mode` で返します。`closed` は `allowed` に挙げた形式だけを使える、`open` は `excluded` に挙げた形式だけを禁止する（除外だけの BREX）、`unrestricted` はこの BREX では制限しない、という意味です |
| [`check_against_brex`](/s1000d-stack/ja/reference/stack/brex/check-against-brex/) | データモジュールを BREX に照合し、違反を箇所（XPath と行番号）・実際の値・ルール ID・説明・重大度付きで返します。既定では `brexDmRef` の連鎖をたどり、各層に個別に照合します |

## 答えたサーバーの版（`_server`）

すべてのツールの応答は、最後の項目に `_server` を持ちます。答えたサーバーのパッケージ名（`name`）と版（`version`）、実際に読み込んでいる s1000d-core の版（`core`）です。成功の応答にも、`{"error": …}` の応答にも付きます。

```json
"_server": { "name": "@shuji-bonji/s1000d-brex-mcp", "version": "<版>", "core": "<core の版>" }
```

この版は、ディスクに入っているパッケージではなく、いま答えているプロセスのものです。新しい版が公開された後もホストが起動したままだと、古い版のプロセスが答え続けます。`_server` の版が期待と違うときは、ホストを起動し直してください。

## できないこと

- XML スキーマ（XSD）による検証は行いません。XSD の検証と、XSD・BREX・参照をまとめた検証状態は [`s1000d-verify-mcp`](/s1000d-stack/ja/mcp/verify-mcp/) が返します。
- S1000D への準拠は判定しません。`passed: true` は「見つかったすべての層で、機械で検査できる BREX のルールに違反が無かった」ことだけを意味します。`nonContextRules` は `manualChecks` として返し、判断は人が行います。
- 重大度コード（`brsl01`〜`brsl99`）の意味は解釈しません。そのため `passed` も重大度を見ずに決め、機械で検査できるルールの違反が重大度にかかわらず 1 件でもあれば `false` になります。S1000D の Chap 7.9 は、各層で「関係するルール」（プロジェクトが、破ると DM が無効になると決めた重大度のルール）に通れば有効、としています。プロジェクトが無効の扱いにしない重大度の違反だけが残ったときは、各違反の `brSeverityLevel` を見て人が判断してください。

これらは MCP の `instructions`（クライアントのシステムコンテキストに載る説明）にも書いてあり、LLM がツールを選ぶ前に読めるようにしています。

## 設定

| 環境変数 | 内容 |
| --- | --- |
| `S1000D_SPEC_DIR` | S1000D の配布物を展開したフォルダー。既定 BREX をこの下から探します。内側の zip も展開しておいてください |
| `S1000D_CSDB_DIR` | プロジェクトのデータモジュールが置かれたフォルダー。`:`（Windows は `;`）区切りで複数指定できます |
| `S1000D_DEFAULT_ISSUE` | `brex` を省いたときに使う既定 BREX の S1000D の版。`4.2` のように書きます。引数 `issue` を渡したときは、引数が優先します。どちらも無ければ Issue 7 です（0.10.0 から） |

CSDB は起動時の設定だけで決まります。ツールの引数 `csdbDirs` は 0.15.0 で廃止しました（渡すと `argument-removed`）。既定 BREX は `S1000D_SPEC_DIR` から探します。存在しないフォルダーは使わず、応答の `_notes` に書きます。BREX は、ファイルのパス、DMC（`DMC-` 接頭辞は任意）、省略（既定 BREX）のどれでも指定できます。

引数を直せば済む誤りは、ツールの失敗（`isError`）ではなく、他の S1000D Stack のサーバーと同じ `error: { code, path, detail }` で返します。`code` は `file-not-found`（ファイルが無い）・`not-found`（DMC で指定した BREX、または既定 BREX が見つからない）・`input-error`（引数の形が違う、必要な引数が無い）のどれかで、`path` は直す引数（`/brex`、`/path` など）です。

```json
{
  "mcpServers": {
    "s1000d-brex": {
      "command": "npx",
      "args": ["-y", "@shuji-bonji/s1000d-brex-mcp"],
      "env": {
        "S1000D_SPEC_DIR": "/path/to/s1000d/issue-7",
        "S1000D_CSDB_DIR": "/path/to/project/csdb"
      }
    }
  }
}
```

環境変数が無いときは、設定ファイル `~/.config/s1000d-stack/config.json`（`XDG_CONFIG_HOME` があればその下、`S1000D_CONFIG` で場所を変更可）の `specDir` と `csdbDirs` を読みます。Claude Desktop に plugin で入れたときのように、環境変数がサーバーに渡らない場合に使います。書き方は[はじめに](/s1000d-stack/ja/guide/getting-started/)にあります。CSDB の外のファイルをツールに読ませるには、入力の置き場所（同じファイルの `inputDirs` か `S1000D_INPUT_DIRS`。読むだけ）を設定します。パスの引数は CSDB か入力の置き場所の中に限り（外は `outside-locations`）、どちらも設定していなければ断ります（`locations-not-set`）。[はじめに](/s1000d-stack/ja/guide/getting-started/)を見てください。

既定は stdio です。`--http` を付けると Streamable HTTP（既定 `http://127.0.0.1:3000/mcp`。`--host` / `--port` / `--path` で変更）で起動し、CSDB 製品のサーバーや Web アプリから HTTP で呼べます。loopback に束縛したときは `Host` と `Origin` を localhost 系に限ります。それ以外のアドレスでは、環境変数 `S1000D_HTTP_TOKEN`（16 文字以上）が無いと起動せず、`Authorization: Bearer <トークン>` の無い要求には 401 を返します（`/healthz` はトークン不要）。トークンを設定したときは、loopback でもトークンが要ります。利用者ごとの権限とマルチテナントはサーバーでは持ちません（[CSDB 製品への組み込みの設計](https://github.com/shuji-bonji/s1000d-stack/blob/main/docs/design/agent-platform.md)の境界）。

## 照合の流れ

```mermaid
flowchart TB
  A["1. 対象 DM の brexDmRef を読む"] --> B["2. BREX を探す<br/>S1000D_CSDB_DIR → S1000D_SPEC_DIR"]
  B --> C["3. 連鎖をたどる<br/>プロジェクト → 組織 → 既定 BREX（自己参照で終端）"]
  C --> D["4. 対象 DM のスキーマに合う contextRules を選ぶ<br/>共通 ＋ 該当スキーマ"]
  D --> E["5. 層ごとに objectPath を評価し判定"]
  E --> F["6. 結果<br/>層ごとの違反・skipped・manualChecks、unresolvedBrex、passed"]
```

結果の読み方の要点は 3 つです。

- **`unresolvedBrex` が空でない結果は不完全**です。連鎖の途中の BREX が見つからなかったので、その層の照合は行われていません。`S1000D_SPEC_DIR` か CSDB の設定（`S1000D_CSDB_DIR`・設定ファイルの `csdbDirs`）を確認してください。
- **`skipped`** は XPath を評価できなかったルールです。空でなければ、その BREX の書き方かエンジン側の問題です。
- **`manualChecks`** は `nonContextRules` です。機械では判定できないので、人が読んで確かめます。

0.10.0 から、照合に使う BREX の選び方が 2 点変わりました。

- **既定 BREX は、文書の S1000D の版のものだけに照合します。** 文書か、連鎖の中の BREX が、別の版の既定 BREX を `brexDmRef` で指しているときは、その層に照合せず、`issueMismatch` を返します（`passed` は `false`）。連鎖が既定 BREX に届かずに終わったときは、`defaultBrexReached` が `false` になります。
- **`brexDmRef` に発行番号があれば、その発行番号の BREX に照合します。** `layers[]` の `issue` が照合に使った発行番号、`requestedIssue` が `brexDmRef` の指した発行番号です。指した発行番号の BREX が無く別の版で照合したときは `requestedIssueNotFound`、もっと新しい版があるときは `newerIssue`、作業中の版で照合したときは `inWork` が付きます。この 3 つでは `passed` は変わりません。

説明のツール（`explain_brex`・`lookup_sns`・`lookup_value`・`list_notations`）は、`brex` を省くと、引数 `issue` か `S1000D_DEFAULT_ISSUE` の版の既定 BREX を使います。その版の既定 BREX が無ければ、別の版で代用せずに `not-found` を返します。

## 応答の例

`check_against_brex` の違反 1 件は次の形です。

```json
{
  "kind": "value",
  "ruleId": "KB-00004",
  "objectPath": "//responsiblePartnerCompany/@enterpriseCode",
  "objectUse": "責任企業は本社コードにする",
  "brSeverityLevel": "brsl02",
  "location": {
    "path": "/dmodule/identAndStatusSection/dmStatus/responsiblePartnerCompany/@enterpriseCode",
    "line": 27,
    "column": 7
  },
  "actualValue": "K0001",
  "allowedValues": ["K0002"]
}
```

`kind` は `forbidden`（使ってはならない対象があった）、`missing`（必ず含める対象が無かった）、`value`（値が許可値に合わない）、`notation`（使っている図の形式が許可されていない）の 4 つです。


# 決定事項と未決事項

s1000d-stack で決めたことと、その理由を記録します。日付は JST です。

## 決定事項

> [!NOTE]
> 古い決定は、文書を小さくするために別の文書に分けています。決定は取り消していません。
>
> - D-01〜D-20（2026-10-22〜2026-10-26 の決定）: [DECISIONS-archive.md](./DECISIONS-archive.md)（2026-11-20 に分けました）
> - D-21〜D-35（2026-10-26〜2026-11-18 の決定）: [DECISIONS-archive-2.md](./DECISIONS-archive-2.md)（2026-12-01 に分けました）

### D-36 入門の続編は Zenn Book に書き、S1000D と Stack のリファレンスはサイトに置く（2026-11-21）

Issue #10（「S1000D入門」の次に実践編を作る）の検討の結果。利用者が 2026-11-21 13:13 JST ごろに方向を示し、2026-11-22 に決定として記録することを了承した。サイトのリファレンスは D-37 で実装した。続編は未着手。

- **続編**: Zenn Book「S1000D入門」の続きとして書く。読者は入門を読み終えた人で、データモジュールを作る人と、S1000D を処理するコードを書く人を分けない。2 つの立場で要る S1000D の知識はほぼ同じで、違いは CSDB の構築、検証の内部（XSD・XPath・正規表現）、表示と出力に限られる。商用の製品を持たない読者は、作る立場でもこれらを自分で行う。
- **サイト**: 属性と値を引く「S1000D リファレンス」と、MCP のツールを引く「Stack リファレンス」を置く。どちらも手で書かず、既定 BREX・XSD・`tools/list` の応答から生成する。
- **分ける基準**: 内容が変わる頻度。S1000D の決まりと自作の DM の例は Issue が変わるまで変わらないので本に書く。ツール名・引数・応答は MCP の版が上がるたびに変わるのでサイトに置く。本には値の一覧とツールの引数を書かず、サイトへのリンクにする。
- **理由**: 公式サイト（s1000d.org）のメニューに、チュートリアルや教育用の文書が無い（2026-11-21 に確認）。見つかった有料の講座は、作成担当者と製品の利用者が対象である。検索サービスの AI が返した `updateReasonType` の説明を既定 BREX（BREX-S1-00242）と照合すると、値の意味が 2 か所ずれていた（2026-11-20）。
- **分かっていないこと**: 「S1000D入門」は需要が無かった（Issue #10）。続編で読者が増える裏付けは無い。Zenn Book は日本語の読者にしか届かない。英語で届けたい章が出たら、その章をサイトに英語で書く。
- 対応する Issue: 続編は #10、Stack リファレンスは #9、S1000D リファレンスは #11。
- 決めていないこと: 続編の章立て。値のコードをまとめて載せる範囲（U-11）。リファレンスの設計の SR-1〜SR-9 は D-37 で決めた。
- 設計は [design/site-reference.md](./design/site-reference.md)。

### D-37 リファレンスの SR-1〜SR-9 は提案のとおりにし、17 属性とツール 27 個のページを生成する（2026-11-22）

D-36 の設計（[design/site-reference.md](./design/site-reference.md)）の決定。2026-11-22 に、利用者が作る範囲として「17 属性まで全部」を選び、SR-1〜SR-9 を提案のとおりに進めることを了承した。同じ日に、ブランチ `feature/site-reference` に実装した（未マージ）。

- **S1000D リファレンス**: 属性 1 つを 1 ページにする。区分の名前は「S1000D リファレンス（非公式）」。URL に版を入れる（`reference/s1000d/issue-7/<属性名>/`）。ページを作るのは、手書きの欄を書いた 17 属性だけ（U-11 は未決のまま）。出典には、オンラインのデータ辞書（`users.s1000d.org/S1000D_DD_7`）の属性のページへのリンクを置く。
- **Stack リファレンス**: MCP のツール 27 個を、1 つ 1 ページにする。Skill はいまのページのままにし、s1000d-core の関数は別の Issue に分ける。
- **生成**: `scripts/generate-reference.mjs` が作る。配布物から取り出した値（属性名・要素名・型・値のコード・ルール ID・章の番号だけ）と、`tools/list` の写しをコミットし、CI（`reference-check.yml`）は仕様書も MCP も使わずに照合する。
- **設計から変えた点**: `tools/list` は CI で取らず、手元で集めた写しをコミットする。日本語の Stack リファレンスは、訳を持たず、`tools/list` の説明と引数の説明を原文（英語）のまま載せる（概要は `ja/mcp/*.md` の表の文を使う）。`extract` は s1000d-core ではなく `@xmldom/xmldom` で直接読む。
- **分かったこと**: writer-mcp の `inputSchema` に日本語の説明がある（5 ツールで、それぞれ約 100 個）。D-22 と合わないので、writer-mcp の側で直す。
- 残っていること: 手書きの欄の「値の選び方」の確認。英語の訳の採点（16 属性）。Stack リファレンスの「応答の例」「使う場面」。日本語の引数の説明を訳すか。残りの属性（U-11）。
- 実装の結果と確認は [design/site-reference.md](./design/site-reference.md) の「実装の結果」。

### D-38 応答の最後に、答えたサーバーの名前と版、core の版を `_server` として載せる（2026-11-24）

[design/server-version.md](./design/server-version.md) の V-1〜V-6 の決定（Issue [#12](https://github.com/shuji-bonji/s1000d-stack/issues/12)）。2026-11-24 04:32 に、利用者がすべて提案どおりと決めた。

- **理由**: MCP の初期化の `serverInfo` はツールの結果として届かない（Grok Build の FINDINGS.md の H-04）。reader-mcp 0.14.0 の公開後も、Grok の reader のプロセスは公開前のコードのまま答え、応答からそれを見分けられなかった（REFCHECK-FINDINGS.md の H-06）。H-06 は core の版の違いで起きた。
- **形**: brex・verify・reader・writer の 4 本のすべてのツールの応答の最上位に、`"_server": { "name", "version", "core" }` を最後の項目として足す。`core` は実際に読み込まれている core の版。成功・想定内の失敗・想定外の失敗の 3 通りすべてに付ける。
- **作り**: core が `CORE_INFO`（`{ name, version }`）を公開する。各 MCP は `src/server.ts` の包みの 1 か所で足す。stdio と HTTP は同じ `buildServer()` を通るので、両方に効く。
- **使い方**: 4 つの Skill の報告に `_server` を書く欄を足す。Grok Build のキットの手順に、最初の呼び出しで `_server` を記録し、npm の公開版と比べることを足す。npm と比べる手順は、キットだけに置き、Skill には入れない（Skill の利用者は npm を確かめる手段を持たないことがあるため。設計メモの「残っている確認」を実装のときにこう決めた）。

### D-39 「基盤」を 1 語で使わず、「S1000D の処理系」と「CSDB 製品への組み込み」に分けて書く（2026-11-25）

2026-11-25 16:15 に、利用者が決めた。

- **理由**: 「基盤」が 2 つの違うものを指していた。D-19 では「CSDB 製品に AI エージェントを組み込めるようにするための部品」、D-29 では「core・MCP・Skill・experiential-manual-model のまとまり（製品を持たない側）」。誰のためのものかが場所によって違い、「基盤の個別の機能」と書くと、発行の操作や DML の書き出しのような S1000D の処理の不足が、組み込みのための機能に見えた。
- **S1000D の処理系**: s1000d-core・MCP サーバー 4 本・Skill 4 つ・experiential-manual-model のまとまりを指す。S1000D の XML を、読む・検証する・組み立てる・直す。判定できることは core が行い、LLM には文章だけを任せる。使う側は 3 通りある。LLM のホストの利用者（Skill と MCP）、自分の製品プロジェクト（core と model）、他社の CSDB 製品（`CsdbSource` と HTTP）。
- **CSDB 製品への組み込み**: D-19 の目標を指すときだけ使う。処理系の使い道の 1 つ。要る仕組み（`CsdbSource`、HTTP、検証状態、機密区分）は段階 2.5 でそろっている。
- **直した文書**: ROADMAP、README（日本語・英語）、サイトの「全体構成」・トップページ・「CSDB 製品への組み込み」・MCP の 3 ページ、`generate-stack.mjs` と `stack.json` の注記。英語では、まとまりを指す `foundation` をやめ、`toolkit` か部品の名前で書く。
- **直していない文書**: D-19・D-29 の本文と、`design/`・`notes/` の文書。決めた当時の記録として、語をそのまま残す。
- **決めていないこと**: このプロジェクトの主題を「CSDB 製品への組み込み」のままにするか（U-12）。

### D-40 OSS の CSDB（RDB ＋ オブジェクトストレージ）を段階 6 として計画に入れ、その前に段階 5 で DML を書けるようにする（2026-11-25）

2026-11-25 17:39 に、利用者が決めた。

- **変えない方針**: CSDB の正本はフォルダー ＋ Git に置き、他社の CSDB 製品には `CsdbSource` で組み込める部品として渡す（[notes/ietp-kickoff.md](./notes/ietp-kickoff.md) の 4 節、D-19）。
- **足すこと**: その次の段階として、RDB とオブジェクトストレージで OSS の CSDB を作る（ROADMAP の段階 6）。ietp-kickoff.md の 4 節にある「DB の CSDB は作らない」は、IETM / IETP の最初の段階についての記述として残し、この決定で後の段階の計画に変える。
- **理由**: 2026-11-25 に調べた範囲では、実績のある CSDB は商用（RWS の Contenta、PTC の Arbortext CSDB、Boeing の S1000Dmanager、HENSOLDT の QuILS、Pennant の R4i など）だけで、OSS は s1kd-tools のフォルダーの CSDB だけだった。DB を持つ OSS の CSDB には、それだけで価値がある。
- **構成の前提**: 版・状態の履歴・参照・DMRL / CSL を RDB に、ICN の実体をオブジェクトストレージに置く。手元では SQLite とフォルダー、サーバーでは PostgreSQL と S3 互換のストレージを同じ表の設計で使う。NoSQL（ドキュメント DB・グラフ DB・検索エンジン・同期型の DB）は、使うとしても RDB から作り直せる派生のデータに限る。理由は、版の一意性・参照の整合・改版の原子性を DB 側で保証できることと、DM の本文が混合内容の XML で JSON に写しにくいこと。
- **段階 5 を先に置く理由**: DMRL（これから作る DM・PM の一覧）と CSL（CSDB にある CSDB オブジェクトの一覧）は、どの CSDB でも計画と納入に要る。段階 6 の表の設計（「計画した DM」と「作った DM」）にもつながる。設計は [design/core-dml-writing.md](./design/core-dml-writing.md)。
- **決めていないこと**: 段階 5 の DL-1〜DL-7（設計文書の 7 節）。段階 6 の置き場所（U-13）、利用者と権限・ワークフローを持つか、全文検索、DDN の書き出し。

### D-41 Issue 4.2 は、読む・検証する側はそのまま対象にし、作る側は版の指定だけを足す（2026-11-28）

2026-11-28 19:26 に、利用者が決めた。Issue [#14](https://github.com/shuji-bonji/s1000d-stack/issues/14) の実測（[notes/issue-4.2-survey.md](./notes/issue-4.2-survey.md)）を受けた決定で、U-07 を解決する。

- **読む・検証する側**: コードを変えずに Issue 4.2 の Bike Sample Data Set を扱えたので、版ごとに読み取りを分けない（[design/reader-mcp.md](./design/reader-mcp.md) の「Issue 4.2 と IMF」の問いへの答え）。
- **作る側**: 最低限の変更にとどめる。`buildDataModule`・`buildComment` に対象とする版（`options.issue`）を足し、`xsi:noNamespaceSchemaLocation` の版だけを切り替える。writer-mcp は `build_data_module`・`convert_manual`・`create_comment` の引数 `issue` で受ける。省いたときは Issue 7 のまま。
- **Issue 4.2 に無い要素**（`hazards`・`safetyInformation`・`infoNameVariant`・`controlAuthority` など）: 今回は扱わず、別の Issue にする（[#26](https://github.com/shuji-bonji/s1000d-stack/issues/26)）。それまでは、Issue 4.2 の XSD の検証で `invalid` になることで分かる。
- **既定 BREX の探索**: `findDefaultBrex` は、同じ DMC の既定 BREX が版を変えて複数あるとき、発行番号のいちばん大きいものを返す。`brexDmRef` をたどる側とそろえるため。DMC の違う既定 BREX の間では比べない。
- **Issue 4.0・4.1**: 配布物で動かして材料を集める（[notes/issue-4.0-4.1-survey.md](./notes/issue-4.0-4.1-survey.md)）。どこまで対応するかは U-14（D-42 で解決）。
- **実装**: s1000d-core 0.19.0、s1000d-writer-mcp 0.10.0。分けた Issue は #23〜#28（下書きは [notes/issue-14-followups.md](./notes/issue-14-followups.md)）。

### D-42 Issue 4.1 と Issue 4.0 系を、どちらも対象にする（2026-11-28）

2026-11-28 20:35 に、利用者が決めた。U-14 を解決する。材料は [notes/issue-4.0-4.1-survey.md](./notes/issue-4.0-4.1-survey.md)。

- **Issue 4.1**: 対象にする。Issue 4.2 に近く、版によらない問題を直した後は、読む側と検証する側が Issue 4.2 と同じ水準になる。残る作業は Issue [#27](https://github.com/shuji-bonji/s1000d-stack/issues/27)（テストへの数の追加、プロセス DM の `dmNode` の題名、乗員の手順の要素の確認）。
- **Issue 4.0 系（4.0・4.0.1・4.0.2）**: 対象にする。作る側まで対応するかは、Issue [#28](https://github.com/shuji-bonji/s1000d-stack/issues/28) の中で決める。**訂正（2026-11-29）**: 決めたときは「BREX の `allowedObjectFlag` の型が 2 値なので、BREX の読み取りを版で読み分ける必要がある」と書いたが、誤りだった。仕様書の Chap 4.10.2 で確かめると、`0`・`1` の意味は Issue 7 と同じで、属性を書かない場合が任意（Issue 4.1 以降の `2`）に当たる。core は元からそのとおりに照合していて、読み分けは要らない。違いは、ルールに識別子（`brDecisionRef`）が無いことと、DML の項目の要素名（`dmEntry`）で、後者は core 0.19.0 で読めるようにした。
- **版によらない問題**: 同じ日に直した（s1000d-core 0.19.0、s1000d-reader-mcp 0.17.0）。BOM で始まる XML を読む（[#23](https://github.com/shuji-bonji/s1000d-stack/issues/23)）。内容部の先頭の参照の一覧を `refs` として返す（[#24](https://github.com/shuji-bonji/s1000d-stack/issues/24)）。中身が同じ XSD の写しを 1 つにまとめ、見つける順を名前の順に固定する（[#25](https://github.com/shuji-bonji/s1000d-stack/issues/25)）。
- **同じ版で中身の違う XSD**（2026-11-29 00:04 に利用者が決定）: どれを使うかは、利用者が設定で選ぶ。環境変数 `S1000D_SCHEMA_DIR` か、設定ファイルの `"schemaDirs"` に、`xml_schema_flat/` そのものか、それを含むフォルダーを書く。指定が無ければ名前の順の先頭を使い、ほかにあることを `_notes` で知らせる（core 0.19.0、verify-mcp 0.12.0、reader-mcp 0.17.0、writer-mcp 0.10.0）。
- **その後**: 作る側で、その版に置けない要素が出るときの扱いは、D-43 で決めた（入力の誤りとして返す）。

### D-43 作る側は、対象の版に置けないものを、組み立てずに入力の誤りとして返す（2026-11-29）

2026-11-29 00:27 に、利用者が決めた（2 つの案のうちの A 案）。

- **決めたこと**: 版を指定して組み立てるとき（D-41 の `issue`）、その版の XSD に置けないと分かっているものが下書きにあれば、組み立てる前に `input-error` と下書きの位置を返す。
- **選ばなかった案**: その要素を出さずに組み立て、`_notes` で知らせる（B 案）。同じ下書きを複数の版に出しやすいが、書き手が `_notes` を読まなければ、内容が消えたことに気付かない。
- **理由**: 読む側の「内容を落とさない」（D-31）と同じ考えにそろえる。
- **いま断るもの**（s1000d-core 0.21.0。2026-11-29 に、下の「その後」のとおり変えた）:

  | 対象 | 断る版 | 位置 | 理由 |
  |---|---|---|---|
  | プロセス DM の節（`dmNode` になる `section`）の題名 | Issue 4.2 より前 | `…/title` | `dmNode` に `title` を置けるのは Issue 4.2 から |
  | パブリケーションモジュールとコメントで、明示した `brexDmRef` | Issue 4.1 より前 | `/brexDmRef` | `pmStatus`・`commentStatus` に `brexDmRef` があるのは Issue 4.1 から |
  | 管理された内容の印（節点の `authority`） | Issue 4.2 より後（既定の Issue 7 を含む） | `…/authority` | `authorityName`・`authorityDocument` があるのは Issue 4.0〜4.2。Issue 7 では `controlAuthority` に置き換わった |
  | 管理された内容の印（節点の `authority`） | その版で `authorityName` を持てない要素になる節点（`para` など。`pmEntry` は Issue 4.0） | `…/authority` | XSD で、その要素の型が属性を持たない |
  | 内容を管理する機関（`controlAuthorities`・節点の `controlAuthorityRefs`） | Issue 4.2 以前 | `/controlAuthorities`、`…/controlAuthorityRefs` | `controlAuthorityGroup` と `controlAuthorityRefs` は、Issue 4.2 までの XSD に無い（s1000d-core 0.21.0） |

- **Issue 4.2 では、断るものが無い**: 組み立てる側が書く要素名と属性名（要素 141、属性 51）は、すべて Issue 4.2 の XSD にある。`hazards`・`safetyInformation`・`infoNameVariant` などの、Issue 4.2 に無い要素は、いまの組み立てる側が書かない。自作の下書き 6 件（説明 2、手順、プロセス、故障探求、PM）は、Issue 4.2 の XSD にそのまま通る。
- **確かめ方**: core の配布物付きのテスト（`src/issues.spec.test.ts`）が、自作の下書きを Issue 4.2・4.1・4.0 を指定して組み立て、その版の XSD にかける。誤りにならずに組み立てられたものは、どの版でも `valid` になる。
- **表に無い版**（5.0・6 など）: 調べない。その版の XSD の検証で確かめる。
- **その後（2026-11-29）**: 利用者が、次の 2 つを決めた。s1000d-core 0.20.0 に入れた。
  - Issue 4.0 系の PM とコメントは、作る側まで対応する。0.19.0 では PM（`/kind`）とコメント（`/options/issue`）を断っていたが、`brexDmRef` を書かずに組み立て、書かなかったことを `_notes` に入れる。これは「黙って落とす」には当たらない（その版に `brexDmRef` を置く場所が無く、書き手が指定したものでもない）。書き手が `brexDmRef` を明示したときだけ断る。#28。
  - Issue 7 で `controlAuthority` に置き換わった `authorityName`・`authorityDocument` を、Issue 4.0〜4.2 向けに書けるようにする。下書きの節点に `authority: { name, document? }` を足した。読む側も、節点の `authority` に返す。#26。
- **その後（2026-11-29、2 回目）**: 利用者の指示で、Issue 7 の `controlAuthority` に対応した（s1000d-core 0.21.0）。**`authority` とは別の項目にした。**
  - 下書きの `controlAuthorities: [{ id, type, source?, value?, text? }]` が `dmStatus`（PM は `pmStatus`）の `controlAuthorityGroup` になり、節点の `controlAuthorityRefs: [id, …]` が属性 `controlAuthorityRefs` になる。
  - 別の項目にした理由: Issue 7 では `controlAuthorityType`（`cat01`〜`cat99`）が必須で、Issue 4.x の `authorityName`・`authorityDocument` に当たるものが無い。値の意味はプロジェクトが決めるので、サーバーが補うこともしない。また、Issue 7 では 1 つの要素が複数の機関を指せる。
  - 断るもの（どれも `input-error` と位置）: 対象の版が Issue 4.2 以前のときの `controlAuthorities`・`controlAuthorityRefs`、一覧に無い id、属性を持てない要素になる節点、`type` が無い・`cat01`〜`cat99` でない、id の重なり。
  - 読む側は、`identAndStatus.controlAuthorities` と、節点の `controlAuthorityRefs` に返す。
- **決めていないこと**: `controlAuthority` の子の `dmRef` と `symbol` を、作る側で書けるようにするか（読む側は返す）。Issue 5.0・6 に `controlAuthority` があるかは、配布物で確かめていない（Issue 4.2 より後の版では、Issue 7 と同じに書く）。

### D-44 作業中の版の発行は、発行日と検証の状態を入力で受け取り、発行後に違反になる組を core が断る（2026-11-29）

D-33 の R-6 で最初の版から外した「発行の操作」の決定。2026-11-29 19:17 に、利用者が設計文書の RL-1〜RL-9 をすべて提案どおりと決め、19:27 に RL-6 を Issue ごとの条件に直すと決めた。未実装。Issue は [#29](https://github.com/shuji-bonji/s1000d-stack/issues/29)（一覧は #15）。

- **名前**（RL-1）: core は `releaseIssue`、writer-mcp は `release_issue`。最初の発行（`000-NN` → `001-00`）も同じ操作で扱う。
- **行うこと**: `issueNumber` を 1 つ上げ、`inWork` を `00` にし、`issueDate` を書く。変更の印と `reasonForUpdate` は変えない（次の `startRevision` が取り除く）。
- **`issueDate`**（RL-2）: 必須の入力。実行した日で補わない（発行日の意味はプロジェクトが決める。BRDP-S1-00049）。
- **`issueType`**（RL-3）: 変えない。`new` のまま始めた `001-NN` を発行するときだけ、入力で受け取る。
- **`qualityAssurance`**（RL-4・RL-5）: 発行のときは必須の入力にし、`unverified`・検証済み（`verificationType` を添える）・`keep`（書かれているまま）から選んでもらう。`startRevision` には、省略できる入力 `qualityAssurance: "unverified"` を足す（省略時はいまと同じ）。Chap 3.7 Para 2.3 の「変更して検証のやり直しが要るときは `unverified` に戻す」は、4 つの Issue で同じ。検証したという事実は、core が作らない。
- **発行の前に core が確かめる条件**（RL-6）: 発行後の版の番号で、「変更の印と `issueType` の組」と「`reasonForUpdate` の有無」を確かめて断る。**条件は、対象の Issue の既定 BREX に合わせて変える**。変更の印を持てる `issueType` は、Issue 7 では `changed`・`status`・`rinstate-changed`・`rinstate-status`、Issue 4.0〜4.2 では `changed`・`rinstate-changed`。
- **writer-mcp が書き込まない条件**（RL-7）: 発行では、XSD のエラーが 1 つでもある結果は書かない。BREX の違反は止めずに応答で返す。
- **作業中の版のファイル**（RL-8）: 残す。`WritableCsdbSource` に取り除く操作は足さない。
- **ほかの DM・PM・DML の古い版への参照**（RL-9）: 変えない。`_notes` で `check_references` と `reconcile_dml` を案内する。
- **範囲に入れないもの**: DML の更新（段階 5）、削除と復帰の版（#15 の 8 件目）、ハイライトの DM、交換パッケージ、利用者・権限・承認の流れ（D-19）。
- **分かったこと**: 作成・変更・削除・復帰を版の発行で表す流れは、Issue 4.0・4.1・4.2・7 で同じ。違うのは、`issueNumber` の桁数（Issue 4.x は 3 桁）と、既定 BREX が機械で判定する条件。D-33 の R-1 に書いた「仕様書の表と BREX-S1-00030 の食い違い」は、Issue 7 だけにある。
- **別の Issue にするもの**: 公開済みの `editContent` の `marking` が、Issue 4.x で違反になる「変更の印を持つ `status` の版」を作れること。Issue 4.0 の既定 BREX が、`001-01` の `reasonForUpdate` を違反にすること。索引（`csdb-index.ts`）の版の並べ方が、`issueNumber` の `999` と `1000` で逆になること。
- **解釈のままのもの**: 削除と復帰でも作業中の版を経ること（どの Issue にも明記が無い）。発行済みの DM が検証済みでなければならないかも、明記が無い。
- 設計、仕様書で確かめたこと、確かめていないことは [design/core-release-issue.md](./design/core-release-issue.md)。

### D-45 文書の版と違う版の XSD では検証せず、足りない版を返す。そのとき writer-mcp は書き込まない（2026-11-30）

[#33](https://github.com/shuji-bonji/s1000d-stack/issues/33) の決定。2026-11-30 に、利用者が案 B（検証せずに `schema-not-found` を返す）と、下の 3 点を決めた。実装済み（core 0.25.0（0.24.0 は公開していない）、verify-mcp 0.13.0、writer-mcp 0.14.0、reader-mcp 0.19.0。公開は未）。

- **決めたこと**: `locateXsd` は、文書の版（`options.issue`、無ければ `xsi:noNamespaceSchemaLocation` の `S1000D_<版>`）と、`brex.xsd` から読んだ XSD の版が同じ候補だけを使う。`xml_schema_flat/` の候補が 1 つだけでも、版が違えば `issue-mismatch` で断る。`verifyDataModule` の `schema.state` は `schema-not-found` になる。
- **理由**: Issue 4.0 の文書が従うのは Issue 4.0 の XSD で、Issue 7 の XSD に通っても Issue 4.0 に沿っていることは分からない。これまでは、候補が 1 つなら版を比べずに使い、`status: "valid"` を返していた。`target.issue` と `schema.issue` を見比べない限り、別の版で検証したことに気付けなかった。Issue 7 の配布物だけを置いて Issue 4.x の文書を扱うのは、参照するべき基準を使っていない状態なので、ツールは「検証できていない」と返して必要な版を伝える。
- **採らなかった案**: 案 A（選び方は変えず、注記を足す）。`status` が `valid` のまま残り、`status` だけを見る利用者や Skill が「検証済み」と受け取る。
- **足りない版の伝え方**: 応答の `verification.schema.missingIssue` に `{ needed: "4.0", found: ["7"] }` を入れる。`_notes` に、配布物を入手して置くまでの操作を文で書く（入手先は s1000d.org の「S1000D Downloads」= `https://users.s1000d.org/`、置く場所は `S1000D_SPEC_DIR` の下、確かめ方は verify-mcp の `list_schemas`）。文は core の `schemaIssueNotes` が作り、verify・writer・reader の 3 つのサーバーが同じ文を返す。`verify_csdb` は、足りない版ごとの文書の数を `missingSchemaIssues` で返す。
- **版を比べられないとき**（利用者の決定）: 候補が 1 つで、文書の版か XSD の版が読めないときは、これまでどおりその XSD で検証し、`schema.issueNotCompared`（`document` / `schema` / `both`）と注記を返す。断らない。`schemaLocation` がファイル名だけの文書や、版の書かれていない自作の XSD を検証できなくしないため。
- **writer-mcp の書き込み**（利用者の決定）: 理由が版の食い違いの `schema-not-found`（`missingIssue` がある）のときは、どのツールも `write: true` で書かない。`writeSkipped.reason` は `schema-issue-mismatch`。`allowInvalid` でも書かない。`convert_manual` は原本（ICN）もコピーしない。XSD が 1 つも無い環境（`no-schema-dir`）は、これまでどおり未検証として書く（writer-mcp の設計「XSD が無い環境を止めない」は変えない）。
- **Skill**: `s1000d-publish`・`experience-to-s1000d`・`s1000d-review`・`s1000d-translate` は、`missingIssue` があれば作業を止め、足りない版と操作を利用者に伝える。`allowInvalid` や `validate_schema` の `issue` で、通ったことにしない。
- **`validate_schema` の `issue`**: 残す。利用者が意図して別の版の XSD で確かめるための引数として扱い、文書に書かれた版と違う版で検証したときは `_notes` に書く。
- **別の Issue にしたもの**: BREX の同じ形の食い違い（Issue 4.0 の文書を、`brexDmRef` をたどった先の Issue 7 の既定 BREX で照合して `passed` と返す）。BREX は文書の `brexDmRef` で決まるので、XSD とは仕組みが違う。[#34](https://github.com/shuji-bonji/s1000d-stack/issues/34) に起票した。
- **既存の結果への影響**: 配布物を 1 つの版しか置いていない環境で、別の版の文書を検証・作成していた場合に、結果が `valid` / `invalid` から `schema-not-found` に変わり、writer-mcp は書かなくなる。評価フォルダー（`s1000d-stack-eval/work/RELEASE-2/`）は、Issue 4.0 の配布物を指定してやり直す。

### D-46 CSDB は S1000D の Issue の違うオブジェクトが同居し得るものとして扱い、別の Issue への書き換えは当面想定しない（2026-11-30）

2026-11-30 22:06〜23:06 に、利用者と決めた。D-45（[#33](https://github.com/shuji-bonji/s1000d-stack/issues/33)）の続き。実装済み（[#35](https://github.com/shuji-bonji/s1000d-stack/issues/35)・[#36](https://github.com/shuji-bonji/s1000d-stack/issues/36)。core 0.26.0、verify-mcp 0.14.0、writer-mcp 0.15.0、reader-mcp 0.20.0。2026-12-01）。

> [!NOTE]
> この決定では、仕様書と XSD の版を「S1000D の Issue」、データモジュール自身の版を「発行番号」「発行情報」（`issueInfo` の `issueNumber` と `inWork`）と書き分ける。2 つは互いに独立している。

- **前提**: CSDB は、S1000D の Issue の違うオブジェクトが同居し得るものとして扱う。Issue は CSDB オブジェクト 1 件ごと（DM・PM・DML などの XML ファイル 1 件）に読み、検証もその単位で行う。1 つの XML ファイルの中に複数の Issue が混じることは無い（ルート要素の `xsi:noNamespaceSchemaLocation` が 1 つ）。
- **既存のオブジェクト**: そのままの Issue で読み、検証し、編集する。プロジェクトが使う Issue と照らして編集や発行を断ることはしない。
- **別の Issue への書き換え**: 当面想定しない。既存のオブジェクトを別の Issue に変換する操作も、CSDB を別の Issue で作り直す操作も作らない。S1000D Stack の中では起きない事象として扱う。意識するのは、CSDB に接続する IETM / IETP Editor の段階から。
- **新しく作るとき**: 設定で既定の Issue を決められるようにする。引数 `issue` を省いたときに、設定の値で作る。設定が無ければ、今と同じ Issue 7。引数を渡したときは引数が優先する（#35）。
- **パッチの版**: `4.0`・`4.0.1`・`4.0.2` は、それぞれ別の Issue として扱う（今の実装どおり）。英字の付いたパッチ（`4.1.A`）は、今は `4.1` と区別できていないので、読めるように直す（[#36](https://github.com/shuji-bonji/s1000d-stack/issues/36)）。
- **違う Issue の XSD で検証するのが正当な場合**: 移行の下調べとして、利用者が意図して行うときだけ（verify-mcp の `validate_schema` の `issue`）。結果は「移行できそうか」の材料で、文書の Issue への適合は示さない。
- **仕様書で確かめたこと**（Issue 7）:
  - 使う Issue を決めるのはプロジェクトで、決定点の文面は 1 つでも複数でも選べる書き方になっている（Chap 2.5.1 Para 2.1.3、BRDP-S1-00003）。統一は S1000D の決まりではない。
  - 前の Issue で作ったパブリケーションは「S1000D のレガシー」と呼ばれ、PM から外部の出版物として参照できる。望ましいのは現在の基準に合わせて作り直すこと。IETP に含めるには、表示するソフトウェアがそれを読めることが条件（Chap 7.4.3 Para 2.2）。
  - Chap 7.3.1.4 は、前の Issue との非互換をまとめ、既存の CSDB を変換する影響を見積もるための章。変換は、行うかどうかを決める対象として書かれている。
  - 既定 BREX とビジネスルールのひな形の DMC は、Issue ごとにシステム差異コードが違う。別の Issue のものと区別するため（Chap 4.10.3 への参照がある箇所）。
- **分かったこと**: PM は DM を DMC と発行情報で指すだけで、参照の仕組みは S1000D の Issue に依存しない。PM と DM の Issue が違っても、参照は解決でき、XSD の検証もオブジェクトごとに通る。齟齬が出るのは、BREX（[#34](https://github.com/shuji-bonji/s1000d-stack/issues/34)）と表示の層。
- **確かめていないこと**: 「PM の Issue が、指す先の DM の Issue を決める」という決まりは、Issue 7 の本文の語句の検索では見つからなかった（Chap 4.9 と Chap 7.4.1 は通読していない）。適用性の表（ACT・CCT・PCT）の Issue ごとの違い。Issue だけを変えて技術的な内容を変えない書き直しで、発行番号を上げる必要があるか。
- **採らなかった案**: プロジェクトが使う Issue を宣言し、違う Issue への書き込みを既定で断る案。既存のオブジェクトをそのままの Issue で編集するのが正しい動きなので、断る理由が無くなった。CSDB の設定の変更に合わせて全体を変換する案。機械的に変換できない箇所があり、既定 BREX の DMC も変わり、すでに外に出たデータと同じ名前で中身の違うファイルができる。
- **段階 6（OSS の CSDB、D-40）への要件**: S1000D の Issue を、オブジェクト 1 件ごとの列として持つ。CSDB 全体に 1 つではない。今のフォルダーの CSDB の層（`CsdbSource`・`CsdbIndex`）は Issue を持たず、Issue はファイルを開かないと分からない。

### D-47 既定 BREX は、文書の S1000D の Issue に合わせて扱う。違う Issue の既定 BREX には照合しない（2026-12-01）

2026-12-01 02:17〜02:51 に、利用者と決めた。D-45（XSD）と同じ考え方を、既定 BREX に当てはめる（[#34](https://github.com/shuji-bonji/s1000d-stack/issues/34)）。調査は [notes/issue-34-survey.md](./notes/issue-34-survey.md)。実装は core 0.27.0。

- **新しく作る文書の `brexDmRef`（Q1）**: 作る Issue の既定 BREX だけを書く。作る Issue の既定 BREX が無ければ、別の Issue のものを代わりにしない（`brexDmRef` を省く。comment は入力の誤り）。これまでは、Issue の違う配布物を並べて置くと、先に見つかった既定 BREX を書いていた（Issue 7 の文書に Issue 4.0 の既定 BREX）。
- **連鎖の中の既定 BREX の Issue が、文書の Issue と違うとき（Q2）**: その層に照合しない。`brex.state` は `incomplete` にし、`brex.missingIssue`（`needed` は文書の Issue、`found` は連鎖がつながっていた既定 BREX の Issue）を返す。違う Issue の既定 BREX に通っても、文書の Issue の決まりに沿っていることは分からないため。
- **連鎖が既定 BREX に届かないとき（Q3）**: 照合は行い、`passed` のままにする。既定 BREX の層が無いことを、`brex.defaultBrexReached: false` と `_notes` で知らせる。自分自身を参照する自作の BREX で連鎖を終える運用を、断らないため。
- **プロジェクトの BREX のスキーマの Issue が、文書と違うとき（Q4）**: 何もしない。BREX のデータモジュール自身の Issue は、CSDB のオブジェクトの Issue の 1 つで、文書と違ってよい（D-46）。決まりの中身が Issue に依存するのは、既定 BREX の層だけと考える。
- **`brexDmRef` の発行番号（Q5）**: この決定では扱わない。解決器は、これまでどおり DMC だけで探し、発行番号のいちばん大きいものを使う。別の Issue にする（[#37](https://github.com/shuji-bonji/s1000d-stack/issues/37)。D-48 で決めた）。
- **Issue の比べ方**: パッチを外した元の Issue で比べる（`4.1` と `4.1.A`、`4.0.1` と `4.0.2` は同じ）。Issue 4.0 の配布物には `S1000D_4-0` を宣言する既定 BREX が無く（あるのは Patch 4.0.1 と Patch 4.0.2 のもの）、Issue 4.1 の最新の既定 BREX は `S1000D_4-1-A` を宣言しているため、パッチの単位では文書と一致しない。XSD（D-46・#36）は、パッチの単位まで比べる。既定 BREX と XSD で、比べ方が違う。
- **書き込み**: BREX の `incomplete` は、writer-mcp の書き込みを止めない。書き込みの条件は、これまでどおり XSD の結果（D-45）。
- **仕様書で確かめたこと**（Issue 7）: 既定 BREX は、その Issue の仕様書に一般に当てはまる決まりを書いたもので、DMC のシステム差異コードで Issue ごとに区別する（Chap 4.10.3）。層になった BREX の連鎖は、既定 BREX で終わる（Chap 4.10.2 Para 2.2）。データモジュールは、1 つの BREX と、そこからたどる層に従って書かれる（Chap 4.10.2 Para 2）。文書の Issue と違う Issue の既定 BREX に連鎖がつながる場合を、認める記述も禁じる記述も見つからなかった（Chap 4.10 は通読していない）。
- **採らなかった案**: 違う Issue の既定 BREX でも照合し、Issue が違うことを知らせるだけにする案（#34 の案 2）。`passed` が残るので、D-45 で採らなかった案 A と同じ弱点がある。連鎖が既定 BREX に届かないときを `incomplete` にする案。自作の BREX で連鎖を終える運用の結果が、すべて `incomplete` になる。

### D-48 `brexDmRef` に発行番号があれば、その発行番号の BREX で照合する（2026-12-02）

2026-12-02 01:01 に、利用者が案 1 と、その対策を決めた（[#37](https://github.com/shuji-bonji/s1000d-stack/issues/37)）。D-47 の Q5 で先送りした項目。調査は [notes/issue-37-and-4.1-xsd-survey.md](./notes/issue-37-and-4.1-xsd-survey.md)。実装は core 0.28.0（2026-12-02 に公開）。

> [!NOTE]
> ここでの「発行番号」は、BREX のデータモジュール自身の版（`issueInfo` の `issueNumber` と `inWork`）で、S1000D の Issue とは別のもの（D-46）。

- **決めたこと**: `brexDmRef` の `dmRef` に `issueInfo` があり、その発行番号の BREX が CSDB にあれば、その BREX で照合する。その発行番号の BREX が無いとき、または `issueInfo` が無いときは、これまでどおり発行番号のいちばん大きいものに照合する。照合は止めない。本文の `dmRef` の解決（`pickByIssue`）と同じ動きにそろえる。
- **連鎖の 2 層目以降**: BREX が持つ `brexDmRef` にも、同じ決まりを当てる。
- **知らせること**（対策）: 層ごとに、`brexDmRef` が指した発行番号と、照合に使った発行番号を返す（`verification.brex.layerIssues[]`）。次の 3 つの場合は `_notes` にも書く。`brex.state` は変えない。
  - 指した発行番号の BREX が無く、別の版で照合した（`requestedNotFound`）。
  - 照合に使った版より新しい版が CSDB にある（`newerIssue`）。古い版に通っても、新しい版の決まりに沿っていることは分からない、と伝える。
  - 作業中の版（`inWork` が `00` でない）の BREX で照合した（`inWork`）。
- **発行番号の比べ方**: 数として比べる（`004` と `4` は同じ）。
- **変えないもの**: `brex` を省いたときの既定 BREX の選び方（`findDefaultBrex`。発行番号のいちばん大きいもの。D-41）。`brexDmRef` が無い場面で、名指しされた版が無いため。
- **理由**: 文書が名指しした版と違う BREX に照合して `passed` を返すと、文書が従うと書いた決まりに照合していないことに気付けない。Issue 4.0 の配布物では、`brexDmRef` を持つ 194 件すべてが発行番号を書いていて、そのうち 75 件は、書かれた版より新しい版の BREX に照合されていた。
- **採らなかった案**: 動きは変えず、違う版で照合したことだけを知らせる案（案 2）。D-45・D-47 で採らなかった「知らせるだけ」と同じ弱点がある。指した版が無ければ照合せず `incomplete` にする案（案 3）。作業中の版を指したまま発行された文書がすべて `incomplete` になり、仕様書に根拠も見つかっていない。
- **仕様書と XSD で確かめたこと**: `brexDmRef` は、Issue 4.0・4.1・4.2・7 のどの XSD でも、1 つの文書に最大 1 つで、中の `dmRef` も 1 つだけ（2026-12-02 に、手元の XSD のフォルダー 12 組で数えた）。Issue 4.2 以降の ICN メタデータファイル（`imfStatus`）だけは、`brexDmRef` を省ける。`dmRefIdent` の `issueInfo` は省略できる（Issue 7 の Chap 3.9.5.2.1.2 Para 2.2.1）。書かれた発行番号で照合することを求める記述も、最新の版を使うとする記述も、語句の検索では見つからなかった（Chap 4.10 は通読していない）。
- **既存の結果への影響**: Issue 4.0 の配布物（サンプルとパッチを置いたフォルダー）で、`brexDmRef` を持つ 194 件のうち 72 件の違反の数が変わった（`passed` が違反 2 件になるなど）。
- **残っていること**: brex-mcp の `check_against_brex` の応答に、層ごとの発行番号を載せる（core 0.28.0 の公開後）。`explain_brex` などに、説明する BREX の発行番号を選ぶ引数は、D-49 で足した。IMF に `brexDmRef` が無いときの照合の扱いは、D-50 で決めた。

### D-49 `explain_brex` などに、説明する BREX の発行番号を渡す引数 `brexIssue` を足す（2026-12-02）

2026-12-02 20:17 に、利用者が案 1 を選んだ（[#38](https://github.com/shuji-bonji/s1000d-stack/issues/38)）。D-48 の「残っていること」の 1 つ。実装は s1000d-brex-mcp 0.11.0（2026-12-03 に公開）。core は変えていない。

> [!NOTE]
> ここでの「発行番号」は、BREX のデータモジュール自身の版（`issueInfo`）で、S1000D の Issue とは別のもの（D-46・D-48）。引数の名前も、S1000D の Issue を渡す `issue` と分けて `brexIssue` にした。

- **起きていたこと**: `check_against_brex` は `brexDmRef` が指した発行番号の BREX に照合する（D-48）。`explain_brex`・`lookup_sns`・`lookup_value`・`list_notations` は、DMC で渡すと発行番号のいちばん大きい BREX を説明する。CSDB に `004-00` と `005-00` があり、文書が `004-00` を指していると、照合は `004-00`、説明は `005-00` になる。
- **決めたこと**: 4 つのツールに、引数 `brexIssue`（`"004-00"` の形。`check_against_brex` の `layers[].issue` と同じ形）を足す。`brex` を DMC で渡したときと、省いたとき（既定 BREX）に使う。省いたときは、これまでと同じく発行番号のいちばん大きいものを説明する。
- **指した発行番号の BREX が無いとき**: `not-found` を返し、別の発行番号で代用しない。照合の側（D-48）は代用して知らせるが、説明の側で代用すると、引数を渡しても照合と説明が食い違う。
- **一緒に入れたこと**:
  - 説明した BREX の発行番号を、応答に必ず返す（`explain_brex` は `brex.issue`、ほかの 3 つは `brexIssue`）。
  - `brexIssue` を省いていて、同じ DMC の BREX が複数の発行番号で置かれているときは、使った発行番号と、ほかにある発行番号を `_notes` に書く。
  - `check_against_brex` の `newerIssue` の `_notes` に、その層のルールを読むときに渡す `brexIssue` の値を書く。
  - `check_against_brex` にも `brexIssue` を足した。`brex` で名指しした BREX の発行番号を選ぶ。連鎖でたどる層には使わない。
- **この決定で無くならないこと**: 照合と説明の食い違いは、無くならない。`check_against_brex` と `explain_brex` は別々の呼び出しで、どの発行番号で照合したかを伝える手段は引数だけであり、引数は呼ぶ側が省ける。この決定は、食い違いを起きにくくし、起きたら応答で分かるようにするもの。違反の説明に限れば、`check_against_brex` の違反 1 件が持つ `objectUse`・`ruleId`・`allowedValues` は照合に使った発行番号の BREX から取っているので、引き直さなくても食い違わない。
- **採らなかった案**: `brex` の値に発行番号を書けるようにする案（案 2。`KENBAIKI-A-00-00-00-00A-022A-D_004-00`）。呼ぶ側が DMC と発行番号をつなげた文字列を組み立てる必要があり、DMC の文字列の読み方も変わる。引数を足さず、`layers[]` にファイルのパスを返して `brex` に渡させる案（案 3）。`CsdbSource` や HTTP 経由で使うときに、パスが意味を持つかを確かめていない。
- **既存の結果への影響**: 説明する BREX は変わらない。Issue 4.2 の配布物に Patch 4.2.B を重ねて置いた環境では、既定 BREX が `001-00` と `002-00` の 2 つあるので、4 つのツールの `_notes` に 1 文増える。
- **Skill の報告（[#40](https://github.com/shuji-bonji/s1000d-stack/issues/40)。2026-12-03）**: Skill 4 つの報告に「照合した BREX」の欄を足した。層ごとの BREX の DMC と、照合に使った発行番号は、いつも書く。`newerIssue`・`requestedNotFound`・`inWork` は、当てはまる層があるときに必ず書く。`brexDmRef` の書き換えは提案しない。照合した層のルールを `explain_brex` などで読むときに `brexIssue` を渡すことも書いた（s1000d-publish 0.10.0、s1000d-review 0.1.6、s1000d-translate 0.1.5、experience-to-s1000d 0.1.9）。
- **残っていること**: verify-mcp・writer-mcp・reader-mcp の `layerIssues[]` の `_notes` は、core が作る文で、`brexIssue` の案内は入れていない。

### D-50 DM・PM・コメント以外の状態部の `brexDmRef` も読んで照合する。`brexDmRef` の無い IMF は照合しない（2026-12-03）

2026-12-03 00:52 に、利用者が Q1〜Q4 を提案どおりと決めた（[#39](https://github.com/shuji-bonji/s1000d-stack/issues/39)）。D-48 の「残っていること」の 1 つ。調査は [notes/issue-39-survey.md](./notes/issue-39-survey.md)。実装は core 0.29.0・brex-mcp 0.12.0（どちらも 2026-12-03 に公開）。

- **調査で分かったこと**: #39 は「`brexDmRef` の無い IMF の扱い」を決める Issue だったが、`brexDmRef` を持つ IMF も照合されていなかった。DML・DDN・UPF も同じ。core の `readBrexDmRefOf` が、`dmStatus`・`pmStatus`・`commentStatus` しか見ていなかった。`verify_data_module` は、`brexDmRef` を持つ文書に `no brexDmRef in the document` と返していた。
- **Q1**: `dmlStatus`・`ddnStatus`・`updateStatus`・`imfStatus`・`scormContentPackageStatus` の `brexDmRef` を読み、DM と同じように連鎖をたどって照合する。既定 BREX は、`dml.xsd`・`ddn.xsd`・`update.xsd`・`icnmetadata.xsd` を `rulesContext` に持つルールを持っている。
- **Q2**: `brexDmRef` の無い IMF は、BREX に照合しない（`brex.state` は `not-run` のまま）。既定 BREX にも照合しない。どの BREX に従うかはプロジェクトの決定で（D-47 の注記）、仕様書にも根拠が見つかっていない。照合したいときは、BREX を名指しする。
- **Q3**: `not-run` の理由の文を分ける。IMF では、XSD が省略を認めているので誤りではない、と分かる文にする。応答には区分 `noBrexDmRef`（`optional`・`not-in-schema`・`missing`）も返す。
  - 実装で足したこと: Issue 4.0 系の DM 以外の文書（PM・DML・DDN・コメント）は、XSD に `brexDmRef` を置く場所が無いので、`not-in-schema` として分けた。Issue 4.0 の配布物の DDN 2 本が当たる。Q3 で決めたのは IMF だけで、この区分は実装のときに足した。
- **Q4**: `check_against_brex` は、照合した層が 1 つも無いとき、`passed` を `false` にし、`_notes` に「BREX には照合していない。違反が見つかったのではない」と書く。verify-mcp の `not-run` と意味をそろえる。core の `BrexCheckReport.passed` を変えた。
- **既存の結果への影響**:
  - DML・DDN・UPF・IMF で `brexDmRef` を持つ文書は、`brex.state` が `not-run` から `passed`・`violations`・`incomplete` のどれかになる。`verify_csdb` の集計にも数えられる。
  - `brexDmRef` が無く、BREX も名指ししていない文書は、`check_against_brex` の `passed` が `true` から `false` になる。
  - 配布物での実測（2026-12-03。サンプルのフォルダーを `csdbDirs` に、配布物全体を `S1000D_SPEC_DIR` に渡した）: Issue 7 の DML・DDN・UPF と `brexDmRef` を持つ IMF 1 本は、2 層に照合して `passed`。`brexDmRef` の無い IMF 2 本は `not-run`（`optional`）。Issue 4.2 の DML・DDN・IMF は `passed`。Issue 4.0 の DDN 2 本は `not-run`（`not-in-schema`）。Issue 4.2 の UPF と Issue 4.1 の DML・DDN・UPF は、`brexDmRef` に発行番号が無く、`S1000D_SPEC_DIR` の下にある別の Issue のサンプルの BREX に連鎖がつながったため、`incomplete`（`missingIssue`）または `violations` になった。Issue ごとにフォルダーを分けた環境では測っていない。
- **追随（2026-12-03）**: brex-mcp 0.12.0、verify-mcp 0.17.0、reader-mcp 0.23.0、writer-mcp 0.18.0（依存を `^0.29.0` に上げた。2026-12-03 に公開）。Skill 4 つの `not-run` の説明に、`noBrexDmRef` の区分を足した（#40 と同じ版）。
- **残っていること**: `check_against_brex` の `target` に、DML・DDN・IMF・UPF の識別（DML コード、ICN など）を返すことは、D-51 で決めた。

### D-51 `target` に、DML・DDN・UPF・IMF・SCORM コンテンツパッケージの識別を入れる（2026-12-03）

2026-12-03 10:48 に、利用者が Q1〜Q9 を提案どおりと決めた（[#41](https://github.com/shuji-bonji/s1000d-stack/issues/41)）。D-50 の「残っていること」。調査は [notes/issue-41-survey.md](./notes/issue-41-survey.md)。実装は core 0.30.0、brex-mcp 0.13.0、verify-mcp 0.18.0、reader-mcp 0.24.0（どれも 2026-12-04 に公開）。

- **起きていたこと**: DML・DDN・UPF・IMF・SCORM コンテンツパッケージを照合・検証した結果の `target` に、コードも発行番号も無かった。`check_against_brex` は `schema` と `schemaLocation` だけ、`verify_data_module` と `read_data_module` は `path`・`schemaName`・`issue` だけを返していた。XML を文字列で渡すと `path` も無く、どの文書の結果かを応答から読み取れなかった。原因は、core の `readNonDmIdent` がルート `pm` と `comment` しか読まないこと。
- **Q1**: core の `readNonDmIdent` を、`dml`・`ddn`・`dataUpdateFile`・`icnMetadataFile`・`scormContentPackage` に広げる。3 つの MCP が同じ関数の結果を使っているので、1 か所で直る。
- **Q2**: `target` には、種類ごとの欄を足す（`dmlCode`・`ddnCode`・`updateCode`・`imfCode`・`scormContentPackageCode`）。欄の名前は XSD の要素名にそろえる。これまでの `dmCode`・`pmCode`・`commentCode` と同じ形で、既存の応答を変えない。
- **Q3**: `imfCode` は、`imfCode/@imfIdentIcn` の文字列をそのまま返す。XSD の型が `xs:string` で、ICN として分解できる保証が無い。
- **Q4**: `updateCode` は、`objectIdentCode` と、`dmCode` と同じ 11 個の属性を返す。brex-mcp では `UPF-S1000DLIGHTING-AAA-D00-00-00-00AA-00GA-D` の形の文字列にする（先頭は `objectIdentCode` の値）。
- **Q5**: 発行番号（`issueInfo`）を入れる。`VerificationStatus.target.issueInfo` に DML・UPF・IMF・SCORM の分も入れ、`BrexCheckReport.target` にも `issueInfo` を足す（DM・PM でも入る）。DDN と comment は、識別に `issueInfo` が無いので入らない。
- **Q6**: brex-mcp の `check_against_brex` は、`dmc`・`pmc`・`commentCode` と同じく文字列で、`dmlCode`・`ddnCode`・`updateCode`・`imfCode`・`scormContentPackageCode` と `issue`（`issueNumber`-`inWork`）を返す。verify-mcp と reader-mcp は、これまでどおり属性のオブジェクトで返す。
- **Q7**: コードの要素が無い、または属性が欠けている文書では、欄を付けない（`pm`・`comment` のこれまでの扱いと同じ）。XSD の違反なので、XSD の検証で分かる。`target` に理由は書かない。
- **Q8**: `language`（UPF・SCORM）と `identExtension` は入れない。DM の `target` にも入っていない。入れるなら DM と一緒に別の Issue で決める。
- **Q9**: verify-mcp の `check_references` の `target` も、一緒に直す。これまでは `dmCode` だけで、PM と comment でもコードが入らず、発行番号はどの文書でも入っていなかった。`verification.target` と同じ識別を返す。
- **実装で足したこと**: core の `checkAgainstBrexLayers`（brex-mcp の `followChain: false` が使う）の `target` も、`dmCode` だけだった。連鎖をたどるときと同じ識別を返すようにした。3 か所（`checkAgainstBrexChain`・`checkAgainstBrexLayers`・`verifyDataModule`）は、core の `readTargetIdent` で同じものを読む。Q1〜Q9 には無く、実装のときに足した。
- **XSD とサンプルで確かめたこと**: 識別の要素までの経路とコードの属性は、Issue 4.0・4.1・4.2・7 の `xml_schema_flat/` の XSD で同じ（`update.xsd` は Issue 4.1 から、`icnmetadata.xsd` は Issue 4.2 からある）。属性はどれも必須。配布物の DML 3 本・DDN 5 本・UPF 3 本・IMF 4 本・SCORM 1 本で、コードを読めた。
- **識別をファイル名から読まない理由**: Issue 4.0 の DDN はファイル名に年が無く、XML の `ddnCode` には `yearOfDataIssue` がある。Issue 4.2 の DDN は、ファイル名の年と連番の間が `_`。Issue 4.1 の DML は、ファイル名の発行番号が `001-01`、XML の `issueInfo` が `001-00`。
- **既存の結果への影響**: 欄が増えるだけで、いまある欄の値は変わらない。`check_against_brex` の DM・PM の `target` に `issue` が加わる。
- **実装後の実測（2026-12-03）**: 配布物の 16 本を XML の文字列で渡し、`check_against_brex`・`verify_data_module`・`check_references` の `target` に、16 本ともコードが入ることを確かめた（公開前の core を MCP に差し替えて測った）。
- **追随（2026-12-04）**: brex-mcp 0.13.0、verify-mcp 0.18.0、reader-mcp 0.24.0、writer-mcp 0.19.0（依存を `^0.30.0` に上げた。2026-12-04 に公開）。writer-mcp は `target` のコードを読んでいないので、依存の更新だけ。公開した core 0.30.0 を入れて、4 つのテスト（配布物を使うものを含む）が通ることを確かめた。
- **公開の後に行ったこと（2026-12-04）**: `stack.json` と、サイトの Stack リファレンス（`site/src/data/reference/stack-tools.json` と、そこから作る 58 ページ）を作り直した。Stack リファレンスは brex-mcp 0.10.0・verify-mcp 0.16.0 のときのままだったので、0.11.0 以降に足した引数（`brexIssue` など）と説明も、今回入った。
- **残っていること**: `read_data_module` に DML や UPF を渡したときの `identAndStatus` の扱いは、別の Issue にした（[#42](https://github.com/shuji-bonji/s1000d-stack/issues/42)）。

### D-52 仕様書の原文を引く MCP `s1000d-spec-mcp` を作る。公開は ASD への確認の後にする（2026-12-26）

2026-12-26 05:00 に、利用者が「s1000d-spec-mcp を作る」と決めた。設計と実測は [design/spec-mcp.md](./design/spec-mcp.md)。実装は `shuji-bonji/s1000d-spec-mcp`（非公開）の 0.1.0（[PR 1](https://github.com/shuji-bonji/s1000d-spec-mcp/pull/1)、2026-12-26 にマージ）。npm には公開していない。

- **経過**: 2026-12-24 には、pdf-reader-mcp を直してから引き方を Skill に書き、Spec MCP は保留とする進め方に決めていた。pdf-reader-mcp の不具合（[pdf-reader-mcp#136](https://github.com/shuji-bonji/pdf-reader-mcp/issues/136)）は 0.47.1 で直り、0.53.0 での再試用は条件をすべて満たした。そのうえで、利用者の依頼「PDF シリーズを把握して、S1000D Spec MCP へ対応してほしい」を受けて見直し、作ることに変えた。
- **作る理由**: PDF Agent Stack は、仕様書の原文を引く部品（pdf-spec-mcp）と、PDF の中身を読む部品（pdf-reader-mcp）を分けている。S1000D Stack には前者に当たる部品が無い。pdf-reader-mcp に S1000D の章・Para の形を持たせない（利用者の指示、2026-12-24）ので、章番号と Para から本文を決める処理は、S1000D 側の MCP に置く。LLM の手順（検索して目次を読み、ページを決める）で行うと、`Chap 7.9` の検索が 11 件、`Chapter 4.1` が 32 件返るなど、誤りやすい。
- **SP-1**: 新しい MCP にする。pdf-spec-mcp には足さない。
- **SP-2**: Issue 7 と Issue 4.2 から始める。
- **SP-3**: 索引をファイルに保存しない。プロセスのメモリーの中にだけ持つ。
- **SP-4**: Para の単位で返す。見出しが見つからない Para は `unresolvedParas` で返し、位置を推測しない。
- **SP-5**: PDF の読み取りは MCP の中に置く。s1000d-core には置かない。
- **SP-6**: Issue 4.2 でも構造ツリーを使わず、Issue 7 と同じ文字の経路で読む。
- **SP-7**: リポジトリは非公開にする。npm・MCP Registry・claude-plugins への公開は、ASD への確認が済むまで行わない（利用条件の条項 1 は、送信と、情報の蓄積検索システムによるものも制限の対象に挙げている）。
- **利用者が決めた範囲**: 作ること、非公開のリポジトリにすること、公開を ASD への確認の後にすること（決定カードの記載）。SP-2〜SP-6 は Claude の案で、利用者が PR 1 をマージした。
- **実装後の実測（2026-12-26）**: Issue 7 は 331 章・3,801 Para、Issue 4.2 は 325 章・3,728 Para の、すべての見出しの位置が決まった。
- **残っていること**: ASD への確認。Skill（s1000d-review・s1000d-publish）に、根拠を `get_section` で引く手順を足すこと。`stack.json` とサイトへの追加（公開の後）。Issue 4.1 の一部の Para と、Issue 4.0 への対応。

## 未決事項

| ID | 内容 | 判断の材料 |
|---|---|---|
| ~~U-01~~ | 最初の公開の時期 | **解決（2026-10-24）**: 段階 2 が揃った時点で hub と brex-mcp を公開する（D-16）。以下は経過。「すべて揃った時点」と「段階 1 の 3 つが揃った時点」のどちらにするか。BREX を扱う MCP は他に無いこと、Zenn Book「IETM入門」を公開済みであることは早い公開の理由になる。「揃った」の条件には、サイトの BREX・データモジュールの説明を仕様書と照合済みであることを含める。**2026-10-24 時点**: s1000d-core は公開済み。hub は Private のため GitHub Pages を有効にできず（Free プラン）、`deploy.yml` は `workflow_dispatch` だけにしてある。hub を Public にするときに push トリガーを戻す。brex-mcp を npm に公開したら、サイトの `guide/getting-started.md` と `mcp/brex-mcp.md` にある「npm 未公開（開発中）」の note を 2 つとも消す |
| ~~U-02~~ | Issue 7 の利用条件の全文に、再配布や組み込みについての特別な許可があるか | **解決（2026-10-23）**: 無い。「Special usage rights」の対象は 8 区分の団体・企業・機関に限られる。D-03 に反映済み |
| U-03 | 自作サンプルデータを共有パッケージに切り出す時期 | 2 つ目の MCP がテストで使い始めた時点を目安にする |
| ~~U-04~~ | 共通データモデルのパッケージ名 | **解決（2026-10-24）**: `@shuji-bonji/experiential-manual-model`（GitHub は `shuji-bonji/experiential-manual-model`、ローカルは `s1000d-stack/lib/experiential-manual-model`）。`manual-model` だけでは IETM や S1000D 一般のマニュアルのモデルと受け取られるため、「体験型」を表す `experiential` を入れる。npm で `experiential-manual-model` / `experiential-manual` / `experience-manual-model` / `xp-manual-model` が空いていることを 2026-10-24 に確認した。文書の中では引き続き「manual-model」と略して書くことがある |
| ~~U-05~~ | 体験型マニュアルの製品名 | **解決（2026-11-14）**: Experiential Manual（作成ツールは Experiential Manual Editor、D-30）。以下は経過。一般の利用者向けの名前にする。試作の間は仮称 `manual-editor`（D-28）。D-29 で製品は別プロジェクトになったので、名前はそのプロジェクトで決め、決まったら player / editor / cli に同じ語を頭に付ける。IETM / IETP のプロジェクト名も別に決める |
| ~~U-10~~ | 簡易 Web マニュアル（段階 4 の参照実装）の技術の選定 | **解決（2026-10-28）**: SvelteKit ＋ PWA（D-28）。作成ツールの試作も同じ |
| ~~U-06~~ | Starlight の日本語検索の精度 | **解決（2026-10-24）**: 生成された Pagefind の索引を Node から検索して確認。単語（照合・券売機・適用性・識別・商標）は期待どおり。Pagefind は日本語を単語に分けて索引するため、「データモジュール」のような複合語をそのまま入れると同じつながりで現れたページ（1 件）だけが返り、「データ モジュール」と空けると 9 件になる。サイトの見出しに主要な複合語をそのまま書くことで補う |
| ~~U-07~~ | Issue 4.2 に対応する時期 | **解決（2026-11-28）**: 読む・検証する側はそのまま対象にし、作る側は版の指定（`issue`）だけを足す（D-41）。IMF は Issue 7 の対象として `read_icn_metadata` で読んでいて、Issue 4.2 の IMF も同じツールで読めた。Issue 4.2 に無い要素の扱いは別の Issue、Issue 4.0・4.1 は U-14。以下は経過。段階 2 で reader を作るときに判断する、としていた。2026-11-28 に配布物で実測した（[notes/issue-4.2-survey.md](./notes/issue-4.2-survey.md)） |
| ~~U-08~~ | XSD 検証の方式（段階 2）。XML の読み取りと XPath は D-12 で決定済み | **解決（2026-10-24）**: `libxml2-wasm` に確定（D-15）。根拠は [notes/u08-xsd-validation.md](./notes/u08-xsd-validation.md) の「U-08 の判断材料」と「U-08 の比較結果（2026-10-24）」 |
| ~~U-10~~ | s1000d-core の npm 公開の時期 | **解決（2026-10-24）**: brex-mcp の CI が `file:` 依存を解決できず落ちたため、core を先に `0.1.0` として npm に公開し、GitHub も Public にした。brex-mcp の依存は `^0.1.0`。hub と brex-mcp の公開（U-01）は従来どおり段階 1 が揃った時点で判断する |
| ~~U-09~~ | Skill のリポジトリ名の規則 | **解決（2026-10-28）**: `shuji-bonji/<名前>-skill`、plugin 名は `<名前>`（D-28） |
| U-11 | サイトの S1000D リファレンスに、既定 BREX と XSD の値のコードをまとめて載せてよいか（90 属性、`objectValue` 1,443 件） | D-03 の利用条件は、再配布と翻訳・翻案を認めていない。値のコード・ルール ID・章の番号は事実の記載だが、まとめて載せることが利用条件に触れないかは確かめていない。法律の専門家の領分で、設計では決められない。決まるまでは、自分の言葉の説明を書いた属性のページだけを公開する（[design/site-reference.md](./design/site-reference.md) の SR-3） |
| U-12 | このプロジェクトの主題を、「CSDB 製品への組み込み」（D-19。D-29 は ROADMAP の「目指すもの」でこれを主にすると書いた）のままにするか、「LLM が S1000D を正しく扱うための処理系」にして、組み込みはその使い道の 1 つにするか | D-19 の後、他社の CSDB 製品への組み込みを目的として挙げた記録は無い。2026-10-30 に「目的は技術マニュアル作成などで、そのついでに S1000D を LLM が正確に扱えるよう MCP を作っている」、2026-11-14 に「その後は IETM・IETP システムを作成する方向」と利用者が述べている。組み込んだ実例はまだ無い。決まれば、ROADMAP の「目指すもの」の順と、README・サイトの最初の説明を合わせる |
| U-13 | 段階 6 の OSS の CSDB を、s1000d-stack の部品（`lib/` や `app/`）にするか、別プロジェクトにするか（D-40） | D-29 では製品を別プロジェクトに分けた。CSDB は利用者が直接使う製品でもあり、IETM / IETP の製品の土台でもある。段階 5 が終わり、段階 6 の設計文書を書き始めるときに決める |
| ~~U-14~~ | Issue 4.0・4.1 にどこまで対応するか | **解決（2026-11-28）**: どちらも対象にする（D-42）。Issue 4.1 は #27、Issue 4.0 系は #28。以下は経過。2026-11-28 に配布物で実測した（[notes/issue-4.0-4.1-survey.md](./notes/issue-4.0-4.1-survey.md)）。Issue 4.1 は、版によらない 2 点（BOM で始まる XML、`content/refs` の題名）を直せば、読む側が Issue 4.2 と同じ水準になる。Issue 4.0 は、BREX のルールに識別子が無い（「`allowedObjectFlag` の型が 2 値なので、いまの照合の結果は使えない」と書いていたのは誤り。D-42 の訂正を参照）。作る側は、Issue 4.1 でプロセス DM、Issue 4.0 で PM・コメント・DML・プロセス・ACT が通らない。MRJ の供給企業に求められたのは Issue 4.0.1。対象に入れる版と、作る側まで対応するかを決める |

U-08 の判断材料と比較結果は、[notes/u08-xsd-validation.md](./notes/u08-xsd-validation.md) にあります。

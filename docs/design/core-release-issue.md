# 作業中の版の発行（core・writer-mcp）

s1000d-core と s1000d-writer-mcp に、作業中の版（`inWork` が `00` でないデータモジュール・パブリケーションモジュール）を発行済みの版にする操作を足すための設計です。

- 作成日: 2026-11-29（JST）
- 状態: **実装済み、公開済み**（2026-11-30）。s1000d-core 0.22.0、s1000d-writer-mcp 0.12.0、Skill `s1000d-publish` 0.5.0 として公開しました。結果は下の「実装の記録」にあります。RL-1〜RL-9 は、利用者が 2026-11-29 19:17 JST に提案どおりと決め、19:27 JST に RL-6 を「対象の Issue の既定 BREX に合わせて条件を変える」形に直すと決めました（DECISIONS の D-44）
- 対応する Issue: [#15](https://github.com/shuji-bonji/s1000d-stack/issues/15) の一覧の 1 件目（発行の操作）。この 1 件だけを扱う Issue は [#29](https://github.com/shuji-bonji/s1000d-stack/issues/29) です
- 前提の決定: D-19（決定論的に確かめられることは core が行う）、D-31（既にある DM は元の XML を保ったまま直す。値を補わない）、D-33（改版。発行の操作は R-6 で最初の版から外した）、D-35（更新の理由を足す入口）
- 前提の設計: [core-revision.md](./core-revision.md)（作業中の版を始める操作 `startRevision` と、変更の印を付ける指定）。版と `issueType` の決まり、変更の印の決まりは、その文書の「仕様書と既定 BREX で確かめたこと」にあります。この文書には、発行に関わる分だけを書きます

> [!WARNING]
> 仕様書の文章は写していません。決まりは自分の言葉で書き、章の番号を添えています。仕様書は、Issue 7 の PDF から取り出した文章で読みました。表（Chap 3.9.5.1 の Table 2・Table 3）は、取り出した文章の並びから読んでいて、PDF のページを画像にして確かめてはいません（Table 3 だけは、2026-11-17 に画像で確かめた記録が core-revision.md にあります）。

## 目的

`startRevision` で作業中の版（例: `005-01`）を始め、`editContent` で直した後、その版を発行済みの版（`006-00`）にする操作がありません。発行するには、XML の `issueInfo`・`issueDate`・`qualityAssurance` とファイル名を、利用者が手で書き換えることになります。Zenn Book「S1000D実践」の「データモジュールを改版する」の章も、発行の手前で終わっています。

```mermaid
flowchart TD
  START(["DM を書き始める"]) --> W0

  W0["000-NN<br>作業中の版<br>issueType = new"]
  R["NNN-00<br>発行済みの版<br>new / changed / revised / status"]
  W["NNN-01<br>作業中の版<br>changed / revised / status"]
  WD["NNN-01<br>作業中の版<br>issueType = deleted"]
  D["NNN+1-00<br>発行済みの版<br>issueType = deleted<br>（CSDB に残す）"]
  WR["NNN+1-01<br>作業中の版<br>rinstate-changed / -revised / -status"]

  W0 ==>|"発行<br>000-NN → 001-00"| R
  R -->|"作業中の版を始める<br>startRevision"| W
  W -->|"直す<br>editContent<br>addReasonForUpdate"| W
  W ==>|"発行<br>NNN-01 → NNN+1-00"| R

  R -.->|"削除として<br>作業中の版を始める"| WD
  WD -.->|"発行"| D
  D -.->|"復帰として<br>作業中の版を始める"| WR
  WR -.->|"直す"| WR
  WR -.->|"発行<br>NNN+2-00"| R
```

| 線 | 意味 |
|---|---|
| 細い実線 | いまある操作（`startRevision`・`editContent`・`addReasonForUpdate`） |
| 太い線 | この文書で足す操作（`releaseIssue`） |
| 点線 | まだ無い操作。削除と復帰は #15 の 8 件目で、この文書の範囲に入れない |

DM を作る・変える・削除する・復帰させる操作は、どれも「新しい版を発行する」形で表します。変更は上書きではなく、前の版のファイルを残したまま新しい版のファイルを足します。削除はファイルを取り除くことではなく、`issueType="deleted"` の版を足すことです（Chap 3.5 Para 2.3.3.4）。この流れは、Issue 4.0・4.1・4.2・7 で同じです（下の「7. Issue 4.0・4.1・4.2 との違い」）。`buildDataModule` は新しい DM を `001-00` で直接組み立てるので、図の `000-NN` を経ません。

> [!NOTE]
> 削除と復帰でも作業中の版（`NNN-01`）を経る、という点線の部分は解釈です。どの Issue の仕様書にも明記がありません。「削除は更新の特別な場合として扱う」（Chap 3.9.5.1）という記述から描きました。

ROADMAP の段階 6（OSS の CSDB）も、前提になる作業にこの操作を挙げています。

## 範囲

| 区分 | 内容 |
|---|---|
| 扱う | 作業中の版の XML から、発行済みの版の XML を作る操作（`inWork` を `00` にし、`issueNumber` を 1 つ上げ、`issueDate` を書く）。DM と PM |
| 扱う | 発行のときの `qualityAssurance` の書き方（RL-4）と、`startRevision` で `qualityAssurance` を `unverified` に戻す入力（RL-5） |
| 扱う | 発行する前に確かめる条件（変更の印と `issueType` の組、`reasonForUpdate` の有無。RL-6） |
| 扱わない | DML（DMRL・CSL）の更新。DML の書き出しは段階 5（[core-dml-writing.md](./core-dml-writing.md)）で、まだありません。発行した結果と DML のずれは、いまある `reconcile_dml` で確かめます |
| 扱わない | ほかの DM・PM が持つ参照（`dmRef`・`pmRef` の `issueInfo`）の書き換え（RL-9） |
| 扱わない | 削除と復帰の版（`issueType` が `deleted`・`rinstate-*`）。#15 の 8 件目で扱います。こうした作業中の版が渡されたときは断ります |
| 扱わない | ハイライト（更新の理由をまとめた前付けの DM）の生成、交換パッケージ（DDN）の作成 |
| 扱わない | 利用者・権限・承認の流れ。D-19 のとおり、処理系は持ちません。「誰が発行してよいか」は、呼ぶ側（CSDB 製品、または利用者）が決めます |

## 仕様書と既定 BREX で確かめたこと（2026-11-29 04:10 JST ごろ）

読んだのは、Issue 7 の仕様書の Chap 3.5 の全体、Chap 3.7 の Para 2〜2.3、Chap 3.9.5.1 の Para 2.1.1.3（`issueInfo`）・Para 2.1.2.1（`issueDate`）・`issueType` の説明と Table 2・Table 3・Para 2.2.13（`qualityAssurance`）、Chap 4.7 の全体、Chap 4.5 の Para 4.1.1.1.6・4.1.1.2、既定 BREX の `structureObjectRule` 274 個のうち `objectPath` か `objectUse` に `inWork`・`issueNumber`・`issueType`・`issueDate`・`qualityAssurance`・`unverified`・`firstVerification`・`reasonForUpdate`・`changeType` のどれかが出るルールです。XSD は `proced.xsd`（`xml_schema_flat`）を見ました。

### 1. 版の番号

| 項目 | 決まり | 出どころ |
|---|---|---|
| 発行と `issueNumber` | 発行のたびに、`issueNumber` を 1 つ上げる | Chap 3.5 Para 2.3.1 |
| 発行と `inWork` | 発行するときに `inWork` を `00` に戻し、`issueNumber` を上げる | Chap 3.9.5.1（Table 2 の後の段落） |
| 最初の発行 | `001`。作業中は `000-01` から始まり、発行で `001-00` になる | Chap 3.9.5.1 Para 2.1.1.3、Table 3 |
| 発行済みの版を直すとき | `001-00` → `001-01`（作業中）→ `002-00`（発行）。作業中の間、`issueNumber` は前の発行済みの版のまま | Chap 3.9.5.1 Para 2.1.1.3 の例、Table 3 |
| 桁数 | `issueNumber` は 3〜5 桁、`inWork` は 2 桁。`issueNumber` が 1000 未満なら 3 桁、1000〜9999 なら 4 桁で書く | `proced.xsd` の `issueNumberAttType`・`inWorkAttType`、BREX-S1-00274・00275（機械で判定する） |
| 発行日 | 発行のたびに、発行日が変わり、発行番号が上がる | Chap 4.7 Para 2.1 |
| PM | Chap 3.5 の決まりは、PM と SCORM のパッケージにも当てはまる | Chap 3.5 Para 1 の注記 |

### 2. `issueType`

| 項目 | 決まり | 出どころ |
|---|---|---|
| 最初の発行まで | `000-NN` と `001-00` は `new` | Chap 3.9.5.1、BREX-S1-00030 |
| `002` から | `new` にしてはならない。その版がどういう更新かを表す値にする | Chap 3.9.5.1（Table 2 の後の段落） |
| 発行済みで変更の印を持つ DM | `inWork` が `00` で、変更の印か `changeInline` を持つ DM は、`issueType` が `changed`・`status`・`rinstate-changed`・`rinstate-status` でなければ違反。**`issueType` の属性が無い DM も違反になる** | BREX-S1-00032 の `objectPath`（`not(dmStatus[@issueType=…])` の形） |
| `reasonForUpdate` が要る DM | `issueType` の属性があって値が `changed` 以外で、`issueNumber` が `000`・`001` でなく、`reasonForUpdate` が 1 つも無い DM は違反 | BREX-S1-00038 |

> [!IMPORTANT]
> **発行すると、新しく違反になる場合が 2 つあります。** 作業中の版では違反にならず、発行した版で違反になるものです。
>
> 1. `001-01` を `issueType="revised"`（または `status`）で始め、`reasonForUpdate` を足していない DM。`001` の間は BREX-S1-00038 の条件に当たらず、発行して `002-00` になると当たります。
> 2. 変更の印を持ち、`dmStatus` に `issueType` の属性が無い DM。作業中の版を見る BREX-S1-00036 は、属性が無いと条件に当たりません（`@issueType != "…"` の比較が成り立たないため）。発行して `inWork` が `00` になると、BREX-S1-00032 の条件に当たります。
>
> どちらも、発行の操作が発行後の版の番号で確かめれば、書く前に分かります（RL-6）。

### 3. 発行日（`issueDate`）

| 項目 | 決まり | 出どころ |
|---|---|---|
| 必須 | 新しく書いた版も、全体を改訂した版も、変更で更新した版も、版ごとに日付（`YYYY-MM-DD`）を割り当てる | Chap 3.9.5.1 Para 2.1.2.1 |
| 日付の意味 | プロジェクトが決める。例は、CSDB に入れた日、納品の締め日 | 同上、BRDP-S1-00049 |
| 形 | `year`（4 桁）・`month`（2 桁、12 以下）・`day`（2 桁、31 以下）の 3 つの属性 | `proced.xsd` |

### 4. 品質保証（`qualityAssurance`）

| 項目 | 決まり | 出どころ |
|---|---|---|
| 書ける形 | `unverified` か、`firstVerification`（その後に `secondVerification` を置ける）のどちらか。`secondVerification` だけは書けない | `proced.xsd` の `qualityAssuranceElemType`、Chap 3.9.5.1 Para 2.2.13.3 |
| `verificationType` | `tabtop`（机上）・`onobject`（実物）・`ttandoo`（両方）。`firstVerification`・`secondVerification` で必須 | Chap 3.9.5.1 Para 2.2.13.2・2.2.13.3 |
| 複数の `qualityAssurance` | 適用性ごとに分けて、複数書ける | Chap 3.9.5.1 Para 2.2.13 |
| `unverified` の意味 | 下書きの段階にあることを表す | Chap 3.7 Para 2.3 |
| **変更したとき** | DM を変更し、検証のやり直しが要るときは、`unverified` に戻す | Chap 3.7 Para 2.3 |
| 検証していない DM の交換 | 交換を認めるかは、プロジェクトが決める | BRDP-S1-00077、Chap 2.5.1 Para 2.7（業務規則の区分 7） |

> [!IMPORTANT]
> **`startRevision` は `qualityAssurance` を変えません。** core-revision.md は「作業中の版を始めるときの `qualityAssurance` の扱いは、Chap 3.5 に書かれていない」と記録しています。Chap 3.5 についてはそのとおりですが、Chap 3.7 の Para 2.3 に「変更して検証のやり直しが要るときは `unverified` に戻す」という決まりがありました。
>
> いまの動きでは、`firstVerification` を持つ `005-00` から始めた `005-01` は、本文を直した後も `firstVerification` のままです。そのまま発行すると、直した内容を検証していないのに、検証済みと書かれた `006-00` ができます。検証のやり直しが要るかどうかは変更の内容によるので、core は決められません。入力で受け取る案を RL-4・RL-5 に書きました。

### 5. 既定 BREX に無いもの

`issueDate` と `qualityAssurance`（`unverified`・`firstVerification`・`secondVerification` を含む）を `objectPath` で見るルールは、既定 BREX に 1 つもありません。発行日の値と、検証の状態が発行に足りているかは、既定 BREX への照合では確かめられません。

### 6. 読んだ範囲に書かれていなかったこと

| 項目 | 状態 |
|---|---|
| 発行済みの DM は検証済みでなければならないか | Chap 3.5・3.7（Para 2〜2.3）・3.9.5.1・4.7 に、その決まりは無かった。`unverified` のまま発行することを禁じる文も、既定 BREX のルールも無い |
| 発行した後、作業中の版（`005-01`）のファイルを CSDB に残すか | 書かれていない。発行済みの前の版（`005-00`）を残すことは、Chap 3.9.5.2.1.1 Para 2.1.1 にある |
| 発行した DM を指している、ほかの DM の `dmRef` の `issueInfo` を直すか | 読んでいない（Chap 3.9.5.2.1.2 を読む必要がある）。「確かめていないこと」に残す |

### 7. Issue 4.0・4.1・4.2 との違い（2026-11-29 19:25 JST ごろ）

各 Issue の仕様書の Chap 3.5、Chap 3.7 Para 2.3、Chap 3.9.5.1 の `issueType` の説明と Table 2、Chap 4.7、`proced.xsd`、既定 BREX を読みました。Issue 4.0 の XSD は 4.0.1 のパッチの写し、Issue 4.2 の XSD はデータ辞書に付いている写しです（同じ版に中身の違う写しがあり得る。#25）。

4 つの Issue で同じもの:

| 項目 | 内容 |
|---|---|
| `issueType` の値 | 8 つで同じ（XSD の `issueTypeAttType` の列挙が一致） |
| 次の版に取れる `issueType` | Table 2 の中身が同じ（Issue 4.0 は列の順だけが違う）。`deleted` の次は `rinstate-*` だけ |
| 発行 | `inWork` を `00` に戻し、発行番号を 1 つ上げる。`002` からは `new` にしない |
| 削除と復帰 | 削除は DM を CSDB に残して `deleted` の版にする。復帰は、発行のときに、削除のときの発行番号を 1 つ上げる |
| 検証 | 変更して検証のやり直しが要るときは `unverified` に戻す（Chap 3.7 Para 2.3） |
| `qualityAssurance` の形 | `unverified` か、`firstVerification`（その後に `secondVerification`）。Issue 4.x には `controlAuthorityRefs` の属性が無い |

Issue で違うもの:

| 項目 | 4.0 | 4.1 | 4.2 | 7 |
|---|---|---|---|---|
| `issueNumber` の桁数（XSD） | 3 桁 | 3 桁 | 3 桁 | 3〜5 桁 |
| 変更の印を持てる `issueType`（既定 BREX） | `changed`・`rinstate-changed` | 同左 | 同左 | これに `status`・`rinstate-status` が加わる |
| `001` の版の `reasonForUpdate`（既定 BREX） | `issueNumber` が `001` なら、作業中でも違反 | `001-00` だけ違反 | ルール無し | ルール無し |
| `002` 以降や `001-01` の `new`（既定 BREX） | ルール無し | ルール無し | ルール無し | 違反（BREX-S1-00030） |
| 発行済みで変更の印を持つ DM のルール | 無い | ある。ただし `objectPath` が属性名を `inwork`（小文字）と書いていて、条件に当たらない | 同左（BREX-S1-00032） | ある（`inWork`） |
| 版の番号と `issueType` の例の表 | Chap 4.7 の Table 2 | Chap 4.7 の Table 2 | Chap 3.9.5.1 の Table 3 | 同左 |
| 「発行」の説明（Chap 3.5 Para 2.9） | ある | ある | 無い | 無い |

Issue 4.0・4.1 の Chap 3.5 Para 2.9 は、発行を、協力会社や顧客に配って使ってよいと宣言する手続きとして説明し、その品質保証の進め方を Chap 3.7 に委ねています。Issue 4.2 で、この段落が無くなりました。

> [!IMPORTANT]
> 既定 BREX が機械で判定する条件は Issue ごとに違うので、発行の前に core が確かめる条件（RL-6）も、対象の Issue に合わせて変えます。core-revision.md の「残っている確認」にあった「仕様書の表と BREX-S1-00030 の食い違いが、ほかの版にもあるか」の答えは、「Issue 7 だけにある」です。

## Bike Samples の実測（2026-11-29 04:15 JST ごろ。XML を直接数えた）

| 測ったもの | 値 |
|---|---|
| DMC・PMC の XML | 110 件（DMC 106、PMC 4） |
| `inWork` が `00` でないファイル | 0 件（core-structural-edit.md の実測） |
| `qualityAssurance` の中身 | `firstVerification` だけが 105 件、`unverified` が 5 件。`secondVerification` を持つものは 0 件 |
| `qualityAssurance` を 2 つ以上持つファイル | 0 件 |
| `issueDate` が無いファイル | 0 件 |
| `issueInfo` を持つ `dmRef` | 440 個（11 件のファイルにある。うち 1 個は `brexDmRef` の中） |
| DML | 1 件（CSL）。108 行のすべてが `issueInfo` を持つ。`issueType` を持つ行は 0 |

配布物のサンプルにも、`unverified` のまま発行済み（`inWork` が `00`）の DM が 5 件あります。作業中の版が 1 件も無いので、発行の操作のテストは、`startRevision` で自分で作った作業中の版を発行し、XSD と既定 BREX で確かめる形になります。

## いまの core と writer-mcp の状態（s1000d-core 0.21.0、s1000d-writer-mcp 0.11.0）

| 項目 | 状態 |
|---|---|
| `startRevision` | `inWork` を `01` にし、`issueType` を入力の値にする。`issueDate`・`qualityAssurance` は変えない。`inWork` が `00` でない文書は `already-in-work` で断る |
| `editContent`・`addReasonForUpdate` | 作業中の版を直す。`inWork` は上げない（D-33 の R-7） |
| `buildDataModule` | 新しい DM を `001-00`（発行済みの形）で組み立てる。同じ DMC が CSDB にあれば、`issuePolicy` の既定（`increment-issue`）で `NNN+1-00` にする。`issueDate` は、入力が無ければ実行した日を書き、`notes` で知らせる。`qualityAssurance` は `unverified` にする |
| `applySegments` | `issueInfo` を渡したときだけ、`issueNumber`・`inWork` を書き換える。`issueDate` は変えない |
| 索引（`CsdbIndex`） | 同じ DMC・PMC の版が複数あるとき、`issueNumber`・`inWork` の大きいものを先に返す。`005-00`・`005-01`・`006-00` があれば `006-00` を選ぶ |
| 参照の解決（`resolveReferences`） | `issueInfo` を持つ参照で、見つかった版が違えば `issueMismatch: true` を返す |
| `WritableCsdbSource` | `writeText`・`writeBytes` だけがある。ファイルを取り除く操作は無い |
| writer-mcp の `start_revision` | 応答の `_notes` に「発行はこのサーバーでは行わない」と書いている。PM のファイル名は、`path` の名前の `_NNN-00` を `_NNN-01` に書き換えて作る |

## 提案する操作

### core: `releaseIssue`（名前は RL-1）

`startRevision` と同じ作りにします。XML の文字列を受け取り、属性を書き換える範囲だけを書き換えた文字列を返します。ファイルは書きません。

| 項目 | 案 |
|---|---|
| 入力 | DM・PM の XML、`issueDate`（`YYYY-MM-DD`。RL-2）、`qualityAssurance`（RL-4）、`issueType`（要るときだけ。RL-3） |
| `issueInfo` | `issueNumber` を 1 つ上げ、`inWork` を `00` にする。桁数は、999 までは 3 桁、1000 からは 4 桁、10000 からは 5 桁。4 桁以上を書けるのは Issue 7 だけ |
| `issueDate` | 入力の日付で、`year`・`month`・`day` の 3 つの属性を書き換える |
| `issueType` | 変えない。例外は、いまの値が `new` で、発行後の `issueNumber` が `002` 以降になるとき（`startRevision` で `new` を選んだ `001-NN`）。このときは入力の `issueType`（`changed`・`revised`・`status`）に書き換える |
| `qualityAssurance` | 入力のとおりにする（RL-4）。`keep` なら変えない |
| 変更の印と `reasonForUpdate` | 変えない。発行済みの版は、その版で示した変更の印を持ったまま残す（Chap 3.9.5.2.1.1 Para 2.1.1）。次の `startRevision` が取り除く |
| 結果 | `released`、`xml`、`refusals[]`、`previous`（作業中の版の `issueInfo` と `issueType`）、`issueInfo`、`issueType`、`issueDate`、`qualityAssurance`（書かれている形）、`fileName`（DM のときだけ。`startRevision` と同じ）、`notes` |
| 文字列の保ち方 | 層 1・層 2 と同じ。書き換える属性と要素の範囲だけを書き換え、DOM で同じ操作をした結果と照らす |

断る場合の案です（`refusals[].reason`）。

| `reason` | 条件 |
|---|---|
| `xml-not-well-formed`・`ranges-unavailable`・`no-issue-info`・`internal-mismatch` | `startRevision` と同じ |
| `not-in-work` | `inWork` が `00`（既に発行済みの版） |
| `unsupported-issue-type` | `issueType` が `deleted`・`rinstate-changed`・`rinstate-revised`・`rinstate-status`（削除と復帰は扱わない） |
| `issue-date-input-error` | `issueDate` が無い、または実在する日付の `YYYY-MM-DD` でない |
| `issue-type-input-error` | `issueType` が要るのに無い、要らないのに渡された、受け付けられない値である。`000-NN` で `issueType` が `new` 以外のときも、これで断る |
| `quality-assurance-input-error` | `qualityAssurance` が無い、または受け付けられない形である |
| `multiple-quality-assurance` | `qualityAssurance` が 2 つ以上あり、入力が `keep` でない（どれを書き換えるかを決められない） |
| `issue-number-overflow` | 発行後の `issueNumber` が、対象の Issue の XSD に書けない（Issue 4.0〜4.2 は `999` の次、Issue 7 は `99999` の次） |
| `change-marks-need-issue-type` | 変更の印か `changeInline` があり、`issueType` が、対象の Issue で変更の印を持てる値でない（属性が無い場合を含む）。持てる値は、Issue 7 では `changed`・`status`・`rinstate-changed`・`rinstate-status`、Issue 4.0〜4.2 では `changed`・`rinstate-changed`。発行済みで変更の印を持つ DM のルール（Issue 7 の BREX-S1-00032）に当たる結果を作らない（RL-6） |
| `reason-for-update-missing` | 発行後の `issueNumber` が `002` 以降で、`issueType` の属性があって値が `changed` 以外で、`reasonForUpdate` が 1 つも無い。BREX-S1-00038 に当たる結果を作らない（RL-6。この条件は 4 つの Issue で同じ） |

`notes` で知らせるものの案です。断りません。

| 条件 | 知らせる内容 |
|---|---|
| 発行後の `qualityAssurance` が `unverified` | 検証していない DM として発行したこと。交換を認めるかはプロジェクトが決めること（BRDP-S1-00077） |
| `qualityAssurance` に `keep` を渡した | 書かれている形（`firstVerification` の `verificationType` など）と、Chap 3.7 Para 2.3 の決まり |
| `issueType` の属性が無い | 属性を足していないこと |
| `issueType` が `changed` で、変更の印が 1 つも無い | `changed` は変更の印で示す版であること（Chap 3.9.5.1） |
| いつも | DML とほかの DM・PM の参照は変えていないこと |

### writer-mcp: `release_issue`（10 個目のツール）

| 項目 | 案 |
|---|---|
| 流れ | 検証 → core の `releaseIssue` → 検証し直す。`start_revision` と同じ |
| 入力 | `path` か `xml`、`issueDate`、`qualityAssurance`、`issueType`（要るときだけ）、`write` |
| `write: true` | 新しい版のファイル名で書く（`path` を渡したときは同じフォルダー、`xml` を渡したときは CSDB の書き込み先）。同じ名前があれば `write-conflict`。作業中の版のファイルは変えない（RL-8） |
| 書かない結果 | XSD のエラーが 1 つでもある結果（RL-7）。core が断った結果 |
| PM のファイル名 | `path` の名前の版の部分（例: `_005-01`）を、発行後の版（`_006-00`）に書き換えて作る（`start_revision` と同じやり方） |
| 応答 | core の結果、検証の状態（`VerificationStatus`）、書いたファイル。`_notes` に、続けて `check_references`（古い版を指す参照）と `reconcile_dml`（DML とのずれ）で確かめることを書く |
| `start_revision` の `_notes` | 「発行はこのサーバーでは行わない」の文を、`release_issue` の案内に直す |

### Skill `s1000d-publish`

`references/edit.md` に、発行の段階を足します。Skill は、発行日・検証の状態・`issueType` のどれも決めず、利用者に聞きます。

| 段階 | 行うこと |
|---|---|
| 発行の前 | `verify_data_module` で作業中の版を確かめ、結果を利用者に見せる。発行するかを聞く |
| 聞くこと | 発行日（プロジェクトの決まりを聞く。決まりが無ければ、今日の日付を候補として示す）、検証の状態（検証していない／1 回目の検証の方法／2 回目の検証の方法／書かれているまま）、`issueType`（`new` のまま始めた `001-NN` のときだけ） |
| 発行 | `release_issue` を呼ぶ。書いた後は、新しいファイルを reader で読み直す |
| 発行の後 | `check_references` と `reconcile_dml` を呼び、古い版を指す参照と DML とのずれを利用者に伝える。直すかどうかは利用者が決める |

## 決めたこと（2026-11-29、利用者の決定。DECISIONS の D-44）

RL-1〜RL-9 のすべてを、「決定」の列のとおりに決めました（19:17 JST。RL-6 を除いて提案のまま）。RL-6 は、Issue 4.0・4.1・4.2 の既定 BREX を確かめた結果を受けて、19:27 JST に「対象の Issue の既定 BREX に合わせて条件を変える」形に直しました。

| # | 項目 | 選択肢 | 決定 |
|---|---|---|---|
| RL-1 | 関数とツールの名前 | A: `releaseIssue`・`release_issue`／B: `releaseRevision`・`release_revision`（`start_revision` と対にする）／C: `publishIssue`・`publish_issue` | A。最初の発行（`000-NN` → `001-00`）は改版ではないので、B の名前に合わない。仕様書の語は release と issue。C の publish は、Skill `s1000d-publish` と npm の公開の両方と紛れる |
| RL-2 | `issueDate` の入力 | A: 必須にする／B: 省略したら実行した日を書き、`notes` で知らせる（`buildDataModule` と同じ）／C: 変えない | A。発行日の意味はプロジェクトが決める（BRDP-S1-00049）。既にある DM を直す経路では、値を補わない（D-31）。C は Chap 4.7 Para 2.1 に合わない |
| RL-3 | `issueType` の入力 | A: 要るときだけ受け取る（`new` のまま始めた `001-NN`）。ほかのときに渡されたら断る／B: いつでも受け取り、渡されたら書き換える／C: いつも必須にする | A。`issueType` は `startRevision` で決めた値で、発行のときに変える理由が無い。B は、変更の印を付けた後に `revised` へ変えるような、印と合わない組を作れる |
| RL-4 | 発行のときの `qualityAssurance` | A: 必須の入力にし、`unverified`／`firstVerification`（`verificationType` を添える）／`firstVerification` と `secondVerification`／`keep`（書かれているまま）のどれかを選んでもらう／B: 変えず、書かれている形を `notes` で知らせる／C: `unverified` なら断る | A。検証したという事実は、core が作らず、呼ぶ側が言ったことだけを書く。`keep` を値として選ばせるのは、「変えない」を黙って既定にしないため。C は、仕様書にも既定 BREX にも根拠が無い（Bike Samples にも `unverified` の発行済みの DM が 5 件ある） |
| RL-5 | `startRevision` と `qualityAssurance` | A: `startRevision` に、省略できる入力 `qualityAssurance: "unverified"` を足す。省略時はいまと同じ（変えない）で、`notes` に Chap 3.7 Para 2.3 の決まりを書く／B: `startRevision` がいつも `unverified` に戻す／C: 何も足さず、発行のときの RL-4 だけで扱う | A。検証のやり直しが要るかは、変更の内容による（`status` の版や編集上の変更では、要らないことがある）。B は、いまの動きを変える。C だと、作業中の版が「検証済み」と書かれたまま CSDB に置かれる |
| RL-6 | 発行する前に core が確かめる条件 | A: 確かめない。writer-mcp の検証の結果に任せる／B: 「変更の印と `issueType` の組」と「`reasonForUpdate` の有無」の 2 つを、発行後の番号で確かめて断る | B。ただし、条件は対象の Issue の既定 BREX に合わせて変える（変更の印を持てる `issueType` は、Issue 7 と Issue 4.0〜4.2 で違う。上の「7. Issue 4.0・4.1・4.2 との違い」）。対象の Issue は、ほかの処理と同じに `schemaLocation` から読み分ける。上の「発行すると、新しく違反になる場合」の 2 つに当たる。`editContent` の `issue-type-not-markable` と同じ考え方で、既定 BREX に当たる結果を core が作らない。CSDB 製品が core を直接呼ぶときも、同じ結果になる |
| RL-7 | writer-mcp が書き込まない条件 | A: いまのツールと同じ（XSD のエラーが増えた結果は書かない）／B: 発行では、XSD のエラーが 1 つでもある結果は書かない。BREX の違反は止めずに応答で返す／C: BREX の違反が 1 つでもあれば書かない | B。発行済みの版は、ほかの人が使う版になる。BREX の違反は、プロジェクトが受け入れているものがあり得るので（Bike Samples は 10 件の DM に 18 個）、止めずに見せる |
| RL-8 | 発行した後の、作業中の版のファイル | A: 残す／B: 取り除く（`WritableCsdbSource` に取り除く操作を足す） | A。索引はいちばん新しい版を選ぶので、残っていても読み取りは変わらない。フォルダーと Git の CSDB では、利用者が取り除いてコミットできる。取り除く操作は、#15 の 8 件目（DM の削除）や段階 6 と一緒に決める |
| RL-9 | ほかの DM・PM・DML が持つ、古い版への参照 | A: 変えず、`_notes` で `check_references` と `reconcile_dml` を案内する／B: 変えず、応答に「古い版を指している参照」の一覧を付ける／C: 書き換える | A。ほかの DM を書き換えると、その DM の改版になる。一覧は `check_references` が既に返す。DML は段階 5 で、発行済みの CSDB から CSL を作り直せるようにする |

## 実装の記録（2026-11-29 19:50 JST ごろ）

「決めたこと」の RL-1〜RL-9 のとおりに実装しました。どのリポジトリも、版は上げず、CHANGELOG の「未リリース」に書いてあります。

| 対象 | 入ったもの |
|---|---|
| s1000d-core | `releaseIssue`（`src/revision/release.ts`）。`startRevision` の `options.qualityAssurance` と、結果の `qualityAssurance[]`。`qualityAssurance` の読み書き（`src/revision/quality-assurance.ts`） |
| s1000d-writer-mcp | `release_issue`（10 個目のツール）。`start_revision` の `qualityAssurance`。`start_revision` の説明文と `_notes` の案内 |
| Skill `s1000d-publish` | `references/edit.md` の E8（発行）と、E1a の「検証のやり直しが要るか」の問い。SKILL.md の案内 |

設計と違う点、設計に無かった点:

| 項目 | 内容 |
|---|---|
| 断る場合 | `no-issue-date`（`issueDate` の要素が無い）と `no-quality-assurance`（書き換える指定だが `qualityAssurance` が無い）を足した |
| `reason-for-update-missing` の対象 | DM（文書要素が `dmodule`）だけ。BREX-S1-00038 の `objectPath` が `//dmodule` で、PM には当たらないため |
| `startRevision` の断る場合 | `quality-assurance-input-error`・`no-quality-assurance`・`multiple-quality-assurance` を足した |
| 結果の `specIssue` | 条件を選ぶのに使った S1000D の版を返す。Issue 5.0・6 と、版を読めない文書では、Issue 7 の条件を使い、`notes` で知らせる（確かめたのは Issue 4.0・4.1・4.2・7 だけ） |
| `qualityAssurance` の文字列 | 書かれている形が渡された形と同じなら、文字列を変えない。書き換えるときは、`<qualityAssurance>` の中身を 1 行で書く（元の字下げは残らない） |
| writer-mcp の `qualityAssurance` の入力 | 文字列（`unverified`・`keep`）か、`{ first, second? }` のオブジェクト。入力スキーマは `anyOf` で書いた |
| writer-mcp の `allowInvalid` | `release_issue` は受け取らない（RL-7） |

テストと確認の結果（クラウドから接続した Linux の VM で実行。Mac では実行していない）:

| 種類 | 結果 |
|---|---|
| core の vitest（配布物なし） | 411 件が通った。足したテストは 23 件（`src/revision/release.test.ts`） |
| core の vitest（`S1000D_SPEC_TESTS=1`、Issue 7 の配布物） | 463 件が通った（スキップ 9 件）。足したテストは 2 件（`src/revision/release.spec.test.ts`） |
| Bike Samples（Issue 7。DMC 106・PMC 4） | 作業中の版を始められる 107 件を、すべて発行できた。DMC 103 件は、`changed`・`status`・`revised` の 3 通りと、`keep`・検証済みの 2 通りを順に回して発行し、XSD のエラーも、BREX-S1-00030・00032・00033・00036・00038 の違反も、元の版より増えなかった |
| Issue 4.0・4.1・4.2 の Bike data set（テストには固定していない。その場で数えた） | `changed` で始めた版は、始められたもの（4.0 は 190 件、4.1 は 91 件、4.2 は 96 件）をすべて発行できた。`status` で始めた DM は、理由を足していないので `reason-for-update-missing` で断られた。`specIssue` は `4.0`（1 件は `4.0.1`）・`4.1`・`4.2` と読めた。XSD と既定 BREX での検証は、していない |
| core の `tsc`・`eslint`・`prettier --check` | 通った |
| writer-mcp の vitest | 81 件が通った（スキップ 2 件）。足したテストは 2 件。core は、手元でビルドした `dist` に差し替えて動かした |
| writer-mcp の `tsc`・`eslint` | 通った |

確かめていないこと:

| 項目 | 内容 |
|---|---|
| Desktop 経由 | **確かめた（2026-11-29〜30）。** 評価フォルダーの `work/RELEASE-1/csdb` で、`s1000d-writer-dev` と plugin 版（0.12.0）の `release_issue` を、チャットから Desktop のサーバー経由で呼んだ。`qualityAssurance` のオブジェクト（`{ first }`、`{ first, second }`）は、そのまま届いた。`001-00`・`001-01`・`002-00` が並んだ CSDB で、reader と `check_references` は `002-00` を選んだ。Desktop のチャット画面からの呼び出しは、試していない |
| Skill の手順 | E8 の手順どおりに LLM が動くかは、試していない |
| Mac でのテスト | 配布物なしの `npm test` は、利用者が Mac で実行した（core 411 件、writer-mcp 81 件）。`S1000D_SPEC_TESTS=1` のテストは、Mac では実行していない |
| サイトと README | **直した（2026-11-30）。** サイトの `mcp/writer-mcp`・`skill/s1000d-publish`・`lib/s1000d-core`（日英）、Stack リファレンス（ツールは 28 個）、ROADMAP、core-revision.md。英語の訳は採点していない |

## 作業の順（案）

| 順 | 作業 | 置き場所 |
|---|---|---|
| 1 | ~~RL-1〜RL-9 を決め、DECISIONS に書く。この 1 件の Issue を作る~~ 済み（2026-11-29。D-44、#29） | docs/ |
| 2 | （済み）`releaseIssue` と型、自作の DM のテスト（`000-NN` → `001-00`、`001-NN` → `002-00`、`new` のまま始めた版、断る場合） | lib/s1000d-core の `src/revision/` |
| 3 | （済み）`startRevision` の `qualityAssurance` の入力（RL-5） | 同上 |
| 4 | （済み）配布物を使うテスト。Bike Samples の 107 件を `startRevision` → `releaseIssue` の順に通し、XSD のエラーと BREX-S1-00030・00032・00033・00036・00038 の違反が元の版より増えないことを確かめる | 同上（`S1000D_SPEC_TESTS=1`） |
| 5 | （済み）`release_issue`、`start_revision` の入力と `_notes`、テスト | mcp/s1000d-writer-mcp |
| 6 | （済み）Skill `s1000d-publish` の `references/edit.md` | skill/s1000d-publish-skill |
| 7 | 券売機の例で、Desktop 経由の確認（`start_revision` → `edit_data_module` → `release_issue` → reader で読み直す → `check_references`・`reconcile_dml`） | examples/s1000d-examples、評価フォルダー |
| 8 | サイト（Stack リファレンスのツールのページ、日英）、ROADMAP、core-revision.md の「Chap 3.5 に書かれていない」の記述に Chap 3.7 を足す。Zenn Book の改版の章に発行を足すかは、利用者が決める | site/、docs/ |
| 9 | 公開（core、writer-mcp、Skill、plugin） | 利用者 |

## 確かめていないこと

| 項目 | 内容 |
|---|---|
| `dmRef` の `issueInfo` の決まり | 参照に版を書くかどうか、書いた版が古くなったときの扱い（Chap 3.9.5.2.1.2）を読んでいない。RL-9 の A は、読まなくても成り立つ案（変えない）だが、`_notes` に書く文は読んでから決める |
| 削除と復帰の作業中の版 | 削除・復帰でも作業中の版を経るかは、4 つの Issue のどれにも明記が無い。この文書の範囲の外だが、「目的」の図の点線はこの解釈で描いている |
| Issue 4.x の配布物での動き | 決まりは仕様書・XSD・既定 BREX で読んだ（上の 7）。Issue 4.x の Bike data set を `startRevision` → `releaseIssue` に通すのは、実装のとき |
| Chap 3.7 の残り | Para 2.4（レビューの流れの例）から後ろは読んでいない |
| 同じ DMC の版が 3 つある CSDB | `005-00`・`005-01`・`006-00` が並んだ CSDB で、`verify_csdb`・`list_data_modules`・`reconcile_dml` がどう返すかを確かめていない。索引が新しい版を先に返すことは、コードで読んだだけ |
| 4 桁の `issueNumber` | `formatDmcFileName` は `issueNumber` をそのまま名前に入れるので、4 桁でも名前は作れる見込み。確かめていない |
| PM | `startRevision` は Bike Samples の PMC 4 件で動いた。発行の操作を PM で試すのは実装のとき。BREX-S1-00013（PM の変更の印）は読んだが、PM の `reasonForUpdate` の読み取りは無いまま（core-revision.md の「決めていないこと」） |

## 分かったこと（この設計の範囲の外）

| 項目 | 内容 |
|---|---|
| 索引の版の並べ方 | `csdb-index.ts` の `issueKey` は、`issueNumber` と `inWork` をつないだ文字列を比べている。3 桁どうしなら数の順と同じになるが、`999` と `1000` では文字列の順が逆になり、`999` の方を新しい版として選ぶ。`issueNumber` が 1000 を超える CSDB でだけ起きる。直すなら別の Issue にする |
| Issue 4.x と、変更の印を持つ `status` の版 | 公開済みの `editContent` の `marking` は、`issueType` が `status`・`rinstate-status` の版にも印を付ける（Issue 7 の BREX-S1-00036 に合わせた）。Issue 4.0〜4.2 の既定 BREX では、変更の印を持つ `status` の版は違反になる。`issue-type-not-markable` の条件も、Issue に合わせて変える必要がある。発行の操作より前に起きるので、別の Issue にする |
| Issue 4.0 と `001-01` の `reasonForUpdate` | Issue 4.0 の既定 BREX は、`issueNumber` が `001` の DM に `reasonForUpdate` があると、作業中でも違反にする。`001-00` から始めた `001-01` に `marking` で印を付けると `reasonForUpdate` が足されるので、この条件に当たる。Issue 4.1 では `001-00` だけが対象になり、Issue 4.2 からはルールが無い。いまの `start_revision`・`edit_data_module` で起きる。別の Issue にする |
| `buildDataModule` と発行 | `buildDataModule` は、同じ DMC があると `NNN+1-00` を直接作る。作業中の版を経ないので、この文書の操作とは別の経路になる。どちらを使うかの案内は、Skill の手順に書く |

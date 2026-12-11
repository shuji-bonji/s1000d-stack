---
title: s1000d-verify-mcp
description: The configuration and tools of the MCP server that validates against XSD, checks against BREX, resolves references, and returns the results as a single verification status.
---

`s1000d-verify-mcp` is an MCP server that validates a data module against the XML schema (XSD), checks it against the BREX (Business Rules Exchange) chain, confirms that its references (`dmRef`, `pmRef`, ICN, `internalRef` and `applicRefId`) can be resolved, and returns the results as a single **verification status** (`verification`). It also suggests fixes (`suggest_fixes`), returning candidate corrections for each finding, and reconciles a data management list or a data dispatch note with the CSDB (`reconcile_dml`), for a total of 7 tools. The verification status has the same shape as the one `s1000d-reader-mcp` embeds in its content responses; both are built by the same function in the shared library `s1000d-core`.

[GitHub](https://github.com/shuji-bonji/s1000d-verify-mcp) / [npm](https://www.npmjs.com/package/@shuji-bonji/s1000d-verify-mcp)

## What it does

| Tool | Description |
| --- | --- |
| [`verify_data_module`](/s1000d-stack/reference/stack/verify/verify-data-module/) | Verifies one data module in the order well-formedness → XSD → BREX chain → references, and returns `verification` together with the details of each step (line numbers of XSD violations, locations of BREX violations, unresolved references and their reasons). Steps can be skipped with `skip` |
| [`validate_schema`](/s1000d-stack/reference/stack/verify/validate-schema/) | Runs XSD validation only. The XSD to use is chosen by the file name in `xsi:noNamespaceSchemaLocation` and looked up in `xml_schema_flat/` under `S1000D_SPEC_DIR`. The issue is read from `Issue number:` at the top of `brex.xsd` |
| [`check_references`](/s1000d-stack/reference/stack/verify/check-references/) | Collects references of 5 kinds and returns whether each target exists, with a reason (`not-found` / `no-entity-declaration` / `file-not-found` / `no-such-id` / `no-csdb`). A `dmRef` to a chapter of the specification (model identification code `S1000D`) is not a broken reference, so it is reported separately |
| [`verify_csdb`](/s1000d-stack/reference/stack/verify/verify-csdb/) | Verifies the CSDB objects in a folder (DMC and PMC by default) in one run, and returns the verification status of each object and a count summary. Read the results in parts with `offset` and `limit`, and write the details to JSON with `reportPath` |
| [`suggest_fixes`](/s1000d-stack/reference/stack/verify/suggest-fixes/) | Runs the same verification as `verify_data_module` and returns candidate corrections for each finding. The server decides the candidates and adds where they come from and how certain they are (`exact` / `several` / `none`). If `product` is given, applicability that cannot be decided because the product lacks a value also gets candidate values. It does not apply any correction to the document |
| [`reconcile_dml`](/s1000d-stack/reference/stack/verify/reconcile-dml/) | Reconciles a data management list (DML) or a data dispatch note (DDN) with the CSDB and returns, per entry, `found` / `issue-mismatch` (the object exists but not the listed issue) / `not-found` / `not-checked`, plus the DMs and PMs that are in the CSDB but not listed in the DML (`notListed`; each row carries the issue of the file as `issueInfo`). Omit both `path` and `xml` to reconcile every DML and DDN in the CSDB. Values such as `dmlType` are not interpreted |
| [`list_schemas`](/s1000d-stack/reference/stack/verify/list-schemas/) | Returns the list of `xml_schema_flat/` folders found under `S1000D_SPEC_DIR` (issue, number of XSDs, schema names). Use it to find the cause of `schema-not-found` |

## Reading the verification status

```mermaid
flowchart LR
  IN["Data module"] --> W["Well-formedness"] --> X["XSD<br/>valid / invalid /<br/>schema-not-found / not-run"]
  X --> B["BREX chain<br/>passed / violations /<br/>incomplete / not-run"]
  B --> R["References<br/>resolved / unresolved / not-run"]
  R --> V["verification"]
```

| Field | Value | Meaning |
| --- | --- | --- |
| `schema.state` | `valid` | The XSD was found, validation ran, and there are 0 violations |
| | `invalid` | There are violations. `errorCount` and the libxml2 messages with line numbers |
| | `schema-not-found` | The XSD of the document's issue was not found, and validation did not run. `reason` says why (`S1000D_SPEC_DIR` not set, no `xml_schema_flat/`, only the XSD of another issue is present, and so on). When the issue differs, `missingIssue` names the missing issue |
| | `not-run` | Skipped with `skip`, or the document is not well-formed |
| `brex.state` | `passed` | 0 violations in every layer, 0 rules that could not be evaluated, 0 unresolved BREX |
| | `violations` | There are violations |
| | `incomplete` | 0 violations, but a BREX in the middle of the chain is missing, some rules cannot be evaluated, or the default BREX of another issue was not checked (`brex.missingIssue`). Part of the document has not been checked |
| `references.state` | `resolved` / `unresolved` | Whether the number of unresolved references is 0 or 1 or more. A `dmRef` to the specification (model identification code `S1000D`) is not counted; their number is returned in `references.specificationReferences` |

:::caution[`schema-not-found` is not `valid`]
When the XSD is not found, validation simply did not run; it does not mean the document is correct. Use `list_schemas` to confirm how the distribution is laid out. In a document that violates the XSD, elements may not be where the specification puts them, so BREX violations can be reported wrongly or hidden. When `schema.state` is `invalid`, treat the BREX results as indicative only (the response says so in `_notes` as well).
:::

### A document is not validated against the XSD of another issue

Only the XSD of the same issue as the document (`S1000D_<issue>` in `xsi:noNamespaceSchemaLocation`) is used. When the document follows Issue 4.0 and only the Issue 7 distribution is present, validation is not run: the result is `schema-not-found`, and `schema.missingIssue` names the missing issue. Passing the Issue 7 XSD does not show that an Issue 4.0 document follows Issue 4.0.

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

Add the distribution of the issue in `missingIssue.needed` to validate the document. The same steps are written in `_notes` of the response.

1. Get the distribution of that issue from [S1000D Downloads](https://users.s1000d.org/) (linked from [s1000d.org](https://s1000d.org/)).
2. Extract its "XML Schema Package" zip into a folder under `S1000D_SPEC_DIR`. Several issues can sit side by side. The issue is read from `brex.xsd`, not from folder names.
3. Call `list_schemas` and check that the issue is listed.
4. Verify again.

`verify_csdb` returns the number of documents per missing issue in `missingSchemaIssues` (for example `[{ "needed": "4.0", "objects": 12 }]`) and in `totals.schemaIssueMismatch`.

:::note[When the issues cannot be compared]
When the issue of the document or of the XSD cannot be read, the two cannot be compared. The only XSD present is then used, and `schema.issueNotCompared` (`document` / `schema` / `both`) is set. Whether that XSD is the one for the document's issue has not been checked.
:::

### A patch is a different issue from the issue it patches

Some patches in the S1000D distributions replace the XSDs. The XSDs of a patch carry a different issue in their URL.

| Declared by the document | Issue that is read | XSD that is used |
| --- | --- | --- |
| `S1000D_4-0` | `4.0` | The XML Schema Package of Issue 4.0 |
| `S1000D_4-0-1`, `S1000D_4-0-2` | `4.0.1`, `4.0.2` | The patch of that name, in the "Patches" of the Issue 4.0 distribution |
| `S1000D_4-1` | `4.1` | The XML Schema Package of Issue 4.1 |
| `S1000D_4-1-A` | `4.1.A` | Patch 4.1.A, in the "Patches" of the Issue 4.1 distribution |

- `4.1` and `4.1.A` are different issues. A document that declares `S1000D_4-1` is not validated against the XSDs of Patch 4.1.A, and the other way round. When only one of the two sets is present, a document of the other issue gets `schema-not-found` (`missingIssue`).
- A patch is written with a third number up to Issue 4.0 (`4.0.1`) and with a letter from Issue 4.1 (`4.1.A`). Issues with a letter are told apart from 0.14.0; before that, `S1000D_4-1-A` was read as `4.1`.
- In the distributions, Patch 4.1.A is the only one whose URL carries a letter. Patches 4.1.B, C and E contain no XSD, and their default BREX data modules also declare `S1000D_4-1-A`. The patches of Issue 4.2, 5.0 and 6 keep the URL of the issue they patch.
- When `"4.1.A"` is passed as the argument `issue`, the document is validated against the XSDs of Patch 4.1.A even if it declares another issue. The result then says nothing about the issue the document itself declares.

### Only the default BREX of the document's issue is checked

The default BREX is the data module that holds the rules of one issue of the specification, and its DMC differs from issue to issue (the system difference code: `S1000D-J-04-10-0301-00A-022A-D` for Issue 7, `S1000D-F-…` for Issue 4.2). Passing the default BREX of another issue does not show that a document follows the rules of its own issue. From 0.15.0 the server therefore works as follows.

| Case | Result in `brex` |
| --- | --- |
| The document, or a BREX in its chain, names the default BREX of another issue in `brexDmRef` | That default BREX is not checked. `state` is `incomplete` (`violations` when another layer has violations), and `missingIssue` and `mismatchedDefaultBrex` are set |
| The chain ends without reaching a default BREX (for example, in a project BREX that refers to itself) | The layers in the chain are checked. `state` stays `passed`, and `defaultBrexReached` is `false` |
| The chain ends in the default BREX of the document's issue | Checked as before. `defaultBrexReached` is `true` |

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

- `missingIssue.needed` is the issue of the document, and `found` is the issue of the default BREX the chain leads to. In both cases `_notes` says the same in a sentence.
- Issues are compared without their patch. A document that declares `S1000D_4-1` and a default BREX that declares `S1000D_4-1-A` are the same issue and are checked. The Issue 4.0 distribution has no default BREX that declares `S1000D_4-0`, and the latest default BREX of Issue 4.1 declares `S1000D_4-1-A`. XSDs are compared down to the patch (see the section above).
- Only the default BREX is compared. A project BREX written against the schemas of another issue than the document is still checked.
- `verify_csdb` returns the counts in `totals.brexIssueMismatch` and `totals.brexWithoutDefaultBrex`.

:::note[Which BREX a document follows is the project's decision]
When `missingIssue` is set, what has to change is the data, not the environment: the `brexDmRef` of the document, or of a BREX in its chain, names the default BREX of another issue. Which BREX a document follows is decided by the project, so the server offers no candidate that rewrites `brexDmRef`.
:::

### When a `brexDmRef` gives an issue number, that issue of the BREX is used

The issue number here is the issue of the BREX data module itself (`issueNumber` and `inWork` in `issueInfo`). It is not the S1000D issue. A CSDB can hold several issues of the same BREX, such as `004-00` and `005-00`. From 0.16.0, the BREX is selected as follows.

| How the `brexDmRef` is written | BREX used for the check |
| --- | --- |
| It gives an issue number, and that issue of the BREX is in the CSDB | That issue of the BREX |
| It gives an issue number, but that issue of the BREX is not found | The BREX with the highest issue number. `requestedNotFound` is added |
| It gives no issue number | The BREX with the highest issue number (the same as up to 0.15.0) |

`brex.layerIssues` lists the issue number that was used for each layer, from the layer nearest to the document. The second and later layers of the chain (the `brexDmRef` of a BREX) are selected by the same rule.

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

| Field | Meaning |
| --- | --- |
| `requested` | The issue number written in the `brexDmRef`. Absent when none is written |
| `used` | The issue number of the BREX that was used for the check |
| `requestedNotFound` | The BREX of the `requested` issue was not found, and another issue was used. `state` is the result against the `used` issue |
| `newerIssue` | A newer issue of the BREX than `used` is in the CSDB. This result does not show whether the document follows the rules of the newer issue |
| `inWork` | An in-work issue of the BREX (`inWork` is not `00`) was used. Its rules are not released and can change |

- `state` does not change when `requestedNotFound`, `newerIssue` or `inWork` is added. Each of them is also written in `_notes`.
- Issue numbers are compared as numbers (`004` and `4` are the same).
- `verify_csdb` returns the number of documents that have such a layer in `totals.brexRequestedIssueNotFound`, `totals.brexNewerIssueAvailable` and `totals.brexInWork`.

:::caution[Results can differ from 0.15.0 and earlier]
A document whose `brexDmRef` names an issue of a BREX that is not the newest one was checked against the newest issue until 0.15.0. From 0.16.0 it is checked against the issue that is written, so the number of violations can change.
:::

## Reading the fix suggestions

The response of `suggest_fixes` contains the verification status (`verification`) and the list of fix suggestions (`fixes`). Each fix suggestion has the following fields.

| Field | Content |
| --- | --- |
| `kind` | What the suggestion is about (`schema` / `brex-value` / `brex-forbidden` / `brex-missing` / `brex-notation` / `reference` / `applicability`) |
| `location` | Where the finding is (XPath and line number) |
| `problem` | What is wrong (the text of the original result) |
| `candidates` | Candidate corrections: `action` (`replace` / `remove` / `add` / `retarget` / `provide`), `value`, `target` (what to change) and `description` |
| `confidence` | `exact` = one candidate with a fixed value, `several` = choose among several candidates, or a value that fits a range or pattern, `none` = no candidate could be decided |
| `source` | Where the candidates come from (BREX rule ID, name of the XSD definition, CSDB, ids in the document, ACT/CCT/PCT) |
| `note` | Why no candidate could be decided, or what to watch for when choosing |

The server decides every candidate. Only values with a clear origin become candidates: for a BREX value violation, the rule's allowed values and their descriptions; for an XSD error, the enumerated values, patterns and element names in the libxml2 message or in the XSD definitions; for a broken reference, similar data module codes in the CSDB or files that differ only in the extension. The intended use is that the LLM chooses among the candidates and explains them, and does not invent values outside them. The MCP `instructions` say the same.

- When `confidence` is `none`, ask the user.
- A candidate whose `valueForm` is `range` or `pattern` is a constraint, not a value. Ask the user for a concrete value that satisfies it.
- A candidate whose `action` is `provide` is not a change to the document; it is a value for the product used to evaluate applicability.
- A `dmRef` to a chapter of the specification (model identification code `S1000D`) is not an error, so by default it is not listed; only the count is returned in `omitted.specificationReferences`.
- After applying a correction, verify the document again.

## Version of the server that answered (`_server`)

Every tool response ends with `_server`: the package name (`name`) and version (`version`) of the server that answered, and the version of s1000d-core it has loaded (`core`). It is present both in successful responses and in `{"error": …}` responses.

```json
"_server": { "name": "@shuji-bonji/s1000d-verify-mcp", "version": "<version>", "core": "<core version>" }
```

These versions belong to the process that is answering now, not to the package installed on disk. If the host keeps running after a new version is published, the old process keeps answering. When the versions in `_server` are not what you expect, restart the host.

## What it does not do

- **It does not judge conformance to S1000D®.** `valid` and `passed` mean only that no errors were found against the XSD and the BREX rules that a machine can check. `nonContextRules` (rules written as prose) are returned as `manualChecks`, and a person makes the judgement. The project's business rules document is not the subject of any tool.
- It does not return explanations of BREX rules or the meaning of values. That is the job of `explain_brex` / `lookup_value` in [`s1000d-brex-mcp`](/s1000d-stack/mcp/brex-mcp/). Severity codes (`brsl01` to `brsl99`) are returned as they are.
- It does not evaluate applicability (which product the content applies to). `check_references` only checks whether the target of `applicRefId` exists. Evaluation is done by [`s1000d-reader-mcp`](/s1000d-stack/mcp/reader-mcp/). The exception is `suggest_fixes` with `product`, which reports only applicability that cannot be decided because the product lacks a value.
- It does not apply corrections to the document. `suggest_fixes` only returns candidates.

## Configuration

| Environment variable | Description |
| --- | --- |
| `S1000D_SPEC_DIR` | The folder where the S1000D distribution is extracted. The XSDs (`xml_schema_flat/`; extract the inner "XML Schema Package" zip beforehand) and the default BREX are looked up under it |
| `S1000D_CSDB_DIR` | The folder that holds the project's data modules. Several folders can be given, separated by `:` (`;` on Windows). The referenced DM, PM and ICN files, and the BREX in the middle of the chain, are looked up here |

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

When the environment variables are not set, the server reads `specDir` and `csdbDirs` from the config file `~/.config/s1000d-stack/config.json` (under `XDG_CONFIG_HOME` if it is set; `S1000D_CONFIG` changes the location). Use it when environment variables do not reach the server, as when it is installed as a plugin in Claude Desktop. See [Getting started](/s1000d-stack/guide/getting-started/) for the format. To let tools read files kept outside the CSDB, set the input folders (`inputDirs` in the same file, or `S1000D_INPUT_DIRS`; read only). Path arguments must be inside the CSDB or an input folder (`outside-locations`), and when neither is set they are refused (`locations-not-set`). See [Getting started](/s1000d-stack/guide/getting-started/).

The CSDB is set only at startup: the tool argument `csdbDirs` was removed (reader 0.26.0, verify 0.20.0), and passing it returns `argument-removed`. Folders that do not exist are skipped and listed in `_notes` of the response.

A mistake that the caller can fix by changing an argument is returned not as a tool failure (`isError`) but as `error: { code, path, detail }`, the same shape as s1000d-writer-mcp. `code` is one of `file-not-found` (no such file), `no-csdb` (no CSDB folder) and `input-error` (an argument is malformed or missing), and `path` names the argument to fix (`/path`, `/fromPath` and so on). A path argument that cannot be used comes back as `locations-not-set`, `outside-locations` or `ambiguous-path`.

The default is stdio. With `--http` the server starts over Streamable HTTP (default `http://127.0.0.1:3000/mcp`; change it with `--host` / `--port` / `--path`), so a CSDB product's server or a web application can call it over HTTP. When bound to a loopback address, `Host` and `Origin` are limited to localhost names. On any other address the server does not start unless the environment variable `S1000D_HTTP_TOKEN` (16 characters or more) is set, and requests without `Authorization: Bearer <token>` get 401 (`/healthz` needs no token). With the token set, loopback requests need it too. Authorization per user and multi-tenancy are not part of the server (the boundary in the [embedding design](https://github.com/shuji-bonji/s1000d-stack/blob/main/docs/design/agent-platform.md)).

## How XSDs are found

The distribution contains 2 `xml_schema_flat/` folders that include `brex.xsd`: the one in the XML Schema Package, and a copy inside the data dictionary (`data_dictionary_7/Files/`). The copy is not used, because its `xs:import` uses absolute URLs such as `http://www.w3.org/2001/xml.xsd`, and libxml2 tries to go out to the network and fails. The XSDs on the XML Schema Package side import with relative paths such as `xml.xsd`, so registering all the XSDs in the same folder together resolves them.

XSD validation is done with `libxml2-wasm` (the WebAssembly build of libxml2); each XSD is compiled once and reused. The 106 Bike Samples of Issue 7 can be validated in under 0.5 seconds. The background to this choice (the comparison with `xmllint-wasm`) is in D-15 of `docs/DECISIONS-archive.md` in the hub repository.

## What the official samples show

All 106 DMCs and 4 PMCs of the Bike Samples conform to the Issue 7 XSD. On the other hand, 954 of the 1,843 `dmRef` elements point to DMCs with the model identification code `S1000D`, that is, to chapters of the specification; they are not in the CSDB, so they are unresolved (almost all of them inside the business rules document `…-024A-D`). `check_references` returns these separately as `specificationReferences` and does not count them in `unresolved`. The verification status counts them the same way in `references.unresolvedCount` and `references.state`, so a data module whose only unresolved references point to the specification is `resolved`. There is also 1 inconsistency where an ICN declared as `.PNG` in the DOCTYPE has an actual file with the extension `.SVG`, which is reported as `file-not-found`. No lenient resolution that tolerates a different extension is included, because a file that is not placed as declared is exactly the kind of fact a delivery inspection should find. Instead, `suggest_fixes` returns "the file with the same name and the extension `.SVG`" as a candidate for this reference, and its description notes that the `NDATA` of the declaration must be changed to match.


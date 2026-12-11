---
title: s1000d-brex-mcp
description: Configuration and tools of the MCP server that lets an LLM read a BREX and checks data modules against the BREX.
---

`s1000d-brex-mcp` is an MCP server that turns a BREX (Business Rules Exchange) data module into a form people can read, and checks data modules against the BREX chain. It has 5 tools and can be used from Claude Desktop and Claude Code.

[GitHub](https://github.com/shuji-bonji/s1000d-brex-mcp) / [npm](https://www.npmjs.com/package/@shuji-bonji/s1000d-brex-mcp)

## What it does

| Tool | Description |
| --- | --- |
| [`explain_brex`](/s1000d-stack/reference/stack/brex/explain-brex/) | Lists the rules of a BREX. Returns the target (XPath), whether it may be used, the allowed values and their meaning, the severity level and the schemas the rule applies to. Narrow the list with `kind` (structure / notation / nonContext), `context` (schema name) and `search` (a string), and read it in parts with `offset` and `limit`. The header carries the whole `commonInfo` text whatever `limit` is; when reading further pages, pass `includeCommonInfo: false` to get only its length (`commonInfoLength`) |
| [`lookup_sns`](/s1000d-stack/reference/stack/brex/lookup-sns/) | Returns what a standard numbering system (SNS) code refers to, from a DMC or a code. When only a prefix matches, `exact: false` |
| [`lookup_value`](/s1000d-stack/reference/stack/brex/lookup-value/) | Returns what an element or attribute value means in the project and which values are allowed. Pass `value` to also get whether that value is allowed |
| [`list_notations`](/s1000d-stack/reference/stack/brex/list-notations/) | Returns the illustration and multimedia formats that may be used, split into the base set (`baseSet`), exclusions from the base set (`baseExcluded`) and the per-schema redefinitions and exclusions (`perContext`). Pass a schema name in `context` to get how that schema is restricted in `effectiveFor.mode`: `closed` means only the formats in `allowed` may be used, `open` means only the formats in `excluded` are forbidden (a BREX with exclusions only), and `unrestricted` means this BREX does not restrict formats |
| [`check_against_brex`](/s1000d-stack/reference/stack/brex/check-against-brex/) | Checks a data module against a BREX and returns each violation with its location (XPath and line number), actual value, rule ID, description and severity level. By default it follows the `brexDmRef` chain and checks against each layer separately |

## Version of the server that answered (`_server`)

Every tool response ends with `_server`: the package name (`name`) and version (`version`) of the server that answered, and the version of s1000d-core it has loaded (`core`). It is present both in successful responses and in `{"error": …}` responses.

```json
"_server": { "name": "@shuji-bonji/s1000d-brex-mcp", "version": "<version>", "core": "<core version>" }
```

These versions belong to the process that is answering now, not to the package installed on disk. If the host keeps running after a new version is published, the old process keeps answering. When the versions in `_server` are not what you expect, restart the host.

## What it does not do

- It does not validate against the XML schema (XSD). XSD validation, and the verification status that combines XSD, BREX and references, are returned by [`s1000d-verify-mcp`](/s1000d-stack/mcp/verify-mcp/).
- It does not judge conformance to S1000D®. `passed: true` means only that no machine-checkable BREX rule was violated in any of the layers that were found. `nonContextRules` are returned as `manualChecks`, and the judgement is left to a person.
- It does not interpret the meaning of severity level codes (`brsl01` to `brsl99`). For the same reason, `passed` does not take severity into account: a single violation of a machine-checkable rule, whatever its severity, makes it `false`. S1000D Chap 7.9 treats a data module as valid when it passes the "relevant rules" of each layer (the severity levels the project decides make a data module invalid). When the only remaining violations have severity levels the project does not treat as invalidating, a person decides, looking at the `brSeverityLevel` of each violation.

These points are also written in the MCP `instructions` (the description placed in the client's system context), so the LLM can read them before choosing a tool.

## Configuration

| Environment variable | Description |
| --- | --- |
| `S1000D_SPEC_DIR` | The folder where the S1000D distribution is extracted. The default BREX is searched for under it. Extract the inner zip files as well |
| `S1000D_CSDB_DIR` | The folder that holds the project's data modules. Several folders can be given, separated by `:` (`;` on Windows) |
| `S1000D_DEFAULT_ISSUE` | The S1000D issue of the default BREX that is used when `brex` is omitted, written like `4.2`. The argument `issue` takes priority. When neither is given, Issue 7 is used (from 0.10.0) |

The CSDB is set only at startup: the tool argument `csdbDirs` was removed in 0.15.0 (passing it returns `argument-removed`). The default BREX is looked up under `S1000D_SPEC_DIR`. Folders that do not exist are skipped and listed in `_notes` of the response. A BREX can be given as a file path, as a DMC (the `DMC-` prefix is optional), or omitted (the default BREX).

A mistake that the caller can fix by changing an argument is returned not as a tool failure (`isError`) but as `error: { code, path, detail }`, the same shape as the other S1000D Stack servers. `code` is one of `file-not-found` (no such file), `not-found` (the BREX given by DMC, or the default BREX, was not found) and `input-error` (an argument is malformed or missing), and `path` names the argument to fix (`/brex`, `/path` and so on).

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

When the environment variables are not set, the server reads `specDir` and `csdbDirs` from the config file `~/.config/s1000d-stack/config.json` (under `XDG_CONFIG_HOME` if it is set; `S1000D_CONFIG` changes the location). Use it when environment variables do not reach the server, as when it is installed as a plugin in Claude Desktop. See [Getting started](/s1000d-stack/guide/getting-started/) for the format. To let tools read files kept outside the CSDB, set the input folders (`inputDirs` in the same file, or `S1000D_INPUT_DIRS`; read only). Path arguments must be inside the CSDB or an input folder (`outside-locations`), and when neither is set they are refused (`locations-not-set`). See [Getting started](/s1000d-stack/guide/getting-started/).

The default is stdio. With `--http` the server starts over Streamable HTTP (default `http://127.0.0.1:3000/mcp`; change it with `--host` / `--port` / `--path`), so a CSDB product's server or a web application can call it over HTTP. When bound to a loopback address, `Host` and `Origin` are limited to localhost names. On any other address the server does not start unless the environment variable `S1000D_HTTP_TOKEN` (16 characters or more) is set, and requests without `Authorization: Bearer <token>` get 401 (`/healthz` needs no token). With the token set, loopback requests need it too. Authorization per user and multi-tenancy are not part of the server (the boundary in the [embedding design](https://github.com/shuji-bonji/s1000d-stack/blob/main/docs/design/agent-platform.md)).

## How a check runs

```mermaid
flowchart TB
  A["1. Read the brexDmRef of the target DM"] --> B["2. Find the BREX<br/>S1000D_CSDB_DIR → S1000D_SPEC_DIR"]
  B --> C["3. Follow the chain<br/>project → organisation → default BREX (ends at the self-reference)"]
  C --> D["4. Select the contextRules that match the target DM's schema<br/>common + that schema"]
  D --> E["5. Evaluate each objectPath per layer and decide"]
  E --> F["6. Result<br/>violations, skipped and manualChecks per layer, unresolvedBrex, passed"]
```

There are 3 key points for reading the result.

- **A result whose `unresolvedBrex` is not empty is incomplete.** A BREX partway along the chain was not found, so that layer was not checked. Check `S1000D_SPEC_DIR` or the CSDB setting (`S1000D_CSDB_DIR` / `csdbDirs` in the config file).
- **`skipped`** lists the rules whose XPath could not be evaluated. If it is not empty, the cause is either the way that BREX is written or a problem on the engine side.
- **`manualChecks`** are the `nonContextRules`. A machine cannot decide them, so a person reads and confirms them.

From 0.10.0, the BREX for a check is selected differently in 2 ways.

- **A default BREX is used only for documents of its own S1000D issue.** When the document, or a BREX in its chain, names the default BREX of another issue in `brexDmRef`, that layer is not checked and `issueMismatch` is returned (`passed` is `false`). When the chain ends without reaching a default BREX, `defaultBrexReached` is `false`.
- **When a `brexDmRef` gives an issue number, that issue of the BREX is used.** In `layers[]`, `issue` is the issue number that was used and `requestedIssue` is the issue number that the `brexDmRef` names. `requestedIssueNotFound` is added when the named issue was not found and another issue was used, `newerIssue` when a newer issue exists, and `inWork` when an in-work issue was used. None of these three changes `passed`.

When `brex` is omitted, the explaining tools (`explain_brex`, `lookup_sns`, `lookup_value`, `list_notations`) use the default BREX of the issue given by the argument `issue` or by `S1000D_DEFAULT_ISSUE`. When the default BREX of that issue is not found, they return `not-found` and do not use another issue instead.

## Example response

One violation from `check_against_brex` has the following shape.

```json
{
  "kind": "value",
  "ruleId": "KB-00004",
  "objectPath": "//responsiblePartnerCompany/@enterpriseCode",
  "objectUse": "The responsible partner company must be the head office code",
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

`kind` is one of 4 values: `forbidden` (a target that must not be used was present), `missing` (a target that must be included was absent), `value` (the value does not match an allowed value) and `notation` (the illustration format in use is not allowed).


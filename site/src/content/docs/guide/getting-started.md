---
title: Getting started
description: What you need before using s1000d-stack, from registering the MCP server to the first requests you can make.
---

This page explains what you need before using `s1000d-stack` and the first steps to take. For what this set of tools does, see [What S1000D Stack is](/s1000d-stack/guide/overview/).

## What you need

```mermaid
flowchart LR
  A["Obtain the distribution from s1000d.org<br/>(accept the terms of use)"] --> B["Extract it into a folder<br/>also extract the inner Default BREX<br/>and XML Schema Package zip files"]
  B --> C["Point S1000D_SPEC_DIR at that folder"]
  D["Your own data modules and BREX<br/>(the CSDB folder)"] --> E["Point S1000D_CSDB_DIR at it"]
  C --> F["Register s1000d-brex-mcp in your MCP client"]
  E --> F
```

1. **The S1000D® distribution.** From the download page at [s1000d.org](https://s1000d.org/), obtain the zip for the same issue as your data modules and extract it into one folder. This page uses Issue 7 (`S1000D Issue 7.zip`) as the example. This gives you the specification PDF and ten inner zip files. The MCP servers read the contents of the following two.

   | Inner zip | Contents | Extract |
   | --- | --- | --- |
   | `S1000D Issue 7 Default BREX.zip` | The default BREX (Business Rules Exchange) data module (`DMC-S1000D-*-04-10-0301-00A-022A-D_*.XML`) | Required |
   | `S1000D Issue 7 XML Schema Package.zip` | The XML schemas (the XSD files in `xml_schema_flat/`) | Required |
   | `S1000D Issue 7 Bike Samples.zip` | The sample bicycle CSDB | Only if you want to try reading it |

   The MCP servers do not read the other seven (Data Dictionary, Example SNS and so on), so you do not need to extract them. The original inner zip files remain after extraction; the servers never open zip files, so you can leave them there. You can name the extracted folders as you like: the servers search under `S1000D_SPEC_DIR` for the default BREX file name and for an `xml_schema_flat/` folder that contains `brex.xsd`.

   For data modules of Issue 4.2, Issue 4.1 or the Issue 4.0 series, extract the distribution of that issue in the same way and point `S1000D_SPEC_DIR` at its folder. The names of the inner zip files and folders differ between issues. The Issue 4.1 and Issue 4.0 distributions contain more than one folder of XSD files for the same issue (the original ones and the ones in patches); the `S1000D_SCHEMA_DIR` environment variable selects which one is used. Even without the patch, Issue 4.1 has two sets of XSD files that differ (`xml_schema_flat/` and `XML Schema package/Schemas/`). The files that differ are `brex.xsd` and `process.xsd`: only the ones in `xml_schema_flat/` allow crew procedure elements (such as `crewDrill`) inside a paragraph. `XML Schema package/Schemas/` has the same content as the XSD files in the data dictionary, Patch 4.1.A and Issue 4.2, so we recommend that you set `S1000D_SCHEMA_DIR` to it for Issue 4.1 documents. What has been checked for each issue is listed in ["Target issue" on the architecture page](/s1000d-stack/guide/architecture/#target-issue).
2. **Node.js 22 or later.** The MCP servers can be started with `npx`.
3. **An MCP client.** Something that can register MCP servers, such as Claude Desktop or Claude Code.

:::caution[The distribution cannot be redistributed]
The terms of use for the S1000D specification, XML schemas, default BREX and official samples grant non-exclusive use only and do not grant redistribution. They are therefore not included in any package or repository: obtain them from s1000d.org yourself and point the `S1000D_SPEC_DIR` environment variable at the extracted folder. For details, see [Specification files and trademarks](/s1000d-stack/guide/license/).
:::

## First steps

Add the following to the Claude Desktop configuration file (`claude_desktop_config.json`) and restart it.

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

Once it is registered, try asking for things like these.

- "From the default BREX, explain 20 rules that concern descript (descriptive data modules) in plain terms" → `explain_brex`
- "Check this data module (path) against the BREX and list the violations" → `check_against_brex`
- "What does `01` for `securityClassification` mean in this BREX?" → `lookup_value`

`s1000d-verify-mcp`, `s1000d-reader-mcp` and `s1000d-writer-mcp` are registered in the same form: change only the name and the package name in `args` (for example `@shuji-bonji/s1000d-verify-mcp`). `s1000d-writer-mcp` can write files, so put the folder you want it to write to first in `S1000D_CSDB_DIR`. See the [s1000d-writer-mcp](/s1000d-stack/mcp/writer-mcp/) page for details.

:::tip[In Claude Code, the servers can also be installed as plugins]
The four MCP servers are listed on the MCP Registry (`io.github.shuji-bonji/s1000d-brex-mcp` and so on) and in the personal marketplace [shuji-bonji/claude-plugins](https://github.com/shuji-bonji/claude-plugins) (category `s1000d`). In Claude Code, run `claude plugin marketplace add shuji-bonji/claude-plugins` and then `claude plugin install s1000d-brex-mcp@shuji-bonji`. The plugin sets no environment variables. In Claude Code, start it from a shell in which `S1000D_SPEC_DIR` and `S1000D_CSDB_DIR` are set, and those values are passed on.
:::

### When environment variables are not passed (config file)

Claude Desktop does not pass environment variables to servers installed as plugins. In such cases, write the locations of the distribution and the CSDB to the config file `~/.config/s1000d-stack/config.json`. When the environment variables are not set, the four servers read this file (brex, verify and reader from 0.3.0, writer from its first release).

```json
{
  "specDir": "/path/to/s1000d/issue-7",
  "csdbDirs": ["/path/to/your/csdb"]
}
```

- Environment variables take precedence when they are set.
- Paths that start with `~/` and paths relative to the folder of the config file are accepted.
- The location follows `XDG_CONFIG_HOME`, and `S1000D_CONFIG` can point to a different file.
- The config file is read again on every call, so the server does not need to be restarted after you edit it.

#### Limiting the folders the servers may read and write (`allowedDirs`)

The tools accept file paths as arguments (the data module to read, the folder to write to, the report to save, and so on). To keep the servers away from files outside your project, list the folders they may use in `allowedDirs` (from reader 0.25.0, writer 0.20.0, verify 0.19.0 and brex 0.14.0). The environment variable `S1000D_ALLOWED_DIRS` (separated by `:`, or `;` on Windows) does the same and takes precedence.

```json
{
  "specDir": "/path/to/s1000d/issue-7",
  "csdbDirs": ["/path/to/your/csdb"],
  "allowedDirs": ["/path/to/your/project"]
}
```

- When `allowedDirs` is not written, paths are not limited (the same as before these versions). An empty array is treated the same way.
- A path given as a tool argument outside these folders is refused with the error code `outside-allowed-dirs`. Symbolic links are resolved before the check.
- `specDir` and `csdbDirs` written in the config file or in environment variables are not checked. Only the values passed as tool arguments are.
- Plugins in Claude Desktop do not receive environment variables, so write `allowedDirs` in this file.


## What to read next

- If you are new to S1000D, start with [IETM and S1000D](/s1000d-stack/guide/ietm-and-s1000d/)
- For the overall picture of this set of tools, go to [What S1000D Stack is](/s1000d-stack/guide/overview/) and [Use cases](/s1000d-stack/use-cases/)
- If you have been handed a BREX, go to [BREX (Business Rules Exchange)](/s1000d-stack/guide/brex/) and [s1000d-brex-mcp](/s1000d-stack/mcp/brex-mcp/)
- To learn the concepts systematically, go to the Zenn Book [IETM入門 — 概念から S1000D まで](https://zenn.dev/shuji_bonji/books/ietm-overview) (in Japanese)

<p align="center">
  <img src="https://raw.githubusercontent.com/bimwright/.github/master/assets/logos/bimwright-logo.png" alt="bimwright" width="480" />
</p>

<h1 align="center">bimwright</h1>

<p align="center">
  Open-source local MCP gateways and BIM knowledge tooling for Autodesk desktop applications.
</p>

<p align="center">
  <a href="https://bimwright.dev"><strong>bimwright.dev</strong></a>
</p>

<p align="center">
  English | <a href="README.vi.md">Tiếng Việt</a> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.ja.md">日本語</a>
</p>

## Overview

`bimwright` builds open-source `.NET` Model Context Protocol (MCP) gateways that connect MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Hermes, OpenClaw, and other stdio MCP clients) directly to local Autodesk Revit, AutoCAD, Inventor, and Navisworks Manage `2022-2027` sessions through their native APIs. Everything runs locally over authenticated loopback transport with no cloud relay.

The name combines **BIM** with **wright**, an old English word for a maker or builder (as in *shipwright*). We build predictable, auditable, reversible tools for people who design and build.

## Repositories

| Repository | Host / Scope | Tools (Read-only) | Summary | License |
|---|---|---:|---|---|
| [**rvt-mcp**](https://github.com/bimwright/rvt-mcp) | Autodesk Revit 2022-2027 | 260 (105) | Query and audit BIM models, create and modify elements, views, sheets, schedules, families, MEP, and structural models. | Apache-2.0 |
| [**dwg-mcp**](https://github.com/bimwright/dwg-mcp) | Autodesk AutoCAD 2022-2027 | 78 (29) | Query entities, layers, and blocks, draft and edit DWG geometry, dimensions, tables, Unicode text formatting, capture views, and export DXF. | Apache-2.0 |
| [**ipt-mcp**](https://github.com/bimwright/ipt-mcp) | Autodesk Inventor 2022-2027 | 150 (39) | Build parametric parts, sketches, features, sheet metal, iParts, assemblies, and native engineering drawings with views, dimensions, and BOM tables. | Apache-2.0 |
| [**nwd-mcp**](https://github.com/bimwright/nwd-mcp) | Autodesk Navisworks Manage 2022-2027 | 35 (25) | Query properties, search and select items, control visibility, and navigate saved viewpoints in federated coordination models. | Apache-2.0 |
| [**bim-wiki**](https://github.com/bimwright/bim-wiki) | BIM Knowledge Base | - | Bilingual (Vietnamese-first) BIM reference covering ISO 19650, information management, project delivery, fillable templates, and Vietnam BIM regulations. | CC-BY-SA 4.0 |

## Shared Architecture

- **Local-only C#/.NET stack:** Every `<ext>-mcp` gateway pairs a local `.NET` MCP stdio server with a per-year in-process desktop add-in over token-authenticated loopback TCP or Named Pipe transport.
- **Safety and verification first:** Every gateway enforces explicit PID and active-document pinning before writes, supports `--read-only` mode with test-verified allowlists, and surfaces live activity toasts and clickable reports inside the host app.
- **Typed tools plus controlled extensibility:** Common workflows use typed MCP tools; advanced automation uses controlled synchronous C# scripting (with explicit off switches) and opt-in ToolBaker workflows that turn repeated patterns into reusable tools only after user approval.

## Naming

The gateway names take inspiration from familiar file extensions: `.rvt` for Revit models, `.dwg` for AutoCAD drawings, `.ipt` for Inventor parts, and `.nwd` for Navisworks coordination models. The `<ext>-mcp` pattern helps users recognize the application and workflows each gateway serves and keeps the family naming consistent. These are recognition cues, not limits on the file types or workflows a gateway supports.

The naming explains the projects' origins; it does not claim ownership of file-format names or suggest they are outside trademark protection. Related trademarks belong to their respective owners. If you are building a related tool under a similar name, please reach out first - we prefer collaboration over fragmentation.

Maintained by [@lekhoa221](https://github.com/lekhoa221).

---

<sub>Autodesk, AutoCAD, DWG, Inventor, Navisworks, and Revit are trademarks or registered trademarks of Autodesk, Inc., and/or its subsidiaries and/or affiliates. bimwright is an independent open-source project and is not affiliated with, sponsored by, or endorsed by Autodesk, Inc.</sub>

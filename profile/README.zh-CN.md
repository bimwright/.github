<p align="center">
  <img src="https://raw.githubusercontent.com/bimwright/.github/master/assets/logos/bimwright-logo.png" alt="bimwright" width="480" />
</p>

<h1 align="center">bimwright</h1>

<p align="center">
  面向 Autodesk 桌面应用的开源本地 MCP 网关与 BIM 知识库工具。
</p>

<p align="center">
  <a href="https://bimwright.dev"><strong>bimwright.dev</strong></a>
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README.vi.md">Tiếng Việt</a> | 简体中文 | <a href="README.ja.md">日本語</a>
</p>

## 概述

`bimwright` 开发基于 `.NET` 的开源 Model Context Protocol (MCP) 网关，将支持 MCP 的 AI 客户端 (Claude、Antigravity、Codex、Grok Build、Pi、OpenCode、Devin、Kilo、Hermes、OpenClaw 及其他 stdio MCP 客户端) 通过原生 API 直接连接到本地 Autodesk Revit、AutoCAD、Inventor 与 Navisworks Manage `2022-2027` 会话。所有操作均通过带认证的本地回环通道执行，无需云端中转。

**bimwright** 由 **BIM** 与 **wright** (英语中意为工匠或建造者的古词，如 *shipwright*) 组成。我们为设计与建造从业者打造可预测、可审计、可回滚的工具。

## 仓库列表

| 仓库 | 宿主应用 / 范围 | 工具数 (只读) | 简介 | 许可证 |
|---|---|---:|---|---|
| [**rvt-mcp**](https://github.com/bimwright/rvt-mcp) | Autodesk Revit 2022-2027 | 260 (105) | 查询与审计 BIM 模型，创建和修改构件、视图、图纸、明细表、族、MEP 与结构模型。 | Apache-2.0 |
| [**dwg-mcp**](https://github.com/bimwright/dwg-mcp) | Autodesk AutoCAD 2022-2027 | 78 (29) | 查询实体、图层与块，绘制和编辑 DWG 几何、标注、表格与 Unicode 排版，截取视图并导出 DXF。 | Apache-2.0 |
| [**ipt-mcp**](https://github.com/bimwright/ipt-mcp) | Autodesk Inventor 2022-2027 | 150 (39) | 创建参数化零件、草图、特征、钣金、iPart、装配体，以及包含视图、标注与明细栏的原生工程图。 | Apache-2.0 |
| [**nwd-mcp**](https://github.com/bimwright/nwd-mcp) | Autodesk Navisworks Manage 2022-2027 | 35 (25) | 在联邦协调模型中查询属性、搜索选择对象、控制可见性并导航已保存视点。 | Apache-2.0 |
| [**bim-wiki**](https://github.com/bimwright/bim-wiki) | BIM 知识库 | - | 双语 (越南语优先) BIM 知识库，涵盖 ISO 19650、信息管理、项目交付、可填写模板与越南 BIM 法规体系。 | CC-BY-SA 4.0 |

## 统一架构

- **纯本地 C#/.NET 技术栈：** 每个 `<ext>-mcp` 网关由本地 `.NET` MCP stdio 服务端与按年份编译的进程内桌面插件组成，通过带令牌认证的本地回环 TCP 或命名管道通信。
- **安全与验证优先：** 写入前强制确认 PID 与当前活动文档，提供带测试校验白名单的 `--read-only` 模式，并在宿主应用内呈现实时活动浮窗与可跳转报告窗口。
- **类型化工具与受控扩展：** 常规流程使用类型化 MCP 工具；进阶自动化通过受控同步 C# 脚本 (可显式关闭) 与需人工确认的 ToolBaker 流程实现。

## 命名方式

各网关名称取自常见文件扩展名：Revit 模型的 `.rvt`、AutoCAD 图纸的 `.dwg`、Inventor 零件的 `.ipt` 与 Navisworks 协调模型的 `.nwd`。统一的 `<ext>-mcp` 命名有助于快速识别目标应用与工作流，同时保持家族命名一致；这些名称仅作识别提示，并不限定支持的文件类型或流程。

上述说明仅解释项目名称由来，不主张文件格式名称所有权，也不意味着相关名称不受商标保护。相关商标归各自权利人所有。如果您计划使用相近名称开发相关工具，欢迎提前联系 - 我们更希望协作，而不是分散生态。

由 [@lekhoa221](https://github.com/lekhoa221) 维护。

---

<sub>Autodesk、AutoCAD、DWG、Inventor、Navisworks 和 Revit 为 Autodesk, Inc. 及/或其子公司、关联公司的商标或注册商标。bimwright 为独立开源项目，与 Autodesk, Inc. 无附属、赞助或背书关系。</sub>

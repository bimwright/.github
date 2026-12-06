<p align="center">
  <img src="https://raw.githubusercontent.com/bimwright/.github/master/assets/logos/bimwright-logo.png" alt="bimwright" width="480" />
</p>

<h1 align="center">bimwright</h1>

<p align="center">
  Autodesk デスクトップアプリ向けオープンソースのローカル MCP ゲートウェイと BIM ナレッジベース。
</p>

<p align="center">
  <a href="https://bimwright.dev"><strong>bimwright.dev</strong></a>
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README.vi.md">Tiếng Việt</a> | <a href="README.zh-CN.md">简体中文</a> | 日本語
</p>

## 概要

`bimwright` は `.NET` 製のオープンソース Model Context Protocol (MCP) ゲートウェイを開発しています。MCP 対応 AI クライアント (Claude、Antigravity、Codex、Grok Build、Pi、OpenCode、Devin、Kilo、Hermes、OpenClaw ほか stdio MCP クライアント) をローカルの Autodesk Revit、AutoCAD、Inventor、Navisworks Manage `2022-2027` セッションへネイティブ API 経由で直接接続します。通信はすべてトークン認証付きのローカルループバックで完結し、クラウド中継はありません。

**bimwright** は **BIM** と、作り手や職人を表す古英語 **wright** (*shipwright* など) を合わせた名前です。設計・建設に関わる人のために、予測可能で監査しやすく取り消し可能なツールを作っています。

## リポジトリ一覧

| リポジトリ | 対象アプリ / 範囲 | ツール数 (読取専用) | 概要 | ライセンス |
|---|---|---:|---|---|
| [**rvt-mcp**](https://github.com/bimwright/rvt-mcp) | Autodesk Revit 2022-2027 | 260 (105) | BIM モデルの照会・監査、要素の作成・編集、ビュー・シート・集計表・ファミリ・MEP・構造モデル操作。 | Apache-2.0 |
| [**dwg-mcp**](https://github.com/bimwright/dwg-mcp) | Autodesk AutoCAD 2022-2027 | 78 (29) | エンティティ・画層・ブロックの照会、DWG 作図・編集、寸法・表・Unicode テキスト整形、ビュー取得、DXF 出力。 | Apache-2.0 |
| [**ipt-mcp**](https://github.com/bimwright/ipt-mcp) | Autodesk Inventor 2022-2027 | 150 (39) | パラメトリックパーツ、スケッチ、フィーチャ、板金、iPart、アセンブリ、ビュー・寸法・部品表付きネイティブ図面作成。 | Apache-2.0 |
| [**nwd-mcp**](https://github.com/bimwright/nwd-mcp) | Autodesk Navisworks Manage 2022-2027 | 35 (25) | 統合調整モデルのプロパティ照会、検索・選択、表示切替、保存済みビューポイント移動。 | Apache-2.0 |
| [**bim-wiki**](https://github.com/bimwright/bim-wiki) | BIM ナレッジベース | - | ベトナム語中心のバイリンガル BIM ナレッジベース。ISO 19650、情報管理、入力可能テンプレート、ベトナム BIM 法規を収録。 | CC-BY-SA 4.0 |

## 共通アーキテクチャ

- **完全ローカルの C#/.NET 構成:** 各 `<ext>-mcp` ゲートウェイは、ローカルの `.NET` MCP stdio サーバーと年次別インプロセスアドインを、トークン認証付きループバック TCP または名前付きパイプで接続します。
- **安全性と検証を最優先:** 書き込み前に PID とアクティブドキュメントの明示確認を必須とし、テスト検証済み許可リスト付きの `--read-only` モード、ホスト内アクティビティトースト、要素リンク付きレポート画面を備えています。
- **型付きツールと制御された拡張性:** 定型作業は型付き MCP ツールで行い、高度な自動化は明示的に無効化できる同期 C# スクリプトと、ユーザー承認制の ToolBaker で再利用可能なツール化を行えます。

## 命名について

ゲートウェイの名前は身近な拡張子 (Revit の `.rvt`、AutoCAD の `.dwg`、Inventor の `.ipt`、Navisworks の `.nwd`) に由来します。`<ext>-mcp` の統一命名により対象アプリとワークフローを直感的に見分けられますが、扱うファイル形式や用途を限定するものではありません。

この説明は命名の由来を示すものであり、ファイル形式名の所有権や商標保護の適用外を主張するものではありません。関連商標は各権利者に帰属します。似た名前で関連ツールを開発される場合は、分断よりも協力を目指したいため事前にご連絡ください。

メンテナー: [@lekhoa221](https://github.com/lekhoa221)。

---

<sub>Autodesk、AutoCAD、DWG、Inventor、Navisworks および Revit は Autodesk, Inc. および/またはその子会社・関連会社の商標または登録商標です。bimwright は独立したオープンソースプロジェクトであり、Autodesk, Inc. との提携、資金提供、推奨関係はありません。</sub>

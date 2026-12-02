---
name: blender-mcp
description: Blender MCP（ahujasid/mcp-for-blender）— MCPサーバー経由で Claude 等のエージェントが Blender を操作し、シーン構築・モデリング・レンダリングを行うための接続知識。Trigger when the user wants an agent to control Blender directly, mentions Blender MCP, or asks to build a 3D scene by instruction rather than by hand.
---

# Blender MCP（mcp-for-blender）の使い方

Blender 本体にアドオンを入れ、MCP サーバー経由でエージェントが Blender を操作する仕組み。リポジトリは `ahujasid/blender-mcp` から `ahujasid/mcp-for-blender` に改名されている（GPL-3.0）。

## 構成
- Blender 側：アドオン `addon.py` を Blender にインストールし、Blender 内で接続を開始する。
- エージェント側：MCP サーバーを `uvx blender-mcp` で起動し、各クライアントの MCP 設定に登録する。
- 接続先はローカルの Blender（既定ポート 9876）。

## この環境での状態
- この VM には Blender 本体が常駐していないため、実行先はユーザーの Mac 側 Blender が前提。
- 部品ライブラリ `~/workspace/parts-library/repos/` に参照用クローンあり（実行はしていない）。
- Blender 自体の操作知識は `blender` スキルと blender-* 系スキル群を参照。

## 注意
- MCP 経由の操作は Blender の Python API をそのまま叩く。大きなシーン変更は実行前に内容を確認する。
- 生成・取得した外部アセット（Poly Haven 等）を勝手にプロジェクトへ混ぜない。

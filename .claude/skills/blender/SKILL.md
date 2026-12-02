---
name: blender
description: Blender（3DCG制作ソフト本体）を Muse の作業で扱うときの要点。3Dシーンの作成・加工、モデリングやレンダリングの自動化、bpy スクリプトの作成、Blender MCP 経由の操作が必要なときに使う。このVMでは Blender 本体を実行できない前提で、Mac側の Blender との連携、bpy によるヘッドレス実行の基本形、部品ライブラリと3エージェント側の既存 Blender 資産への参照をまとめる。
---

# Blender の使い方（Muse 環境向け）

Blender はオープンソースの統合3DCGソフト（モデリング、アニメーション、レンダリング、動画編集まで含む）。公式リポジトリは github.com/blender/blender（C++ 中心のソースコード一式で、規模が非常に大きい）。**このリポジトリ自体を clone して使うものではない**。Muse が使うのは、Blender 本体の「操作」と「自動化」の知識であり、正本ドキュメントは Blender 公式マニュアルと bpy API リファレンス。

## この環境での前提（最重要）

- **このVMには Blender 本体が入っておらず、GUI 実行もヘッドレス実行もできない。** ここでできるのは、bpy スクリプトや連携手順の作成・レビューまで。実際のレンダリングやシーン操作の実行は Blender のあるマシン（ユーザーの Mac）側で行う。
- Mac 側で Blender を使うときの連携は **Blender MCP**（Blender 内で動くアドオン＋MCPサーバー）経由が既定路線。セットアップ手順は部品ライブラリの `~/workspace/parts-library/TOOLS-SETUP.md` の「Blender MCP」節が正本。
- VM 側で生成した3D成果物は、原則としてスクリプト（.py）や手順書の形で Mac 側に渡す。実行結果の確認（レンダリング画像など）は Mac 側の出力を受け取ってから行う。

## 既存資産（重複させない）

- **部品ライブラリ**：`~/workspace/parts-library/repos/blender-mcp/` に Blender MCP（ahujasid/blender-mcp）の参照用コピーを格納済み。セットアップメモは `~/workspace/parts-library/TOOLS-SETUP.md`。
- **3エージェント側スキル**：Claude Code／Codex／OpenCode には EL4CTEO/blender-skills の28件が導入済み（blender-core、blender-animation、blender-geometry-nodes、blender-character-rigging、blender-rendering、blender-export-pipelines 等）。モデリング手法やパイプラインの詳細な作法はそちらが担当する。このスキルは Muse 自身が Blender 案件を受けたときの入口と環境前提を担う。

## bpy（Blender Python API）の基本形

Blender の自動化は Python API `bpy` で行う。ヘッドレス実行の基本形：

```bash
blender --background --python script.py
# 既存ファイルを開いて処理する場合
blender --background scene.blend --python script.py
```

スクリプト側の要点：

- ほぼすべての操作は `bpy.ops.*`（GUI操作の関数化）か `bpy.data.*`（データブロックへの直接アクセス）で行う。繰り返し処理や再現性が要る場合は `bpy.data` ベースの方が安定する。
- 起動直後はデフォルトシーン（Cube 等）が残っていることが多い。自動生成スクリプトでは冒頭で既存オブジェクトを消すか、新規シーン前提を明示する。
- レンダリング出力は `bpy.context.scene.render.filepath` を設定し、`bpy.ops.render.render(write_still=True)` で書き出す。出力先は絶対パスで指定する。
- `.blend` の保存は `bpy.ops.wm.save_as_mainfile(filepath=...)`。
- 引数をスクリプトに渡す場合は `--` の後ろに置き、`sys.argv` の `--` 以降を読むのが定石。
- バージョン差で API が変わることがある（特に 4.x 系）。対象の Blender バージョンを確認してから API を使う。バージョン不明のまま新しめの API を前提にしない。

## Mac 側 Blender との連携パターン

1. **MCP 経由の対話的操作**：Mac の Blender にアドオンを入れて MCP サーバーを起動し、クライアント側の MCP 設定から接続する（手順は TOOLS-SETUP.md）。シーンの状態を見ながらの小刻みな調整向き。
2. **スクリプト受け渡し**：VM 側で bpy スクリプトを作成し、Mac 側で `blender --background --python ...` または Blender 内の Scripting ワークスペースで実行してもらう。バッチ処理・再現性が必要な生成向き。
3. **成果物の受け取り**：レンダリング画像や書き出しファイル（.blend / .glb / .fbx 等）を共有フォルダ経由で受け取り、VM 側で確認・後段の作業（Web 表示など）に使う。

## 注意点

- Blender 本体のソースコード（github.com/blender/blender）は巨大なため、参照目的でも丸ごと取得しない。必要な情報は公式マニュアル・API リファレンス・該当モジュールのドキュメントで確認する。
- このVMで「Blender でレンダリングした」とは言わない。実行していない処理は未実行として明示し、Mac 側での実行と結果確認を分けて報告する。
- GPU レンダリング前提の重いシーンは Mac 側の負荷になる。解像度・サンプル数などの負荷条件はスクリプトに明記して渡す。

---
name: hunyuan3d
description: Hunyuan3D-2（Tencent-Hunyuan/Hunyuan3D-2）— 画像やテキストからテクスチャ付き3Dモデルを生成するモデル群の知識。Trigger when the user asks to generate a 3D model/asset from an image or text, or mentions Hunyuan3D. Note: requires a GPU; this VM has none, so this skill is guidance for GPU machines (e.g. the user's Mac or a cloud GPU), not a runnable install here.
---

# Hunyuan3D-2 の使い方（GPU必須・このVMでは実行不可）

画像1枚（またはテキスト）から、形状生成（Hunyuan3D-DiT）とテクスチャ生成（Hunyuan3D-Paint）の2段でテクスチャ付き3Dメッシュを作る生成モデル。公式リポジトリ `Tencent-Hunyuan/Hunyuan3D-2`。

## 実行要件
- NVIDIA GPU と CUDA が必須級（形状生成だけでも相応の VRAM が必要）。この VM は GPU なしのため実行できない。
- 実行先の候補：ユーザーの Mac（MPS 対応は限定的）、またはクラウド GPU。
- モデルのライセンスは Tencent Hunyuan の独自ライセンス（商用条件に制限あり）。使う前にライセンス本文を確認すること。

## 使い方の要点（GPU 機での手順）
- 公式の推論パイプライン（`hy3dgen` パッケージ）で画像→メッシュ生成→テクスチャ付与。
- 出力は glb/obj 等。Blender や Three.js へ持ち込んで使うのが定番。
- 代替の軽量ルート：TRELLIS（`trellis` スキル）も画像→3D生成で、用途で使い分ける。

## この環境での扱い
- スキルは知識のみ。生成が必要になったら、実行先（GPU 機）をユーザーと決めてから進める。生成AIで作った3Dは「実在の再現」ではなくアセット生成用途に限る（実測・写真ベースが正のプロジェクトには混ぜない）。

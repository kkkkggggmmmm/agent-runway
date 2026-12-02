---
name: framepack
description: FramePack（lllyasviel/FramePack）— 次フレーム予測の仕組みで、6GB級のGPUメモリでも長尺のAI動画生成を可能にするフレームワークの知識。Trigger when the user mentions FramePack or wants long AI video generation on modest GPU hardware. Requires an NVIDIA GPU; this VM has none.
---

# FramePack の使い方（GPU必須・このVMでは実行不可）

lllyasviel による動画生成フレームワーク（Apache-2.0）。入力フレームの文脈を圧縮して次フレームを予測する方式で、ノートPC級 GPU（VRAM 6GB 程度）でも長尺（数十秒〜）の動画生成を狙えるのが売り。

## 実行要件
- NVIDIA GPU 必須（最低ラインが低いだけで、GPU 自体は要る）。この VM は GPU なしのため導入していない。
- ベースモデルは HunyuanVideo 系。モデル側のライセンスにも注意。

## 使い方の要点（GPU 機での手順）
- 公式の GUI（gradio）で画像を入力し、プロンプトで動きを指定して生成するのが基本ルート。
- 長尺生成では「ティーザー」的な短い動きの連鎖として設計すると破綻しにくい。
- Wan 2.1 との使い分け：短い高品質クリップは Wan、長尺を小さな GPU で回すなら FramePack。

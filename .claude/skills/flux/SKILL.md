---
name: flux
description: FLUX（black-forest-labs/flux）— Black Forest Labs の画像生成モデル FLUX.1 の公式推論リポジトリに関する知識。Trigger when the user mentions FLUX, wants text-accurate image generation, or asks about open image models. Local inference needs a GPU; API route also exists.
---

# FLUX の使い方（ローカル推論はGPU必須）

Black Forest Labs の画像生成モデル FLUX.1 系の公式推論リポジトリ（Apache-2.0、モデルウェイト側はモデルごとのライセンスに従う）。文字の描画が比較的正確なことで知られる。

## モデルの系統
- FLUX.1 [pro]：API 専用（最高品質）。
- FLUX.1 [dev]：オープンウェイト（非商用ライセンス）。ローカル推論は GPU 必須。
- FLUX.1 [schnell]：Apache-2.0、高速・軽量。ローカルでも比較的現実的だが、それでも GPU 前提。

## この環境での状態
- この VM は GPU なしのため、ローカル推論は導入していない。
- 画像生成そのものは既存のメディア生成ツールで足りる場面が多い。FLUX が要るのは、特定モデルの画風・文字精度を再現性をもって使いたい場合で、その際は API ルート（BFL 公式 API）か GPU 機での実行をユーザーと決める。
- ComfyUI 経由で FLUX を回す構成も一般的（`comfyui` スキル参照）。

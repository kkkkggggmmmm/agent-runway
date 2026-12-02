---
name: trellis
description: TRELLIS（microsoft/TRELLIS）— テキストや画像から構造化3D潜在表現（SLat）経由で高品質な3Dアセット（メッシュ／ガウシアン／Radiance Field）を生成するモデルの知識。Trigger when the user asks for text/image-to-3D asset generation or mentions TRELLIS. Requires a GPU; this VM has none, so this is guidance for GPU machines.
---

# TRELLIS の使い方（GPU必須・このVMでは実行不可）

Microsoft の画像／テキスト→3D生成モデル（MIT）。Structured Latents（SLat）という統一表現から、メッシュ・3Dガウシアン・Radiance Field など複数形式で出力できるのが特徴。公式リポジトリ `microsoft/TRELLIS`。

## 実行要件
- NVIDIA GPU（CUDA）必須。この VM は GPU なしのため実行できない。
- 実行先はユーザーの GPU 機またはクラウド GPU。セットアップは公式 README の conda 環境手順に従う。

## 使い方の要点（GPU 機での手順）
- 画像入力が基本ルート（背景除去済みの単体被写体画像が安定）。テキスト入力も可。
- 出力形式を選べる：glb メッシュが他ツール連携では扱いやすい。
- Hunyuan3D-2 との違い：TRELLIS は表現の汎用性（ガウシアン等）が強み、Hunyuan はテクスチャ品質と実用パイプラインが強み。

## この環境での扱い
- 知識のみのスキル。生成は GPU 機の手配が決まってから。生成アセットは実在再現系プロジェクト（写真・実測ベース）には混ぜない。

---
name: wan-video
description: Wan 2.1（Wan-Video/Wan2.1）— オープンな大規模動画生成モデル群の知識。Trigger when the user mentions Wan, Wan2.1/Wan2.2, or wants locally-runnable text/image-to-video generation. Requires a GPU; this VM has none, so this is guidance for GPU machines.
---

# Wan 2.1 の使い方（GPU必須・このVMでは実行不可）

Alibaba 系のオープン動画生成モデル Wan の公式リポジトリ（Apache-2.0）。テキスト→動画、画像→動画など複数タスクのモデルが公開されている。

## 実行要件
- NVIDIA GPU 必須。小型の 1.3B モデルでも VRAM 約8GB 級、14B モデルは遥かに大きい。
- この VM は GPU なしのため導入していない（メモのみだったものをスキル化）。
- 実行先はユーザーの GPU 機かクラウド GPU。ComfyUI 経由のワークフローも一般的（`comfyui` スキル参照）。

## 使い方の要点（GPU 機での手順）
- タスクに合うモデル（t2v / i2v、パラメータ規模）を選び、公式の推論スクリプトか ComfyUI で実行する。
- 生成動画は「雰囲気のリファレンス」用途が中心。実在の場所・物の再現が求められるプロジェクトでは、生成動画を実物として扱わない。

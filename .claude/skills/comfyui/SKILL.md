---
name: comfyui
description: ComfyUI（Comfy-Org/ComfyUI）— ノードベースで拡散モデルの生成パイプライン（画像・動画）を組む GUI／API バックエンドの知識。Trigger when the user mentions ComfyUI, node-based generation workflows, or wants a reusable image/video generation pipeline. GPU-oriented; this VM has no GPU, so treat as guidance plus API knowledge, not a local install.
---

# ComfyUI の使い方（GPU前提・このVMでは未取得）

拡散モデルの推論をノードグラフで組む生成基盤（GPL-3.0）。リポジトリは旧 `comfyanonymous/ComfyUI` から `Comfy-Org/ComfyUI` に移転している。

## 概要
- ワークフローは JSON で保存・再利用でき、HTTP API（`/prompt` 等）からも実行できるため、エージェントからの自動実行と相性が良い。
- 対応モデルは広い：SD 系、FLUX、Wan、Hunyuan 系動画モデルなどもノード経由で使える。
- カスタムノードの生態系が大きい反面、出所不明のノードはコード実行を伴うので導入前に中身を確認する。

## この環境での状態
- この VM は GPU なし・ComfyUI 未取得。CPU 実行は実用速度にならないため、ローカル導入はしていない。
- 生成が必要な場合は、ユーザーの GPU 機かクラウド GPU で ComfyUI を立て、API 経由で叩く構成が現実的。
- 画像1枚の生成だけなら、既存のメディア生成ツールの方が早い。ComfyUI が要るのは「同じワークフローを繰り返し回す」「モデルや制御を細かく指定する」場合。

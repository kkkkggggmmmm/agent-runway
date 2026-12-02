---
name: sam2
description: SAM 2（facebookresearch/sam2）— Meta の Segment Anything Model 2。画像と動画の両方で、点やボックスの指定からオブジェクトをフレーム単位で切り抜く（セグメンテーション）モデルの知識と使い方。Trigger when the user wants to cut out/mask an object in a video or image, track a region across frames, or mentions SAM 2 / Segment Anything.
---

# SAM 2 の使い方

Meta のセグメンテーションモデル SAM 2（Apache-2.0）。画像だけでなく動画でも、最初に点やボックスで対象を指定すると全フレームにわたってマスクを伝播できる。動画編集では「特定の物だけ切り抜く・ぼかす・差し替える」の前処理に使う。

## この環境での状態
- この VM には未導入。推論は GPU が快適だが、小さいモデル（tiny/small）は CPU でも短いクリップなら試せる。
- 導入する場合は `~/workspace/python-tools/` 配下に venv を作り、公式リポジトリの手順でチェックポイントを取得する（ダウンロード前にユーザーへ確認）。

## 使い方の要点
- Python API：`SAM2VideoPredictor` でフレーム列にプロンプト（点／ボックス）を与え、`propagate_in_video` でマスク列を得る。
- 画像だけなら `SAM2ImagePredictor`。自動全抽出（automatic mask generator）もあるが、動画編集用途では対象指定が基本。
- 出力マスクは FFmpeg や Remotion 側の合成に渡す（マスクをアルファ付き連番画像や動画として書き出す）。

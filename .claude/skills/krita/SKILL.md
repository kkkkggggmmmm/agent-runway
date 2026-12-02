---
name: krita
description: Krita — デジタルペイントの定番デスクトップアプリで、フレームアニメーション機能も持つ。Python スクリプトとコマンドライン書き出しにも対応。Trigger when the user mentions Krita, digital painting for animation frames, or hand-drawn textures/frames. Desktop app; not installed in this VM.
---

# Krita の知識（デスクトップアプリ）

イラスト・漫画制作の定番ペイントソフトで、アニメーション用のタイムラインとオニオンスキンも備える。アニメーションの「絵を描く」工程の主役。

## この環境での状態
- デスクトップ GUI アプリのため、この VM には導入していない（スキルは知識のみ）。
- 特記事項：Krita はコマンドラインでの書き出し（画像変換・エクスポート）や Python スクリプトに対応するため、ユーザーのマシンに導入済みなら定型処理の自動化は可能。
- 描いたフレームの合成・動画化は FFmpeg／Remotion、動きの設計は OpenToonz や Synfig と役割分担する。

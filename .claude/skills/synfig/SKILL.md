---
name: synfig
description: Synfig Studio — ベクターの切り抜きパーツとボーン（リグ）でアニメーションを作るデスクトップアプリの知識。コマンドラインでのレンダリングも可能。Trigger when the user mentions Synfig, cut-out animation, or bone-rigged 2D animation. Desktop app; not installed in this VM.
---

# Synfig の知識（デスクトップアプリ）

ベクター図形をパーツに分け、ボーンでリグを組んで動かす「切り抜きアニメーション」が得意な2Dアニメーションソフト。トゥイーンは自動補完が中心で、手描きフレーム数を抑えて動画を作れる。

## この環境での状態
- デスクトップ GUI アプリのため、この VM には導入していない（スキルは知識のみ）。
- 特記事項：Synfig はコマンドライン実行（synfig バイナリで .sif ファイルをレンダリング）に対応しており、ユーザーのマシンに導入済みならヘッドレス書き出しの自動化は可能。
- Web 向けの軽量ベクターアニメーションなら Glaxnimate／Lottie 系、コード制御なら Scene.js 等と使い分ける。

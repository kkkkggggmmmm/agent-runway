---
name: opentoonz
description: OpenToonz — 手描きセルアニメーションのプロ仕様デスクトップアプリ（Toonz のオープンソース版）の知識。Trigger when the user mentions OpenToonz, cel animation, or hand-drawn 2D animation production. Desktop app: install on the user's own machine; not runnable in this VM.
---

# OpenToonz の知識（デスクトップアプリ）

Studio Ghibli などが使った Toonz の流れを汲む、本格的な手描き2Dアニメーション制作ソフト。ラスターとベクターの両系統の作画、スキャン取り込み、撮影（コンポジット）、エフェクトまでを1本で担う。

## この環境での状態
- デスクトップ GUI アプリのため、この VM には導入していない（スキルは知識のみ）。
- 使う場合はユーザーの Mac/PC に公式配布版を入れる。プロジェクトファイルや書き出し（連番画像・動画）は FFmpeg や Remotion 側の工程とつなげられる。
- 動画の最終合成は Remotion／FFmpeg、Web での動き付けは GSAP 等と役割分担する。

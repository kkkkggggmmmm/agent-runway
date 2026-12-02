---
name: glaxnimate
description: Glaxnimate — ベクターパスをアニメーション化し、Lottie や SVG で書き出すデスクトップエディタ（KDE プロジェクト）の知識。Trigger when the user mentions Glaxnimate or wants a GUI editor for Lottie/SVG vector animation. Desktop app; main development is on KDE Invent (GitLab), GitHub is a mirror. Not installed in this VM.
---

# Glaxnimate の知識（デスクトップアプリ）

ベクターアニメーション専用のエディタ。Lottie（JSON／dotLottie）やアニメーション SVG の読み書きに強く、「コードではなく GUI で Lottie を作りたい」ときの選択肢。

## この環境での状態
- デスクトップ GUI アプリのため、この VM には導入していない（スキルは知識のみ）。
- 開発の本拠地は KDE の GitLab（invent.kde.org）で、GitHub 側はミラー。導入する場合は公式サイトの配布を使う。
- 作った Lottie の再生は lottie-web／dotlottie-web、コード側の制御は GSAP 等とつなげる。

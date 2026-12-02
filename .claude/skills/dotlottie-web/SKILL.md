---
name: dotlottie-web
description: dotLottie Web（@lottiefiles/dotlottie-web）— .lottie 形式（ZIP 化された Lottie）の再生プレイヤー。WASM ベースで高速・軽量。部品ライブラリ template に導入済み。Trigger when the user wants to play .lottie files, needs a faster/smaller Lottie player than lottie-web, or mentions dotLottie.
---

# dotLottie Web の使い方

Lottie アニメーションの新形式 `.lottie`（アセットを同梱した ZIP 形式）を再生する公式プレイヤー。レンダラーが WASM（dotLottie-rs）で動くため、lottie-web より高速で、状態遷移やインタラクション（ホバーで再生など）の API も持つ。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `@lottiefiles/dotlottie-web` ^0.83.2 を導入済み。
- 従来の JSON 形式 Lottie は `lottie-web` スキルが担当。形式で使い分ける。

## 使い方の要点
```js
import { DotLottie } from '@lottiefiles/dotlottie-web';
new DotLottie({ autoplay: true, loop: true, canvas: document.querySelector('#canvas'), src: 'animation.lottie' });
```
- Web コンポーネント版（`<dotlottie-player>`）もある。
- .lottie への変換は LottieFiles のツールやデザインツール側の書き出しで行う。

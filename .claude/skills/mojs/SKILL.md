---
name: mojs
description: mo.js（@mojs/core）— 図形のバーストや弾けるようなモーションを得意とする JavaScript アニメーションライブラリ。部品ライブラリ template に導入済み。Trigger when the user wants burst/particle-like shape animations, celebratory UI effects, or mentions mo.js.
---

# mo.js の使い方

宣言的に図形アニメーションを作るライブラリ。特に「バースト」（中心から図形が弾けて飛ぶ演出）とシェイプのモーフィングが看板機能。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `@mojs/core` ^1.3.0 を導入済み。

## 使い方の要点
```js
import mojs from '@mojs/core';
const burst = new mojs.Burst({ left: 0, top: 0, radius: { 0: 100 }, count: 8 });
burst.replay();
```
- `mojs.Html` で DOM 要素、`mojs.Shape` で図形、`Timeline` で連結できる。
- 用途は短い祝福・強調エフェクトが中心。ページ全体のモーション設計には GSAP や Motion を本線にし、mo.js はアクセントに使うのが合う。

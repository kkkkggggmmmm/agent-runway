---
name: laxjs
description: lax.js — スクロールに連動して要素を動かす軽量ライブラリ。部品ライブラリ template に導入済み。Trigger when the user wants simple scroll-driven animations (parallax, fade/slide on scroll) with minimal setup, or mentions lax.js.
---

# lax.js の使い方

スクロール位置に応じて要素の transform や opacity を変える、軽量なスクロールアニメーションライブラリ。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `lax.js` ^2.0.3 を導入済み。

## 使い方の要点（v2 系）
```js
import lax from 'lax.js';
window.onload = () => {
  lax.init();
  lax.addDriver('scrollY', () => window.scrollY);
  lax.addElements('.fade-in', { scrollY: { elInY: 0, elOutY: 200, opacity: [[0, 1]] } });
};
```
- HTML 属性ベースのプリセット指定もできる。
- 複雑なスクロール演出（ピン留め、シーケンス）は GSAP ScrollTrigger の守備範囲。lax.js は「軽くパララックスやフェードを付けたい」ときの選択肢。

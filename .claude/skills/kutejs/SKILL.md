---
name: kutejs
description: KUTE.js — SVG パスのモーフィングを中心にした軽量トゥイーンエンジン。部品ライブラリ template に導入済み。Trigger when the user wants SVG path morphing or lightweight tweens without a big animation framework, or mentions KUTE.js.
---

# KUTE.js の使い方

SVG のパス形状を別の形状へ滑らかに変形させる「モーフ」が看板のトゥイーンライブラリ。スクロール連動やテキスト効果などのモジュールも分かれている。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `kute.js` ^2.2.6 を導入済み。

## 使い方の要点
```js
import KUTE from 'kute.js';
KUTE.fromTo('#path1', { path: '#path1' }, { path: '#path2' }, { duration: 1000 }).start();
```
- モーフする2つのパスはアンカーポイントの数が近いほど綺麗に変形する（パス設計側の工夫が要る）。
- 汎用トゥイーンだけなら GSAP で足りる場面が多い。KUTE.js の出番は SVG モーフそのものが要件のとき。

---
name: regl
description: regl — WebGL を関数型の薄いラッパーで扱うライブラリ。GPU パーティクルやシェーダー中心の描画に向く。部品ライブラリ template に導入済み。Trigger when the user wants raw WebGL with less boilerplate, GPU particles, or custom shader rendering, or mentions regl.
---

# regl の使い方

WebGL の状態管理やボイラープレートを肩代わりする薄いラッパー。「コマンド」を宣言的に定義して描く関数型スタイルが特徴で、シェーダー中心の表現や GPU パーティクルで真価を発揮する。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `regl` ^2.1.1 を導入済み。

## 使い方の要点
```js
import createREGL from 'regl';
const regl = createREGL();
const draw = regl({
  frag: `precision mediump float; void main(){ gl_FragColor = vec4(1.0); }`,
  vert: `attribute vec2 position; void main(){ gl_Position = vec4(position, 0, 1); }`,
  attributes: { position: [[-1, -1], [1, -1], [0, 1]] },
  count: 3
});
regl.frame(() => { regl.clear({ color: [0, 0, 0, 1] }); draw(); });
```
- 3D シーン全体を組むなら Three.js や OGL の方が速い。regl は「生 WebGL の自由度が欲しいが定型コードは減らしたい」ときの選択肢。

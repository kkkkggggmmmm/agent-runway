---
name: aframe
description: A-Frame — HTML のようなマークアップで WebXR（VR/AR）シーンを組めるフレームワーク。内部は Three.js。部品ライブラリ template に導入済み。Trigger when the user wants a VR/AR scene, a spatial 3D experience declaratively, or mentions A-Frame.
---

# A-Frame の使い方

`<a-scene>` のようなカスタム要素で3D/VRシーンを宣言的に書けるフレームワーク。エンティティ＋コンポーネント設計で、Three.js の上に構築されている。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `aframe` ^1.8.0 を導入済み。

## 使い方の要点
```html
<script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
<a-scene>
  <a-box position="-1 0.5 -3" rotation="0 45 0" color="#4CC3D9"></a-box>
  <a-sky color="#ECECEC"></a-sky>
</a-scene>
```
- アニメーションは `animation` コンポーネントで属性に付けられる。
- npm 経由でバンドルする場合は `import 'aframe'` で読み込む。
- 細かい制御や大規模シーンは Three.js 直接の方が向く。A-Frame は「空間シーンを素早く試す・VR で見せる」用途が本線。

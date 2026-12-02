---
name: ogl
description: OGL — Three.js よりずっと小さい、最小構成の WebGL ライブラリ（oframe）。シェーダー演出や軽い3Dシーンに向く。部品ライブラリ template に導入済み。Trigger when the user wants a lightweight WebGL scene or shader effect without Three.js's size, or mentions OGL.
---

# OGL の使い方

WebGL の最小限の抽象化だけを提供する軽量ライブラリ。ヒーローセクションのシェーダー背景や、軽い3Dオブジェクト表示など「Three.js を入れるほどではない」場面で使われる。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `ogl` ^1.0.11 を導入済み。

## 使い方の要点
```js
import { Renderer, Camera, Transform, Program, Mesh, Triangle } from 'ogl';
const renderer = new Renderer();
const gl = renderer.gl;
document.body.appendChild(gl.canvas);
const geometry = new Triangle(gl);
const program = new Program(gl, { vertex, fragment });
const mesh = new Mesh(gl, { geometry, program });
requestAnimationFrame(function update(){ requestAnimationFrame(update); renderer.render({ scene: mesh }); });
```
- クラス構成は Three.js に似ているため移行しやすい。本格的な3D（モデル読み込み、物理、ポストプロセス）は Three.js 系スキル群を使う。

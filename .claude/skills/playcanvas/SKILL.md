---
name: playcanvas
description: PlayCanvas Engine — WebGL/WebGPU のオープンソースゲームエンジン。キャラクターアニメーションのブレンドやインタラクティブ3Dをブラウザで動かす。部品ライブラリ template に導入済み。Trigger when the user wants a browser game/interactive 3D scene with an entity-component engine, skeletal animation blending, or mentions PlayCanvas.
---

# PlayCanvas の使い方

ブラウザ向けの本格ゲームエンジン（MIT）。エンティティ＋コンポーネント構成で、スケルタルアニメーションのブレンド（AnimComponent / ステートグラフ）や物理、パーティクルまでエンジン内に揃う。エディタ（クラウド）とエンジン単体（npm）の両方の使い方がある。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `playcanvas` ^2.24.3（エンジン本体）を導入済み。

## 使い方の要点
```js
import * as pc from 'playcanvas';
const app = new pc.Application(canvas, {});
app.start();
const entity = new pc.Entity();
entity.addComponent('model', { type: 'box' });
app.root.addChild(entity);
```
- Three.js との使い分け：シーン描画や可視化は Three.js、ゲームとしてのアニメーション状態管理や物理まで要るなら PlayCanvas。
- アセット（glTF 等）は外部ファイルとして読み込む設計。大きなプロジェクトでは PlayCanvas エディタ側の管理も検討する。

---
name: pts
description: Pts — 幾何学・数学的なビジュアルを Canvas/SVG でアニメーションさせるための TypeScript フレンドリーなライブラリ。部品ライブラリ template に導入済み。Trigger when the user wants generative/geometric animation, data-driven visuals, or mentions Pts.
---

# Pts の使い方

点・線・円などの幾何学プリミティブと、物理・数学のヘルパーを備えたジェネラティブ表現向けライブラリ。Canvas と SVG の両方に出せる。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `pts` ^1.0.3 を導入済み。

## 使い方の要点
```js
import { CanvasSpace, Form, Pt } from 'pts';
const space = new CanvasSpace('#canvas').setup({ bgcolor: '#111' });
const form = space.getForm();
space.add((time, ftime) => { /* 毎フレーム描画 */ });
space.bindMouse().play();
```
- `Pt`、`Group`、`Geom`、`Num` などの数学ユーティリティが核。アルゴリズミックな背景アニメーションやデータ可視化の土台に向く。

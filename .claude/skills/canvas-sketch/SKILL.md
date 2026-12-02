---
name: canvas-sketch
description: canvas-sketch — ジェネラティブアートのスケッチを書き、PNG や動画として高品質に書き出すためのフレームワーク（mattdesl 作）。部品ライブラリ template に導入済み。Trigger when the user wants generative art/code art with print or video export, looping sketches, or mentions canvas-sketch.
---

# canvas-sketch の使い方

クリエイティブコーディングのスケッチ管理フレームワーク。単位（cm/inch、DPI）やループ再生、PNG／MP4 書き出しなど「作品として出す」ための周辺機能が揃っているのが特徴。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `canvas-sketch` ^0.7.8 を導入済み。
- 動画書き出しは内部で FFmpeg を使う（この VM には FFmpeg 導入済み）。

## 使い方の要点
```js
import canvasSketch from 'canvas-sketch';
const settings = { dimensions: [2048, 2048], animate: true, duration: 5, fps: 30 };
const sketch = ({ context, width, height }) => {
  return ({ context, width, height, playhead }) => { /* playhead は 0..1 のループ進行 */ };
};
canvasSketch(sketch, settings);
```
- 開発は `canvas-sketch` CLI で起動し、ブラウザ上で Ctrl+S で書き出す運用が基本。
- ループ動画の書き出しは Remotion とは別系統の「コードアート専用」ルートとして使い分ける。

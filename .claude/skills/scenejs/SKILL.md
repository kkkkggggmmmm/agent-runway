---
name: scenejs
description: Scene.js（scenejs）— CSSアニメーションをキーフレームとタイムラインで精密に制御するライブラリ（daybrush 作）。部品ライブラリ template に導入済み。Trigger when the user wants timeline-controlled CSS keyframe animation, animated text/lettering sequences, or mentions Scene.js.
---

# Scene.js の使い方

CSS のプロパティアニメーションを「シーン（場面）」単位で組み立て、再生位置をフレーム単位で制御できるライブラリ。文字を1文字ずつ動かすようなシーケンス演出が得意。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `scenejs` ^1.10.3 を導入済み。

## 使い方の要点
```js
import Scene from 'scenejs';
const scene = new Scene({ '.item': { 0: { opacity: 0 }, 1: { opacity: 1 } } }, { selector: true });
scene.play();
```
- 再生・一時停止・シークが API で制御でき、動画書き出し（録画系の連携）とも相性がよい。
- 似た用途の GSAP との使い分け：DOM/CSS のキーフレーム演出なら Scene.js、複雑なタイムラインとプラグイン生態系なら GSAP。

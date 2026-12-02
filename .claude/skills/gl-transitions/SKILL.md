---
name: gl-transitions
description: GL Transitions — GLSL で書かれた画面遷移（トランジション）エフェクトの定義集。動画編集や WebGL シーンの場面転換に使う。部品ライブラリ template に導入済み。Trigger when the user wants shader-based transitions between scenes/videos, or mentions GL Transitions / gl-transitions.
---

# GL Transitions の使い方

gl-transitions.com で共有されている、GLSL シェーダーによるトランジション（フェード、ワイプ、歪み系など）の定義コレクション。各トランジションは `{ name, glsl, defaultParams }` の形で配布され、描画側（WebGL キャンバスや動画レンダラー）が2つのテクスチャと進行度 progress を渡して使う。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `gl-transitions` ^3.5.0 を導入済み（定義集のみ。描画ラッパーは別途必要）。

## 使い方の要点
```js
import transitions from 'gl-transitions';
const t = transitions.find(t => t.name === 'crosswarp');
// t.glsl をフラグメントシェーダーに組み込み、progress と2枚のテクスチャを渡して描画する
```
- WebGL での実行は regl や素の WebGL、動画側では Remotion と WebGL キャンバスの組み合わせなどで行う。
- CSS トランジションとは別物（あくまでシェーダーで2画面を混ぜる仕組み）と理解しておく。

---
name: excalidraw
description: 手書き風の図・フロー・ワイヤーフレームを描く／埋め込むときに使う。部品ライブラリ template に導入済み。
---

# Excalidraw

手書き風ダイアグラム／ワイヤーフレームの描画ライブラリ。部品ライブラリ `template/` に `@excalidraw/excalidraw` 導入済み。

## React への埋め込み
```tsx
import { Excalidraw } from "@excalidraw/excalidraw";
import "@excalidraw/excalidraw/index.css";
<div style={{ height: "600px" }}><Excalidraw initialData={{ elements, appState }} /></div>
```
- 親要素に高さが必須（デフォルトでは広がらない）。
- シーンは `elements`（配列）と `appState` の JSON で表現でき、プログラムから図を生成して渡せる。AI に図を描かせる用途では、この JSON を組み立てて渡すのが確実。
- 図の共有・永続化は elements の JSON 保存で足りる。画像化は `@excalidraw/utils` の `exportToSvg` / `exportToBlob`。

## 注意
- フォント（手書き風）は CSS と一緒に読み込まれる。SSR では dynamic import（ssr: false）にする。
- 正式な設計図ではなく「スケッチ」が役割。本番 UI の図面には使わない。

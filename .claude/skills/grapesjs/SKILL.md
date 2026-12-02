---
name: grapesjs
description: ドラッグ＆ドロップ式のビジュアルページ／レイアウトビルダーを組み込むときに使う。部品ライブラリ template に導入済み。
---

# GrapesJS

ビジュアルエディタ（ページビルダー）のフレームワーク。部品ライブラリ `template/` に `grapesjs` 導入済み。

## 最小構成
```ts
import grapesjs from "grapesjs";
import "grapesjs/dist/css/grapes.min.css";
const editor = grapesjs.init({
  container: "#gjs",
  fromElement: true,
  storageManager: false,
  plugins: [],
});
```
- 生成物は HTML＋CSS（`editor.getHtml()` / `editor.getCss()`）。公開側はその静的出力をそのまま使う。
- ブロック（部品）は `editor.BlockManager.add(id, { label, content })`、独自コンポーネント型は `editor.DomComponents.addType` で追加する。
- 保存先は `storageManager` に local／remote を設定。remote は自分の API に POST する形。

## 注意
- エディタ本体は管理画面側の道具。閲覧者向けページにエディタをそのまま出さない。
- React では useEffect 内で init し、StrictMode の二重マウントで二重初期化しないようクリーンアップ（`editor.destroy()`）を入れる。

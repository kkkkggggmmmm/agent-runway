---
name: base-ui
description: スタイル未適用の高品質プリミティブ（MUI チーム製）を自分のデザインで仕上げるときに使う。部品ライブラリ template に導入済み。
---

# Base UI

MUI チーム製の無地（headless）コンポーネント集。部品ライブラリ `template/` に `@base-ui/react` 導入済み。

## 使い方
```tsx
import { Dialog } from "@base-ui/react/dialog";
<Dialog.Root>
  <Dialog.Trigger className="btn">開く</Dialog.Trigger>
  <Dialog.Portal>
    <Dialog.Backdrop className="backdrop" />
    <Dialog.Popup className="popup"><Dialog.Title>タイトル</Dialog.Title></Dialog.Popup>
  </Dialog.Portal>
</Dialog.Root>
```
- パーツ構成は Radix に近い（Root／Trigger／Portal／Popup）。状態は `data-open`、`data-closed` 等の data 属性と CSS 変数（`--anchor-width` 等）で装飾する。
- アニメーションは CSS transitions／keyframes 前提。終了時のマウント保持も data 属性で扱う。
- フォーム部品（Field、Select、Slider、NumberField 等）が厚く、検証連携も内蔵側にある。

## 注意
- Radix（template の既定）と役割が重なる。新規でどちらかに寄せる案件用で、既存 Radix 実装の置換はしない。
- パッケージ名は現行 `@base-ui/react`（旧 `@base-ui-components/react` から改名）。

---
name: vaul
description: モバイル向けのスワイプで閉じられるドロワー／ボトムシートを実装するときに使う。部品ライブラリ template に導入済み。
---

# Vaul

スワイプ操作のドロワー（ボトムシート）コンポーネント。部品ライブラリ `template/` に `vaul` 導入済み。Radix Dialog の上に構築されている。

## 基本形
```tsx
import { Drawer } from "vaul";
<Drawer.Root>
  <Drawer.Trigger>開く</Drawer.Trigger>
  <Drawer.Portal>
    <Drawer.Overlay className="fixed inset-0 bg-black/40" />
    <Drawer.Content className="fixed bottom-0 inset-x-0">
      <Drawer.Title>タイトル</Drawer.Title>
    </Drawer.Content>
  </Drawer.Portal>
</Drawer.Root>
```
- スナップポイントは `snapPoints`（例：[0.4, 1]）。背景のスケール効果は `shouldScaleBackground`（親に `vaul-drawer-wrapper` 属性）。
- 入れ子ドロワーは `Drawer.NestedRoot`。方向は `direction="right"` 等で右シートにもできる。

## 注意
- デスクトップ主体の画面では通常の Dialog（Radix／Base UI）で足りる。Vaul はモバイル体験を重視する画面専用。
- コンテンツ側のスクロールとスワイプの競合に注意（スクロール領域はドロワー内側に閉じる）。

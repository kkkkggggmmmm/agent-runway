---
name: phosphor-icons
description: 統一感のあるアイコンセット（6ウェイト）を React で使うときに使う。部品ライブラリ template に導入済み。
---

# Phosphor Icons

アイコンセット（thin／light／regular／bold／fill／duotone の6ウェイト）。部品ライブラリ `template/` に `@phosphor-icons/react` 導入済み。

## 使い方
```tsx
import { House, MagnifyingGlass, Heart } from "@phosphor-icons/react";
<House size={24} weight="bold" color="currentColor" />
```
- ウェイトを画面ごとに揃えると統一感が出る。本文 UI は regular／bold、強調は fill が定番。
- `IconContext` で size／weight／color を一括既定化できる。
- Web フォント版や素の SVG 版もあるが、この環境では React 版を使う。

## 注意
- template の既定アイコンは lucide-react。案件ごとにどちらか一方に統一し、混在させない（線の太さと角の処理が違うため並べると違和感が出る）。
- 個別 import ならツリーシェイキングが効く。一括 import は避ける。

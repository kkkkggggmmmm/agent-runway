---
name: react-aria
description: アクセシビリティ（キーボード操作・フォーカス・ARIA）を正しく実装した操作部品を自前スタイルで組むときに使う。部品ライブラリ template に導入済み。
---

# React Aria

Adobe 製のアクセシビリティ基盤。部品ライブラリ `template/` に `react-aria-components` 導入済み（adobe/react-spectrum リポジトリ由来）。

## 使い方
```tsx
import { Button, Dialog, DialogTrigger, Modal, Heading } from "react-aria-components";
<DialogTrigger>
  <Button>開く</Button>
  <Modal><Dialog><Heading slot="title">タイトル</Dialog></Modal>
</DialogTrigger>
```
- スタイルは完全に自前（className／data 属性セレクタで当てる）。状態は `data-[hovered]`、`data-[pressed]`、`data-[focus-visible]` 等で参照できる。
- hooks だけ使う場合は `react-aria` の `useButton`、`useDialog` 等を自作コンポーネントに被せる。
- 日付・数値・国際化は `@internationalized/date` 等の姉妹パッケージが担う。

## 注意
- 見た目は一切付いてこない。「a11y は担保したいがデザインは独自」という案件専用。手早く見た目まで要るなら Mantine／Chakra を選ぶ。
- 同じ Adobe の React Spectrum（スタイル付き）と混同しない。こちらは無地のプリミティブ側。

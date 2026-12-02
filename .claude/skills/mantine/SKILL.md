---
name: mantine
description: 洗練された React コンポーネント一式で管理画面やアプリ UI を素早く組むときに使う。部品ライブラリ template に導入済み。
---

# Mantine

React コンポーネントライブラリ（100以上のコンポーネント＋hooks）。部品ライブラリ `template/` に `@mantine/core` と `@mantine/hooks` 導入済み。

## 導入
```tsx
import "@mantine/core/styles.css";
import { MantineProvider, createTheme } from "@mantine/core";
<MantineProvider theme={createTheme({ primaryColor: "blue" })}><App /></MantineProvider>
```
- フォームは `@mantine/form`、日付は `@mantine/dates`、通知は `@mantine/notifications`（必要時に追加導入）。
- テーマは `createTheme` で色・半径・フォントを一元管理。CSS 変数ベースなのでダークモードは `defaultColorScheme` と属性で切り替わる。
- hooks（useDisclosure、useDebouncedValue 等）は単体でも便利。

## 注意
- 既定の見た目が強い。ブランド案件では theme と各コンポーネントの `styles`/`classNames` で寄せる前提で使う。
- shadcn／Radix 系（template の既定）と思想が違う。1プロジェクトで混在させず、Mantine を選んだら Mantine で統一する。

---
name: chakra-ui
description: アクセシビリティに配慮したコンポーネントをテーマ駆動で組むときに使う。部品ライブラリ template に導入済み。
---

# Chakra UI（v3）

テーマ駆動の React コンポーネントライブラリ。部品ライブラリ `template/` に `@chakra-ui/react` と `@emotion/react` 導入済み。

## 導入（v3）
```tsx
import { ChakraProvider, createSystem, defaultConfig } from "@chakra-ui/react";
const system = createSystem(defaultConfig, { theme: { tokens: { colors: { brand: { value: "#0f62fe" } } } } });
<ChakraProvider value={system}><App /></ChakraProvider>
```
- v3 は `extendTheme` ではなく `createSystem`＋レシピ（recipe）の体系。v2 の記法（`theme` prop、`ChakraProvider theme=`）は使えないので注意。
- style props（`bg`、`p`、`fontSize` 等）で素早く組める。アイコンは別途 `@chakra-ui/icons` か lucide-react を使う。
- 色モードは `next-themes` 連携（ColorModeProvider）が公式の推奨経路。

## 注意
- Emotion 依存のため実行時 CSS 生成のコストがある。大規模な公開 LP では Mantine や shadcn 系と比べて検討する。
- v2 前提の記事・コードが検索に混ざる。API は v3 の公式ドキュメントで確認する。

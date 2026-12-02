---
name: unocss
description: ユーティリティCSSをオンデマンド生成したいとき、Tailwind の代替・併用を検討するときに使う。部品ライブラリ template に導入済み。
---

# UnoCSS

オンデマンド型の原子CSSエンジン。部品ライブラリ `template/` に `unocss` 導入済み。Tailwind と文法互換のプリセットが使える。

## 導入（Vite の例）
```ts
// vite.config.ts
import UnoCSS from "unocss/vite";
export default { plugins: [UnoCSS()] };
// uno.config.ts
import { defineConfig, presetUno, presetAttributify, presetIcons } from "unocss";
export default defineConfig({ presets: [presetUno(), presetAttributify(), presetIcons()] });
// エントリで import "virtual:uno.css";
```
- Tailwind 相当のプリセットが本体。導入版（v66 系）では Tailwind v4 相当は `presetWind4`、v3 相当は `presetWind3` で、`presetUno` はその別名として残っている。クラス名は Tailwind の知識がそのまま使える。
- `presetAttributify` で `bg="blue-500"` のような属性記法も可能。`presetIcons` は Iconify のアイコンをクラスで使える。
- 独自ユーティリティは uno.config の `shortcuts` と `theme` で定義する。

## 注意
- この環境の標準は Tailwind CSS v4（template の既定）。UnoCSS は「生成が速い／属性記法が欲しい」案件で選び、1プロジェクト内で Tailwind と混在させない。
- 動的に組み立てるクラス名は走査で拾えない。完全なクラス文字列をソース内に残す。

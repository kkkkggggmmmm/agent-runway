---
name: daisyui
description: Tailwind にコンポーネントクラスとテーマ切替を足して素早く見た目を作るときに使う。部品ライブラリ template に導入済み。
---

# daisyUI（v5）

Tailwind CSS のコンポーネントクラス集。部品ライブラリ `template/` に `daisyui` 導入済み。template の Tailwind は v4 なので v5 が対応する。

## 導入（Tailwind v4）
```css
@import "tailwindcss";
@plugin "daisyui";
```
- `btn`、`card`、`modal`、`drawer` 等の意味クラスが使えるようになる。ユーティリティと併用可。
- テーマは `@plugin "daisyui" { themes: light --default, dark --prefersdark, cupcake; }` のように宣言し、`data-theme="dark"` で切り替える。30以上の内蔵テーマがある。
- 色は `primary`、`base-100` 等の意味名で当てる（テーマが差し替わる前提の設計）。

## 注意
- 意味クラスに寄せすぎると独自デザインに寄せにくくなる。プロトタイプや管理画面の速度優先案件で使い、本番のブランド面はユーティリティ主体で組む。
- v4 系（Tailwind v3 用）の `@tailwind base; @plugin` とは書き方が違う。混同しない。

---
name: swiper
description: タッチ対応カルーセル／スライダーを実装するときに使う。部品ライブラリ template に導入済み。
---

# Swiper

タッチスライダーの定番ライブラリ。部品ライブラリ `template/` に `swiper` 導入済み。

## 使い方（導入版は v14）
- **React 用の公式ラッパー（`swiper/react`）は v12 で廃止された**。React では Web Components 版を使う：
```tsx
import { register } from "swiper/element/bundle";
register();
<swiper-container pagination="true" autoplay="true" loop="true">
  <swiper-slide>…</swiper-slide>
</swiper-container>
```
- フレームワークなしの場合はコアを直接使う（LP の静的ページ向き）：
```ts
import Swiper from "swiper";
import { Pagination, Autoplay } from "swiper/modules";
import "swiper/css";
import "swiper/css/pagination";
new Swiper(".swiper", { modules: [Pagination, Autoplay], pagination: { clickable: true }, loop: true });
```
- 機能は modules で足す（Navigation、EffectFade、Thumbs、FreeMode 等）。CSS も機能ごとに import が要る。
- サムネイル連動は Thumbs モジュール＋2台構成が定型。

## 注意
- スライド内の画像は先読みされすぎないよう `loading="lazy"` と幅・高さ指定で CLS を防ぐ。
- カルーセルは a11y の観点で自動再生の停止手段とキーボード操作を確認する。単なる横並びギャラリーなら CSS scroll-snap で足りる場合も多い。

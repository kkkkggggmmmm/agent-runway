---
name: popmotion
description: Popmotion — バネ（spring）や慣性、ポインタ追従などの物理ベースアニメーションのプリミティブ集。Motion（旧Framer Motion）の土台になったライブラリ。部品ライブラリ template に導入済み。Trigger when framework-agnostic spring/inertia animation primitives are needed, or the user mentions Popmotion.
---

# Popmotion の使い方

スプリング、慣性（decay）、キー フレーム、ポインタ追従などを小さな関数で提供するアニメーションエンジン。Motion（motiondivision/motion）の前身系統で、React に縛られない素の実装が欲しいときに使う。

## この環境での状態
- 部品ライブラリ `~/workspace/parts-library/template/` に `popmotion` ^11.0.5 を導入済み。
- React の UI アニメーションは既存の `motion` スキルが本線。Popmotion はフレームワーク非依存の場面や、値の補間だけ欲しい場面で使う。

## 使い方の要点
```js
import { animate } from 'popmotion';
animate({ from: 0, to: 100, type: 'spring', onUpdate: v => {} });
```
- `spring`、`decay`、`keyframes`、`timeline`、`styler` 等が主要 API（v11 系。詳細は公式ドキュメントで確認）。

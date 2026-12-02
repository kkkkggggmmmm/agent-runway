---
name: react-spring
description: 物理演算ベースの自然なアニメーションを React で付けるときに使う。部品ライブラリ template に導入済み。
---

# React Spring

ばね（物理演算）ベースのアニメーションライブラリ。部品ライブラリ `template/` に `@react-spring/web` 導入済み。

## 基本形
```tsx
import { useSpring, animated } from "@react-spring/web";
const styles = useSpring({ from: { opacity: 0, y: 12 }, to: { opacity: 1, y: 0 }, config: { tension: 210, friction: 20 } });
return <animated.div style={styles}>…</animated.div>;
```
- 値の補間はライブラリ側（再レンダリングなしで style を更新）。連続アニメーションは `useSprings`／`useTrail`、画面遷移は `useTransition`。
- 質感は `config`（tension／friction／mass）かプリセット（`config.gentle` 等）で調整する。時間指定ではなく物理量で考えるのがコツ。
- ジェスチャ連携は `@use-gesture/react` との併用が定番（ドラッグで値が追随する表現）。

## 注意
- この環境の既定は Motion（template 導入済み）と GSAP。React Spring は「ばねの質感そのものが欲しい」案件で選び、1プロジェクトでモーション基盤を混在させない。
- `animated` を付け忘れると補間が効かない（ただの値になる）。

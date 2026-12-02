---
name: motion
description: Motion（旧 Framer Motion の後継）アニメーションライブラリの使い方。Webページ・React成果物・HTMLウィジェットにモーションを付けるとき、要素の出現・退場、レイアウト遷移、スクロール連動、ドラッグやホバーなどのジェスチャー、スプリング物理ベースの動きを実装するときに使う。部品ライブラリの template に motion 11.x が導入済みで、React 版（motion/react）と素の JavaScript 版（motion）の両方の要点をまとめる。
---

# Motion ライブラリの使い方

Motion は JavaScript / React 向けのアニメーションライブラリ（MIT）。旧 Framer Motion の後継で、パッケージ名は `motion`。宣言的な指定と命令的な制御の両方に対応し、変形（transform）と透明度を中心に GPU で滑らかに動かす設計。

## この環境での前提

- 部品ライブラリの土台プロジェクト（`~/workspace/parts-library/template/`）に **motion 11.18.2**（package.json では `^11.0.0`）がインストール済み。React 19 と一緒に使う前提。
- 新規プロジェクトでは template を土台にすれば追加インストールは不要。単独で入れる場合は `npm install motion`。
- **import 先は必ず `motion` 系**。旧名の `framer-motion` パッケージからは import しない。

## React 版（成果物のページ・アプリ向け）

```jsx
import { motion } from "motion/react"
```

- 基本形：`motion.div` のようにタグ名を付けたコンポーネントに、`initial`（開始状態）→ `animate`（到達状態）を渡す。`x`, `y`, `scale`, `rotate`, `opacity` などがそのまま書ける（単位は px / deg が自動）。
- 退場アニメーション：消える要素は `exit` を指定し、親に `AnimatePresence` を置く。これがないと要素は即座に消える。
- レイアウト遷移：`layout` プロパティを付けると、並び替えやサイズ変更が自動で補間される。共有要素遷移には `layoutId` を使う。
- ジェスチャー：`whileHover`, `whileTap` で押下・ホバー時の状態、`drag` でドラッグ可能化（`dragConstraints` で範囲制限）。
- 遷移の調整：`transition` に `{ type: "spring", stiffness, damping }` のバネか、`{ duration, ease }` のトゥイーンを指定。バネは「物理っぽさ」が要るとき、時間指定は正確な同期が要るとき。
- まとめて振り付け：親子に `variants`（名前付き状態の集合）を渡し、親の `transition` の `staggerChildren` / `delayChildren` で子要素をずらして出す。
- スクロール連動：`useScroll()` で進捗を取り、`useTransform()` で値域を変換、`useSpring()` で滑らかにして `style` に渡す。画面内に入ったら動かす用途は `whileInView` か `useInView()`。
- 命令的に動かす：`useMotionValue()` で値を保持し、`useAnimate()` でスコープ内の要素を後から動かす。

軽量版が要る場合は `motion/react-m`（機能を絞った m 版）や `motion/react-mini` がある。通常は `motion/react` でよい。

## JavaScript 版（素の HTML・ウィジェット向け）

```js
import { animate, inView, scroll, stagger } from "motion"
```

- `animate(対象, 値, オプション)`：対象は CSS セレクタ文字列、要素、要素の配列のいずれも可。戻り値は再生制御オブジェクトで、`stop()` / `pause()` / `play()` が呼べ、`finished` プロパティ（Promise）で完了を待てる。
- `inView(対象, コールバック)`：要素がビューポートに入ったときに発火。出現アニメーションの起点に使う。
- `scroll(コールバック or アニメーション)`：スクロール進捗に連動させる。
- `stagger(間隔)`：複数要素の開始をずらす遅延関数。`animate` の `delay` に渡す。
- イージングは名前（`"easeOut"` 等）かベジェ配列 `[0.17, 0.55, 0.55, 1]` の形。バネにしたい場合は `type: "spring"` と `stiffness` / `damping` / `mass`。

## 実務上の注意

- **動かすプロパティは transform 系と opacity を基本にする**。width / height / top などのレイアウトプロパティを毎フレーム変えると再計算が走って重くなる（レイアウト遷移は `layout` に任せる）。
- **モーション過敏への配慮**：React では `MotionConfig` の `reducedMotion="user"` を根に置くと、OS の「視差効果を減らす」設定に追随する。素の HTML でも `prefers-reduced-motion` を確認し、大きな移動や自動再生は止める。
- 退場（exit）を付けたら必ず `AnimatePresence` の内側で条件レンダリングすること。付け忘れが最も多い不具合。
- 数値の単位：`x: 100` は 100px、`x: "100%"` のように文字列なら相対指定も可能。混在させると補間が壊れるので一貫させる。
- 公式ドキュメントは motion.dev。詳細な API や例はそこを正とする（このスキルは要点のみ）。

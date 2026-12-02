---
name: gsap
description: GSAP（GreenSock Animation Platform）アニメーションライブラリの使い方。Webページ・成果物・HTMLウィジェットに高度なモーションを付けるとき、タイムラインで動きを編成するとき、スクロール連動アニメーション（ScrollTrigger）、SVG のモーフィングや線描画、テキスト分割、ドラッグ、FLIP レイアウト遷移を実装するときに使う。部品ライブラリの template に gsap 3.15.1 が導入済みで、全プラグイン同梱の実バージョンに即した要点をまとめる。
---

# GSAP の使い方

GSAP はフレームワーク非依存の JavaScript アニメーションライブラリ。CSS プロパティ、SVG、Canvas、WebGL オブジェクト、通常のオブジェクトまで、JavaScript が触れるものは何でも動かせる。単発のトゥイーンだけでなく、Timeline による時系列の編成と ScrollTrigger によるスクロール連動が中核。

## この環境での前提

- 部品ライブラリの土台プロジェクト（`~/workspace/parts-library/template/`）に **gsap 3.15.1**（package.json では `^3.15.1`）がインストール済み。新規プロジェクトでは template を土台にすれば追加インストールは不要。単独で入れる場合は `npm install gsap`。
- **ライセンス**：GSAP は MIT ではなく GreenSock 独自の「Standard 'no charge' license」（無償利用可、再配布には条件あり）。かつて有料の Club プラグインだったものも、Webflow による GreenSock 買収後に無料化され、3.13 以降は公開 npm パッケージに全プラグインが同梱されている。インストール済みの 3.15.1 でも、MorphSVG や SplitText 等が本体パッケージ内にあることを実物で確認済み。つまりこの環境では全プラグインをそのまま import して使える。
- プラグインは使う前に `gsap.registerPlugin(ScrollTrigger)` のように登録する（1回でよい）。

## 基本：トゥイーン

```js
import gsap from "gsap"

gsap.to(".box", { x: 100, autoAlpha: 1, duration: 0.6, ease: "power3.out" })
gsap.from(".box", { y: 40, autoAlpha: 0, duration: 0.6 })
gsap.fromTo(".box", { scale: 0.8 }, { scale: 1, duration: 0.4 })
gsap.set(".box", { xPercent: -50, yPercent: -50 })
```

- `to` は現在値から目標値へ、`from` は指定値から現在値へ、`fromTo` は両端を指定。`from` はレンダリング直後の値に依存するので、初期状態を CSS 側でも担保したい場面では `fromTo` が安全。
- よく使う指定：`duration`、`delay`、`ease`、`stagger`、`repeat`（-1 で無限）、`yoyo`、`overwrite: "auto"`（同じ対象の競合トゥイーンを打ち消す）、`onComplete` 等のコールバック。
- `opacity` の代わりに `autoAlpha` を使うと、0 のときに `visibility: hidden` まで面倒を見てくれる。
- 位置は `x` / `y`（transform）、基準点ずらしは `xPercent` / `yPercent`。レイアウトプロパティ（width、top 等）ではなく transform と透明度を中心に動かすのが性能面の基本。
- 頻繁に更新する値（マウス追従スなど）は `gsap.quickTo()` で専用のトゥイーン関数を作ると滑らかで速い。

## イージングと stagger

- 標準イージング：`power1`〜`power4`、`back`、`elastic`、`bounce`、`expo`、`sine`、`circ`、それぞれ `.in` / `.out` / `.inOut`。迷ったら `power3.out`（出現系）と `power2.inOut`（移動系）が無難。
- 独自カーブは `CustomEase`（SVG パス文字列から生成）で作れる。
- `stagger` は数値（間隔秒）かオブジェクト指定：`{ each: 0.08, from: "start" | "center" | "random", grid: [rows, cols], ease: "..." }`。

## Timeline（時系列の編成）

```js
const tl = gsap.timeline({ defaults: { ease: "power3.out", duration: 0.5 } })
tl.from(".title", { y: 30, autoAlpha: 0 })
  .from(".item", { y: 20, autoAlpha: 0, stagger: 0.08 }, "-=0.2")
  .addLabel("end")
  .to(".badge", { scale: 1.1, yoyo: true, repeat: 1 }, "end")
```

- 位置パラメータ：数値（絶対秒）、`"-=0.2"` / `"+=0.3"`（相対）、ラベル名、`"<"`（直前と同時開始）。
- Timeline 自体も `play()` / `pause()` / `reverse()` / `seek()` / `timeScale()` で制御できる。入れ子（マスタータイムラインに子を add）も可能。
- 動的な値を毎回計算したい場合は `invalidateOnRefresh: true` と関数ベースの値（`x: () => ...`）を組み合わせる。

## ScrollTrigger（スクロール連動）

```js
import { ScrollTrigger } from "gsap/ScrollTrigger"
gsap.registerPlugin(ScrollTrigger)

gsap.from(".section", {
  y: 60, autoAlpha: 0, duration: 0.8,
  scrollTrigger: { trigger: ".section", start: "top 80%", toggleActions: "play none none reverse" },
})

// スクロール量に同期させる場合
gsap.to(".bar", { scaleX: 1, ease: "none",
  scrollTrigger: { trigger: document.body, start: "top top", end: "bottom bottom", scrub: 0.3 } })
```

- `start` / `end` は「要素側の位置 画面側の位置」。開発中は `markers: true` で目視確認し、本番では外す。
- `scrub: true` でスクロールに完全同期、数値を入れると遅れ追従（なめらか）。
- `pin: true` で要素を固定しながらの演出も可能。その場合は後続レイアウトへの影響を確認する。
- 画像読み込みやフォント適用でレイアウトが変わったら `ScrollTrigger.refresh()` を呼ぶ。生成を遅らせた要素がある成果物では、表示後に refresh するのが定石。

## 主要プラグイン（すべて同梱・追加料金なし）

- **ScrollToPlugin**：指定位置へのスムーススクロール。
- **Flip**：`const state = Flip.getState(targets)` → DOM を変更 → `Flip.from(state, {...})` でレイアウト遷移をアニメーション化。
- **Draggable**：ドラッグ可能化（境界、慣性は InertiaPlugin 併用）。
- **Observer**：スクロール／ポインタ等の入力を正規化して拾う（セクション送り UI 等）。
- **MotionPathPlugin**：パスに沿った移動。`MotionPathHelper` は調整用。
- **TextPlugin**：文字列のタイプライタ的な置き換え。**ScrambleTextPlugin** は文字のスクランブル演出。
- **SplitText**：テキストを文字・単語・行に分割して stagger させる。分割で読み上げ順が崩れることがあるので、対象は見出し等の装飾テキストに絞り、`aria-label` 側で原文を担保する。
- **DrawSVGPlugin**：SVG パスの線描画（strokeDashoffset 制御）。**MorphSVGPlugin**：パ
...[truncated 2085 chars]
---
name: lottie-web
description: Lottie 再生ライブラリ lottie-web（airbnb/lottie-web）の使い方。After Effects から書き出された Lottie JSON（Bodymovin 形式）を Web ページや成果物で再生するとき、再生・停止・速度・方向・セグメント再生などの制御を実装するときに使う。部品ライブラリの template に lottie-web 5.13.0 が導入済みで、その実 API に即した要点をまとめる。モーションデザインの原則論（タイミングやイージングの考え方）は motion-design スキルが担当し、こちらは再生実装専用。
---

# lottie-web の使い方

lottie-web は Airbnb が公開する Lottie の Web 再生ライブラリ（MIT）。After Effects＋Bodymovin で書き出された JSON アニメーションを、SVG／Canvas／HTML としてブラウザ上で再生する。「アニメーションを作る」道具ではなく「書き出された JSON を再生・制御する」道具だと捉える。

## この環境での前提

- 部品ライブラリの土台プロジェクト（`~/workspace/parts-library/template/`）に **lottie-web 5.13.0**（package.json では `^5.12.0`）がインストール済み。新規プロジェクトでは template を土台にすれば追加インストールは不要。単独で入れる場合は `npm install lottie-web`。
- モーションデザインの原則（どんなタイミングで動かすべきか等）は `motion-design` スキル（LottieFiles 公式）の担当。このスキルは再生 API の実装面だけを扱う。

## 基本形：loadAnimation

```js
import lottie from 'lottie-web';

const anim = lottie.loadAnimation({
  container: document.getElementById('lottie-box'), // 描画先の要素（必須）
  renderer: 'svg',          // 'svg' | 'canvas' | 'html'
  loop: true,               // true=無限 / false=1回 / 数値=回数
  autoplay: true,           // 読み込み後に自動再生
  path: 'animation.json',   // JSON の URL。または animationData にオブジェクトを直接渡す
  name: 'hero-intro',       // 任意。名前で一括制御するときに使う
});
```

- データの渡し方は2通り。`path`（URL から取得）か `animationData`（JSON オブジェクトを直接）。どちらか一方を指定する。
- 戻り値の `AnimationItem` を保持しておき、再生制御はすべてこのオブジェクト経由で行う。
- `rendererSettings` で renderer ごとの詳細（SVG の `preserveAspectRatio`、Canvas のコンテキスト等）を渡せる。

## renderer の選択

| renderer | 向いている用途 | 注意 |
|---|---|---|
| `svg`（既定） | UI アイコン、ロゴ、イラスト系。拡大しても粗くならない | DOM ノード数が増えるので、パス数の多い大規模アニメーションでは重くなる |
| `canvas` | パーティクル的・要素数の多いアニメーション、画面全体の演出 | 解像度は描画サイズ依存。Retina では `rendererSettings` でスケール配慮 |
| `html` | テキストや 3D レイヤーを含む特殊な書き出し | 使用頻度は低い。まずは svg／canvas で足りることが多い |

軽量版ビルド（`lottie_light` 等、エフェクトや表現式の一部を削ったもの）もパッケージに同梱されているが、通常は標準ビルドでよい。

## 再生制御（AnimationItem のメソッド）

- `play()` / `pause()` / `stop()`（停止して先頭に戻る）/ `togglePause()`
- `setSpeed(n)`：再生速度（1 が等倍、負の値は使わず方向で制御）
- `setDirection(1 | -1)`：順再生／逆再生。ホバーで「巻き戻る」演出はこれと `play()` の組み合わせ
- `goToAndPlay(value, isFrame)` / `goToAndStop(value, isFrame)`：指定位置へ移動。`isFrame` が true ならフレーム番号、false ならミリ秒。マーカー名（文字列）を渡すこともできる
- `setSubframe(false)`：フレーム単位でカクつかせたい場合（既定はサブフレーム補間で滑らか）
- `resize()`：コンテナのサイズが変わったら呼ぶ（canvas では特に）
- `destroy()`：破棄。SPA でコンポーネントを外すときは必ず呼んで DOM とリスナーを残さない

イベントは `anim.addEventListener(name, callback)` で受ける。主なもの：`complete`（再生完了）、`loopComplete`（1ループ完了）、`enterFrame`（毎フレーム）、`segmentStart`、`data_ready`、`DOMLoaded`。

## セグメント再生

1つの JSON の一部区間だけを再生できる。イントロ→ループ部→アウトロのように区間が設計されたアニメーションで使う。

```js
// フレーム 0〜30 を再生（[開始, 終了] の配列）
anim.playSegments([0, 30], true); // 第2引数 true=現在の再生を中断して即切り替え

// 区間をキューに積むこともできる
anim.playSegments([[0, 30], [30, 60]], false);
```

- `playSegments` に渡す数値はフレーム番号。
- 区間外は再生されない。`loop: true` の設定と組み合わせると、セグメント内でのループになる。

## dotLottie との違い（混同注意）

- **lottie-web が再生するのは素の Lottie JSON**（`.json`）。`.lottie` ファイル（dotLottie 形式）は ZIP 圧縮された別フォーマットで、lottie-web では直接再生できない。dotLottie を扱う場合は `@lottiefiles/dotlottie-web` 等の専用プレイヤーを使う。
- LottieFiles が配布する素材は JSON 形式でダウンロードできることが多い。実装前に拡張子と中身（JSON か ZIP か）を確認する。

## React での扱い

template には lottie-web 本体のみが入っており、React ラッパーは入っていない。素の実装が基本形になる。

```jsx
import { useEffect, useRef } from 'react';
import lottie from 'lottie-web';

function LottiePlayer({ path, loop = true }) {
  const ref = useRef(null);

  useEffect(() => {
    const anim = lottie.loadAnimation({
      container: ref.current,
      renderer: 'svg',
      loop,
      autoplay: true,
      path,
    });
    return () => anim.destroy(); // アンマウント時に必ず破棄
  }, [path, loop]);

  return <div ref={ref} />;
}
```

- StrictMode では useEffect が二重実行されるため、`destroy()` の後始末がないとアニメーションが二重に描画される。クリーンアップは必須。
- ホバーで再生／離すと逆再生、といったインタラクションは、返り値の AnimationItem を ref に保持してイベントハンドラから叩く。

## 実務注意

- **コンテナにサイズを持たせる**：幅・高さが 0 の要素に読み込むと何も見えない。CSS で明示する。
- **autoplay とユーザー設定**：動きを減らす設定（prefers-reduced-motion）を尊重し、該当する場合は `autoplay: false` にして静止画的に見せる配慮をする。
- **複数アニメーションの一括制御**：`lottie.play(name)` のように名前指定でまとめて制御できる API が用意されているが、基本は AnimationItem ごとの制御が確実。
- **パフォーマンス**：同時に多数の Lottie を再生すると描画負荷が積み上がる。画面外のものは `pause()` する、常時再生は必要最小限に絞る。
- **検証**：JSON の書き出し設定（画像のアセット埋め込み有無など）で表示が変わる。素材を受け取ったら、まず単体で再生確認してから組み込む。

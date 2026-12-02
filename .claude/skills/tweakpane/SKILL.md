---
name: tweakpane
description: Tweakpane（パラメータ調整用 GUI ライブラリ）の使い方。Three.js シーンやアニメーション、生成パラメータなどの数値・色・ON/OFF を画面上の小さなパネルでリアルタイムに調整したいとき、デバッグ・調整用 UI を付けるときに使う。部品ライブラリの template に tweakpane 4.x と @tweakpane/plugin-essentials が導入済み。Pane の生成、addBinding、フォルダ／タブ、ボタン、モニター表示、プラグイン、状態の保存・復元の要点をまとめる。
---

# Tweakpane の使い方

Tweakpane は、パラメータを微調整するためのコンパクトな GUI ライブラリ（MIT、cocopon 作）。オブジェクトのプロパティにコントロールを結び付け（バインディング）、スライダーやカラーピッカーを触ると対象の値がその場で変わる。フレームワーク非依存で、素の HTML でも React でも使える。用途はあくまで「調整・デバッグ用のパネル」で、利用者向けの本番 UI の代わりにはしない。

## この環境での前提

- 部品ライブラリの土台プロジェクト（`~/workspace/parts-library/template/`）に **tweakpane 4.0.5**（package.json では `^4.0.5`）と **@tweakpane/plugin-essentials 0.2.1**（`^0.2.1`）がインストール済み。
- 新規プロジェクトでは template を土台にすれば追加インストールは不要。単独で入れる場合は `npm install tweakpane`（essentials は任意で `@tweakpane/plugin-essentials`）。
- **現行は v4 の API**。`addBinding` が正式名で、旧 v3 の `addInput` / `addMonitor` は使わない。

## Pane の生成

```js
import { Pane } from 'tweakpane';

const pane = new Pane({
  title: 'Parameters', // パネルの見出し（任意）
  expanded: true,      // 最初から開いておくか
  // container: document.querySelector('#pane-holder'), // 置き場所を指定したいとき
});
```

- `container` を省略すると `body` 直下に置かれ、既定のテーマで右上寄りのフローティング表示になる。自作レイアウトに埋め込むときだけ container を指定する。
- 後始末は `pane.dispose()`。React では `useEffect` で生成し、クリーンアップで dispose するのが定形。
- 表示・非表示は `pane.hidden = true/false` で切り替える（キーボードショートカットに割り当てることが多い）。

## addBinding：値を結び付ける

```js
const PARAMS = {
  speed: 0.5,
  color: '#ff8800',
  wireframe: false,
  mode: 'a',
};

pane.addBinding(PARAMS, 'speed', { min: 0, max: 1, step: 0.01, label: '速度' });
pane.addBinding(PARAMS, 'color');
pane.addBinding(PARAMS, 'wireframe');
pane.addBinding(PARAMS, 'mode', {
  options: { 標準: 'a', 高速: 'b', 低速: 'c' }, // 候補があるとプルダウンになる
});
```

- 第1引数のオブジェクトと第2引数のキーを結び付ける。コントロールを操作するとオブジェクト側の値が書き換わるので、描画ループなどはその値を読むだけでよい（PARAMS オブジェクトを1つに集約するのが実務の定形）。
- 型ごとに自動でコントロールが決まる：数値（`min` と `max` を付けるとスライダー併記）、真偽値（チェックボックス）、文字列（テキスト入力、`options` を付けるとリスト選択）、色（カラーピッカー）。
- 色は `'#ff8800'` のような文字列のほか `{r, g, b}`（0–255）や `{r, g, b, a}` のオブジェクトも可。浮動小数で扱いたいときは `{ color: { type: 'float' } }` を付ける。
- 座標のような複合値は `{x, y}`（Point2d）、`{x, y, z}`、`{x, y, z, w}` のオブジェクトを渡すと、まとめて編集できる（`picker: 'inline'` で常時展開、`expanded: true` で初期展開）。
- 変化を拾うときは戻り値に `.on('change', (ev) => { ... ev.value ... })` を付ける。全バインディング共通の反応は `pane.on('change', ...)` でも受けられる。
- 外部から値を書き換えたら `pane.refresh()` で表示を同期する。

## フォルダとタブで整理する

```js
const f1 = pane.addFolder({ title: 'ライト', expanded: false });
f1.addBinding(PARAMS, 'intensity', { min: 0, max: 10 });

const tabs = pane.addTab({
  pages: [{ title: 'シーン' }, { title: 'カメラ' }],
});
tabs.pages[0].addBinding(PARAMS, 'speed');
tabs.pages[1].addBinding(PARAMS, 'fov', { min: 10, max: 120 });
```

- パラメータが増えたらフォルダで畳む。フォルダもタブのページも Pane と同じ `addBinding` / `addFolder` / `addButton` を持つコンテナとして扱える。
- 区切り線は `addBlade({ view: 'separator' })`、注記テキストは `addBlade({ view: 'text', label: '注記', parse: (v) => String(v) })` の形で差し込める。

## ボタン

```js
pane.addButton({ title: 'リセット', label: '操作' }).on('click', () => {
  Object.assign(PARAMS, DEFAULTS);
  pane.refresh();
});
```

- ボタンは値を保持しないアクション専用。初期化、ランダム化、書き出し（JSON 保存など）の起点に使う。

## モニター表示（読み取り専用）

```js
pane.addBinding(STATS, 'fps', {
  readonly: true,
  interval: 200, // ms ごとに再読込。省略時は毎フレーム相当
});
pane.addBinding(STATS, 'log', { readonly: true, multiline: true, rows: 5 });
```

- `readonly: true` にすると表示専用になる。数値・文字列・真偽値の現在値を定期的に覗く用途。
- グラフ表示は essentials プラグイン側の機能（下記）。数値バインディングに `view: 'graph'`、`min` / `max` を付けると波形で見られる。

## プラグイン（essentials）

```js
import * as EssentialsPlugin from '@tweakpane/plugin-essentials';

pane.registerPlugin(EssentialsPlugin);
```

- 登録は Pane を作った直後、バインディング追加の前に行う。
- essentials で増えるもの：FPS グラフ（`addBlade({ view: 'fpsgraph', label: 'fps' })` を作り、描画ループで `blade.begin()` / `blade.end()` を挟む）、モニターのグラフ表示（`view: 'graph'`）、ラジオグリッド（`view: 'radiogrid'`）、ボタングリッド（`view: 'buttongrid'`）、イージング編集用の cubic-bezier ピッカー、区間（min–max の組）を扱うレンジスライダー。
- プラグインは必要なときだけ入れる。素の Tweakpane だけで足りる調整パネルなら登録不要。

## 状態の保存と復元

- `pane.exportState()` で現在の値一式をオブジェクトとして取り出し、`pane.importState(state)` で戻せる。localStorage や JSON ファイルに調整結果を残すときの仕組みはこれを使う（独自に全プロパティを走査しない）。

## テーマと見た目

- 色や角丸などは CSS 変数（`--tp-base-background-color`、`--tp-input-background-color` など `--tp-` 接頭辞）で上書きできる。プロジェクト側の配色に寄せたいときに使う。
- パネル幅は既定で固定幅。container を指定した場合は親要素の幅に従う。

## 実務上の注意

- **調整用パネルは本番の見た目と分離する**。デバッグ用に付けた Pane をそのまま公開物に残さない（残す場合は意図的に、隠しトグル付きで）。
- 値は必ず1つの PARAMS 的オブジェクトに集め、描画・計算側はそれを読むだけにする。バインディング先が散らばると refresh や状態保存が効かなくなる。
- 数値には原則 `min` / `max` / `step` を付ける。範囲なしの数値入力は調整用として使いにくい。
- Three.js のシーン調整と組み合わせることが多い。その場合は threejs スキルの側（シーン構成・レンダリングループ）と役割を分け、こちらはパラメータの受け口に徹する。

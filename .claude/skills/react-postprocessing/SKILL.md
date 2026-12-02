---
name: react-postprocessing
description: React Three Fiber のシーンにポストプロセス（Bloom、被写界深度、ビネット、ノイズ、色収差などの画面エフェクト）を付けるときに使う。@react-three/postprocessing（pmndrs/react-postprocessing）の EffectComposer と各種エフェクトの使い方を、部品ライブラリ template に導入済みの実バージョン（@react-three/postprocessing 3.2.2 / postprocessing 6.39.6 / three 0.170.0 / @react-three/fiber 9.8.2）に即してまとめる。
---

# react-postprocessing の使い方

`@react-three/postprocessing` は、pmndrs の `postprocessing` ライブラリを React Three Fiber から宣言的に使うためのラッパー（MIT）。three 標準の `examples/jsm/postprocessing` と違い、複数のエフェクトを自動で1つの EffectPass にマージして描画回数を抑えるのが特徴。エフェクトごとにブレンド方法も選べる。

## この環境での前提

- 部品ライブラリの土台プロジェクト（`~/workspace/parts-library/template/`）に **@react-three/postprocessing 3.2.2** と **postprocessing 6.39.6** がインストール済み（three 0.170.0、@react-three/fiber 9.8.2、@react-three/drei 10.7.9、React 19 と組み合わせる前提で peer 互換を確認済み）。新規プロジェクトでは template を土台にすれば追加インストールは不要。単独で入れる場合は `npm install @react-three/postprocessing`（postprocessing 本体は一緒に入る）。
- バージョン対応に注意：**v3 系は fiber v9 / React 19 用**。fiber v8 のプロジェクトでは v2 系を使う。
- 素の Three.js（命令形）には使えない。ポストプロセスは R3F で組んだシーン専用。

## 基本形

`<Canvas>` の中、シーンの中身の後に `<EffectComposer>` を置き、その子にエフェクトを並べる。**書いた順に適用される**ので、順序が結果を左右する（例：DepthOfField → Bloom → Noise → Vignette のような「撮影系→発光→質感→周辺」の並びが定番）。

```jsx
import { Canvas } from '@react-three/fiber'
import { EffectComposer, Bloom, DepthOfField, Noise, Vignette } from '@react-three/postprocessing'

<Canvas gl={{ antialias: false }}>
  {/* シーン本体（メッシュ、ライト、drei のヘルパー等） */}
  <EffectComposer>
    <DepthOfField focusDistance={0} focalLength={0.02} bokehScale={2} height={480} />
    <Bloom mipmapBlur luminanceThreshold={0} luminanceSmoothing={0.9} intensity={0.7} />
    <Noise opacity={0.02} />
    <Vignette offset={0.1} darkness={1.1} />
  </EffectComposer>
</Canvas>
```

- Canvas 側の `antialias` はレンダーターゲット経由の描画には効かないので `false` にし、アンチエイリアスは EffectComposer の `multisampling`（デフォルト 8、WebGL2 の MSAA）に任せる。
- 切り替え確認には `<EffectComposer enabled={false}>` が便利（エフェクトなしの素の描画と見比べられる）。

## 代表的なエフェクト

| エフェクト | 用途と主な props |
|---|---|
| `Bloom` | 発光表現。`mipmapBlur` を付けると柔らかく速い。`luminanceThreshold`（光らせ始める明るさ）、`luminanceSmoothing`、`intensity` で調整 |
| `DepthOfField` | 被写界深度（背景ボケ）。`focusDistance`（0〜1）、`focalLength`、`bokehScale`。`Autofocus` と組合わせると注視点に自動で合う |
| `Vignette` | 周辺減光。`offset`、`darkness`。写真・動画っぽさの仕上げに |
| `Noise` | フィルムグレイン。`opacity` は控えめに（0.02 前後）。`premultiply` で質感が変わる |
| `ChromaticAberration` | 色収差。`offset` は [x, y] の微小値（例 [0.0005, 0.0012]）。`radialModulation` / `modulationOffset` で周辺だけにもできる |
| `BrightnessContrast` / `HueSaturation` / `Sepia` | 色調補正。`brightness`、`contrast`、`saturation` 等 |
| `ToneMapping` | トーンマッピング方式の指定（ACESFilmic 等）。色味の最終決定に関わる |
| `SMAA` / `FXAA` | ポストプロセス側のアンチエイリアス。使うときは EffectComposer の `multisampling={0}` にする（二重にかけない） |
| `N8AO` / `SSAO` | アンビエントオクルージョン。`SSAO` は EffectComposer の `enableNormalPass` が必要（重いので既定では切る） |
| `Glitch` | グリッチ表現。`delay`、`duration`、`strength`。常時より演出タイミング向け |
| `Pixelation` | ドット化。`granularity` |
| `Scanline` / `DotScreen` / `Halftone` | レトロ・印刷風の質感 |
| `TiltShift` / `TiltShift2` | ミニチュア風の上下ボケ |
| `GodRays` | 光源メッシュへの参照（ref）を渡して光芒を作る。対象メッシュを `<Select>` で囲う選択系と併用する場面もある |
| `Outline` / `SelectiveBloom` | `Selection` / `Select` で対象を選んで適用する選択系エフェクト |
| `LUT` | .cube 等の LUT テクスチャで映画風グレーディング |
| `LensDistortion` | レンズ歪み |

一覧にないエフェクトでも、`wrapEffect` で postprocessing 本体の Effect クラスを包めば自作・追加できる。カスタムシェーダーのエフェクトも同様。

## EffectComposer の主な props

- `multisampling`：MSAA のサンプル数（デフォルト 8）。重いシーンでは 4 や 0 に落とす
- `enableNormalPass`：SSAO 等が必要なときだけ `true`（法線バッファ分コストが増える）
- `depthBuffer`：DepthOfField など深度を使うエフェクトに必要（通常は既定で有効）
- `resolutionScale`：内部解像度を下げて軽量化する
- `frameBufferType`：HDR 描画が要る場合は `HalfFloatType` 系を指定
- `enabled`：全体のオン/オフ

## 実務上の注意

- **順序が大事**：色調補正を Bloom の前に置くか後ろに置くかで発光の色が変わる。まず定番の並び（深度→発光→ノイズ→ビネット）で組み、違和感があれば1つずつ外して切り分ける。
- **重さの主因は解像度とエフェクト数**：DepthOfField、SSAO/N8AO、Bloom の高解像度適用が効く。モバイル想定なら `resolutionScale` を下げる、`multisampling` を落とす、DOF を切る、の順に調整する。
- **色が想定と違うとき**：EffectComposer を挟むと最終出力の色空間・トーンマッピングの扱いが素の描画と変わる。`ToneMapping` エフェクトで方式を明示すると安定する。drei の環境マップやライトの強さは Bloom のしきい値と合わせて再調整する。
- **透過オブジェクト**：ポストプロセスは不透明な最終画像への処理なので、HTML オーバーレイ（drei の Html 等）には効かない。UI は 3D 側のエフェクトと分けて考える。
- 公式ドキュメント（docs.pmnd.rs/react-postprocessing）と postprocessing 本体のドキュメントが正。props の詳細は導入済みパッケージの型定義（`node_modules/@react-three/postprocessing/dist/`）でも確認できる。

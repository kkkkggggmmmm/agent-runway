---
name: threejs
description: Three.js（mrdoob/three.js）の使い方。WebGL で 3D シーンを作るとき、GLB/GLTF モデル（PLATEAU の都市モデル等）を読み込んで表示・操作させるとき、OrbitControls、ライティング、レンダリングループを実装するときに使う。部品ライブラリの template に three 0.170.0（r170）が導入済みで、その実バージョンの API に即した要点をまとめる。React で宣言的に書きたい場合は React Three Fiber（同じく template 導入済み）が別にある。
---

# Three.js の使い方

Three.js は WebGL 上の 3D ライブラリ（MIT）。素の JavaScript でシーンを命令的に組み立てるのが基本形で、この環境では主に「都市モデル（GLB）のビューア」「3D を含む成果物ページ」で使う。

## この環境での前提

- 部品ライブラリの土台プロジェクト（`~/workspace/parts-library/template/`）に **three 0.170.0（r170）**（package.json では `^0.170.0`）がインストール済み。新規プロジェクトでは template を土台にすれば追加インストールは不要。単独で入れる場合は `npm install three`。
- React で宣言的に書きたい場合の `@react-three/fiber` と `@react-three/drei` も template に入っている。命令形の素の Three.js と混ぜず、プロジェクトごとにどちらかへ寄せる。
- 公式ドキュメントと examples が正。API はバージョンで変わるので、このスキルは要点のみ。

## モジュールの読み込み方

ブラウザでそのまま使う場合は import map で `three` と `three/addons/` を解決するのが標準形。

```html
<script type="importmap">
{
  "imports": {
    "three": "./node_modules/three/build/three.module.js",
    "three/addons/": "./node_modules/three/examples/jsm/"
  }
}
</script>
<script type="module">
import * as THREE from "three";
import { OrbitControls } from "three/addons/controls/OrbitControls.js";
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";
</script>
```

- **r170（npm 版）の `three.module.js` は単体で完結する**（build フォルダにそれ以外の本体ファイルは要らない）。
- **r186 系の配布物は形式が違う**：`three.module.js` が `three.core.js` に依存する分割形式になっている。CDN や手置きファイルで r186 を使うときは **両方のファイルを同じ場所に置かないと読み込みが失敗する**（この環境でのビューア実装時の実績）。バージョンを上げ下げしたら build フォルダの中身を実物で確認すること。
- addons（examples/jsm）は本体とバージョンを必ず揃える。本体だけ新しい／古い組み合わせは import エラーや挙動不良の元。

## 基本構成

3点セットは `Scene`（置き場）／`Camera`（視点）／`WebGLRenderer`（描画）。

```js
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, width / height, 0.1, 2000);
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(width, height);
```

- 色の扱い：r152 以降は出力色空間が sRGB 前提（`renderer.outputColorSpace` の既定は `SRGBColorSpace`）。テクスチャ側は画像ごとに `texture.colorSpace = THREE.SRGBColorSpace` を付けるかどうかで見え方が変わる。写真由来のテクスチャは sRGB、データ用のテクスチャは付けない、が基本。
- 明暗の締まりは `renderer.toneMapping = THREE.ACESFilmicToneMapping` と `toneMappingExposure` で調整する。モデルが白飛び／真っ黒なときは素材より先にここを疑う。
- 背景は `scene.background` に色かテクスチャ。霧は `scene.fog` で遠景を馴染ませられる（都市モデルの継ぎ目隠しに有効）。

## GLB / GLTF の読み込み

```js
const loader = new GLTFLoader();
const gltf = await loader.loadAsync("model.glb");
scene.add(gltf.scene);
```

- 圧縮された GLB では追加のデコーダが要る：Draco 圧縮は `DRACOLoader`、KTX2 テクスチャは `KTX2Loader` を `loader.setDRACOLoader(...)` / `setKTX2Loader(...)` で紐付ける。付け忘れると読み込みがエラーになるので、配布元の形式を確認してから組む。
- 読み込みは非同期。失敗を無言で握りつぶすと「真っ白な画面」だけが残るので、エラー時は必ず画面かログに出す（サイレントフォールバックを信用しない）。
- 大きなモデルは `gltf.scene.traverse` でメッシュ単位に材質・影の要否を調整できる。影を落とす／受けるは `castShadow` / `receiveShadow` を必要なものだけに付ける（全部付けると重い）。

## カメラ操作（OrbitControls）

- `new OrbitControls(camera, renderer.domElement)` で回転・ズーム・パンの操作が付く。
- `enableDamping = true` にしたら、レンダリングループの中で毎フレーム `controls.update()` を呼ぶこと（呼ばないと慣性が効かず動きが止まる）。
- 対象の中心は `controls.target` で決まる。都市モデルのような大きなシーンでは、初期表示で target とカメラ位置をモデルの中心に合わせてから見せる。
- ズームの限界は `minDistance` / `maxDistance`、見下ろし角度の限界は `maxPolarAngle` で制限すると迷子になりにくい。

## ライティング

- 土台は `HemisphereLight`（空と地面の反射光）か `AmbientLight`、主光源は `DirectionalLight`。この2種で大抵の屋外シーンは成立する。
- 影は DirectionalLight の `castShadow` を有効化し、`shadow.camera` の範囲を表示対象に絞る。範囲が広すぎると影が粗くなり、狭すぎると影が切れる。
- 環境光として室内・金属質感が要る場合は `RoomEnvironment`（addons）＋ `PMREMGenerator` で環境マップを作る方法がある。屋外の都市モデルでは通常不要。

## レンダリングループとリサイズ

```js
renderer.setAnimationLoop(() => {
  controls.update();
  renderer.render(scene, camera);
});
```

- ループは `requestAnimationFrame` 直書きではなく `setAnimationLoop` を使う（VR 等の将来形とも揃う）。
- リサイズ時は `camera.aspect` の更新＋ `camera.updateProjectionMatrix()` ＋ `renderer.setSize(...)` の3点セット。忘れると描画が引き伸ばされる。
- 画素比は `Math.min(devicePixelRatio, 2)` 程度に抑える。全画面 3D はフィルレートが支配的で、無制限はモバイルで破綻する。

## 実務上の注意（この環境の文脈）

- **PLATEAU の GLB は桁違いに大きい**（武蔵野市一式で数百 MB 級）。全タイル一括読み込みはせず、タイル単位の分割読み込み・表示範囲に応じた読み替えを前提に設計する。不要になったタイルは `geometry.dispose()` / `material.dispose()` で GPU 資源を解放する。
- **座標の精度**：GLB はメートル単位・Y-up。緯度経度から変換した大きな絶対座標をそのまま頂点に持つと float 精度の震え（ジッタ）が出るので、表示対象の中心を原点に引き直してから配置する。なお PLATEAU の CityGML 元データは EPSG:6697 で座標順は [緯度, 経度, 高さ]。変換時に順序を取り違えない。
- **見た目の検証は実描画で**：モデル変換や材質の置き換えは無言で欠落することがある。ヘッドレスブラウザでスクリーンショットを撮り、建物の欠け・色の異常がないかを目視確認してから納品する。
- WebGPU 版（`three.webgpu.js`）は r170 に同梱されているが、この環境の成果物は WebGL 版を標準とする。

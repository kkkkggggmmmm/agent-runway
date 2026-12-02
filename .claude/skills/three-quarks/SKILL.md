---
name: three-quarks
description: three.quarks（Three.js 用パーティクルシステム／VFX エンジン）の使い方。Three.js のシーンに炎・煙・火花・魔法エフェクト・軌跡（トレイル）などのパーティクル表現を付けるときに使う。部品ライブラリの template に three.quarks 0.16.0 が導入済み（three 0.170 系向け）。ParticleSystem のパラメータ設計、エミッタ形状、ビヘイビア（寿命に沿ったサイズ・色・速度の変化）、BatchedRenderer による一括描画の要点をまとめる。
---

# three.quarks の使い方

three.quarks は Three.js 用の汎用パーティクルシステム／VFX エンジン（MIT、npm パッケージ名は `three.quarks`、中核ロジックは `quarks.core` に分離）。エミッタから粒子を出し、時間経過に沿って大きさ・色・速度などを曲線で制御するタイプのエフェクトを作る。多数のシステムをバッチ化してまとめて描く設計で、描画コールを抑えられるのが特徴。

## この環境での前提

- 部品ライブラリの土台プロジェクト（`~/workspace/parts-library/template/`）に **three.quarks 0.16.0** がインストール済み。template の three は **0.170.0** で、0.16.0 の peer 条件（three >=0.165.0）を満たす。
- **バージョンの注意**：three.quarks 0.17 以降は three >=0.182.0 が必須。template の three を 0.182 以上に上げるまでは `three.quarks@^0.16.0` に固定する。three 本体の更新は fiber／drei など他部品にも影響するので単独で上げない。
- 素の Three.js ライブラリであり、React Three Fiber 専用ではない。R3F で使う場合も中身はこの API をそのまま使い、フレームごとに更新を呼ぶ。

## 基本構成（3つの部品）

```js
import * as THREE from "three"
import {
  BatchedRenderer, ParticleSystem, RenderMode,
  ConeEmitter, ConstantValue, IntervalValue, PiecewiseBezier, Bezier,
  ColorRange, SizeOverLife, ColorOverLife, SpeedOverLife,
} from "three.quarks"

const batchRenderer = new BatchedRenderer()
scene.add(batchRenderer)

const ps = new ParticleSystem({
  duration: 3,               // 1サイクルの長さ（秒）
  looping: true,
  startLife: new IntervalValue(0.5, 1.2),
  startSpeed: new IntervalValue(2, 4),
  startSize: new IntervalValue(0.1, 0.3),
  startColor: new ColorRange(new THREE.Color(1, 0.6, 0.2, 1), new THREE.Color(1, 0.3, 0.1, 1)),
  shape: new ConeEmitter({ radius: 0.2, angle: 0.4 }),
  emissionOverTime: new ConstantValue(60),
  material: new THREE.MeshBasicMaterial({
    map: texture, transparent: true, blending: THREE.AdditiveBlending, depthWrite: false,
  }),
  renderMode: RenderMode.BillBoard,
  behaviors: [
    new SizeOverLife(new PiecewiseBezier([[new Bezier(1, 0.7, 0.3, 0), 0]])),
    new ColorOverLife(/* グラデーション */),
    new SpeedOverLife(new PiecewiseBezier([[new Bezier(1, 0.8, 0.4, 0), 0]])),
  ],
})
batchRenderer.addSystem(ps)
scene.add(ps.emitter)   // エミッタ（Object3D）をシーンに置く。位置・向きはこれで決まる

// レンダリングループ内
batchRenderer.update(delta)  // 毎フレーム必須。これがないと粒子は動かない
```

- 登録は2か所：システムは `BatchedRenderer` に、エミッタはシーン（または任意の親 Object3D）に。片方だけだと表示されない／動かない。
- 制御は `ps.play()` / `pause()` / `stop()` / `restart()`、破棄は `ps.dispose()`。

## ParticleSystem の主なパラメータ

- 放出：`emissionOverTime`（秒あたり個数）、`emissionOverDistance`（移動距離あたり）、`emissionBursts`（`{ time, count, cycle, interval, probability }` で瞬間的な大量放出）。
- 初期値：`startLife`（寿命）、`startSpeed`、`startSize`、`startColor`、`startRotation`。いずれも「値ジェネレータ」を渡す（下記）。
- 振る舞い：`looping`、`duration`、`prewarm`（開始時点で既に放出済みの状態にする）、`autoDestroy`、`worldSpace`（true だと粒子はワールドに残り、false だとエミッタの動きに付いてくる。煙の尾引きは true、乗り物に付く炎は false が目安）。
- 見た目：`renderMode`、`material`（必須）、`renderOrder`、`uTileCount`／`vTileCount`（テクスチャアトラスの分割。`FrameOverLife` と組み合わせてアニメーションさせる）。

## 値の指定（カーブ／グラデーション）

スカラーや色は固定値でなくジェネレータで渡すのが基本形。

- `ConstantValue(v)`：常に一定。
- `IntervalValue(a, b)`：粒子ごとに a〜b のランダム。
- `PiecewiseBezier([[bezier, startTime], ...])`：寿命（0〜1）に沿った曲線。`Bezier(p0, p1, p2, p3)` で区間を描く。サイズや速度の「だんだん小さく／速く」に使う。
- 色は `ColorRange(色1, 色2)`（ランダム補間）、`Gradient([[color, position], ...])`（位置つきの勾配）、`RandomColor` など。

## エミッタ形状（shape）

- 点・面・立体：`PointEmitter`、`CircleEmitter`、`RectangleEmitter`、`GridEmitter`、`SphereEmitter`、`HemisphereEmitter`、`ConeEmitter`（炎や噴水の基本形）、`DonutEmitter`。
- `MeshSurfaceEmitter`：メッシュ表面から放出する（モデル表面から火花・オーラを出す用途）。

## ビヘイビア（behaviors）

寿命や速度に応じた変化・力の適用を差し込む仕組み。代表例：

- 変化系：`SizeOverLife`、`ColorOverLife`、`SpeedOverLife`、`RotationOverLife`、`Rotation3DOverLife`、`FrameOverLife`（アトラスのコマ送り）。
- 速度依存：`SizeBySpeed`、`ColorBySpeed`、`RotationBySpeed`、`LimitSpeedOverLife`。
- 力・場：`GravityForce`、`ApplyForce`、`ForceOverLife`、`Noise`／`TurbulenceField`（揺らぎ）、`OrbitOverLife`（周回）。
- その他：`ApplyCollision`（平面との衝突）、`EmitSubParticleSystem`（粒子の消滅時などに子システムを出す）、`WidthOverLength`（トレイルの幅）。

後から足す場合は `ps.addBehavior(behavior)` でもよい。

## レンダーモード（renderMode）

- `BillBoard`：常時カメラを向く四角形（基本）。
- `StretchedBillBoard`：速度方向に伸びる（火花・雨・スピード感）。
- `Mesh`：`instancingGeometry` に渡したジオメトリを粒子として描く（破片・結晶など）。
- `Trail`：軌跡を帯状に描く（`rendererEmitterSettings` のトレイル設定と `WidthOverLength` を併用）。
- `HorizontalBillBoard`／`VerticalBillBoard`：地面や壁に固定した向きの板。

## 実務注意

- **BatchedRenderer は共有する**：同じマテリアル・レンダーモード・タイル分割などの設定が一致するシステム同士は自動で1バッチにまとまる。システムごとに Renderer を作らない。設定が違うと別バッチになるので、マテリアルは使い回す設計にする。
- 加算ブレンド（`AdditiveBlending`）＋ `depthWrite: false` が発光系の定番。煙など暗い粒子は通常ブレンドで、描画順は `renderOrder` で調整する。
- ソフトパーティクル（地形との交差を柔らかくする）には `softParticles` と深度テクスチャ（`batchRenderer.setDepthTexture(...)`）が要る。必要なときだけ有効化する。
- JSON 入出力：システムは `toJSON`／`ParticleSystem.fromJSON` でシリアライズでき、公式エディタで作ったエフェクトは `QuarksLoader` で読み込む流れ。手組みが大変な複雑エフェクトはエディタ側で作って JSON を持ち込む方が速い。
- パフォーマンス：粒子数は `emissionOverTime × startLife` が目安。増やしすぎるとフィルレート側が先に詰まるので、サイズと数のバランスで調整する。

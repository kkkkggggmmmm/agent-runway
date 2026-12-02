---
name: react-three-rapier
description: React Three Fiber 用の物理演算ライブラリ @react-three/rapier（Rapier WASM エンジンの React バインディング）の使い方。R3F のシーンに重力・落下・衝突・跳ね返り・センサー・ジョイントなどの物理挙動を付けるときに使う。部品ライブラリの template に 2.2.0 が導入済みで、Physics／RigidBody／コライダーの要点と実務上の注意をまとめる。
---

# @react-three/rapier の使い方

Rapier（Rust 製の物理エンジン、WASM 版）を React Three Fiber から宣言的に使うためのライブラリ。物理世界の構成要素を JSX コンポーネントとして置けるのが特徴で、内部の Rapier オブジェクトにも ref 経由で命令的にアクセスできる。

## この環境での前提

- 部品ライブラリの土台プロジェクト（`~/workspace/parts-library/template/`）に **@react-three/rapier 2.2.0** がインストール済み。組み合わせは **@react-three/fiber 9.8.2 / three 0.170.0 / React 19** で、peer 条件（fiber ^9、React ^19、three >=0.159）を満たす。物理エンジン本体は依存の `@dimforge/rapier3d-compat` 0.19.2。
- **バージョンの互換が最重要**：v2 系は fiber v9 + React 19 専用。React 18 のプロジェクトでは rapier v1 + fiber v8 を使う。混在させると動かない。
- 新規プロジェクトでは template を土台にすれば追加インストールは不要。単独で入れる場合は `npm install @react-three/rapier`。

## 基本形

`<Physics>` が物理世界のルート。Rapier の WASM を遅延ロードするため、**必ず `<Suspense>` の内側に置く**。

```tsx
import { Canvas } from "@react-three/fiber"
import { Physics, RigidBody, CuboidCollider } from "@react-three/rapier"
import { Suspense } from "react"

<Canvas>
  <Suspense>
    <Physics>
      {/* 落ちる箱 */}
      <RigidBody position={[0, 5, 0]}>
        <mesh>
          <boxGeometry args={[1, 1, 1]} />
          <meshStandardMaterial />
        </mesh>
      </RigidBody>

      {/* 地面：RigidBody の外に置いたコライダーは静的な当たり判定になる */}
      <CuboidCollider position={[0, -1, 0]} args={[20, 0.5, 20]} />
    </Physics>
  </Suspense>
</Canvas>
```

## Physics の主な props

- `gravity`：重力ベクトル。既定は地球相当 `[0, -9.81, 0]`。無重力は `[0, 0, 0]`。
- `timeStep`：シミュレーションの刻み。既定は 1/60 固定。`"vary"` でフレームの実時間に追従させることもできるが、安定性と再現性が落ちるので通常は固定のまま。
- `debug`：全コライダーをワイヤーフレーム表示する。開発中だけ付け、本番では外す。
- `paused`：シミュレーションを止める。
- `colliders`：配下の RigidBody の自動コライダー生成の既定値を全体に指定（下記）。
- `updateLoop="independent"`：物理をレンダリングループから切り離し、動いている物体があるときだけ再描画させる。`frameloop="demand"` の Canvas と組み合わせる省電力向け設定。

## RigidBody

メッシュを `<RigidBody>` で包むと物理ボディになる。主要な props：

- `type`：挙動の種類。既定は `"dynamic"`（重力と力で動く）。
  - `"fixed"`：動かない（地面・壁）。
  - `"kinematicPosition"`：コードで位置を指定して動かす（エレベーター、動く足場）。`setNextKinematicTranslation` で動かすのが正規の手順。
  - `"kinematicVelocity"`：速度を指定して動かす。
- `colliders`：自動コライダーの形状。`"cuboid"`（外接ボックス）、`"ball"`（外接球）、`"hull"`（凸包）、`"trimesh"`（実形状そのまま）、`false`（自動生成を切って手動コライダーだけにする）。既定は `"cuboid"`。
- 物理パラメータ：`restitution`（反発係数）、`friction`（摩擦）、`density` / `mass`（質量。どちらか一方でよい）、`linearDamping` / `angularDamping`（減衰）、`gravityScale`（このボディだけ重力の効きを変える）。
- `ccd`：連続衝突判定。高速で動く小さな物体が薄い壁をすり抜ける場合に付ける（コストは上がる）。
- `canSleep={false}`：静止してもスリープさせたくない場合。スリープ中のボディは力が加わるまで計算から外れる。
- `position` / `rotation`：初期配置。重心が形状の中心に来るよう作ると補間が安定する。

ref で生の Rapier ボディ（`RapierRigidBody` 型）に触れる。動かし方の作法はボディの種類で違う：

- dynamic：`applyImpulse`（瞬間的な押し）、`addForce`（継続的な力。毎フレーム加えるなら useFrame 内で）、`applyTorqueImpulse`、`setLinvel` / `setAngvel`（速度の直接指定）、`setTranslation` / `setRotation`（ワープさせる場合）。
- kinematicPosition：`setNextKinematicTranslation` / `setNextKinematicRotation` を毎フレーム呼ぶ。`setTranslation` で直接置くと衝突解決が正しく働かない。
- 座標の読み取りは `translation()` / `rotation()`。戻り値は Three.js の型と互換がないので、変換ヘルパー `vec3()`、`quat()`、`euler()`（すべてこのライブラリから import できる）を通す。逆に「セット側」は Three.js のオブジェクトをそのまま渡せる。

## コライダー

- RigidBody 内にコライダーコンポーネントを置くと、その形状が追加される。複数を組み合わせた複合形状（コンパウンド）も作れる。
- 種類：`CuboidCollider`、`RoundCuboidCollider`、`BallCollider`、`CapsuleCollider`、`CylinderCollider`、`ConeCollider`、`ConvexHullCollider`、`TrimeshCollider`、`HeightfieldCollider`、任意のメッシュに付ける `MeshCollider`（`type` で hull / trimesh を指定）。
- **最重要の注意：`CuboidCollider` の `args` は「半分のサイズ」（half extents）**。幅 2 の箱なら `args={[1, 1, 1]}`。BallCollider は半径、CapsuleCollider は `[halfHeight, radius]` の順。
- `trimesh` は実形状どおりの判定になるが処理が重く、**dynamic ボディに付けると不安定**。地形や建物など fixed 側に使うのが定石。可動部は cuboid / ball / hull で近似する。
- `sensor` を付けたコライダーは「すり抜ける検知専用」になる。物理的な接触は起きず、`onIntersectionEnter` / `onIntersectionExit` で出入りだけが分かる（ゴール判定、エリア侵入検知など）。
- `collisionGroups` / `solverGroups` で「どのグループ同士が当たるか」を制御できる。ビットマスクを直接書く代わりに `interactionGroups(所属, [相手...])` ヘルパーを使う。両方向で一致しないと衝突しない点に注意。

## イベント

RigidBody と各コライダーに付けられる：

- `onCollisionEnter` / `onCollisionExit`：衝突の開始・終了。引数の `{ other, target, manifold }` から相手のボディや Object3D、接触点が取れる。
- `onContactForce`：衝突の力の大きさ（`totalForceMagnitude` 等）。落下ダメージ判定などに。
- `onSleep` / `onWake`：スリープ状態の変化。
- センサー用は `onIntersectionEnter` / `onIntersectionExit`。

## ジョイント（hooks）

2つの RigidBody をつなぐ拘束はコンポーネントではなく hooks で作る。対象ボディの ref を2つ渡し、戻り値の ref に生のジョイントが入る。

- `useFixedJoint`：完全固定（くっつける）。
- `useSphericalJoint`：ボールジョイント（鎖、腕）。
- `useRevoluteJoint`：ヒンジ（ドア、車輪）。モーター制御（`configureMotorVelocity`）で車輪を回すような使い方もできる。
- `usePrismaticJoint`：一軸スライド（ピストン）。
- `useRopeJoint`：最大距離だけを制限（ロープ）。
- `useSpringJoint`：距離に応じたバネの力（引数に静止長・剛性・減衰）。

## 大量の物体

同じメッシュを大量に落とすような場合は、1つの `InstancedMesh` を `<InstancedRigidBodies>` で包むとインスタンスごとに個別のボディが付く。`instances` prop に初期位置・回転の配列を渡し、ref は `RapierRigidBody[]` になる（index 指定や forEach で一括操作）。

## 高度な使い方

- `useRapier()`：`world` と `rapier` モジュール自体へのアクセス。手動ステップ（`step(1/60)`）やワールドのスナップショット（`world.takeSnapshot()` と `setWorld(rapier.World.restoreSnapshot(...))` による巻き戻し）に使う。スナップショットの復元は、物体の生成順まで同一でないと崩れる。
- `useBeforePhysicsStep` / `useAfterPhysicsStep`：物理ステップの前後に処理を差し込む。
- `useFilterContactPair` / `useFilterIntersectionPair`：衝突ペア自体をフィルタする（片側通行の足場など）。**物理ステップの最中にボディのプロパティを読むとエラーになる**ため、必要な状態は `useBeforePhysicsStep` でキャッシュしておくのが必須パターン。

## 実務上の注意まとめ

- まず `debug` 表示でコライダーの形を確認する。見た目と判定のズレは大抵ここで分かる。
- パフォーマンスの要点は「コライダーの数を減らす・形を単純にする」。trimesh と hull は必要最小限に。
- 薄い壁や床を高速物体が抜ける場合は、壁を厚くするか、物体側に `ccd` を付ける。
- 物理の見た目がカクつくときは `timeStep` を `"vary"` にせず固定のままにし、補間（interpolation、既定で有効）に任せる。
- 詳細な props と型は公式 API ドキュメント（https://pmndrs.github.io/react-three-rapier/ ）と Rapier 本体のドキュメント（https://rapier.rs/docs/user_guides/javascript ）を参照する。

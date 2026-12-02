---
name: react-flow
description: ノードとエッジのインタラクティブな図（フロー図・エディタ）を組むときに使う。部品ライブラリ template に導入済み。
---

# React Flow（@xyflow/react）

ノードベース UI のライブラリ。部品ライブラリ `template/` に `@xyflow/react` 導入済み。

## 基本形
```tsx
import { ReactFlow, Background, Controls, useNodesState, useEdgesState, addEdge } from "@xyflow/react";
import "@xyflow/react/dist/style.css";
const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
<ReactFlow nodes={nodes} edges={edges} onNodesChange={onNodesChange} onEdgesChange={onEdgesChange}
  onConnect={(c) => setEdges((e) => addEdge(c, e))} fitView>
  <Background /><Controls />
</ReactFlow>
```
- 独自ノードは `nodeTypes` に React コンポーネントを登録。ハンドル（`Handle`）で接続点を作る。
- 状態は React 側が持つのが原則（ノード／エッジは通常の state）。レイアウト自動化は dagre／elk の追加導入で。
- 親要素に明示的な高さが必須。

## 注意
- 描画専用の図なら Excalidraw や SVG で足りる。React Flow は「ユーザーがノードを動かし、つなぎ替える」編集体験が要る案件用。
- 大量ノード（数千）では仮想化がないため重くなる。`onlyRenderVisibleElements` を使う。

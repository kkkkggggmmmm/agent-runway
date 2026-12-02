---
name: tanstack-table
description: ソート・フィルタ・ページング付きテーブルを自前レンダリングで組むときに使う。部品ライブラリ template に導入済み。
---

# TanStack Table

ヘッドレスなテーブル状態管理。部品ライブラリ `template/` に `@tanstack/react-table` 導入済み（導入版は v9 系。下記の基本形は v8 系の形なので、row model 等の import 名は v9 の公式ドキュメントで確認してから使うこと）。

## 基本形
```tsx
import { useReactTable, getCoreRowModel, getSortedRowModel, flexRender, createColumnHelper } from "@tanstack/react-table";
const table = useReactTable({ data, columns, getCoreRowModel: getCoreRowModel(), getSortedRowModel: getSortedRowModel() });
```
- 見た目は完全自前（thead／tbody を `table.getHeaderGroups()` 等から描く）。状態（sorting、columnFilters、pagination）は table インスタンスが持つ。
- 行モデルは必要なものだけ足す：`getFilteredRowModel`、`getPaginationRowModel`、`getExpandedRowModel`。
- 大量データはサーバー側ページング（`manualPagination: true` と `pageCount`）に切り替える。行仮想化が要れば TanStack Virtual と組み合わせる。

## 注意
- 列定義はレンダー外で安定させる（毎回作り直すと状態が飛ぶ）。`createColumnHelper` で型を付けると楽。
- UI 付きの表がすぐ要るだけなら Mantine 等の DataTable 的部品の方が速い。これは「表の振る舞いを細かく制御したい」案件用。

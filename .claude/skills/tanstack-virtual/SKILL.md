---
name: tanstack-virtual
description: 長いリストや巨大テーブルを仮想スクロールで軽く描くときに使う。部品ライブラリ template に導入済み。
---

# TanStack Virtual

リスト仮想化（見える範囲だけ描く）のヘッドレスライブラリ。部品ライブラリ `template/` に `@tanstack/react-virtual` 導入済み。

## 基本形
```tsx
import { useVirtualizer } from "@tanstack/react-virtual";
const virtualizer = useVirtualizer({ count: rows.length, getScrollElement: () => parentRef.current, estimateSize: () => 36 });
```
- 親に固定高＋`overflow: auto`、内側に `height: virtualizer.getTotalSize()` の器を置き、行を `transform: translateY(start)` で絶対配置するのが定型。
- 可変高は `measureElement` を行に付けて実測させる。グリッドは `lane` オプション、横方向は `horizontal: true`。
- テーブルと組み合わせる場合は TanStack Table の行モデルと併用する（公式の組み合わせ例がある）。

## 注意
- 数十件程度なら仮想化は不要（a11y と検索性が落ちる）。数百件を超えるリストで初めて効く。
- スクロール位置の復元や末尾追加（チャット型）は自前で面倒を見る必要がある。

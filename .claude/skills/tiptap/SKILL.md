---
name: tiptap
description: リッチテキストエディター（WYSIWYG）を組み込むときに使う。部品ライブラリ template に導入済み。
---

# Tiptap

ProseMirror ベースのヘッドレス WYSIWYG エディタ。部品ライブラリ `template/` に `@tiptap/react`、`@tiptap/starter-kit`、`@tiptap/pm` 導入済み。

## 基本形
```tsx
import { useEditor, EditorContent } from "@tiptap/react";
import StarterKit from "@tiptap/starter-kit";
const editor = useEditor({ extensions: [StarterKit], content: "<p>初期値</p>" });
return <EditorContent editor={editor} />;
```
- 機能は拡張で足す（Link、Image、Table、Placeholder、CharacterCount 等はいずれも `@tiptap/extension-*` を追加導入）。
- ツールバーは自前で組み、`editor.chain().focus().toggleBold().run()` の形で命令する。活性判定は `editor.isActive("bold")`。
- 出力は `editor.getHTML()`／`editor.getJSON()`。保存の正本は JSON（再編集が安定）、表示専用なら HTML。
- Markdown 入出力は公式の `@tiptap/markdown`（v3 系）を使う。

## 注意
- ユーザー入力 HTML をそのまま描画しない（保存時・表示時にサニタイズ）。getHTML の結果も信頼しすぎない。
- SSR では `immediatelyRender: false` を検討（ハイドレーション不一致の回避）。

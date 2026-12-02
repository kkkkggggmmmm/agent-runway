---
name: react-hook-form
description: React のフォーム状態管理と検証を軽く正確に実装するときに使う。部品ライブラリ template に導入済み。
---

# React Hook Form

非制御コンポーネント中心の軽量フォームライブラリ。部品ライブラリ `template/` に `react-hook-form` 導入済み。

## 基本形
```tsx
import { useForm } from "react-hook-form";
const { register, handleSubmit, formState: { errors } } = useForm<Inputs>();
<form onSubmit={handleSubmit(onSubmit)}>
  <input {...register("name", { required: "必須です" })} />
  {errors.name && <p>{errors.name.message}</p>}
</form>
```
- 再レンダリングが少ないのが強み。入力値は ref 経由で読む。
- スキーマ検証は zod と `@hookform/resolvers/zod`（必要時に追加導入）が定番。resolver に渡せば検証と型が一本化できる。
- 制御コンポーネント（独自 UI 部品）は `Controller` で包む。Mantine／Base UI 等の部品と組み合わせる場合はこちら。
- 動的フィールドは `useFieldArray`、監視は `watch`／`useWatch`（useWatch の方が再描画範囲が狭い）。

## 注意
- `register` の検証ルールだけで済ませず、サーバー側検証と必ず二重化する（フロント検証は UX 用）。

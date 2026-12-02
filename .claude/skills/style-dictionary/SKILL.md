---
name: style-dictionary
description: デザイントークン（色・余白・文字）を CSS／iOS／Android 等へ一括変換・同期するときに使う。部品ライブラリ template に導入済み。
---

# Style Dictionary

デザイントークンの正本（JSON）を各プラットフォーム形式へ変換するビルドツール。部品ライブラリ `template/` に `style-dictionary` 導入済み。

## 流れ
1. トークンを JSON で書く（`tokens/color.json` など。値は `{ "value": "#fff" }` 形式、参照は `{color.base.value}` の形）。
2. 設定でプラットフォームと出力形式を指定して `npx style-dictionary build`。
```js
// sd.config.js
export default { source: ["tokens/**/*.json"], platforms: {
  css: { transformGroup: "css", buildPath: "build/", files: [{ destination: "variables.css", format: "css/variables" }] },
  js: { transformGroup: "js", buildPath: "build/", files: [{ destination: "tokens.js", format: "javascript/es6" }] },
}};
```
- Tailwind v4 へ渡す場合は CSS 変数形式で出し、`@theme` から参照するのが素直。
- Figma 側のトークン（Tokens Studio の JSON）はそのまま source にできる。

## 注意
- トークンの命名が全プラットフォーム共通の設計になる。色は用途名（surface／on-surface 等）で持ち、見た目名で持たない。
- 変換はビルド工程。生成物を手で編集しない（正本はトークン JSON）。

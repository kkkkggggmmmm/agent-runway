---
name: testing-library
description: React コンポーネントをユーザーの操作目線でテストするときに使う。部品ライブラリ template に導入済み。
---

# Testing Library

「ユーザーが画面をどう使うか」の目線でテストするライブラリ群。部品ライブラリ `template/` に devDependencies として `@testing-library/react`、`@testing-library/dom`、`@testing-library/jest-dom`、`@testing-library/user-event` 導入済み。ランナーは vitest（または jest）を案件側で用意する。

## 基本形
```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import "@testing-library/jest-dom/vitest";
test("送信できる", async () => {
  render(<Form />);
  await userEvent.type(screen.getByLabelText("名前"), "山田");
  await userEvent.click(screen.getByRole("button", { name: "送信" }));
  expect(await screen.findByText("保存しました")).toBeInTheDocument();
});
```
- クエリの優先順位：getByRole ＞ getByLabelText ＞ getByText。data-testid は最終手段。
- 操作は fireEvent より userEvent（実際のユーザー操作に近い）。非同期の出現待ちは findBy*。
- セットアップファイルで jest-dom のマッチャを読み込む（vitest は `setupFiles`）。

## 注意
- 実装詳細（state やクラス名）をテストしない。壊れやすいテストの主因。
- ブラウザ実機での確認は Playwright（template 導入済み）の担当。役割を分ける。

---
name: uppy
description: 再開可能なアップロードやドラッグ＆ドロップ式のアップロード UI を付けるときに使う。部品ライブラリ template に導入済み。
---

# Uppy

ファイルアップロードのフレームワーク。部品ライブラリ `template/` に `@uppy/core`、`@uppy/dashboard`、`@uppy/xhr-upload` 導入済み。

## 基本形
```ts
import Uppy from "@uppy/core";
import Dashboard from "@uppy/dashboard";
import XHRUpload from "@uppy/xhr-upload";
import "@uppy/core/css/style.min.css";
import "@uppy/dashboard/css/style.min.css";
const uppy = new Uppy({ restrictions: { maxFileSize: 10 * 1024 * 1024, allowedFileTypes: ["image/*"] } })
  .use(Dashboard, { inline: true, target: "#uppy" })
  .use(XHRUpload, { endpoint: "/upload" });
```
- 再開可能アップロードは `@uppy/tus`（tus プロトコル、必要時に追加導入）。S3 直送は `@uppy/aws-s3`。
- 取得元はプラグインで増やせる（Webcam、ScreenCapture、Url、GoogleDrive 等はいずれも追加導入）。
- React では `@uppy/react` の `<Dashboard>` コンポーネントか、useEffect で手動マウントする。

## 注意
- アップロード先の認証・署名はサーバー側の責務。フロントに恒久キーを置かない。
- 単発の小さなアップロードなら素の input＋fetch で十分。Uppy は「複数・大容量・再開・進捗表示」が要る案件用。

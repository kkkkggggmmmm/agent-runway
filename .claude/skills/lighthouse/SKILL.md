---
name: lighthouse
description: Web ページのパフォーマンスとアクセシビリティを監査し、スコアと改善項目を出すときに使う。部品ライブラリ template に導入済み。
---

# Lighthouse

Google 製の Web 監査ツール。部品ライブラリ `template/` に `lighthouse` 導入済み（CLI として使う）。

## 実行
```bash
npx lighthouse https://example.com --output=json --output-path=./report.json --chrome-flags="--headless --no-sandbox"
```
- この VM では Chrome のサンドボックス制約があるため `--no-sandbox` が要る。対象は到達可能な URL（ローカル開発サーバーでも可）。
- 主要指標：Performance スコア、LCP／INP／CLS、Accessibility スコア。監査結果 JSON の `audits` に項目別の所見と推定改善量が入る。
- CI で継続監査する場合は Lighthouse CI（`@lhci/cli`、必要時に追加導入）。

## 注意
- スコアは実行環境の速度に強く依存する。絶対値ではなく「同条件での前後比較」と「失敗している監査項目の中身」で判断する。
- 実ページの監査は対象サイトへの通常アクセスの範囲で行う。ログインが必要な画面は認証付き Chrome のリモートデバッグ経由になるため、その場合は手順を別途相談する。

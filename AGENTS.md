# Agent Runway engineering contract

## Product invariant

- ChatGPT Work and Codex are one shared allowance in the primary UI.
- Never invent a Work-versus-Codex attribution split.
- Treat App Server values as authoritative. Derived forecasts must disclose freshness and confidence.
- Missing windows are unavailable, never zero or full.

## Security invariant

- Never read, copy, serialize, upload, or directly manage OAuth credential files.
- In Cloud Broker mode, only the documented `codex app-server` may manage its own authentication state in the host-owned private persistent volume. Agent Runway code must never inspect that state or move it between hosts.
- Never call private ChatGPT backend endpoints.
- Never store prompts, thread contents, repository paths, or email addresses.
- Bind the local bridge to loopback only.
- Mobile access may relay quota snapshots only through encrypted HTTPS and a revocable high-entropy token.
- Cloud Broker mode may return only authentication state and quota snapshots over same-origin HTTPS. It must use app-server's stdio protocol internally; never expose an app-server WebSocket or generic Codex execution endpoint to the internet.
- The Cloud Broker must run on a single-user, private persistent container with TLS at the edge. Serverless/edge runtimes without a durable private volume are not valid auth hosts.
- The cloud snapshot table must deny direct browser/table access; only the custom-authenticated Edge Function may read or write it.
- Pairing and bootstrap secrets must stay out of query strings, server logs, and source control. A one-time bootstrap secret may appear only in a URL fragment and must be invalidated after issuance of the mobile session.
- Desktop builds must use the documented `codex app-server` stdio protocol and discard stderr that may contain local paths.
- Do not bundle, copy, or inspect the user's Codex authentication files.

## Quality gate

Run `npm run check` and `npm run desktop:test` on a Rust-capable host. Core calculation or App Server protocol regressions block release.

## 配色の決まり（2026-12-02 本人指示・全作品共通）

- 本人の指示（原文、2026-12-02）：「なんでテンプレート配色にしちゃうの?」「配色の松葉色とクリーム色主体なのはテンプレート感強いからやめて。他のプロジェクトにも徹底して。」
- クリーム色・生成りの紙色（例 `#f6f3ec`・`#faf7f1`・`#fffdf8`・`#ece6da`）を地の色にしない。松葉・深緑などのくすんだ緑を主な色にしない。クリーム地に赤茶（テラコッタ）を合わせない。紺青1色にリンク・ボタン・選択中・見出し・注意書きをすべて担わせない。
- 「クリーム地＋明朝（セリフ）の見出し＋くすんだ強調色1色」のような、生成AIが作りがちな型を避ける。色は役割で決め、題材に根ざして選ぶ。
- 新しい配色は、実際の画面に当てた見本・写真で本人に見せてから採用する。図・グラフの色は、色覚の多様性とコントラストを点検する道具で確かめる。
- 今の配色がこの決まりに当たる場合は、作り直しを本人と相談してから行う（勝手に全面変更しない）。
- 共通の正本：本人の共通の作業標準（非公開のリポジトリ）§2.5。

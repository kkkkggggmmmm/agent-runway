---
name: vercel-cost-efficiency
description: Vercel Cost Efficiency Protocol v1.0 — shared operating rules for Claude Code, Codex and OpenCode on this machine. Use this skill whenever a task involves Vercel deployments, Preview generation, production releases, re-running CI or builds, or anything that affects Vercel / GitHub Actions / external AI API costs. It separates saving work to GitHub from deploying to Vercel, limits Preview generation to the stages where it is actually needed, forbids re-running already-passed verification for the same SHA without a concrete reason, and reserves billing settings, retention changes, deployment deletion and production releases for explicit user approval.
---

# Vercel Cost Efficiency Protocol v1.0（候補）

The source of truth is `~/workspace/parts-library/VERCEL-COST-EFFICIENCY.md`.
This skill is the distributed copy of the same text. If the two ever differ,
the source of truth wins.

Adopted 2026-11-30 after a Vercel operations cost audit: the Pro plan's
monthly usage credit ($20) had reached 75% consumption ($15, notified
2026-11-29). Measured billing was ~87% build CPU and ~12% deployment /
function storage, so the first priority is reducing Preview frequency and
duplicate builds — not lowering the quality of the published apps.

## 開発・配信原則

1. GitHubへの成果保存とVercelデプロイを分離する。
2. 通常の開発・研究・文言修正では、原則としてPreviewを生成しない。
3. ローカル検証、成果の統合、既存レビューを優先する。
4. Previewは利用者の画面確認、統合受入、公開前検証に必要な段階で生成する。
5. 同一SHA・同一条件の合格済み検証は、具体的な懸念や変更なしに再実行しない。
6. 既存の医学的安全境界、セキュリティ、容量上限、公開ゲートを節約のために緩和しない。

## 利用クレジットに応じた運用

- 50%未満：通常の節約運用。
- 50〜75%：不要なPreviewと重複ビルドを重点的に抑制。
- 75〜90%：Previewを受入候補・重要な画面確認に限定する。
- 90%以上：緊急修正と明示的に承認された配信を優先する。

## アセット

- 静的配信を基本とする。
- 内容ハッシュ付きアセットを再利用する。
- 巨大な画像、3Dモデル、地図データは必要時に取得する。
- HTML、更新目録、Service Worker、認証対象の応答を無条件に長期キャッシュしない。
- 医学画像の原本性を損なわない。

## 費用と権限

- Vercel、GitHub Actions、外部AI APIの費用を別々に評価する。
- 既存担当との重複作業を避ける。
- 課金設定、契約、保持期間の変更、デプロイ削除、本番公開は許可なしに行わない。
- 費用削減の実績は請求・利用記録で確認し、推定を実績と呼ばない。

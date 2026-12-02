---
name: mem0-local
description: Self-hosted Mem0 memory layer running entirely on this VM (embedded Qdrant + SQLite). Use it as a supplementary semantic memory alongside MEMORY.md — store durable facts, decisions and state changes with `add`, recall them with `search` when starting or resuming long tasks, and check `list` before acting on possibly stale assumptions. Trigger when a task spans sessions, when the user says "remember this in mem0", or when you need to check whether a newer decision supersedes an older one.
---

# Mem0（セルフホスト版）— このVM内の永続メモリ

Mem0 の OSS SDK をこの VM 内だけで動かす構成。記憶データは外部に出ない。

## 構成
- SDK: `mem0ai`（Python）— venv は `~/workspace/python-tools/mem0-venv/`
- ヘルパー: `~/workspace/mem0-local/bin/mem0_local.py`
- ベクトル保存: embedded Qdrant `~/workspace/mem0-local/qdrant/`（サーバー不要）
- 履歴: SQLite `~/workspace/mem0-local/history.db`
- 事実抽出 LLM: OpenAI `gpt-4o-mini`、埋め込み: `text-embedding-3-small`
  - API キーは Muse の資格情報サロゲート経由（実キーはスクリプトに見えない）。外部送信は api.openai.com への抽出・埋め込みリクエストのみ
- Mem0 のテレメトリは無効化済み（`MEM0_TELEMETRY=false`）
- クラウド版 Mem0（app.mem0.ai）とは無関係。アカウント登録はしていない

## 使い方

```bash
PY=~/workspace/python-tools/mem0-venv/bin/python
HELPER=~/workspace/mem0-local/bin/mem0_local.py

# 記憶する（文章から事実を自動抽出して保存）
$PY $HELPER add --user-id mizoguchi --text "ユーザーは…という決定をした"

# 抽出せず原文のまま保存
$PY $HELPER add --user-id mizoguchi --text "…" --raw

# 思い出す（意味検索、スコア付きで返る）
$PY $HELPER search --user-id mizoguchi --query "駐車場の条件"

# 一覧・削除
$PY $HELPER list --user-id mizoguchi
$PY $HELPER delete --id <memory-id>
$PY $HELPER delete-all --user-id mizoguchi
```

## 運用ルール
- `user_id` は原則 `mizoguchi`。テストは別 ID を使い、終わったら `delete-all` で消す。
- 記憶は上書きされず時系列で蓄積される（ADD-only）。矛盾する新情報もそのまま追加してよい。検索結果では `created_at` が新しいものと、内容に変化が書かれたものを最新として扱う。
- これは補助レイヤーであり、正本は従来どおり `~/MEMORY.md`。重要な決定・恒常ルールは MEMORY.md にも書く。Mem0 側だけにしかない情報を根拠に重要な判断をしない。
- パスワード・APIキー・認証コードなどの秘密は絶対に保存しない。
- 長時間タスクの開始時と再開時に、タスクの前提条件を `search` で確認すると、前提の取り違えを防げる。

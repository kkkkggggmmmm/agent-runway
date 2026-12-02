---
name: yt-dlp
description: yt-dlp — 1000以上のサイトに対応する動画・音声ダウンロード CLI。この VM では media-venv に導入済み。Trigger when the user asks to download a reference video/audio from a supported site for their own project work. Hard constraint: do NOT use it for YouTube, Spotify, or Instagram — downloads from those services are out of scope in this environment; offer alternatives (e.g. reading captions/comments via connectors) instead.
---

# yt-dlp の使い方

動画・音声の取得用 CLI（Unlicense）。`~/workspace/python-tools/media-venv/bin/yt-dlp` に導入済み。

## 使ってよい範囲（重要）
- ユーザー自身のプロジェクト素材や、権利上問題のない参考動画の取得に使う。
- **YouTube / Spotify / Instagram からのダウンロードには使わない**（この環境のルールで対象外）。それらの内容確認は、字幕・キャプション・コメントを読むコネクタ経由の方法を案内する。
- 有料・限定公開コンテンツの回避取得、DRM 回避はしない。

## 基本コマンド
```bash
YTDLP=~/workspace/python-tools/media-venv/bin/yt-dlp
$YTDLP -F <URL>            # 形式一覧
$YTDLP -f "bv*+ba/b" -o "%(title)s.%(ext)s" <URL>   # 最良の映像+音声
$YTDLP -x --audio-format mp3 <URL>                    # 音声だけ
$YTDLP --write-subs --sub-langs "ja.*" <URL>          # 字幕だけ取得
```
- 取得したファイルは `~/workspace/` 配下の作業フォルダに置く（/tmp は消える）。
- サイト側の利用規約とレート制限を守り、大量取得はしない。

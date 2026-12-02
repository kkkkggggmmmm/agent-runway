---
name: ffmpeg
description: このVMに導入済みの FFmpeg／ffprobe（8.1.2）で動画・音声を処理するときの要点。メタ情報の取得、切り出し・結合、リサイズ・クロップ、音声の抽出・変換、GIF化、サムネイル抽出など、Muse の動画作業でよく使うパターンと、Remotion 等のレンダリング結果の後処理・検証の作法をまとめる。
---

# FFmpeg の使い方（このVMの実物に基づく）

FFmpeg は動画・音声の変換／加工ツール。GitHub の FFmpeg/FFmpeg はその本体リポジトリで、clone して使うものではない。このVMではシステムパッケージとして導入済みで、そのままコマンドを使う。

## この環境での前提（2026-11-29 実測）

- `/usr/bin/ffmpeg` と `/usr/bin/ffprobe`、バージョンは **8.1.2**（Ubuntu ビルド、GPL 有効）。部品ライブラリ INDEX にも「システム導入済み」として登録済み。新規導入は不要。
- 使える主要エンコーダ（実測で確認）：映像は libx264、libx265、libvpx-vp9、AV1（libaom-av1、libsvtav1）、libwebp／アニメーション WebP、GIF、PNG／APNG、JPEG XL。音声は AAC、libmp3lame（MP3）、libopus、libvorbis。
- 字幕焼き込み（libass）、drawtext（libfreetype／fontconfig）、手ぶれ補正（libvidstab）、rubberband（テンポ変更）等も有効。
- ハードウェア支援（cuda／vaapi 等）が一覧に出るが、**このVMに GPU はないので使わない**。CPU エンコード前提で時間を見積もる。

## まず ffprobe で中身を見る

変換の前後に、必ず実物を確認する。「コマンドが成功した」だけでは成果物の保証にならない。

```bash
# 概要（長さ・ビットレート・ストリーム構成）
ffprobe -hide_banner input.mp4

# 機械可読で全部出す（検証・スクリプト処理用）
ffprobe -v error -show_format -show_streams -of json input.mp4

# 長さだけ（秒）
ffprobe -v error -show_entries format=duration -of csv=p=0 input.mp4

# 解像度とフレームレート
ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate -of csv=p=0 input.mp4
```

## よく使うパターン

### 切り出し

```bash
# 先頭から速く切り出す（キーフレーム単位、無劣化・高速。境界は粗い）
ffmpeg -ss 00:01:30 -i input.mp4 -t 20 -c copy out.mp4

# 正確に切り出す（再エンコード。-ss を -i の後ろに置くとフレーム精度）
ffmpeg -i input.mp4 -ss 00:01:30 -t 20 -c:v libx264 -c:a aac out.mp4
```

### 結合

```bash
# 同じコーデック・解像度のファイル群（list.txt に file 'a.mp4' の形式で列挙）
ffmpeg -f concat -safe 0 -i list.txt -c copy out.mp4

# 形式がばらばらの場合は concat フィルタで再エンコードして繋ぐ
ffmpeg -i a.mp4 -i b.mp4 -filter_complex "[0:v][0:a][1:v][1:a]concat=n=2:v=1:a=1[v][a]" -map "[v]" -map "[a]" out.mp4
```

### リサイズ・クロップ

```bash
# 横幅1280に（高さは偶数に自動調整）
ffmpeg -i input.mp4 -vf "scale=1280:-2" out.mp4

# 中央を 16:9 にクロップしてから 1280x720 に
ffmpeg -i input.mp4 -vf "crop=ih*16/9:ih,scale=1280:720" out.mp4
```

### 音声の抽出・変換

```bash
# 音声だけを MP3 で取り出す
ffmpeg -i input.mp4 -vn -c:a libmp3lame -q:a 2 audio.mp3

# WAV（文字起こし等の前処理向け、16kHz モノラル）
ffmpeg -i input.mp4 -vn -ac 1 -ar 16000 audio.wav

# 音量の正規化（配信向けの目安は loudnorm）
ffmpeg -i input.mp4 -af loudnorm -c:v copy out.mp4
```

### GIF 化（2パスでパレットを作るのが定石）

```bash
ffmpeg -ss 5 -t 3 -i input.mp4 -vf "fps=12,scale=480:-1:flags=lanczos,palettegen" -y palette.png
ffmpeg -ss 5 -t 3 -i input.mp4 -i palette.png -lavfi "fps=12,scale=480:-1:flags=lanczos[x];[x][1:v]paletteuse" out.gif
```

### サムネイル抽出

```bash
# 指定時刻の1フレーム
ffmpeg -ss 00:00:10 -i input.mp4 -frames:v 1 thumb.jpg

# 映像の中から代表フレームを自動で選ばせる
ffmpeg -i input.mp4 -vf "thumbnail" -frames:v 1 thumb.jpg
```

### その他

- 速度変更：映像は `-vf "setpts=0.5*PTS"`（2倍速）、音声は `-af "atempo=2.0"` を併用。
- Web 配信用の無難な MP4：`-c:v libx264 -crf 20 -preset medium -c:a aac -b:a 128k -movflags +faststart`。CRF は小さいほど高画質・大容量（18〜23 が実用域）。
- WebM：`-c:v libvpx-vp9 -b:v 0 -crf 30 -c:a libopus`。

## Remotion 等と組み合わせるとき

- Remotion のレンダリング自体は Remotion が行う。ffmpeg の出番は**後処理と検証**：レンダリング結果の切り出し・結合・圧縮、サムネイルや GIF の派生生成、音声トラックの抽出（文字起こし用）、素材側の事前変換（解像度や形式を揃える）。
- レンダリング後は ffprobe で長さ・解像度・音声ストリームの有無を確認してから納品する。音が出ない、長さが合わない等の不具合はここで先に捕まえる。
- 動画ハーネス（部品ライブラリ HARNESS.md の系統B）でも書き出し後の再生確認が品質ゲートになっている。ffmpeg はその確認・修正の道具。

## 実務注意

- 上書きには `-y`、対話を避けるためバッチ処理では常時付ける。出力を上書きで潰す前に、入力と出力のパスが同じになっていないか確認する。
- パスに空白や日本語が含まれる場合は必ずクォートする。
- 大きな中間ファイルは `/tmp`（容量の小さい tmpfs）に置かず、`~/workspace` 配下で作業する。
- 無劣化で済む処理（切り出し・結合）は `-c copy` を優先し、再エンコードは必要なときだけ。再エンコードした場合は画質と容量の両方を結果で確認する。
- 終了コードが 0 でも成果物が壊れていることがある。最後は ffprobe（と必要なら数フレームの画像抽出）で実物を見る。

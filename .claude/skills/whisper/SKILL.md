---
name: whisper
description: OpenAI Whisper（openai/whisper）— 多言語対応の音声認識モデル。この VM では media-venv に導入済みで、CPU で小さいモデル（tiny/base/small）を動かせる。Trigger when the user wants subtitles/transcription from an audio or video file and a local, file-based run fits (for long or resumable jobs prefer the transcribe-recordings skill; for GPU diarization see the whisperx skill).
---

# Whisper の使い方（このVMで実行可能）

OpenAI の音声認識モデル Whisper（MIT）。90以上の言語に対応し、日本語の文字起こしと字幕（srt/vtt）出力ができる。

## この環境での状態
- `~/workspace/python-tools/media-venv/` に `openai-whisper` を導入済み。呼び出しは `~/workspace/python-tools/media-venv/bin/whisper`。
- この VM は GPU なし。CPU では tiny/base が実用、small は短めの音声まで。medium 以上は時間がかかりすぎるため、長い音声は分割するか `transcribe-recordings` スキルの手順を使う。
- モデルファイルは初回実行時にダウンロードされる（~/.cache/whisper）。

## 使い方
```bash
WHISPER=~/workspace/python-tools/media-venv/bin/whisper
# 日本語の文字起こし（srt字幕も同時に出す）
$WHISPER input.mp4 --model base --language ja --output_format all --output_dir out/
# 形式を指定：txt / srt / vtt / json
$WHISPER input.wav --model small --language ja --output_format srt
```
- 動画ファイルもそのまま渡せる（内部で FFmpeg を使う。FFmpeg は導入済み）。
- 話者分離（誰が話したか）は本家 Whisper には無い。必要な場合は WhisperX（`whisperx` スキル、GPU 前提）を検討する。

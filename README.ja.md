# OffScribe · 100% オフライン AI 文字起こし＆オンデバイス話者分離 (Android)

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

**公式ページ:** https://wjsghk7664.github.io/offscribe-android/  
**Pro 買い切り版購入 (`$19.99` · APK 即時DL):** https://buy.polar.sh/polar_cl_MD9NWkJ4fLxyUWDKrVVYHZVRdcXG08xKK8KSt1SFnf2  
**無料体験版 APK (10分まで無料):** https://github.com/wjsghk7664/offscribe-android/releases  
**プライバシーポリシー:** https://wjsghk7664.github.io/offscribe-android/privacy-policy.html

**OffScribe** は、音声ファイル・声紋特徴量・議事録テキストを外部クラウドへ **1バイトも送信せず**、Android 端末内だけで録音・話者分離・多言語文字起こしを完結させるローカルファーストの議事録スタジオです。

---

## 主な機能

- **完全オンデバイス話者分離 + 多言語 ASR**
  - `sherpa-onnx` 2.0.4 ネイティブエンジン (`arm64-v8a` / `armeabi-v7a` / `x86_64`) を搭載
  - **ステージ 1 (話者分離):** Pyannote Segmentation 3.0 (`int8`) + 3D-Speaker ERes2Net Base 埋め込み + FastClustering (1名高速モード時は Silero VAD)
  - **ステージ 2 (多言語文字起こし):** SenseVoice-Small (`int8`) により **日本語・韓国語・英語・中国語・広東語** に対応し、句読点付与と逆テキスト正規化 (ITN) をローカル実行
- **メモリ上限管理 2 ステージ処理**
  - 話者分離完了後にネイティブメモリを解放してから ASR モデルを読み込むため、両エンジンが同時に RAM を占有しません。
  - 24 秒を超える連続発話は静音 (低 RMS) 区間で自動分割し、1 発話ごとにローカル SQLite へ逐次保存します。
- **画面オフ・省電力対策フォアグラウンドサービス**
  - `microphone` / `dataSync` 専用 Foreground Service と `PARTIAL_WAKE_LOCK` により、画面オフ時やアプリ切り替え中も長時間録音・変換を継続します。
- **ローカル音声デコード＆通話録音フォルダ連携 (SAF)**
  - Android 標準 `MediaExtractor`/`MediaCodec` で `WAV`, `M4A`, `MP3`, `OGG`, `OPUS`, `AMR`, `3GP`, `AAC`, `FLAC` を端末内デコード。
  - 制限権限を使わず Storage Access Framework (SAF) でユーザー選択フォルダ (例: `Recordings/Call`) を連携し、2 名話者分離プリセットをワンタップ適用します。
- **インタラクティブ議事録＆オフライン書き出し**
  - 話者別発話比率バーおよび話者名の一括変更
  - 発言・ブックマークのタップで同期音声再生へジャンプ (`0.75x`〜`2.0x`)
  - 日本語・韓国語・英語・中国語対応のローカル全文検索
  - **A4 PDF レポート**、**Markdown (`.md`)**、**SRT 字幕 (`.srt`)**、**テキスト (`.txt`)** 書き出し

---

## 実機オンデバイス検証の実測値

実機 **Google Pixel 9** (`Android 16`, `arm64-v8a`) 上で正式署名済み Release APK を使い、27.27 秒の韓・英 2 名会話 WAV サンプルを処理した計測結果です。

| 項目 | 実測値 | 計測条件 |
| :--- | :---: | :--- |
| 処理速度 (RTF) | **`0.26x`** (約 7.1 秒) | 27.27 秒 KO+EN 2 名 WAV（ステージ 1 話者分離 + ステージ 2 SenseVoice-Small Int8） |
| ピーク RAM | **`316 MB`** | 話者分離解放後に ASR を読み込む 2 段階パイプライン |
| モデル消費容量 | **`268.3 MB`** | ローカル ONNX 4 モデル（圧縮ダウンロード約 `210 MB`、展開 53 秒） |
| 話者分離結果 | **`2 SPK`** (`69%` / `31%`) | 発話ごとの `KO` / `EN` 自動判定、logcat エラー `0` 件 |

---

## プライバシーと APK 検証

| コンポーネント | 通信有無 | 説明 |
| :--- | :---: | :--- |
| 音声録音・再生 | なし | 100% ローカル `16kHz` PCM WAV・アプリ専用ストレージ |
| 話者分離・文字起こし | なし | 初回モデル取得後は機内モードで完全動作 |
| 議事録保管庫・検索 | なし | ローカル SQLite (`android:allowBackup="false"`) |
| モデル取得機能 | ユーザー操作時のみ | 公式 `k2-fsa/sherpa-onnx` GitHub Releases から直接レジューム取得 |
| ライセンス検証 | オフライン (`direct`) | ローカル ECDSA P-256 署名検証（通信 0 回） |

- **署名証明書 SHA-256:** `d45c6aa62955e2c111883234c4fbb55d1b6d51aaac38d67490e341fa2e2076cd`
- **永続無料枠:** 1 ファイル **10 分以内** の話者分離＋文字起こし＋`.txt` 書き出し・コピーを無料提供しており、ご自身の端末で実測できます。

---

## サポートおよびライセンス表記

- 不具合報告・お問い合わせ: [GitHub Issues](https://github.com/wjsghk7664/offscribe-android/issues)
- プライバシーポリシー: [PRIVACY_POLICY.md](PRIVACY_POLICY.md)
- サードパーティライセンス: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

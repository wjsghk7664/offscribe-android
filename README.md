# OffScribe · 100% Offline AI Transcription & Speaker Diarization for Android

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

**Website:** https://wjsghk7664.github.io/offscribe-android/  
**Buy Pro (Lifetime Android APK · `$19.99`):** https://buy.polar.sh/polar_cl_MD9NWkJ4fLxyUWDKrVVYHZVRdcXG08xKK8KSt1SFnf2  
**Free APK Releases (10-min free):** https://github.com/wjsghk7664/offscribe-android/releases  
**Privacy Policy:** https://wjsghk7664.github.io/offscribe-android/privacy-policy.html

**OffScribe** is a local-first Android voice recorder and transcription studio with **on-device speaker diarization**. Audio recordings, voiceprints, and transcripts stay strictly inside your phone's private storage with **0 bytes uploaded to cloud transcription servers**.

---

## Core Capabilities

- **True On-Device Speaker Diarization + Multilingual ASR**
  - Powered by `sherpa-onnx` 2.0.4 (`arm64-v8a` / `armeabi-v7a` / `x86_64`)
  - **Stage 1 (Speaker Separation):** Pyannote Segmentation 3.0 (`int8`) + 3D-Speaker ERes2Net Base speaker embeddings + FastClustering (or Silero VAD in Solo Fast Mode)
  - **Stage 2 (Multilingual Speech-to-Text):** SenseVoice-Small (`int8`) supporting **Korean, English, Japanese, Chinese, and Cantonese** with automatic punctuation and inverse text normalization (ITN)
- **Memory-Bounded 2-Stage Pipeline**
  - Diarization models are explicitly released before loading ASR so both engines never occupy RAM simultaneously.
  - Utterances longer than 24 seconds are split at low-energy RMS valleys, and each transcribed turn is immediately checkpointed to local SQLite.
- **Screen-Off Foreground Protection**
  - Dedicated `microphone` and `dataSync` Foreground Services with `PARTIAL_WAKE_LOCK` keep screen-off recordings and long offline AI jobs alive.
- **Local Audio Import & Call Recording Folder Link (SAF)**
  - Decodes `WAV`, `M4A`, `MP3`, `OGG`, `OPUS`, `AMR`, `3GP`, `AAC`, and `FLAC` locally via Android `MediaExtractor`/`MediaCodec`.
  - Connects any user-chosen folder (such as `Recordings/Call`) via Android Storage Access Framework (SAF) with zero restricted permissions and applies a 2-speaker preset in one tap.
- **Interactive Transcript Studio & Offline Exports**
  - Proportional speaker talk-time bar and global speaker renaming
  - Tap any turn or bookmark to jump synced audio playback (`0.75x`–`2.0x`)
  - Offline CJK-safe search across titles, speakers, and text
  - Export to **Editorial A4 PDF**, **Markdown** (`.md`), **SRT Subtitles** (`.srt`), and **Plain Text** (`.txt`)

---

## Verified On-Device Measurements

Measured on a physical **Google Pixel 9** (`Android 16`, `arm64-v8a`) running the signed release APK on a 27.27-second bilingual Korean + English 2-speaker WAV sample:

| Metric | Measured Result | Conditions |
| :--- | :---: | :--- |
| End-to-End Speed (RTF) | **`0.26x`** (~7.1 s) | 27.27 s KO+EN 2-speaker WAV (Stage 1 diarization + Stage 2 SenseVoice-Small Int8) |
| Peak Process RAM | **`316 MB`** | 2-stage pipeline releasing diarizer before ASR load |
| Installed Model Footprint | **`268.3 MB`** on disk | 4 local ONNX models (`~210 MB` compressed download, 53 s install) |
| Speaker Separation | **`2 SPK`** (`69%` / `31%`) | Automatic per-turn `KO` / `EN` detection, `0` logcat errors |

---

## Privacy & Verification

| Component | Network Access | Details |
| :--- | :---: | :--- |
| Audio recording & playback | None | 100% local `16kHz` PCM WAV in app-private storage |
| Speaker diarization & ASR | None | Full Airplane Mode operation after one-time ONNX model install |
| Transcript vault & search | None | Local SQLite DB (`android:allowBackup="false"`) |
| Model downloader | User-initiated once | Downloads official ONNX weights directly from `k2-fsa/sherpa-onnx` GitHub Releases with HTTP Range resume |
| License verification | Offline (`direct`) | Local ECDSA P-256 signature verification (`0` network calls) |

- **Release Signing Certificate SHA-256:** `d45c6aa62955e2c111883234c4fbb55d1b6d51aaac38d67490e341fa2e2076cd`
- **Free Tier:** Full on-device speaker diarization + transcription up to **10 minutes per file** + unlimited `.txt` export and copy so you can benchmark speed and accuracy on your own phone first.

---

## Support & Notices

- Bug reports & feature requests: [GitHub Issues](https://github.com/wjsghk7664/offscribe-android/issues)
- Privacy Policy: [PRIVACY_POLICY.md](PRIVACY_POLICY.md)
- Open-Source Licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

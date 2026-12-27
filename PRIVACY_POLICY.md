# OffScribe Privacy Policy (EN / KO / JA / ZH-CN)

Last updated: 2026-12-27  
Package IDs: `io.rooflinelab.offscribe`, `io.rooflinelab.offscribe.pro`  
Support: https://github.com/wjsghk7664/offscribe-android/issues

---

## English
1. **Zero Audio or Transcript Collection:** OffScribe and OffScribe Pro record, decode, diarize, transcribe, search, and export your audio strictly on your Android device. No audio files, voiceprints, speaker names, or transcript text are ever transmitted to any developer server or third-party cloud API.
2. **Offline Storage & Backup Exclusion:** Recordings and transcripts are stored inside your device's private application directory and local SQLite database with Android cloud backup disabled (`android:allowBackup="false"`).
3. **Explicit Limited Network Use:** Internet access is used solely when you explicitly tap to download open ONNX inference models from official `k2-fsa/sherpa-onnx` GitHub Releases, or in the Google Play build when Google Play Billing processes an optional Pro purchase/restore. In the Direct build, offline ECDSA P-256 license keys verify locally with zero network calls; in the standalone Pro Edition build, no billing SDK network calls occur. Once models are installed, all builds work completely in Airplane Mode.
4. **Permissions:**
   - `RECORD_AUDIO`: Used only while you actively record audio.
   - `FOREGROUND_SERVICE` / `POST_NOTIFICATIONS`: Keeps recording and long on-device AI jobs alive with a visible status notification.
   - Optional Storage Access Framework (SAF) folder link: Only reads audio files inside the specific folder you manually grant.
5. **No Tracking SDKs:** OffScribe contains zero advertising SDKs, zero third-party analytics SDKs, and requires no user account.

---

## 한국어
1. **음성 및 회의록 미수집 (업로드 0바이트):** 오프스크라이브(OffScribe) 및 오프스크라이브 Pro는 녹음, 디코딩, 화자분리, 음성인식, 검색, PDF/마크다운/SRT 내보내기 전 과정을 사용자의 안드로이드 기기 내부에서만 처리합니다. 음성 파일, 성문 임베딩, 화자 이름, 텍스트 기록은 개발자 서버나 외부 클라우드 API로 일절 전송되지 않습니다.
2. **로컬 저장 및 클라우드 백업 차단:** 모든 녹음과 회의록은 앱 전용 내부 저장소와 로컬 SQLite DB에 저장되며, 안드로이드 클라우드 자동 백업이 비활성화(`android:allowBackup="false"`)되어 있습니다.
3. **제한적 네트워크 사용:** 네트워크 연결은 사용자가 직접 공식 `k2-fsa/sherpa-onnx` GitHub Releases에서 오프라인 ONNX AI 모델을 다운로드하거나, Google Play 에디션에서 Google Play 결제/복원을 실행할 때만 사용됩니다. Direct 에디션의 오프라인 ECDSA P-256 라이선스 키 검증은 네트워크 없이 로컬에서 수행되며, 단독 유료판(Pro Edition)은 결제 SDK 통신을 하지 않습니다. 모델 설치 후에는 모든 에디션이 비행기 모드에서 동작합니다.
4. **권한 안내:**
   - `RECORD_AUDIO`: 사용자가 녹음을 시작한 동안에만 사용합니다.
   - `FOREGROUND_SERVICE` / `POST_NOTIFICATIONS`: 화면이 꺼진 상태에서 녹음 및 장시간 오프라인 AI 처리를 유지하고 진행 상태를 알리기 위해 사용합니다.
   - 선택적 SAF 폴더 연결: 사용자가 직접 선택한 폴더 내 오디오 파일만 읽기 전용으로 확인합니다.
5. **추적 SDK 없음:** 광고 SDK, 외부 행동 분석 SDK, 회원가입 절차가 전혀 없습니다.

---

## 日本語
1. **音声・議事録データの非収集:** OffScribe および OffScribe Pro は録音、デコード、話者分離、文字起こし、検索、書き出しのすべてを Android 端末内で完結させます。音声ファイル、声紋特徴量、話者名、文字起こしテキストが外部サーバーやクラウド API へ送信されることはありません。
2. **ローカル保存とクラウドバックアップ無効化:** すべてのデータは端末内のアプリ専用領域およびローカル SQLite DB に保存され、Android のクラウド自動バックアップは無効化 (`android:allowBackup="false"`) されています。
3. **ネットワーク通信の用途:** 通信は、ユーザーが明示的に `k2-fsa/sherpa-onnx` 公式 GitHub Releases から ONNX AI モデルをダウンロードする際、または Google Play 版で Google Play Billing による Pro 購入・復元を行う際にのみ発生します。Direct 版の ECDSA P-256 ライセンスキー検証はローカル完結で通信を行わず、単体有料版 (Pro Edition) は課金 SDK 通信を行いません。モデル取得後は全版が機内モードで動作します。
4. **権限について:** マイク権限 (`RECORD_AUDIO`) は録音中のみ使用し、`FOREGROUND_SERVICE` / `POST_NOTIFICATIONS` は画面オフ時の録音・ローカル処理維持と進捗通知にのみ使用します。通話録音フォルダ連携はユーザーが手動選択したフォルダのみを SAF 経由で読み取ります。
5. **トラッキング SDK なし:** 広告 SDK、外部アナリティクス SDK、アカウント登録は一切ありません。

---

## 简体中文
1. **零音频与文本上传:** OffScribe 与 OffScribe Pro 的录音、解码、说话人分离、语音转写、检索与导出全程在用户 Android 设备本地完成，绝不向开发者服务器或第三方云端 API 上传任何音频、声纹特征或文字内容。
2. **本地私有存储:** 所有数据均保存在设备应用私有目录与本地 SQLite 数据库中，且已禁用 Android 云端自动备份 (`android:allowBackup="false"`)。
3. **明确的网络使用范围:** 仅当用户手动从官方 `k2-fsa/sherpa-onnx` GitHub Releases 下载离线 ONNX 模型包，或在 Google Play 版本中通过 Google Play Billing 购买/恢复 Pro 权益时才访问网络。Direct 版本的离线 ECDSA P-256 激活码校验完全在本地完成、零网络通信；独立付费版 (Pro Edition) 不发起计费 SDK 网络通信。模型安装完成后所有版本均可在飞行模式下运行。
4. **权限说明:** `RECORD_AUDIO` 仅在用户主动录音时使用；`FOREGROUND_SERVICE` 与 `POST_NOTIFICATIONS` 仅用于锁屏保活与进度通知；可选的通话录音目录联动通过系统 SAF 仅读取用户手动授权的单个目录。
5. **无追踪 SDK:** 应用不含任何广告 SDK 或第三方数据分析 SDK，且无需注册账号。

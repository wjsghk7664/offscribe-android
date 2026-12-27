# 오프스크라이브 (OffScribe) · 100% 오프라인 AI 화자분리 음성전사 (Android)

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

**공식 페이지:** https://wjsghk7664.github.io/offscribe-android/  
**Pro 평생 소장판 구매 (`$19.99`, APK 즉시 다운로드):** https://buy.polar.sh/polar_cl_MD9NWkJ4fLxyUWDKrVVYHZVRdcXG08xKK8KSt1SFnf2  
**무료 체험판 APK (10분 무료):** https://github.com/wjsghk7664/offscribe-android/releases  
**개인정보 처리방침:** https://wjsghk7664.github.io/offscribe-android/privacy-policy.html

**오프스크라이브(OffScribe)**는 외부 클라우드 서버 업로드 없이 스마트폰 기기 내부에서만 동작하는 **로컬 우선(Local-First) 안드로이드 음성 녹음·전사·화자분리 스튜디오**입니다. 녹음 파일, 성문(화자 임베딩), 회의록 텍스트가 기기 밖으로 단 **0바이트**도 전송되지 않습니다.

---

## 핵심 기능

- **완전 온디바이스 화자분리 + 다국어 음성인식(ASR)**
  - `sherpa-onnx` 2.0.4 네이티브 엔진(`arm64-v8a` / `armeabi-v7a` / `x86_64`) 탑재
  - **1단계 (화자분리):** Pyannote Segmentation 3.0(`int8`) + 3D-Speaker ERes2Net Base 화자 임베딩 + FastClustering (1인 고속 모드에서는 Silero VAD 사용)
  - **2단계 (다국어 텍스트 변환):** SenseVoice-Small(`int8`) 기반 **한국어·영어·일본어·중국어·광둥어** 동시 지원 + 자동 문장부호·숫자 정규화(ITN)
- **장시간 녹음 메모리 상한 2단계 파이프라인**
  - 1단계 화자분리 완료 직후 네이티브 메모리를 즉시 해제한 뒤 2단계 ASR을 로드하여 두 엔진이 RAM을 동시에 점유하지 않습니다.
  - 24초를 초과하는 긴 발화는 저에너지 RMS 무음 구간에서 자동 분할되며, 발화 1줄마다 로컬 SQLite에 즉시 저장됩니다.
- **화면 꺼짐·절전 방어 포그라운드 서비스**
  - `microphone` 및 `dataSync` 전용 Foreground Service + `PARTIAL_WAKE_LOCK`으로 화면 꺼짐이나 앱 전환 중에도 녹음·오프라인 AI 변환이 중단되지 않습니다.
- **로컬 오디오 디코딩 & 통화녹음 폴더 연동 (SAF)**
  - Android 내장 `MediaExtractor`/`MediaCodec`으로 `WAV`, `M4A`, `MP3`, `OGG`, `OPUS`, `AMR`, `3GP`, `AAC`, `FLAC`을 서버 없이 직접 변환합니다.
  - 민감 권한 없이 Android SAF로 사용자가 선택한 폴더(예: `Recordings/Call`)를 연결해 2인 화자분리 프리셋을 원터치 적용합니다.
- **인터랙티브 회의록 스튜디오 & 오프라인 내보내기**
  - 화자별 발화 비중 그래프 및 화자 이름 일괄 변경
  - 문장 또는 북마크 탭 시 오디오 즉시 점프 재생 (`0.75x`~`2.0x`)
  - 한글·영문·CJK 전체 보관함 오프라인 통합 검색
  - **A4 인쇄용 PDF 보고서**, **마크다운(`.md`)**, **SRT 자막(`.srt`)**, **일반 텍스트(`.txt`)** 내보내기

---

## 실기기 온디바이스 검증 실측

실제 **Google Pixel 9** (`Android 16`, `arm64-v8a`)에서 정식 서명 Release APK로 27.27초 한·영 2인 대화 WAV 샘플을 처리해 측정한 결과입니다.

| 항목 | 실측 결과 | 측정 조건 |
| :--- | :---: | :--- |
| 종단간 처리 속도 (RTF) | **`0.26x`** (약 7.1초) | 27.27초 한·영 2인 WAV (1단계 화자분리 + 2단계 SenseVoice-Small Int8) |
| 피크 프로세스 RAM | **`316 MB`** | 화자분리 해제 후 ASR 로드 2단계 파이프라인 |
| 모델 디스크 점유량 | **`268.3 MB`** | 로컬 ONNX 4종 (압축 다운로드 약 `210 MB`, 설치 53초) |
| 화자분리 결과 | **`2 SPK`** (`69%` / `31%`) | 발화별 `KO` / `EN` 자동 감지, logcat 오류 `0`건 |

---

## 프라이버시 & APK 검증

| 구성 요소 | 네트워크 사용 | 설명 |
| :--- | :---: | :--- |
| 음성 녹음·재생 | 없음 | 100% 로컬 `16kHz` PCM WAV 및 앱 전용 저장소 |
| 화자분리 및 텍스트 변환 | 없음 | 최초 모델 설치 후 완전 비행기 모드 동작 |
| 회의록 보관함·검색 | 없음 | 로컬 SQLite DB (`android:allowBackup="false"`) |
| AI 모델 다운로더 | 사용자 최초 1회 실행 | 공식 `k2-fsa/sherpa-onnx` GitHub Releases에서 직접 이어받기 다운로드 |
| 라이선스 검증 | 오프라인 (`direct`) | 로컬 ECDSA P-256 서명 검증 (네트워크 통신 0회) |

- **정식 서명 인증서 SHA-256:** `d45c6aa62955e2c111883234c4fbb55d1b6d51aaac38d67490e341fa2e2076cd`
- **영구 무료 범위:** 파일당 **10분 이하** 화자분리 + 전사 + `.txt` 내보내기 및 복사를 무료 제공하여 내 스마트폰의 실제 속도와 정확도를 먼저 확인할 수 있습니다.

---

## 지원 및 고지

- 버그 제보 및 문의: [GitHub Issues](https://github.com/wjsghk7664/offscribe-android/issues)
- 개인정보 처리방침: [PRIVACY_POLICY.md](PRIVACY_POLICY.md)
- 오픈소스 라이선스 고지: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

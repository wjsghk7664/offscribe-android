# OffScribe · 100% 离线 AI 语音转写与端侧说话人分离 (Android)

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

**官方主页:** https://wjsghk7664.github.io/offscribe-android/  
**购买 Pro 一次性买断版 (`$19.99` · 即时下载 APK):** https://buy.polar.sh/polar_cl_MD9NWkJ4fLxyUWDKrVVYHZVRdcXG08xKK8KSt1SFnf2  
**免费体验版 APK (10分钟内免费):** https://github.com/wjsghk7664/offscribe-android/releases  
**隐私政策:** https://wjsghk7664.github.io/offscribe-android/privacy-policy.html

**OffScribe** 是一款面向 Android 的本地优先录音与会议纪要工具，支持 **100% 端侧说话人分离 (Speaker Diarization) 与多语种语音识别**。所有音频、声纹特征与文字记录均保存在设备私有存储内，**向云端转写服务器上传 0 字节数据**。

---

## 核心功能

- **纯端侧说话人分离 + 多语种语音转文字 (ASR)**
  - 内置 `sherpa-onnx` 2.0.4 原生推理引擎 (`arm64-v8a` / `armeabi-v7a` / `x86_64`)
  - **阶段 1 (说话人分离):** Pyannote Segmentation 3.0 (`int8`) + 3D-Speaker ERes2Net Base 声纹提取 + FastClustering (单人极速模式自动切换为 Silero VAD)
  - **阶段 2 (多语种识别):** SenseVoice-Small (`int8`) 原生支持 **中文、韩语、英语、日语、粤语**，自带标点恢复与逆文本正则化 (ITN)
- **两阶段内存封顶管线**
  - 说话人分离结束后显式释放原生内存，再加载 ASR 模型，避免两大引擎同时占用手机 RAM。
  - 超过 24 秒的连续发言会在静音低能量谷值处自动分段，且每转写完一条发言立即写入本地 SQLite。
- **锁屏防休眠前台服务**
  - 独立的 `microphone` 与 `dataSync` 前台服务配合 `PARTIAL_WAKE_LOCK`，避免锁屏或切换应用中断录音与长时间本地转写。
- **全格式本地解码与通话录音目录联动 (SAF)**
  - 通过 Android `MediaExtractor`/`MediaCodec` 在本地直接解码 `WAV`, `M4A`, `MP3`, `OGG`, `OPUS`, `AMR`, `3GP`, `AAC`, `FLAC`。
  - 基于 Storage Access Framework (SAF) 仅访问用户手动授权的目录 (例如 `Recordings/Call`)，无需敏感权限，一键套用双人分离预设。
- **交互式纪要工作台与离线导出**
  - 说话人发言时长占比条与全局说话人重命名
  - 点击任意发言或时间书签即可同步跳转音频播放 (`0.75x`–`2.0x`)
  - 支持中日韩英混合内容的本地全文检索
  - 支持导出 **A4 排版 PDF 报告**、**Markdown (`.md`)**、**SRT 字幕 (`.srt`)** 与 **纯文本 (`.txt`)**

---

## 实机端侧实测数据

在真机 **Google Pixel 9** (`Android 16`, `arm64-v8a`) 上运行正式签名 Release APK，对一段 27.27 秒韩英双语双人 WAV 样本进行端到端离线处理后的实测结果：

| 指标 | 实测结果 | 测试条件 |
| :--- | :---: | :--- |
| 端到端速度 (RTF) | **`0.26x`** (约 7.1 秒) | 27.27 秒 KO+EN 双人 WAV（阶段 1 分离 + 阶段 2 SenseVoice-Small Int8） |
| 进程峰值 RAM | **`316 MB`** | 分离阶段释放内存后再加载 ASR 的两阶段管线 |
| 模型磁盘占用 | **`268.3 MB`** | 4 个本地 ONNX 模型（压缩包约 `210 MB`，安装耗时 53 秒） |
| 说话人分离结果 | **`2 SPK`** (`69%` / `31%`) | 逐条自动识别 `KO` / `EN`，logcat 报错 `0` 条 |

---

## 隐私与 APK 校验

| 模块 | 网络访问 | 说明 |
| :--- | :---: | :--- |
| 录音与播放 | 无 | 100% 本地 `16kHz` PCM WAV 与应用私有目录 |
| 说话人分离与转写 | 无 | 首次安装模型后可在飞行模式下完整运行 |
| 档案库与全文检索 | 无 | 本地 SQLite 数据库 (`android:allowBackup="false"`) |
| 模型下载器 | 仅用户手动触发一次 | 直接从官方 `k2-fsa/sherpa-onnx` GitHub Releases 断点续传下载 |
| 授权校验 | 离线 (`direct`) | 本机 ECDSA P-256 验签（零网络请求） |

- **正式签名证书 SHA-256:** `d45c6aa62955e2c111883234c4fbb55d1b6d51aaac38d67490e341fa2e2076cd`
- **永久免费档:** 单文件 **10 分钟以内** 免费提供完整端侧说话人分离 + 语音转写 + `.txt` 导出与复制，方便先在自己手机上实测速度与准确率。

---

## 支持与许可声明

- 问题反馈与建议: [GitHub Issues](https://github.com/wjsghk7664/offscribe-android/issues)
- 隐私政策: [PRIVACY_POLICY.md](PRIVACY_POLICY.md)
- 开源组件许可声明: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

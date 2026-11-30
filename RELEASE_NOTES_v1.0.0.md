# 实时翻译 v1.0.0 — Windows x64

纯 CPU 便携版。监听电脑默认播放设备，识别中文、日语、英语和韩语语音，并使用本地模型翻译为简体中文。支持原文与译文字幕、会话回看、TXT/JSONL 持续保存。

下载 `Realtime-Translation-v1.0.0-Windows-x64.zip` 和 `SHA256SUMS.txt`，校验后完整解压到可写目录。首次建议运行 `一键适配.exe`，再运行 `实时翻译.exe` 并点击“开始监听”。正常推理离线进行；若系统缺少 Microsoft Visual C++ 运行库（x64，14.51 以上），需在本人确认后从微软官方安装。

本版仅使用 CPU 推理，不提供 CUDA 或 Vulkan 加速。AMD、Intel 等未实测设备的兼容性仍有边界，任何电脑都不保证恒定实时速度。目标系统为 Windows 10 1809 及以上或 Windows 11 x64。

解压、复制或使用前请阅读仓库中的 `THIRD_PARTY_NOTICES.md` 与 `PROPRIETARY_RUNTIMES_TERMS.md`；第三方 LGPL 组件对应源码及替换说明包含在 ZIP 内。不同意条款请勿使用。项目自有源码未授予开源许可证。

SHA-256 校验：在 PowerShell 运行 `Get-FileHash .\Realtime-Translation-v1.0.0-Windows-x64.zip -Algorithm SHA256`，与 `SHA256SUMS.txt` 比较。遇到问题请在本仓库 Issues 反馈，分享日志前请清除私人信息。

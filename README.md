# 实时翻译 · 纯 CPU 便携版

面向 Windows x64 的本地系统音频字幕与翻译工具。软件监听默认播放设备，使用内置模型识别语音并翻译为简体中文，在窗口中显示字幕。本仓库用于发布成品和反馈问题；完整开发工程保存在私人仓库。发行 ZIP 含程序运行所需的 Python 生产源码。

## 功能与特点

- 监听电脑默认播放设备的声音，不采集麦克风。
- 默认识别中文、日语、英语和韩语；使用 Whisper Small 语音识别和 Hy-MT3-1.8B 本地翻译模型，默认输出简体中文。实际识别与翻译质量随音频内容变化。
- 显示原文与译文，可在字幕区向上滚动回看本次会话；点击“保存”后，将 TXT 和 JSONL 写入 `translations` 文件夹，并持续追加后续译文。
- 内置便携 Python、模型和 CPU 推理后端。正常识别与翻译无需联网、账号或 API Key。

## 下载与运行

在 [v1.0.0 Release 页面](https://github.com/IceTeaitz711/Realtime-Translation/releases/tag/v1.0.0) 下载 `Realtime-Translation-v1.0.0-Windows-x64.zip` 和 `SHA256SUMS.txt`。完整解压到桌面或其他可写目录，保留 `实时翻译` 根目录及其所有子目录；不要在 ZIP 内直接运行，也不要只复制两个 EXE。

首次建议双击 `一键适配.exe`，检查本机 CPU、音频环境和运行库并配置参数，然后双击 `实时翻译.exe`，播放电脑声音，点击“开始监听”。若主程序启动失败，可用一键适配工具重新检测、恢复上一份有效配置、查看日志并启动主程序。它不能恢复被删除的 Python、模型或运行库文件。

若缺少或低于 14.51 的 Microsoft Visual C++ 运行库（x64），一键适配工具会在征得同意后从[微软官方地址](https://aka.ms/vc14/vc_redist.x64.exe)下载安装包，并打开微软原始安装界面；安装许可由用户本人确认。正常离线推理不需要网络，首次安装缺失运行库时需要联网。

## 系统与硬件

目标系统为 Windows 10 1809 及以上或 Windows 11 x64，需正常的 .NET Framework 4.x、默认音频输出、足够内存和可写目录。适配器检查 CPU 指令集及核心数。本版本**仅提供 CPU 推理**；NVIDIA、AMD、Intel 显卡均不启用 CUDA 或 Vulkan 加速。AMD、Intel 及其他未实测设备的兼容性尚无真机验证结论。CPU 速度因设备而异，不保证所有电脑都能保持实时。Windows x86、ARM 原生、macOS、Linux 不在本包支持范围。

## 许可与反馈

下载前请阅读 [第三方组件及版权说明](THIRD_PARTY_NOTICES.md) 和 [第三方专有运行库终端用户条款](PROPRIETARY_RUNTIMES_TERMS.md)。解压、复制或使用软件即表示接受该条款；不同意请勿使用。第三方 LGPL 组件的对应源码及替换说明随 ZIP 提供。本仓库没有对项目自有源码授予开源许可证。

问题请在本仓库 [Issues](https://github.com/IceTeaitz711/Realtime-Translation/issues) 反馈。分享诊断日志前请检查其中可能包含的本机路径、硬件信息或识别文本。

Use: Windows x64 offline audio transcription and translation, CPU only. See the Chinese instructions above for requirements and terms.

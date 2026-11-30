# Third-Party Notices & License Compliance / 第三方组件许可与合规声明

更新日期：2026-11-29  
发行版本：**纯 CPU 便携版（Pure CPU Edition，不随包分发独立 Microsoft VC++ 运行库）**

本软件在分发时包含以下第三方开源组件、模型权重、公开音频样本及随上游构建引入的运行库组件。各第三方组件均按其各自适用的许可证及版权声明提供，**不改变本项目自有源代码的版权归属与闭源/私有许可状态**。

> **发行边界与已移除组件声明**：
> 1. **不随包分发独立 Microsoft Visual C++ 运行库**：本发行目录 `.release/python/` 与 `.tools/llama-cpu/` 不包含独立的 `msvcp140*.dll` 或 `vcruntime140*.dll`。程序启动时自动检测用户系统 `C:\Windows\System32` 中的 x64 VC++ 运行库版本（要求 `>= 14.51`），缺失或过旧时弹窗引导用户自行前往微软官方地址 `https://aka.ms/vc14/vc_redist.x64.exe` 下载安装。
> 2. **已移除全部 GPU 加速后端**：已彻底移除所有 NVIDIA CUDA / cuBLAS / cuDNN 专有运行库（`nvidia/`、`nvidia_*dist-info`、`ctranslate2/cudnn64_9.dll`、`.tools/llama-cuda/`）以及 Vulkan GPU 后端（`.tools/llama-vulkan/`），当前版本仅运行于 **纯 CPU 模式**。
> 3. **已移除 PyAV / FFmpeg / x264 / x265**：已通过可复现最小补丁（`licenses/faster-whisper-1.2.1-optional-pyav.patch`）解除 `faster-whisper 1.2.1` 对 PyAV 的强制顶层导入，并完整移除 PyAV 18.1.0、FFmpeg、libx264、libx265 及全部 `av.libs` 动态库。

完整 Python 包元数据索引见 `licenses/python-dependencies.json`；全目录文件校验清单见 `RESOURCE_MANIFEST.json`；专有运行库终端用户条款见 `licenses/PROPRIETARY_RUNTIMES_TERMS.md`。

---

## 一、核心运行环境、模型与原生后端（纯 CPU）

| 组件 | 实际版本 | 适用许可证 | 版权/原文位置与官方来源 |
|---|---|---|---|
| CPython 及标准库 | 3.11.9 (win_amd64) | PSF-2.0 及内嵌组件组合许可 | `.release/python/LICENSE.txt`；含 bzip2 1.0.8、libffi（MIT）、zlib/expat/lzma；https://www.python.org/downloads/release/python-3119/ |
| OpenSSL（CPython 内嵌） | 3.0.13 (`libcrypto-3.dll`, `libssl-3.dll`) | Apache-2.0 | `licenses/OpenSSL-3.0-LICENSE.txt`、`.release/python/LICENSE.txt`；https://www.openssl.org/ |
| SQLite（CPython 内嵌） | 3.45.1 (`sqlite3.dll`) | Public Domain | https://www.sqlite.org/copyright.html |
| Tcl/Tk（CPython 内嵌） | 8.6.12 (`tcl86t.dll`, `tk86t.dll`, `tcl/`) | Tcl/Tk Permissive License | `licenses/Tcl-license.terms`、`.release/python/tcl/tk8.6/license.terms`、`.release/python/LICENSE.txt`；https://www.tcl.tk/software/tcltk/license.html |
| Faster-Whisper（含本地最小补丁） | 1.2.1（patched: optional PyAV） | MIT（保留 SYSTRAN 原始版权） | `.release/python/Lib/site-packages/faster_whisper-1.2.1.dist-info/LICENSE`、`licenses/faster-whisper-1.2.1-optional-pyav.patch`；https://github.com/SYSTRAN/faster-whisper |
| Whisper Small 模型权重 | `Systran/faster-whisper-small`（转换自 OpenAI Whisper Small） | MIT | `licenses/Whisper-LICENSE`、`models/faster-whisper-small/README.md`；https://huggingface.co/Systran/faster-whisper-small |
| CTranslate2（纯 CPU 运行） | 4.8.2 | MIT（核心）+ 内嵌原生组件（见下） | `licenses/CTranslate2-LICENSE`；https://github.com/OpenNMT/CTranslate2/tree/v4.8.2 |
| — Intel oneDNN（静态链接于 `ctranslate2.dll`） | 3.1.1 | Apache-2.0 | `licenses/oneDNN-LICENSE`；https://github.com/oneapi-src/oneDNN |
| — Intel oneAPI OpenMP (`ctranslate2/libiomp5md.dll`) | 2025.3.0（FileVersion `20250910`，SHA-256 与官方 `intel_openmp-2025.3.0` wheel 一致未修改） | Intel End User License Agreement for Developer Tools (Version August 2024)（专有） | `licenses/Intel-OpenMP-LICENSE.txt`、`licenses/Intel-OpenMP-third-party-programs.txt`、`licenses/PROPRIETARY_RUNTIMES_TERMS.md` |
| — Intel oneAPI MKL（静态链接于 `ctranslate2.dll`） | 2025.3.0（无独立 `mkl_*.dll`） | Intel Simplified Software License (Version October 2022) / Intel Developer Tools EULA（专有） | `licenses/Intel-MKL-ISSL-LICENSE.txt`、`licenses/Intel-OpenMP-LICENSE.txt`、`licenses/PROPRIETARY_RUNTIMES_TERMS.md` |
| llama.cpp（纯 CPU 后端） | b12774 (`.tools/llama-cpu/`) | MIT | `.tools/llama-cpu/LICENSE-llama.cpp`；https://github.com/ggml-org/llama.cpp/releases/tag/b12774 |
| LLVM OpenMP (`libomp.dll`) | 随 llama.cpp b12774 分发 | Apache-2.0 WITH LLVM-exception | `.tools/llama-cpu/LICENSE-LLVM-OpenMP` |
| Hy-MT3-1.8B Q4_K_M 权重 | Tencent Hy-MT3-1.8B-GGUF (`Q4_K_M`) | Apache-2.0（Copyright (C) 2026 Tencent，无附加限制） | `models/translation/hy-mt3-1.8b-gguf/LICENSE.txt`、`README_CN.md`；https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF |
| Silero VAD 模型权重 | v6.2.1 (`models/silero/silero_vad.onnx`) 及 `faster_whisper/assets/silero_vad_v6.onnx` | MIT | `licenses/Silero-LICENSE`、`models/silero/silero_vad.manifest.json`；https://github.com/snakers4/silero-vad |
| 离线硬件探活音频 | Google FLEURS `en_us/test` (`1003119935936341070.wav` 截取前 5.000 秒) | CC BY 4.0 | `src/system_audio_asr/assets/README.md`、`probe_speech_source.json`、`licenses/CC-BY-4.0.txt`；https://huggingface.co/datasets/google/fleurs |

---

## 二、Python 第三方库及其原生依赖（共 27 项纯 CPU 生产分布）

| 组件 | 版本 | 适用许可证 | 版权/原文与补充说明 |
|---|---|---|---|
| **soxr (Python-SoXR) & libsoxr** | 1.1.0 | **LGPL-2.1-or-later**（含 PFFFT 类 BSD 许可） | `licenses/LGPL-2.1.txt`、`licenses/soxr-LICENSE.txt`、`licenses/libsoxr-LICENSE.txt`、`licenses/PFFFT-LICENSE.txt`；**对应完整源码包已随本目录提供：`licenses/lgpl-source/soxr-1.1.0.tar.gz`**（SHA-256 `9f228ae21c78fa9359ca98d8a5e8e91f30639e438e574133dace62c5b5309e44`），重编及替换方法见 `licenses/lgpl-source/README-soxr-LGPL.md`。本软件动态导入 `soxr`，不限制用户按 LGPL-2.1 §6 自行替换及调试修改。 |
| **NumPy**（含 OpenBLAS、LAPACK、GCC Runtime） | 2.4.6 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0；`libscipy_openblas64` 含 OpenBLAS（BSD-3-Clause）、LAPACK（BSD-3-Clause-Open-MPI）及 GCC Runtime（GPL-3.0-or-later WITH GCC-exception-3.1） | `numpy-2.4.6.dist-info/licenses/LICENSE.txt`（已完整包含 OpenBLAS、LAPACK 及 GCC Runtime Library Exception 3.1 原文）；上游 wheel 内保留原样未改动的 `numpy.libs/msvcp140-a4c2229bdc2a2a630acdc095b4d86008.dll`。 |
| **ONNX Runtime**（CPU） | 1.30.0 | MIT | `onnxruntime/LICENSE`、`onnxruntime/ThirdPartyNotices.txt`；https://onnxruntime.ai |
| **PyAudioWPatch**（含 PyAudio 与 PortAudio v19） | 0.2.12.8 | Apache-2.0（PyAudioWPatch）+ MIT（PyAudio、PortAudio v19） | `pyaudiowpatch-0.2.12.8.dist-info/licenses/LICENSE.txt`、`licenses/Apache-2.0.txt`、`licenses/PyAudio-MIT-LICENSE.txt`、`licenses/PortAudio-LICENSE.txt`；https://github.com/s0d3s/PyAudioWPatch |
| **OpenCC**（含内置词典与 `marisa-trie`） | 1.4.2 | Apache-2.0（代码与词典）；`marisa-trie` 为 BSD-2-Clause OR LGPL-2.1（按 BSD-2-Clause 分发） | `opencc-1.4.2.dist-info/licenses/LICENSE`、`AUTHORS`、`licenses/Apache-2.0.txt`、`licenses/marisa-trie-COPYING.md`；上游 wheel 内保留原样未改动的 `opencc.libs/msvcp140-a4c2229bdc2a2a630acdc095b4d86008.dll`；https://github.com/BYVoid/OpenCC |
| **psutil** | 7.2.2 | BSD-3-Clause | `psutil-7.2.2.dist-info/LICENSE` |
| **certifi** | 2026.7.22 | MPL-2.0（纯 Python 源码形式随包提供，未修改） | `certifi-2026.7.22.dist-info/licenses/LICENSE`、`licenses/MPL-2.0.txt`；https://github.com/certifi/python-certifi |
| **tqdm** | 4.70.1 | MPL-2.0 AND MIT（纯 Python 源码形式随包提供，未修改） | `tqdm-4.70.1.dist-info/licenses/LICENCE`、`licenses/MPL-2.0.txt`；https://github.com/tqdm/tqdm |
| **anyio** | 4.15.1 | MIT | `anyio-4.15.1.dist-info/licenses/LICENSE` |
| **click** | 8.5.0 | BSD-3-Clause | `click-8.5.0.dist-info/licenses/LICENSE.txt` |
| **colorama** | 0.4.6 | BSD-3-Clause | `colorama-0.4.6.dist-info/licenses/LICENSE.txt` |
| **filelock** | 4.0.1 | MIT | `filelock-4.0.1.dist-info/licenses/LICENSE` |
| **flatbuffers** | 25.12.19 | Apache-2.0 | `licenses/Flatbuffers-LICENSE`、`licenses/Apache-2.0.txt` |
| **fsspec** | 2026.9.0 | BSD-3-Clause | `fsspec-2026.9.0.dist-info/licenses/LICENSE` |
| **h11** | 0.16.0 | MIT | `h11-0.16.0.dist-info/licenses/LICENSE.txt` |
| **hf-xet** | 1.6.0 | Apache-2.0 | `hf_xet-1.6.0.dist-info/licenses/LICENSE`、`licenses/Apache-2.0.txt` |
| **httpcore** | 1.0.9 | BSD-3-Clause | `httpcore-1.0.9.dist-info/licenses/LICENSE.md` |
| **httpx** | 0.28.1 | BSD-3-Clause | `httpx-0.28.1.dist-info/licenses/LICENSE.md` |
| **huggingface_hub** | 1.32.0 | Apache-2.0 | `huggingface_hub-1.32.0.dist-info/licenses/LICENSE`、`licenses/Apache-2.0.txt` |
| **idna** | 3.20 | BSD-3-Clause | `idna-3.20.dist-info/licenses/LICENSE.md` |
| **packaging** | 26.3 | Apache-2.0 OR BSD-2-Clause | `packaging-26.3.dist-info/licenses/LICENSE*` |
| **protobuf** | 7.36.2 | BSD-3-Clause | `protobuf-7.36.2.dist-info/LICENSE` |
| **PyYAML**（含 LibYAML） | 6.0.3 | MIT | `pyyaml-6.0.3.dist-info/licenses/LICENSE` |
| **tokenizers** | 0.23.2 | Apache-2.0 | `licenses/Tokenizers-LICENSE`、`licenses/Apache-2.0.txt` |
| **typing_extensions** | 4.16.0 | PSF-2.0 | `typing_extensions-4.16.0.dist-info/licenses/LICENSE` |

（Faster-Whisper 与 CTranslate2 已列于第一节，连同本节 25 项共 27 项纯 CPU 生产分布。）

---

## 三、系统运行库依赖与 Intel 专有运行库合规说明

1. **Microsoft Visual C++ 运行库（系统前置依赖，不随包分发独立 DLL）**：
   - 本发行目录 `.release/python/` 与 `.tools/llama-cpu/` **不包含**任何独立 `msvcp140*.dll` 或 `vcruntime140*.dll`。
   - 启动器与自检逻辑在运行时直接检查目标电脑 `C:\Windows\System32\` 下的 `msvcp140.dll`、`msvcp140_1.dll`、`vcruntime140.dll`、`vcruntime140_1.dll` 版本不低于 **`14.51`**（匹配本包剩余 101 个 PE 二进制的最高 MSVC 链接器版本 `14.51`）。缺失或过旧时：`实时翻译.exe` 弹窗提示官方永久链接 `https://aka.ms/vc14/vc_redist.x64.exe`（不自动下载）；`一键适配.exe` 经用户明确点击同意后，从该官方链接下载安装包至系统临时目录（`%TEMP%`）并启动微软官方交互式安装界面（无静默参数），由用户本人确认许可安装，装完后自动清理临时文件并继续适配。
   - 上游 PyPI wheel 原样附带的 delvewheel 哈希命名运行库（`numpy.libs/msvcp140-a4c2229bdc2a2a630acdc095b4d86008.dll` 与 `opencc.libs/msvcp140-a4c2229bdc2a2a630acdc095b4d86008.dll`）因被对应 `.pyd` 导入表硬编码引用而原样保留，未作任何改动或二次复制（详见 `licenses/Microsoft-VC-Runtime-Notice.txt`）。
2. **Intel oneAPI OpenMP & MKL 专有运行库**：
   - `ctranslate2/libiomp5md.dll`（SHA-256 `982233366b0afcda1e0f55a0b134097e35b779613f54ddb69e685e6cd06b755f`）与官方 `intel_openmp-2025.3.0-py2.py3-none-win_amd64.whl` 字节级一致且未修改，属于 Intel 官方可再分发运行库；Intel MKL 2025.3.0 运行库代码由 OpenNMT `CTranslate2 v4.8.2` 静态链接于 `ctranslate2.dll` 内，无独立 `mkl_*.dll`。
   - 原版 Intel 协议全文已原样放置于 `licenses/Intel-MKL-ISSL-LICENSE.txt`（ISSL Oct 2022）、`licenses/Intel-OpenMP-LICENSE.txt`（Intel Developer Tools EULA Aug 2024）及 `licenses/Intel-OpenMP-third-party-programs.txt`。两份协议均**无强制首次启动交互弹窗同意条款**，随离线文档附带许可全文与 `licenses/PROPRIETARY_RUNTIMES_TERMS.md` 即可满足终端用户条款传递要求。

---

本声明反映截至 2026-11-29 对本纯 CPU 发行目录实际文件的许可核查与材料归档，不构成正式法律意见书；所有第三方商标与版权均归其各自权利人所有。

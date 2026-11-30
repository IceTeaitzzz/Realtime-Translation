# Proprietary Third-Party Runtime Terms / 第三方专有运行库终端用户条款（纯 CPU 版）

**IMPORTANT NOTICE / 重要提示**：  
By extracting, copying, or using this software application ("the Application", Pure CPU Edition),
you agree to be bound by the following terms with respect to the proprietary
third-party runtime libraries bundled inside the Application. If you do not
agree to these terms, do not use the Application.

解压、复制或使用本软件（纯 CPU 版）即表示您同意就本软件内嵌的以下第三方专有运行库遵守本条款。
如您不同意本条款，请停止使用并删除本软件。

> **LGPL-2.1 Carve-Out / LGPL-2.1 开源组件豁免声明**：  
> None of the reverse-engineering restrictions below apply to open-source
> components licensed under LGPL-2.1-or-later (specifically `python-soxr` /
> `libsoxr`). Recipients retain all rights granted under LGPL-2.1 Section 6 to
> modify `python-soxr` / `libsoxr` and reverse engineer solely for debugging
> such modifications (see `lgpl-source/README-soxr-LGPL.md`).

> **Scope Notice / 发行范围声明**：  
> This Pure CPU Edition does **not** include any NVIDIA CUDA, cuBLAS, cuDNN, or Vulkan GPU acceleration runtime libraries, and does **not** bundle standalone Microsoft Visual C++ Runtime DLLs (`msvcp140*.dll`, `vcruntime140*.dll`). End users obtain the system Microsoft Visual C++ Runtime (x64, `>= 14.51`) directly from Microsoft (`https://aka.ms/vc14/vc_redist.x64.exe`).

---

## 1. Intel oneAPI OpenMP Runtime (`libiomp5md.dll`) & Intel oneAPI MKL

Included unmodified via CTranslate2 4.8.2 CPU Windows build:
- `.release/python/Lib/site-packages/ctranslate2/libiomp5md.dll` (Intel OpenMP Runtime Library, 2025.3.0 / FileVersion `20250910`, SHA-256 `982233366b0afcda1e0f55a0b134097e35b779613f54ddb69e685e6cd06b755f`, byte-for-byte identical to official `intel_openmp-2025.3.0-py2.py3-none-win_amd64.whl`)
- Intel oneAPI MKL 2025.3.0 runtime code statically linked inside `.release/python/Lib/site-packages/ctranslate2/ctranslate2.dll` (no standalone `mkl_*.dll` files are bundled)

Governing agreements (full verbatim copies included in `licenses/`):
- `Intel-MKL-ISSL-LICENSE.txt` (*Intel Simplified Software License, Version October 2022* — extracted verbatim from official `mkl-2025.3.0-py2.py3-none-win_amd64.whl`)
- `Intel-OpenMP-LICENSE.txt` (*Intel End User License Agreement for Developer Tools, Version August 2024* — extracted verbatim from official `intel_openmp-2025.3.0-py2.py3-none-win_amd64.whl`)
- `Intel-OpenMP-third-party-programs.txt`

Binding end-user terms (per Intel ISSL and Intel EULA Sections 2.1.D(2), 3.1, 6, and 7.3):
1. **Executable Distribution Only**: Intel Redistributables are provided solely in binary/executable form as part of this Application and may not be extracted or redistributed standalone.
2. **No Reverse Engineering or Modification**: You are prohibited from reverse engineering, decompiling, disassembling, modifying, or altering the Intel Redistributables or their operation (including during execution), or removing copyright/proprietary notices.
3. **No Certification or Endorsement**: Neither the name of Intel nor the names of its suppliers may be used to endorse or promote products derived from this software without prior written permission; Intel does not certify, support, or guarantee this Application.
4. **No Warranty & Limitation of Liability**: INTEL PROVIDES THE SOFTWARE "AS IS" AND DISCLAIMS ALL WARRANTIES OF ANY KIND (EXPRESS, IMPLIED, OR STATUTORY). INTEL SHALL NOT BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING LOSS OF REVENUE, PROFITS, DATA, BUSINESS, OR GOODWILL), AND UNDER THE INTEL EULA INTEL'S TOTAL CUMULATIVE LIABILITY SHALL NOT EXCEED US$100.
5. **No High-Risk Use & Export Compliance**: Not intended for systems where failure may cause personal injury or death; use and transfer must comply with applicable laws and trade/export control regulations, and may not be operated as a third-party SaaS / service bureau.

*(Compliance Note: Neither `Intel-MKL-ISSL-LICENSE.txt` nor `Intel-OpenMP-LICENSE.txt` mandates an interactive click-through popup dialog at first launch; offline distribution of the verbatim license texts and these binding terms satisfies the redistribution requirements.)*

---

## 2. Upstream PyPI Wheel Bundled Microsoft Runtime Files

Standalone Microsoft Visual C++ Runtime DLLs are **not** bundled with this Application. Two upstream PyPI binary wheels (`numpy 2.4.6` and `OpenCC 1.4.2`) retain their original, unmodified, Microsoft-signed delvewheel-hashed runtime files inside their respective `.libs` subdirectories solely because their compiled `.pyd` import tables hardcode those filenames:
- `.release/python/Lib/site-packages/numpy.libs/msvcp140-a4c2229bdc2a2a630acdc095b4d86008.dll`
- `.release/python/Lib/site-packages/opencc.libs/msvcp140-a4c2229bdc2a2a630acdc095b4d86008.dll`

Governing terms: Microsoft Visual Studio Software License Terms (Distributable Code) & REDIST List (`Microsoft-VC-Runtime-Notice.txt`, `Microsoft-VS2022-Redistribution.html`).

Binding end-user terms:
1. You may not modify, alter, or remove any copyright, trademark, or patent notice in Microsoft Distributable Code.
2. You may not use Microsoft's trademarks in program names or in any way that suggests programs come from or are endorsed by Microsoft.
3. Microsoft Distributable Code may be used only on Microsoft Windows operating systems as part of this Application and may not be redistributed standalone.
4. You may not include Microsoft Distributable Code in malicious, deceptive, or unlawful programs.
5. Microsoft provides Distributable Code "AS IS" without warranties from Microsoft to end users.

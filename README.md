# 🧠 pycld3 – Windows x64 Prebuilt Wheel

This repository provides a **precompiled Windows (x86_64)** wheel for the [`pycld3`](https://github.com/bsolomon1124/pycld3) package — Python bindings for Google’s Compact Language Detector v3 (CLD3).

The official project does not distribute a ready-to-install wheel for Windows, and building it from source requires a full C++ toolchain, `protobuf`, and Abseil libraries.  
This repository provides a verified `.whl` file built under:
- **Windows 10 / 11 (x64)**
- **Python 3.11**
- **MSVC 14.44 (Visual Studio 2022)**
- **Protobuf 33.0**
- **Abseil (lts_20250512)**

## 📦 Package Information

| Component | Version / Details |
|------------|------------------|
| Package name | `pycld3` |
| Upstream version | 0.22 |
| Python ABI | `cp311-cp311-win_amd64` |
| Build type | Static linkage (`vcpkg` build, static MD runtime) |
| License | Apache 2.0 |
| Maintainer of this build | _Custom community build (non-official)_ |

## 🔧 Installation

You can install the wheel directly with `pip` — no compiler required:

```bash
pip install wheels/pycld3-0.22-cp311-cp311-win_amd64.whl
```

## ✅ Verifying Integrity

Check the SHA256 checksum listed in `CHECKSUMS.sha256`:

```bash
certutil -hashfile wheels\pycld3-0.22-cp311-cp311-win_amd64.whl SHA256
```

## 🧪 Quick Test

```python
import cld3
print(cld3.get_language("Questo è un test in italiano."))
```

Expected output:

```
LanguagePrediction(language='it', probability≈1.0, is_reliable=True, proportion=1.0)
```

## 🪪 License

Distributed under the **Apache License 2.0**.  
See [`LICENSE`](LICENSE) for details.

## ⚠️ Disclaimer

This is an **unofficial build** of `pycld3` for Windows users.  
The maintainers of this repository are **not affiliated with Google or the original pycld3 author**.  
Use it at your own discretion.

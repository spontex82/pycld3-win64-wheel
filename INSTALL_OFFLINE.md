# Offline Installation Instructions

This document explains how to install `pycld3` from the prebuilt Windows x64 wheel without internet access.

## 1. Prerequisites
- Python 3.11 (64-bit) installed on your system.
- Pip available in your PATH (`python -m ensurepip` if missing).

## 2. Extract the package
Unzip the archive locally, e.g. into `C:\pycld3-win64-wheel`.

## 3. Install the wheel
Run the following command from a command prompt:

```bash
pip install wheels\pycld3-0.22-cp311-cp311-win_amd64.whl
```

## 4. Verify installation
Run a quick test in Python:

```python
import cld3
print(cld3.get_language("Questo è un test in italiano."))
```

Expected output:
```
LanguagePrediction(language='it', probability≈1.0, is_reliable=True, proportion=1.0)
```

## 5. Verify checksum (optional)
You can confirm integrity with:

```bash
certutil -hashfile wheels\pycld3-0.22-cp311-cp311-win_amd64.whl SHA256
```

Compare the result with the hash in `CHECKSUMS.sha256`.

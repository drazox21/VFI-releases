# Third-party software in VFI

VFI bundles the following components. Each remains under its own licence.

| Component | Version | Licence | Source |
|---|---|---|---|
| RIFE / Practical-RIFE (IFNet model + weights) | 4.25 | MIT, © 2021 hzwer | https://github.com/hzwer/Practical-RIFE |
| FFmpeg (`ffmpeg`, `ffprobe` executables) | 9.1 | GPL v3 (built with `--enable-gpl --enable-version3`) | https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz |
| x264 (statically linked into FFmpeg) | git b35605ac | GPL v2 or later | https://code.videolan.org/videolan/x264 |
| PyTorch | 2.x | BSD-3-Clause | https://github.com/pytorch/pytorch |
| Qt for Python (PySide6) / Qt | 6.12 | LGPL v3 (dynamically linked) | https://code.qt.io |
| NumPy | 2.x | BSD-3-Clause | https://github.com/numpy/numpy |
| Python | 3.12 | PSF License | https://www.python.org |

## FFmpeg / x264 (GPL)

`ffmpeg` and `ffprobe` are separate programs that VFI runs as subprocesses. They are built from the unmodified
upstream sources listed above with `scripts/build_ffmpeg.sh`, which is the complete build recipe (exact versions,
checksum and configure flags). The corresponding source code is available from the URLs above, or on request
from the VFI author for at least three years from the date of each release.

FFmpeg is a trademark of Fabrice Bellard. x264 is a trademark of x264 LLC.

## Qt (LGPL)

Qt libraries are included as unmodified dynamic libraries inside `VFI.app/Contents/Frameworks` and can be
replaced with compatible builds. Qt source: https://download.qt.io/official_releases/qt/

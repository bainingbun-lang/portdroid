# portdroid

Unofficial Android ports of desktop software.

## OpenToonz (ARM64)

`OpenToonz-fca.apk`: [OpenToonz](https://github.com/opentoonz/opentoonz) 2D animation on Android. Not affiliated with or endorsed by the OpenToonz team. Work in progress, tested on one phone; no video export.

## Source code

- OpenToonz at commit [`376c65e`](https://github.com/opentoonz/opentoonz/tree/376c65e9994f3dcc5792e60306c773d391ffe76a)
- Patch and build scripts: [opentoonz-android](https://github.com/bainingbun-lang/opentoonz-android)
- Exact versions of the libraries and where they are downloaded from: [`deps.sh`](https://github.com/bainingbun-lang/opentoonz-android/blob/main/deps.sh) and [`fetch.sh`](https://github.com/bainingbun-lang/opentoonz-android/blob/main/fetch.sh)

## Credits and licenses

| Component | Authors | License |
|---|---|---|
| [OpenToonz](https://github.com/opentoonz/opentoonz) | DWANGO and OpenToonz contributors, based on Toonz by Digital Video | [BSD 3-Clause](LICENSE-OpenToonz.txt) |
| [Qt 5.15.2](https://download.qt.io/archive/qt/5.15/5.15.2/) | The Qt Company and contributors | LGPL-3.0 |
| [LZO 2.10](https://www.oberhumer.com/opensource/lzo/) | Markus F.X.J. Oberhumer | GPL-2.0-or-later |
| [gl4es](https://github.com/ptitSeb/gl4es) | ptitSeb and contributors | MIT |
| [OpenCV 4.10.0](https://opencv.org) | OpenCV team | Apache-2.0 |
| [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS) | OpenBLAS contributors | BSD 3-Clause |
| [SuperLU](https://github.com/xiaoyeli/superlu) | Regents of the University of California | BSD 3-Clause |
| [libmypaint](https://github.com/mypaint/libmypaint) | MyPaint contributors | ISC |
| [json-c](https://github.com/json-c/json-c) | json-c contributors | MIT |
| [LZ4](https://github.com/lz4/lz4) | Yann Collet | BSD 2-Clause |
| [libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo) | libjpeg-turbo project, Independent JPEG Group | IJG and BSD 3-Clause |
| [libpng](http://www.libpng.org) | libpng authors | libpng |
| [libtiff](https://libtiff.gitlab.io/libtiff/) | Sam Leffler, Silicon Graphics | libtiff |
| [FreeType](https://freetype.org) | FreeType Project | FTL |
| [libusb](https://libusb.info) | libusb contributors | LGPL-2.1 |
| [Mesa GLU](https://gitlab.freedesktop.org/mesa/glu) | Silicon Graphics, Mesa | SGI Free B 2.0 |
| [Boost](https://www.boost.org) | Boost authors | BSL-1.0 |
| libc++ | LLVM project | Apache-2.0 with LLVM exception |

This software is based in part on the work of the Independent JPEG Group. Portions copyright the FreeType Project.

Ported with [FCA](https://github.com/bainingbun-lang/Fullcode-Alchemist-V3).

## License of this repository

[GPL-3.0](LICENSE). Third-party components keep their own licenses.

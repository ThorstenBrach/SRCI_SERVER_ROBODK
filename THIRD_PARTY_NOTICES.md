# Third-party components of SrciRoboDkPlugin.dll

The add-in itself has its own license, see [LICENSE.md](LICENSE.md). The components below keep theirs.

| Component | Use | License |
|---|---|---|
| SRCI Server SDK | compiled in | proprietary, not covered by an open source license; its source code is not published and not part of this repository or the download |
| RoboDK Plug-In Interface | compiled in | MIT, text below |
| Qt 5.15 (Core, Gui, Widgets) | loaded at run time, not part of the download | GNU LGPL version 3 |

## RoboDK Plug-In Interface

Source: https://github.com/RoboDK/Plug-In-Interface

MIT License

Copyright (c) 2020 RoboDK Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation
files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Qt

The add-in uses the Qt libraries (Copyright (C) The Qt Company Ltd. and other contributors) under the GNU Lesser General
Public License version 3. It is linked dynamically and uses the Qt DLLs that RoboDK installs; the download contains no Qt
files. The Qt DLLs can be replaced by a compatible modified version.

- License texts: [licenses/LGPL-3.0.txt](licenses/LGPL-3.0.txt) and [licenses/GPL-3.0.txt](licenses/GPL-3.0.txt), also part of
  every download
- Source code of Qt: https://download.qt.io/archive/qt/5.15/

# ESLauncher

> A lightweight open source launcher for Lineage 2 that bootstraps `l2.bin` to start the game.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Platform](https://img.shields.io/badge/platform-Windows-lightgrey.svg)](https://www.microsoft.com/windows)
[![Language](https://img.shields.io/badge/language-C%2B%2B-orange.svg)](https://isocpp.org/)

---

## 📖 About

**ESLauncher** is a minimal Windows executable (`l2.exe`) whose sole purpose is to act as an entry point for Lineage 2 private servers. It launches `l2.bin` — the actual game binary — via the Windows `CreateProcess` API, waits for the process to finish, and exits cleanly.

This is useful for private server distributions that rename or protect the original game executable as `l2.bin`, requiring a separate launcher stub to invoke it.

---

## ⚙️ How It Works

```
l2.exe  ──►  CreateProcess("l2.bin")  ──►  Game runs
                  │
                  └─ WaitForSingleObject (blocks until game closes)
                  └─ CloseHandle (cleanup)
```

1. `l2.exe` is executed by the player.
2. It calls `CreateProcess` to spawn `l2.bin` in the same directory.
3. The launcher waits indefinitely (`INFINITE`) for `l2.bin` to exit.
4. Once the game closes, process and thread handles are released and `l2.exe` exits.

---

## 🗂️ Project Structure

```
ESLauncher/
├── Main.cpp        # Full source code of the launcher
├── README.md       # This file
└── LICENSE         # GNU General Public License v3.0
```

---

## 🔧 Building

### Requirements

- Windows SDK (XP or later target: `_WIN32_WINNT_WINXP`)
- Any C++ compiler targeting Win32 — recommended options:
  - [MinGW-w64](https://www.mingw-w64.org/) (`g++`)
  - [MSVC](https://visualstudio.microsoft.com/) (Visual Studio)
  - [LLVM/Clang](https://clang.llvm.org/) for Windows

### With MinGW-w64

```bash
g++ Main.cpp -o l2.exe -lkernel32 -limagehlp -mwindows -municode
```

### With MSVC (Developer Command Prompt)

```bash
cl Main.cpp /link imagehlp.lib kernel32.lib /SUBSYSTEM:WINDOWS /OUT:l2.exe
```

---

## 🚀 Usage

1. Place `l2.exe` in the same directory as `l2.bin`.
2. Run `l2.exe`.
3. The game will start automatically.

> **Note:** `l2.bin` must be present in the same working directory as `l2.exe`. The launcher does not search subdirectories or system paths.

---

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or pull requests for:

- Support for passing command-line arguments to `l2.bin`
- Error dialogs when `l2.bin` is not found
- Logging or debug output
- Cross-compiler build scripts / Makefile

### Steps to contribute

```bash
# 1. Fork the repository
# 2. Create your feature branch
git checkout -b feature/your-feature-name

# 3. Commit your changes
git commit -m "feat: describe your change"

# 4. Push and open a Pull Request
git push origin feature/your-feature-name
```

---

## 📄 License

This project is distributed under the **GNU General Public License v3.0**.

> Copyright (C) 2025  
> This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.  
>  
> This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.  
>  
> You should have received a copy of the GNU General Public License along with this program. If not, see <https://www.gnu.org/licenses/>.

See the full license in the [LICENSE](./LICENSE) file.

---

## ⚠️ Disclaimer

This project is intended for use with **Lineage 2 private servers** and is not affiliated with, endorsed by, or connected to **NCSoft** or **Ncsoft West** in any way. Lineage 2 is a registered trademark of NCSoft. Use this software responsibly and in accordance with the terms of service of any server you connect to.

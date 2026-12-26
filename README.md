<div align="center">

<img width="760" alt="AVR Coder" src="docs/assets/AVR_Coder_black_cropped.png" />

### Free portable offline IDE for Arduino AVR boards on Windows

Arduino C++ for Arduino AVR Boards in one standalone app, with Arduino IDE and PlatformIO project import.<br />
No VS Code, plugins or Arduino CLI required.<br />
Rust (beta) is available in [ESP32 Coder](https://github.com/RAAMVZ/ESP32-Coder) and [Pico Coder](https://github.com/RAAMVZ/Pico-Coder).

[![Latest release](https://img.shields.io/github/v/release/RAAMVZ/AVR-Coder?label=release&color=2ea44f)](https://github.com/RAAMVZ/AVR-Coder/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/RAAMVZ/AVR-Coder/total?color=blue)](https://github.com/RAAMVZ/AVR-Coder/releases)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows)
![Offline](https://img.shields.io/badge/works-offline-success)
[![Sigstore](https://img.shields.io/badge/release-signed%20%28Sigstore%29-blueviolet)](https://raamvz.github.io/AVR-Coder/sigstore-en.html)

**[⬇️ Download for Windows](https://github.com/RAAMVZ/AVR-Coder/releases/latest)** ·
**[🌐 Website](https://raamvz.github.io/AVR-Coder/en.html)** ·
**[📖 Docs](https://raamvz.github.io/AVR-Coder/docs-en.html)**

<br />

<img src="docs/assets/interface-light-en-coder-css.png?v=shots-26-12" width="900" alt="AVR Coder main window in the light theme: project tree, code editor and Intel HEX build output" />

</div>

---

## ✨ Why AVR Coder

| | |
|---|---|
| 🌐 **Works offline** | Fully offline once Arduino AVR Boards, tools and libraries are installed. |
| 🧰 **All in one app** | Editor, AVR-GCC builder, AVRDUDE flasher, Serial Monitor and Plotter. |
| 🦀 **Rust (beta) in sister apps** | Rust (beta) projects are supported in [ESP32 Coder](https://github.com/RAAMVZ/ESP32-Coder) and [Pico Coder](https://github.com/RAAMVZ/Pico-Coder); AVR Coder focuses on Arduino C++. |
| ⚡ **Turbo builds** | Parallel compilation, persistent object cache and reuse of compiled files. |
| 🔍 **Smart dependency scan** | Finds required libraries via `#include`, skips unused sources and cleans up unused project libraries after a successful build. |
| 🔌 **Arduino AVR boards** | UNO, Nano, Mega 2560, Leonardo, Micro, Pro Mini and other boards from the Arduino AVR Boards package. |
| 📥 **Easy import** | Open Arduino IDE sketches and PlatformIO projects together with their libraries. |
| 🔄 **No forced updates** | No nagging update prompts, plus rollback of the core or libraries to an earlier version. |

## 🚀 Quick start

1. Download the **ZIP archive** from the [latest release](https://github.com/RAAMVZ/AVR-Coder/releases/latest)
   *(the separate `.exe` asset is used by the built-in updater)*.
2. Extract the whole **AVR Coder** folder into a permanent location, for example `C:\Dev\AVR Coder\`, and run **avrcoder.exe**.
   Keep the folder together - settings, projects and components live beside the app.
3. Open **Components** and install Arduino AVR Boards, AVR-GCC, avr-libc, AVRDUDE and Arduino Ctags.
   For custom code, open **Libraries** and install the missing dependencies.
4. Create or import a project, select your board and COM port, then **Verify**, **Build** and **Upload** the firmware.
   For Arduino Nano, open the board settings (F4) and choose the processor, including **ATmega328P (Old Bootloader)**.

Want to try it right away? Grab a sample project:
[AVR Demo Blink](docs/assets/AVR_Demo_Blink.zip) ·
[Arduino import example](docs/assets/Arduino_Import_Example.zip) ·
[PlatformIO import example](docs/assets/PlatformIO_Import_Example.zip)

## 📸 Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/assets/serial-en-coder-css.png?v=shots-26-12" alt="Serial Monitor" /><br /><b>Serial Monitor</b></td>
    <td align="center"><img src="docs/assets/plotter-en-coder-css.png?v=shots-26-12" alt="Plotter" /><br /><b>Real-time Plotter</b></td>
  </tr>
</table>

## 🧰 Features

<details open>
<summary><b>Projects</b></summary>

- Create and open projects, browse recent projects, restore deleted items
- Import Arduino IDE sketches and PlatformIO projects; work with multiple files
- A dedicated `libs/` folder for each project's libraries and `avrcoder.ini` for the board profile
- Shared Projects folder for local, network or cloud-synced workspaces (Quick Start → Set Projects folder)
</details>

<details>
<summary><b>Code editor</b></summary>

- Syntax highlighting for C/C++, HTML, CSS and JavaScript; autocomplete, folding, file tabs
- Matching brackets and HTML tags, nesting guides
- Regex search & replace; jump to files, symbols and definitions (`Ctrl+P`, `F12`)
- Line operations: comment, duplicate, move
</details>

<details>
<summary><b>Build &amp; cache</b></summary>

- Verify checks compilation; Build saves Intel HEX and ELF to the project `build/` folder
- Parallel compilation with a persistent object cache reused across builds and restarts
- Reads `boards.txt` and `platform.txt` and runs AVR-GCC, avr-objcopy and Arduino Ctags directly
- Board-specific settings, including the processor for Arduino Nano
</details>

<details>
<summary><b>Libraries &amp; components</b></summary>

- Library Manager: search libraries on GitHub, install, update, pin versions, import from a folder
- Import libraries from the shared Arduino IDE folder into the project `libs/`
- Automatic dependency analysis from `#include` and project library cleanup after a successful build
- Components Manager: Arduino AVR Boards, AVR-GCC, avr-libc, AVRDUDE and Arduino Ctags, downloaded from the official Arduino package index with SHA-256 verification
- Version check for core, tools and libraries
</details>

<details>
<summary><b>Flashing &amp; tools</b></summary>

- Upload built firmware or flash a ready-made Intel HEX without source code via AVRDUDE
- 1200-baud reset for USB bootloader boards such as Leonardo and Micro
- Serial Monitor releases the COM port before upload
- Serial Monitor and graphical Plotter
</details>

## 🔒 Security &amp; trust

Every release is checked and signed, and the reports are public:

- **[Microsoft Defender report](https://raamvz.github.io/AVR-Coder/security-en.html)** - published scan results for the release artifacts
- **[GitHub Sigstore attestation](https://raamvz.github.io/AVR-Coder/sigstore-en.html)** - verifies the identity of the published release artifacts
- **[Code security audit](https://raamvz.github.io/AVR-Coder/audit-en.html)**

## ❓ FAQ

<details>
<summary><b>Do I need Arduino IDE, PlatformIO, VS Code or Arduino CLI?</b></summary>

No. AVR Coder is a standalone Windows app for Arduino C++. Arduino AVR Boards, AVR-GCC, avr-libc, AVRDUDE and Arduino Ctags are installed from its interface.
</details>

<details>
<summary><b>Does AVR Coder support Rust?</b></summary>

No. AVR Coder focuses on Arduino C++; Rust (beta) projects are available in [ESP32 Coder](https://github.com/RAAMVZ/ESP32-Coder) and [Pico Coder](https://github.com/RAAMVZ/Pico-Coder).
</details>

<details>
<summary><b>Which boards are supported?</b></summary>

Arduino UNO, Nano, Mega 2560, Leonardo, Micro, Pro Mini and other boards from the Arduino AVR Boards package. For Nano you can pick the processor, including ATmega328P (Old Bootloader).
</details>

<details>
<summary><b>Can I flash a ready HEX without the source code?</b></summary>

Yes, if the Intel HEX matches the selected board and its bootloader. Choose Firmware → .hex file, select the board and COM port, then click Upload.
</details>

<details>
<summary><b>Can I work offline?</b></summary>

Yes. Once Arduino AVR Boards, tools and libraries are installed, editing, building and flashing work without internet.
</details>

<details>
<summary><b>How do I get updates?</b></summary>

Download the latest GitHub Release or use the app's built-in signed update check.
</details>

## 💬 Feedback

Found a bug or have an idea? [Open an issue](https://github.com/RAAMVZ/AVR-Coder/issues) - and if AVR Coder saves you time, a ⭐ helps other makers find it.

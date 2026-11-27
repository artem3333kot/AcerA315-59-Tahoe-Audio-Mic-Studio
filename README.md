<div align="center">

# 🎙️ AcerA315-59 Tahoe Audio & Mic Studio

**OpenCore Audio Configurator, Realtek ALC256 PinConfig / `alc-verb` Generator & `config.plist` Auditor**  
*Built specifically for Acer Aspire 3 A315-59-53ER (Alder Lake `8086:51C8` / `Callisto_ADU`)*

![macOS](https://img.shields.io/badge/macOS-Tahoe%2026%20%2F%20Sequoia%2015-black?style=for-the-badge&logo=apple)
![Bootloader](https://img.shields.io/badge/OpenCore-1.0.3+-blue?style=for-the-badge)
![Codec](https://img.shields.io/badge/Codec-Realtek%20ALC256-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

[🌐 Launch Web Studio](https://artem3333kot.github.io/AcerA315-59-Tahoe-Audio-Mic-Studio/) • [📦 Download Kext (Releases)](../../releases) • [🐛 Report an Issue](../../issues)

</div>

---

## ✨ Features

* **`PinConfig` & `alc-verb` Generator:** Calculates pin configurations and verb commands for the **Realtek ALC256** codec (nodes `0x12`, `0x14`, `0x19`, `0x21`).
* **`config.plist` Auditor:** Validates `DeviceProperties`, `Kernel -> Add`, and `NVRAM` entries for macOS Tahoe 26 (`SimpleHDA` / `AppleALC`).
* **Intel SST / DMIC Diagnostics:** Visualizes audio routing on Intel Alder Lake (`8086:51C8`) platforms.
* **Ready-to-Use Presets for Acer Aspire 3 A315-59:** Verified `layout-id` values and configuration snippets ready to copy into ProperTree.

---

## 🖥️ Interface Preview

![Preview](docs/preview.png)

---

## 💻 Target Hardware

| Component | Specification |
| :--- | :--- |
| **Laptop** | Acer Aspire 3 A315-59-53ER (`Callisto_ADU`) |
| **CPU** | Intel Core i5-1235U (Alder Lake-U) |
| **Audio Controller** | Intel Smart Sound Technology (`8086:51C8`) |
| **Audio Codec** | Realtek ALC256 |
| **Bootloader** | OpenCore (`MacBookPro16,2`) |
| **macOS Version** | macOS Sequoia 15 / macOS Tahoe 26.7 |

---

## 🚀 Quick Start

1. Open the [Web Studio](https://artem3333kot.github.io/AcerA315-59-Tahoe-Audio-Mic-Studio/) (or open `index.html` locally in your browser).
2. Upload your `config.plist` to run an automated audit, or select an ALC256 node preset.
3. Copy the generated `DeviceProperties` keys into your `config.plist` using **ProperTree**.
4. Place the required kexts (`Lilu.kext`, `AppleALC.kext` / `SimpleHDA.kext`) into `EFI/OC/Kexts` and run `OC Clean Snapshot`.
5. Reboot and perform an **NVRAM Reset** in the OpenCore picker.

---

## ⚠️ Important Note

> On Intel Alder Lake platforms, the built-in digital microphone array (DMIC) is wired directly to the Intel SST controller (`8086:51C8`) rather than the HDA codec. Because macOS lacks native support for Intel SST DMIC, use a 3.5 mm combo headset (node `0x19`), Bluetooth headset, or USB microphone for voice input.

---

## 📄 License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for more information.

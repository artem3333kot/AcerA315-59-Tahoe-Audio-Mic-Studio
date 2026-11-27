<div align="center">

# 🎙️ Acer Aspire 3 A315-59-53ER — Audio & Built-in Microphone Guide
### macOS Tahoe 26 (`SimpleHDA` + `AppleALC`)

![macOS](https://img.shields.io/badge/macOS-Tahoe%2026%20(Darwin%2025.x)-black?style=for-the-badge&logo=apple)
![Bootloader](https://img.shields.io/badge/OpenCore-1.0.3+-blue?style=for-the-badge)
![Codec](https://img.shields.io/badge/Audio-Realtek%20ALC256%20%7C%20Intel%20SST-green?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Alder%20Lake%20(8086%3A51C8)-orange?style=for-the-badge)

*Complete audio configuration audit, `alc-verb` pin-mapping guide, and HDA vs. Intel SST hardware routing reference for Acer Aspire 3 A315-59-53ER.*

</div>

---

## 🔍 1. Kext Audit on macOS Tahoe 26 (Darwin 25.x)

Starting with **macOS Tahoe 26**, Apple completely removed the native `AppleHDA.kext` from `/System/Library/Extensions`.  
To restore audio, this setup relies on **`SimpleHDA.kext`** (a Lilu plugin by *laobamac*), which dynamically reconstructs the `AppleHDA` stack in memory during boot.

> [!IMPORTANT]
> **Why standalone codeless kexts fail on Tahoe:**  
> A codeless kext targeting `AppleHDAHardwareConfigDriver` will **not** load on its own in macOS Tahoe because `com.apple.driver.AppleHDAHardwareConfigDriver` no longer exists on disk. Furthermore, matching `AppleHDAController` on PCI ID `0x51C88086` directly conflicts with the `SimpleHDA` + `AppleALC` pipeline.

### ✅ Error-Free OpenCore Configuration (`Tahoe 26 + SimpleHDA`)

| Setting / Section | Required Value | Notes |
| :--- | :--- | :--- |
| **`Kernel -> Add` Order** | 1. `Lilu.kext` (`v1.7.1+`)<br>2. `AppleALC.kext`<br>3. `SimpleHDA.kext` (`MinKernel: 25.0.0`) | Strict load order is required so `SimpleHDA` hooks properly after `AppleALC`. |
| **`Kernel -> Quirks`** | `DisableLinkeditJettison = true` | **Mandatory** for Lilu plugins and dynamic kext injection on Darwin 25.x. |
| **`NVRAM -> boot-args`** | `keepsyms=1 shda-lang=en` | Enables symbolication and sets `SimpleHDA` logging language to English. |
| **Single `layout-id` Source** | **Either** `DeviceProperties -> PciRoot(0x0)/Pci(0x1F,0x3) -> layout-id` **OR** `alcid=21` in `boot-args` | **Never use both simultaneously** — `SimpleHDA` requires a single `layout-id` source. |
| **Pin Verbs (`alc-verbs=1`)** | Run `apply_alc_verbs_tahoe.sh` | If `layout-id` (`21`) enables speakers but the mic stays silent or quiet, add `alc-verbs=1` and push ALC256 pin verbs (`NID 0x12 / 0x19 / 0x1A`) via `alc-verb`. |

---

## ⚙️ 2. Critical Hardware Check: HDA vs. Intel SST

On Acer laptops powered by **Intel Core i5-1235U (Alder Lake)**, the internal microphone array can be physically wired in one of two ways. Check **Device Manager** in Windows under *Audio inputs and outputs* / *Sound, video and game controllers* to identify your routing:

| Windows Device Manager Entry | Hardware Routing | macOS Solution |
| :--- | :--- | :--- |
| **Realtek(R) Audio** | Wired directly to the **Realtek ALC256** HDA codec | Fully supported via **`SimpleHDA` + `AppleALC`**. Test `layout-id` values (`13`, `21`, `56`, `66`, `11`, `28`) combined with `alc-verb` overrides. |
| **Intel® Smart Sound Technology (Intel® SST) for Digital Microphones** | Digital Mic Array (DMIC) is wired directly to the **Intel DSP (`8086:51C8`)**, bypassing Realtek | Neither `SimpleHDA` nor `AppleALC` can read Intel SST DMIC.<br>• **Option A:** Use the **3.5 mm combo headset jack** (routed through ALC256 `NID 0x19`, works out of the box).<br>• **Option B:** Use the included C++ IOKit driver template in `AcerA315SSTDMIC_Source/` (requires SOF firmware loading based on *OhMyDSP* / *IntelSSTDMIC*). |

---

## 🚀 Quick Deployment Checklist

1. **Verify `Kernel -> Add` order:** `Lilu.kext` → `AppleALC.kext` → `SimpleHDA.kext` (`MinKernel: 25.0.0`).
2. **Confirm `DisableLinkeditJettison`** is set to `true` under `Kernel -> Quirks`.
3. **Ensure only one `layout-id`** is defined (remove `alcid=` if injecting via `DeviceProperties`, or vice versa).
4. **Apply ALC256 pin verbs** via `apply_alc_verbs_tahoe.sh` with `alc-verbs=1` if using HDA microphone routing.
5. **Reset NVRAM** in the OpenCore boot picker before booting into macOS Tahoe 26.

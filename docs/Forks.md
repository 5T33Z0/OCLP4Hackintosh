# Alternative Repositories

## Long Live the Fork!

With the release of macOS 27 (codenamed Golden Gate), Hackintoshing is slowly coming to an end, and several kext repositories have become dormant: development has stalled, pull requests go unmerged, and issues remain unresolved.

But not all is lost! While the main repository of a kext or app may be dormant, plenty of work continues behind the scenes – or, more precisely, in forks. Other community members are picking up development and, with the help of AI-assisted coding, not only keeping projects alive but also addressing long-standing issues that have remained unresolved for years.

Two prime examples are Intel Wi-Fi support in macOS Sequoia and Tahoe, as well as Metal support for modern NVIDIA graphics cards.

The purpose of this document is to provide a list of alternative repositories for existing kexts, drivers, and tools that are still actively maintained.

Below is an incomplete list of actively maintained alternatives to existing kext, driver, and app repositories.

## 🔊 Audio

| Original Kext | Alternative | Description |
| --- | --- | --- |
| [**SimpleHDA**](https://github.com/laobamac/SimpleHDA) | N/A (new kext) | Restores the native AppleHDA stack in macOS Tahoe without root patching, allowing AppleALC to use existing audio configurations. |
| [**CirrusAudioFixup**](https://github.com/hoaug-tran/CirrusAudioFixup)|  N/A (new kext) | Experimental support for laptops with CS35L41 smart amplifiers. Initializes the amplifier, loads DSP firmware, and enables internal speakers with volume control and sleep/wake support. |
| [**AMDMicrophone**](https://github.com/qhuyduong/AMDMicrophone) | N/A (new kext) | Enables digital microphone input on compatible AMD laptops using the Audio Co-Processor (ACP). Primarily targets Renoir-based systems. Requires installation in `/Library/Extensions` and reduced SIP security; AppleALC is still needed for audio output. |
| [**TGLDmic**](https://github.com/labrouss/TGLDmic) | N/A (new kext) | Enables Internal digital microphones (DMIC) of Intel Tiger Lake and Comet Lake / Cannon Lake laptops via the Intel Smart Sound DSP (SOF). AppleALC is still needed for audio output. |

---

## 🧠 CPU

### 🟥 AMD

| Original Kext / Utility  | CPU Type / Generation | Description |
| --- | --- | --- |
| [**SMCAMDProcessor**](https://github.com/trulyspinach/SMCAMDProcessor) | AMD Zen | Provides AMD CPU power management and temperature monitoring through `AMDRyzenCPUPowerManagement.kext` and `SMCAMDProcessor.kext`. |
| [**ryzenstatus-utils**](https://github.com/DrogaBox/ryzenstatus-utils) | AMD Ryzen | Utilities supporting RyzenStatus for AMD Ryzen CPU monitoring and power management. |

---

## Chipset

### 🟥 AMD USB

| Original Kext | Alternative | Chipset / Controller | Description |
| --- | --- | --- | --- |
| [**FCHXHCIFix**](https://github.com/CL0utM4N/FCHXHCIFix) | N/A (new kext) | AMD FCH xHCI (1022:7914) | Fixes slow USB performance on AMD Carrizo, Bristol Ridge and Stoney Ridge platforms by addressing an xHCI controller interrupt issue that prevents interrupts from reaching macOS. |

---

## 🎨 Graphics

### 🟥 AMD

#### GPU

| Original Kext | Alternative | GPU Type / Generation | Description |
| --- | --- | --- | --- |
| [**Cobalt64**](https://github.com/Almosst-DEV/Cobalt64) | N/A (new driver) | AMD RDNA 4 (Navi 48 / RX 9070 XT) | Experimental native macOS graphics driver for unsupported AMD Radeon GPUs. Combines a custom IOKit kernel driver, a port of Mesa's RADV Vulkan driver and a Metal-on-Vulkan translation layer to provide display output and Metal acceleration. Demonstrated a GPU-composited macOS desktop across three displays on an RX 9070 XT. Currently in preview; application compatibility, display modes and hardware video decoding remain works in progress. Not recommended for everyday use yet. |
| [**AMDRadeonRDNA4**](https://github.com/RX4Darwin/AMDRadeonRDNA4.kext) | N/A (new kext) | AMD RDNA 4 (Navi 48 / Navi 44) | Experimental Lilu plugin providing native macOS graphics support for AMD RDNA 4 GPUs. Implements its own display engine, Metal driver and accelerator, with support for OpenGL, Vulkan (MoltenVK / Mesa RADV), hardware video decoding and encoding, HDR, variable refresh rates and multi-display configurations. Tested primarily on the RX 9070 XT under macOS Tahoe; RX 9070 and RX 9060 XT have also seen testing, with varying levels of support. Requires Lilu 1.7.1 or newer and additional SIP/AMFI configuration. |
| [**RedNavi**](https://github.com/Helemen7/RedNavi) | N/A (new driver) | RDNA 3 (Navi 32) | Native macOS display driver for AMD Radeon RX 7800 XT. ⚠️ Research prototype, not a driver you can install and use. |
| [**AMD RDNA 3 macOS Driver**](https://github.com/luuumi-dev/amd-rdna3-macos-driver) | N/A (new driver) | RDNA 3 (Navi 3x) | Work-in-progress driver for AMD RDNA 3 GPUs, aiming to enable graphics acceleration in macOS. Experimental; full graphics acceleration and Metal support are not yet established. |
| [**NootRX**](https://git.chefkiss.dev/AppleHax/NootRX) | N/A (new kext) | AMD RDNA 2 (Navi 21 / 22 / 23) | Lilu plugin providing support for unsupported AMD RDNA 2 discrete GPUs in macOS by patching Apple's existing AMD graphics drivers. Experimental; the project describes itself as almost fully functional, but compatibility and stability may vary. |

#### APU

| Original Kext | Alternative | GPU Type / Generation | Description |
| --- | --- | --- | --- |
| [**NootedRed**](https://github.com/ChefKissInc/NootedRed) | N/A (new driver) | Vega-based APUs (GCN 5) | Patches Apple's AMD graphics drivers to enable graphics acceleration on unsupported AMD Vega integrated GPUs, including those found in Raven Ridge, Picasso, Renoir, Cezanne, and Barcelo APUs. Experimental and under active development. |
| [**CarrizoRed**](https://github.com/CL0utM4N/CarrizoRed) | N/A (new driver) | GCN 3 (GFX8) APUs | Experimental graphics support for older AMD GCN 3 (GFX8) APUs using Apple's Polaris drivers. Targets Carrizo, Bristol Ridge, and Stoney Ridge. Currently experimental, with demonstrated functionality limited to Stoney Ridge; Carrizo and Bristol Ridge remain untested. |
| [**KaberiRed**](https://github.com/CL0utM4N/KaberiRed) | N/A (new driver) | AMD GCN 2 (Bonaire) | Adapts Apple's GCN 2 drivers for AMD Kabini, Mullins and Kaveri APUs. |

### 🟦 Intel

| Original Kext | Alternative | GPU Type / Generation | Description |
| --- | --- | --- | --- |
| [**intel-gpu-macos-driver**](https://github.com/yusufklncc/intel-gpu-macos-driver) | N/A (new driver) | Intel Arc (Xe-HPG; B580) | Experimental native Metal driver for Intel Arc GPUs on macOS Tahoe 26. Uses a Linux Xe-style kernel driver, Mesa ANV and Vulkan-to-Metal translation to provide graphics acceleration, with VideoToolbox codec support. Initial development and testing target the Intel Arc B580. Experimental; broader GPU compatibility and stability are not yet established. |
| [**WhateverXe**](https://github.com/b00t0x/WhateverXe) + [**WhateverXe-Graphics**](https://github.com/b00t0x/WhateverXe-Graphics) | N/A (new driver) | Intel Xe-LP (Tiger Lake, Alder Lake-N, Twin Lake) | Experimental graphics acceleration for selected Intel Xe-LP iGPUs. Currently targets Tiger Lake (IDs `9A40`, `9A49`, `9A78`) and Alder Lake-N / Twin Lake (IDs `46D0`–`46D4`). Requires Lilu, a modified OpenCore Legacy Patcher Xe root patch, a modified AMFIPass kext and specific system security settings. Current documented target: macOS Big Sur 11. Additional macOS versions and GPU families are planned. Check the repositories for supported GPU IDs, macOS compatibility and installation instructions. |
| [**NootedGreen**](https://github.com/sgiammori/NootedGreen) | N/A (new kext) | Intel Gen11 / Gen12 (Ice Lake, Tiger Lake, Alder Lake, Raptor Lake) | Lilu plugin adapting Apple's Tiger Lake graphics drivers for unsupported Intel iGPUs. Includes experimental acceleration support for newer architectures. Also retains legacy NootedBlue support for Haswell, Broadwell, Braswell and Gemini Lake. Work in progress; hardware compatibility and graphics acceleration vary by platform. |
| [**VPXFixUp**](https://github.com/medkintos/VPXFixUp) | N/A (new kext) | Intel 7th–10th Gen Core (Kaby Lake - Comet Lake) | Lilu plugin addressing VP9/HEVC hardware-decoding issues and GPU sandbox compatibility in macOS browsers. Also aims to preserve Apple Music FairPlay DRM with `unfairgva=4`. Experimental; hardware compatibility and functionality require further verification. |
| [**VP8MetalDecoder**](https://github.com/medkintos/VP8MetalDecoder) | N/A (new kext) | Kaby Lake+ | Experimental VP8 hardware-decoding implementation using Apple's Metal framework. Supported Intel GPU generations and macOS compatibility need verification. |
| [**WhateverGreen**](https://github.com/acidanthera/WhateverGreen) | [**WhateverGreen (Experimental)**](https://github.com/amane1234/WhateverGreen/tree/experimental) | Intel iGPUs (Kaby Lake, Coffee Lake, Comet Lake; experimental) | Experimental fork adding advanced Intel graphics power-management controls, including alternative RPS frequency governors, GPU load monitoring, GuC-based minimum frequency control, and display power-management experiments. |
| [**CASyncFix**](https://github.com/trungkiengrxer/CASyncFix) | N/A (new kext) | Intel iGPU | Lilu plugin that reduces WindowServer animation stutter on Intel iGPU Hackintosh systems by patching QuartzCore and SkyLight in memory. Improves frame pacing in Mission Control, Exposé, desktop switching, window animations and live resizing. Requires Lilu 1.7.2+. Full SkyLight support is currently limited to specific macOS 26.6–26.7.4 builds; QuartzCore patches also work on other macOS 26 builds. Experimental; may cause visual content to freeze temporarily during animations. |

### 🟩 NVIDIA

| Original Kext | Alternative | GPU Type / Generation | Description |
| --- | --- | --- | --- |
| [**nvidia-macos-driver**](https://github.com/nullmoth/nvidia-macos-driver) | N/A (new kext) | Modern NVIDIA GPUs (Turing and newer) | Experimental driver aiming to enable Metal 3 support for modern NVIDIA graphics cards in macOS. 

---

## 🟪 Virtualization

| Original Kext | Alternative | Platform | Description |
|---------------|-------------|----------|-------------|
| [**RyzenHV**](https://github.com/OverlordDev/ryzen-hypervisor.framework) | N/A (new kext) | AMD Ryzen (AMD-V / SVM) | Experimental kernel extension implementing Apple's Hypervisor.framework API on AMD Ryzen systems. Enables virtualization software such as Docker Desktop, Parallels Desktop and QEMU to use hardware virtualization through AMD-V (SVM). Compatibility and stability vary depending on the virtualization software and macOS version. |
| [**MacHyperVSupport**](https://github.com/acidanthera/MacHyperVSupport) | - | macOS guests on Microsoft Hyper-V | Provides Hyper-V guest integration services for macOS virtual machines, including synthetic device support and improved guest integration. |

---

## 🌐 Networking

### Ethernet

| Original Kext | Alternative | Improvements |
| --- | --- | --- |
| [**AppleIGC**](https://github.com/SongXiaoXi/AppleIGC) | [dr0pmead/AppleIGC](https://github.com/dr0pmead/AppleIGC) | Focuses on stability with Intel I225/I226 2.5GbE controllers on macOS Sequoia and Tahoe. Includes fixes for kernel panics caused by malformed network packet buffers, improved sleep/wake handling, and driver optimizations to reduce link instability and buffer-related stalls. |
| [**IntelMausi**](https://github.com/acidanthera/IntelMausi) | [IntelMausiEthernet](https://github.com/Mieze/IntelMausiEthernet) | Added AppleVTD support in macOS Tahoe |

### 🛜 Wi-Fi

#### Broadcom Wi-Fi

This is not a direct replacement, but an alternative for specific Broadcom Wi-Fi cards.

| Original Kext | Alternative | Improvements/Limitations |
| --- | --- | --- |
| [**AirportBrcmFixup**](https://github.com/acidanthera/AirportBrcmFixup) | [laobamac/SimpleBCM](https://github.com/laobamac/SimpleBCM) | SimpleBCM aims to restore native Wi-Fi support for legacy Broadcom cards on macOS Sequoia and Tahoe without OCLP root patches. Experimental; check the repository for supported chipsets, macOS versions, and current limitations before use. |
[**AirportBrcmFixup**](https://github.com/acidanthera/AirportBrcmFixup) | [AppleBCMWLANCompanion](https://github.com/0xFireWolf/AppleBCMWLANCompanion) | Enables the use of supported Broadcom Wi-Fi cards on macOS Sonoma, Sequoia, and Tahoe without root patches. However, only a limited selection of Broadcom FullMAC Wi-Fi cards is supported. |

#### 🟦 Intel Wi-Fi

| Original Kext/App | Alternative | Improvements |
| --- | --- | --- |
| [**AirportItlwm**](https://github.com/OpenIntelWireless/itlwm) | [**ForbiddenItlwm**](https://github.com/retropineaple/ForbiddenItlwm) | Fork adding support for Apple Wireless Direct Link to Intel Wi-Fi, enabling AirDrop while maintaining a normal Wi-Fi connection. Also enables Handoff and Universal Clipboard. Experimental public beta; currently tested primarily with Intel AX211. Supports specific builds of macOS Tahoe 26 and Sequoia 15, with a Sonoma 14.8.9 test build. Requires a separate BTLEAdvFixup kext for Bluetooth LE advertising. 
|[**HeliPort**](https://github.com/OpenIntelWireless/HeliPort) | [joshcalvert47/HeliPort](https://github.com/joshcalvert47/HeliPort) | Adds a signal quality graph and speeds up automatic connection to saved networks at login |
| [**itlwm**](https://github.com/OpenIntelWireless/itlwm) | [laobamac/itlwm](https://github.com/laobamac/itlwm/releases) | Provides native AirportItlwm kexts for macOS Sequoia and Tahoe, eliminating the need for OCLP root patches ([More details](https://github.com/5T33Z0/OCLP4Hackintosh/blob/main/Enable_Features/AirportItlwm_Sequoia.md)) |
| [**itlwm**](https://github.com/OpenIntelWireless/itlwm) | [jzrodriguez98/itlwm](https://github.com/jzrodriguez98/itlwm/tree/laobamac-updates-integration) | Includes laobamacs changes for AirportItlwm in Sequoia/Tahoe but adds Apple-VTD compatibility for `Itlwm.kext`

#### Realtek Wi-Fi

| Original Kext | Alternative | Wi-Fi Chipset | Improvements |
| --- | --- | --- | --- |
| [**Realtek AirPort Family**](https://github.com/xnoah222/Realtek-AirPort-Family) | N/A (new kext) | Various Realtek chipsets | Collection of native-style AirPort Wi-Fi drivers for selected Realtek wireless chipsets, with support targeting macOS Mojave through Tahoe. Chipset and macOS compatibility vary by driver. |
| [**RTL8723BE-macOS-WiFi**](https://github.com/AA-EION/RTL8723BE-macOS-WiFi) | N/A (new kext) | RTL8723BE | Experimental Wi-Fi support providing network scanning and connection to 2.4 GHz WPA2 networks through a menu bar app. Performance and stability may be limited. |
| [**AirPort_RTW88**](https://github.com/xnoah222/Airport_RTW88) | N/A (new kext) | RTL88xx | Native macOS Wi-Fi support for selected Realtek RTL88xx PCIe adapters, based on Linux's `rtw88` driver. Provides Wi-Fi through macOS's native interface; full AirDrop and AWDL support is not yet available. |
| [**AirPort_RTW89**](https://github.com/FranciumOS-org/Airport_RTW89) | N/A (new kext) | RTL8852BE, RTL8852CE, RTL8852AE, RTL8851BE and other selected RTL89xx chipsets | Native macOS Wi-Fi support for selected Realtek PCIe adapters, based on Linux's `rtw89` driver. Targets Wi-Fi 6/6E/7 chipsets. Experimental; 6 GHz and Wi-Fi 7 functionality, sleep/wake support and full AirDrop/AWDL integration are not established. |
| [**RTLAirLink**](https://github.com/xnpty/RTLAirLink) | N/A (new kext) | RTL8852BE (tested); RTL8852BTE, RTL8852CE, RTL8851BE, RTL8852AE, RTL8922AE, RTL8922DE (untested) | All-in-one native macOS Wi-Fi and Apple Continuity driver suite based on Linux `rtw89`. Supports WPA2/WPA3, 802.1X Enterprise Wi-Fi, AWDL/AirDrop, Instant Hotspot, Handoff, Universal Clipboard, Continuity Camera and Sidecar. Includes S3 sleep/wake support and a Bluetooth HCI bridge. Requires macOS Tahoe 26 (Intel/AMD, x86_64). |

---

## Bluetooth

### BrcmPathRAM

| Original Kext | Alternative | Improvements/Limitations |
| --- | --- | --- |
[**BrcmPathRAM**](https://github.com/acidanthera/BrcmPatchRAM) | [hexxyan/BlueToolFixup-FixA2DP](https://github.com/hexxyan/BlueToolFixup-FixA2DP) | This is from an [open PR](https://github.com/acidanthera/BrcmPatchRAM/pull/38) which hasn't been merged for months. It adds an opt-in runtime patch for `bluetoothd` to **`Bluetoolfixup.kext`** that resolves the infamous "Connected but No Sound" issue when using third-party Bluetooth controllers (e.g. Intel) with modern Apple headphones equipped with W1/H1/H2 chips (AirPods Pro 2, AirPods Pro 3, etc.). Requires additional boot-arg `-btlfxa2dpcheck` to enable the patch, since it intercepts a core system daemon path at the binary level.

### 🟦 Intel Bluetooth

| Original Kext | Alternative | Improvements/Limitations |
| --- | --- | --- |
| [**IntelBluetoothFirmware**](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) + [**IntelBTPatcher**](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) + [**BlueToolFixup**](https://github.com/acidanthera/BrcmPatchRAM) | [**IntelBTUnified**](https://github.com/laguillo/IntelBTUnified) | Combines Intel Bluetooth firmware uploading, Bluetooth stack compatibility patches and BlueToolFixup functionality into a single kext. Simplifies installation by consolidating three previously separate components. |
| [**IntelBluetoothFirmware**](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) | [lshbluesky/IntelBluetoothFirmware](https://github.com/lshbluesky/IntelBluetoothFirmware/releases) | Improved BLE pairing; additional and updated firmware; macOS Tahoe compatibility. |

--- 

## 🧩 Device Support

### 🔐 Fingerprint Readers

Project | Supported Hardware | Description
--- | --- | ---
[**ControlVault Fingerprint for macOS**](https://github.com/Amossella/controlvault-fingerprint-macos) | Dell ControlVault2 / Broadcom BCM5880 (`0a5c:5834`) | Experimental native fingerprint enrollment and authentication for compatible Dell fingerprint readers. Provides fingerprint verification, `sudo` authentication via PAM, screen unlocking and a GUI manager. Tested on a Dell Latitude 5580 running macOS Sequoia. Screen unlocking relies on password auto-typing rather than native Touch ID integration.

### 💾 SD Card Readers

| Original Kext | Alternative | Improvements |
| --- | --- | --- |
| [**RealtekCardReader**](https://github.com/0xFireWolf/RealtekCardReader) | [Baio1977/RealtekCardReader](https://github.com/Baio1977/RealtekCardReader) | Adds support for macOS Sonoma through Tahoe |
| [**Sinetek-rtsx**](https://github.com/cholonam/Sinetek-rtsx) | [enigma131/Sinetek-rtsx](https://github.com/enigma131/Sinetek-rtsx) | Adds legacy build support for OS X Tiger and Leopard (Xcode 2.5, 32-bit) and Snow Leopard (Xcode 4.2, 64-bit). Provides a universal binary intended to extend compatibility across older and newer macOS versions, including Tahoe. Focuses on build compatibility rather than new chipset support or driver performance improvements. |

### 📷 Webcams

| Kext | Alternative | Improvements |
| --- | --- | --- |
| [**UVCProbeFix**](https://www.insanelymac.com/forum/topic/363309-uvcprobefix-for-macos-tahoe-fix-broken-usb-webcam-video-and-black-screen-on-hackintosh/) | N/A (new kext) | Experimental fix for USB UVC webcams that are detected by macOS Tahoe but produce a black screen because of malformed UVC PROBE/COMMIT negotiation. Source code is not publicly provided. |

### Trackpad Support (I²C)

| Original Kext | Alternative | Platform / Hardware | Description |
|---|---|---|---|
| [**VoodooI2C**](https://github.com/VoodooI2C/VoodooI2C) | [**VoodooI2C_APIC**](https://github.com/amane1234/VoodooI2C_APIC) | Intel I²C controllers | Fork enabling APIC interrupt pins above `0x2F`, addressing systems where BIOS-locked GPIO pads prevent conventional GPIO pinning. Includes additional I²C transfer and controller error-handling fixes. |

---

## 🍎 macOS Features

### Continuity

| Original Kext | Alternative | Platform | Description |
| --- | --- | --- | --- |
| [**Acidanthera/FeatureUnlock**](https://github.com/acidanthera/FeatureUnlock) | [**FeatureUnlock-Tahoe**](https://github.com/kgp-macPro/FeatureUnlock-Tahoe) | macOS Tahoe (Darwin 25) | Fork of FeatureUnlock with fixes targeting AirPlay Screen Mirroring on Hackintosh systems running macOS Tahoe. Also includes experimental Sidecar support. |

---

## UEFI Drivers

| Original Driver | Alternative | Improvements |
| --- | --- | --- |
| [**DisablePROCHOT.efi**](https://github.com/arter97/DisablePROCHOT) | [Magniquick/DisablePROCHOT](https://github.com/Magniquick/DisablePROCHOT/releases) | The original dates back to 2018, while the fork was released in 2026 and includes bug fixes and other improvements. |

---

## 🧰 Apps/Tools

### OpenCore Config Editors

| Original | Fork | Improvements |
| --- | --- | --- |
[**OCAuxiliaryTools**](https://github.com/ic005k/OCAuxiliaryTools) | [YBronst/OCAuxiliaryTools](https://github.com/YBronst/OCAuxiliaryTools/releases) | Supports drag and drop of list entries, added more kexts, general improvements

###📊 System Monitoring and Management

| Original | Fork | Improvements |
| --- | --- | --- |
| [**MenuMeters**](https://github.com/yujitach/MenuMeters) | [leeliu/MenuMeters](https://github.com/leeliu/MenuMeters/releases) or as an alernative: [Stats](https://github.com/exelban/stats) | Compatible with macOS Tahoe 26.x
| [**YogaSMC**](https://github.com/zhen-zen/YogaSMC) | [**ReYogaSMC**](https://github.com/hoaug-tran/ReYogaSMC/) | Community-maintained fork extending support for Lenovo laptops running macOS 11 Big Sur through macOS 26 Tahoe. Provides Lenovo-specific power management, hotkey handling, battery information, and hardware monitoring. |


### 💽 NTFS Support

| Original Kext / Driver | Alternative | Improvements |
| --- | --- | --- |
| [**NTFS Oficial**](https://github.com/dmanske/ntfs-oficial-publico)|  N/A (new driver) | Free, open-source NTFS read/write support for Intel and Apple Silicon Macs without NTFS-3G or macFUSE. Includes automatic mounting, a menu bar app, and tools to verify, repair, and format NTFS volumes. Requires macOS 14 or newer. Experimental project; back up important data before use. |

### 🔌 USB Mapping Tools

- [**XHUB-Mapper**](https://github.com/5T33Z0/XHUB-Mapper) — Automates ACPI-based USB port mapping by generating an `SSDT-XHUB.aml` from ACPI tables and USB mapping data. Uses the XHUB/HUBX method to define a macOS-specific USB root hub while preserving the original hub for other operating systems.

*To be continued…* 

**PS: Create an Issue/PR, if you find more up-to-date repos to add.**

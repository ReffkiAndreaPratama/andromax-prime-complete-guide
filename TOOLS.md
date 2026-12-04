# Tools

Tool dipilih karena relevan; **tidak diunduh/rehost; source must match model**. Tidak ada tool yang direkomendasikan blindly. No `softwarecrackguru` source. Use safe official source where possible; no token/secret in repo.

## ADB / Android

- **ADB / Android SDK Platform Tools**: `adb devices`, `adb shell`, read-only `dumpsys`, `logcat`, `adb pull`, `adb backup`, `adb sideload`, `adb reboot recovery`, `adb reboot bootloader`. **No NVRAM writes.**
- **USB driver** matching Spreadtrum/F17A1H; microUSB cable; stable power; no clone malware.
- **MTP/PTP/USB mass storage**: stock source; USB mass storage requires microSD. microSD separate from internal eMMC.

## Recovery / flashing

- **TWRP matching F17A1H**.
- **MIUI recovery mod matching F17A1H**.
- **Custom recovery matching**.
- **FOTA update system** stock.
- **`ota_f17a1h_injector`** link only `https://github.com/thefirefox12537/ota_f17a1h_injector`.
- **`Andromax Prime Tools`** link only `https://martview-forum.com/threads/andromax-prime-tools-v2-2-after-sales-tool-free-released.87435/latest`.
- **`GooManager`** source mentions TWRP; no guarantee.
- **Magisk/SuperSU/KingRoot/Framaroot** no guarantee on old Android/Spreadtrum; use matching safe source.
- **Stock ROM flashing tools** matching source; no `dd` blindly; no random `.img`.

## Backup / verify

- **Stock Backup and Restore**.
- **`Titanium Backup`** root; no malware; no secrets.
- **`adb backup`** compatible builds.
- **Matching recovery backup**.
- **`sha256sum` / `md5sum`** verify source ROM; source-provided checksum preferred.
- **`rsync/cp`** microSD file backup; raw image for microSD; keep original safe.
- **NVRAM/EFS backup tools** only matching recovery + no cross-unit restore; no public upload.

## WiFi/Bluetooth

- Reset WiFi/mobile/Bluetooth.
- Forget/re-pair.
- **WiFi Tether for Root Users** community; no verified safe source here; no guarantee.
- USB tethering; Bluetooth tethering; no operator block.
- No tool to add missing RF bands/hardware; no random NVRAM patch.
- `Google Bluetooth fix` source `https://support.google.com/android/answer/9769184`.
- `HiPoin` hotspot source `https://hipoin.com/artikel/andromax-prime-tidak-bisa-mengaktifkan-hotspot/`.

## ROM / apps

- **Stock Mocordroid backup**.
- **SourceForge AndromaxPrime** `https://sourceforge.net/projects/andromaxprime/files`.
- **Custom ROM matching F17A1H**; no modern Android guarantee; no Linux guarantee.
- **J2ME Loader**; **Melange/BREW emulator**; **RetroArch/emulator apps** compatible + legal; no modern gaming guarantee.
- **Launcher**; **theme/bootanimation**; **debloat** after backup; no touchscreen.
- **Termux/Linux Deploy** kalau compatible; no full Linux replacement; no stable server guarantee.
- **FM radio** stock + matching ROM/hardware; no BLE guarantee.

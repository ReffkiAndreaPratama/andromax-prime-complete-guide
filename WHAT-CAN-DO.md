# Semua Yang Bisa Dilakuin

Daftar ini memisahkan **kondisi stok**, **kondisi rooted/custom ROM**, dan **yang tidak realistis**. Andromax Prime sudah lama; kompatibilitas aplikasi/ROM sangat tergantung sistem aktual kamu.

## Kondisi stok (tanpa root)

- Telepon + SMS + MMS; VoLTE/4G kalau operator/band cocok.
- Original network restriction can be changed only via network unlock route; **don't assume carrier unlock**.
- 4G/LTE internet di dalam HP kalau APN/data/operator/band benar.
- WiFi untuk konek ke router/HP lain.
- **WiFi hotspot** sampai 3 perangkat pada sumber utama; **custom hardware/ROM/carrier bisa rusak**.
- **Bluetooth tethering**; **USB tethering**.
- WhatsApp stock + apps ringan; modern apps bisa tidak kompatibel dengan Android 4.4.4/512 MB; no stock APK bypass without root/custom recovery route.
- Opera Mini stock; browser ringan; no guarantee modern banking/social apps.
- Smartworld/MySmartfren, Smart Pulsa, Smart Music, Smart Tone, Smart Clip.
- FM radio; music player; video player; basic games.
- Camera rear 2MP + front VGA; video low-res; no high-end camera.
- Kontak, notes, calendar, calculator, alarm, SOS message, call blacklist, backup/restore, memory cleaner.
- MTP/PTP; USB mass storage kalau microSD ada.
- **Offline device**: tidak perlu internet untuk musik/radio/kontak/catatan/basic apps.
- **No touchscreen** pada sumber utama; no volume keys; 12-key keypad.

## Kondisi rooted + custom recovery

Root memberi kontrol sistem, bukan otomatis memperbaiki hardware/operator. Kalau kamu sudah root + ROG, banyak langkah root tidak perlu diulang. Backup dulu.

- Install/uninstall sistem apps; debloat; modifikasi permissions; SELinux; `init.rc`; `system`/`vendor`; `build.prop`; overlays; scripts. **Advanced + rawan bootloop.**
- Install custom recovery: **TWRP**, **MIUI recovery mod**, custom recovery, FOTA recovery matching; **source must match F17A1H**.
- **Custom ROM**; restore stock; wipe cache/dalvik; wipe data; flash `boot`, `recovery`, `system`, `modem`, `NVRAM`, etc only with matching guide. **Don't blindly flash.**
- **Root apps**: `Magisk`, `SuperSU`, `KingRoot`, `Framaroot`, `GooManager`, rooted custom ROM, `Andromax Prime Tools`, `ota_f17a1h_injector`, etc only sources matching model. **No verified modern Magisk support guaranteed.**
- **Network unlock**; SIM lock removal; **not band unlock**, **not operator permission**, **not hotspot fix**.
- **Hotspot workaround** apps: **WiFi Tether for Root Users** was found in community search; **not verified**. Root doesn't guarantee AP mode.
- **USB/Bluetooth tethering workaround**; check separately.
- **ADB debugging**; `adb shell`; **ADB over WiFi** if networking works; **read-only diagnostics** first.
- **Termux/Linux chroot/Linux Deploy** style use if compatible; **not full Linux replacement**; RAM/storage/old Android limits; **no verified postmarketOS**.
- **SSH/light server** experiment; **not stable always-on router/server**; power/battery/old ROM issues.
- **J2ME loader / BREW emulator apps**; retro gaming; **RetroArch/emulators** if APK compatible + legal ROMs; **not modern gaming**; no HDMI guarantee.
- **Android app testing** on old Android; custom ROM testing; recovery testing; **not full CI**.
- **Backup/restore testing**; **hardware service diagnostics**; **not a safe permanent data store**.
- **Automation** with root/apps if compatible; **not reliable SMS gateway/router** unless tested.
- **Custom launcher/keypad themes/bootanimation/themes** pada sumber utama community; no guarantee custom ROM. No touchscreen.
- **Debloat**; **no volume keys** mods not hardware; **not add bands**.
- **No USB-C**; microUSB. **No touchscreen** cannot become touchscreen by ROM.
- **No PC replacement**; no 5G; no modern 64-bit app guarantee; no high-end camera; no stable production server; no full `postmarketOS` unless source exists + recoverable.

## Saran jadiin apa

1. **Ponsel sekunder/basic** + 4G/LTE + VoLTE; no reliance on hotspot if broken.
2. **Offline device** musik/radio/catatan/kontak/basic Android + game ringan.
3. **WiFi hotspot kalau hardware+ROM+operator support**; pakai hotspot khusus kalau tidak.
4. **Retro/offline emulation testing** kalau apps compatible + legal ROMs; **not TV HDMI guarantee**.
5. **Android/custom ROM testing lab** karena root + recovery + backup; **keep recovery + backup**.
6. **Hardware repair testbench** kalau ada backup + recovery; no guarantee.
7. **Secondary phone for nomor Telkom** kalau band/APN/operator works; **not automatically band unlocked**.

## Tidak disarankan

- Router/internet sharing utama kalau hotspot rusak + operator restriction; pakai MiFi/HP baru.
- Server stabil/always-on; 512MB RAM, old Android, eMMC degradation, battery, sleep issues.
- Modern app/game; 2.4" 240x320 no touchscreen + old Android + 512MB.
- Full PC/Linux replacement; no HDMI guarantee.
- Permanent important backup solely on eMMC + microSD; copy offsite.
- Flashing unknown ROM/NVRAM/IMEI; can brick.

# ROM / “Roomnya Apa Aja” / Stock / Custom ROM

Jawaban jujur: **tidak ada daftar resmi modern lengkap dan tidak ada jaminan Android versi baru**. Stoknya **Mocordroid Android 4.4.4**. Karena model ini lama + 512 MB RAM + no touchscreen + 12-key + Spreadtrum kernel + WiFi/BT hardware, **custom ROM harus matching F17A1H + kernel + baseband + recovery + partitions**.

## Klasifikasi

- **Stock stock ROM**: original Mocordroid 4.4.4; best fallback for WiFi/BT/hotspot.
- **Stock PAC stock ROM**: community-hosted stock/PAC package; **not rehost here**; verify matching build and checksum.
- **Custom ROM**: modified Android system; can root, improve features, break WiFi/BT/hotspot/sleep; **not guaranteed**.
- **ROG ROM**: community custom ROM name used in search results; your current system; **not verified here**; compare source + kernel + modem; hotspot issue likely ROM-specific.
- **MIUI recovery mod / MIUI-style ROM**: recovery mod or ROM name; **not same as stock**; verify.
- **Rooted stock**: stock + root; safer than random custom ROM for WiFi/BT.
- **Recovery-only package**: TWRP/MIUI recovery/fix bootloop; **not OS replacement**.
- **Network unlock package**: `ota_f17a1h_injector`, custom recovery + OTA injection, etc; **not ROM and not band unlock**.
- **J2ME/BREW apps**: app-level emulation; **not system ROM replacement**.
- **Retro gaming apps**: RetroArch/emulator apps; **not ROM replacement**.
- **Linux/other OS**: no verified full replacement; don't flash without official guide + backup.

## ROM yang ditemukan via pencarian, link ke sumber aslinya

**Tidak diunduh/re-host.** `ROG`, `MIUI`, `Android 6`, `Android 10`, `Android 11`, `Android 12`, `Android 13`, `Android 14`, `Android 15`, `LineageOS`, `AOSP`, `Emuelec`, `postmarketOS`, `SpectralElec`, `GameStick` images **tidak otomatis cocok**. Kalau nama mirip, tetap verifikasi `F17A1H` + `Andromax Prime` + board + baseband + recovery + partitions.

### Stock

- **Original Mocordroid Android 4.4.4** stock; restore from your own full backup safest.
- **SourceForge `AndromaxPrime`** project: `https://sourceforge.net/projects/andromaxprime/files`
- **Stock ROM (PAC)** directory: `https://sourceforge.net/projects/andromaxprime/files/Stock%20ROM%20(PAC)/`
- Found stock/PAC file link (do not blindly flash): `Andromax_F17A1H_V5.1_LF071_M00_S42_181016.7z`, `https://sourceforge.net/projects/andromaxprime/files/Stock%20ROM%20(PAC)/Andromax_F17A1H_V5.1_LF071_M00_S42_181016.7z/download`
- Hard reset info: `https://www.hardreset.info/devices/haier/haier-andromax-prime/faq/firmware/haier-firmware`
- AndroidFileHost `Firmware Andromax Prime F17A1H.zip` / `Root Andromax prime` / `TWRP Andromax prime` search results; **community source; not verified; link only**: `https://www.androidfilehost.com/`, `https://www.androidfilehost.com/?w=files&flid=335139`, `https://www.androidfilehost.com/?fid=15664248565197187841`

### Custom ROM / tools

- **SourceForge AndromaxPrime Custom ROM directory**: `https://sourceforge.net/projects/andromaxprime/files/Custom%20ROM/`
- Found custom ROM link (not rehost/verified): `Andromax-Prime-6.0-12042023.zip`, `https://sourceforge.net/projects/andromaxprime/files/Custom%20ROM/Andromax-Prime-6.0-12042023.zip/download`
- **Custom ROM Andromax Prime F17A1H community page**: `https://cari-tengtang.blogspot.com/2019/03/download-custom-rom-andromax-prime.html`
- **Custom ROM + Play Store + ROG + MIUI recovery + root + unlock + bootloop tool `Andromax Prime Tools`**: `https://www.youtube.com/watch?v=6eNSL6Kj80s`, `https://martview-forum.com/threads/andromax-prime-tools-v2-2-after-sales-tool-free-released.87435/latest`
- **MIUI RECOVERY MOD `F17A1H` community video**: `https://www.youtube.com/watch?v=gTDUPdNSIz4`
- **XDA `ROM's and rooting for the Prime`**: `https://xdaforums.com/t/roms-and-rooting-for-the-prime.1642718/`
- **XDA `After Unlocking`**: `https://xdaforums.com/t/after-unlocking.1652441`
- **GitHub `andromaxprime` topic**: `https://github.com/topics/andromaxprime`
- **GitHub `ota_f17a1h_injector`**: `https://github.com/thefirefox12537/ota_f17a1h_injector`

### Recovery / root links

- **TWRP + Root generic source**: `https://xdaforums.com/t/twrp-root.4328611/`
- **Andromax Prime root/unlock guide source**: `https://newyork.odkblog.com/new/how-to-unlock-andromax-prime-all-types-root`
- **Root/unlock tutorial source**: `https://id.scribd.com/document/417610701/Tutorial`
- **FOTA offline OTA + root injection source**: `https://github.com/thefirefox12537/ota_f17a1h_injector/blob/main/README.md`

## ROM yang tidak diklaim

- **No verified official modern Android update** for this model.
- **No verified full Linux/postmarketOS replacement**.
- **No verified stable Android 10/11/12/13/14/15 ROM** from this search; custom ROM names in community sources don't prove stability.
- **No guarantee hotspot/WiFi/Bluetooth** on any custom ROM.
- **No guarantee `Magisk`, TWRP modern, GApps, Play Store, apps** on Android 4.4.4/Spreadtrum.
- **No guarantee network unlock or band unlock**.
- **No guarantee eMMC degradation fix**.
- **No guarantee touchscreen/no-keypad hardware changes**.

## Flashing rules

1. **Backup full original before flashing.**
2. Verify **model `F17A1H` + `Andromax Prime`**, **board revision**, **baseband**, **recovery**, **partitions**, **kernel**, **modem/NVRAM requirements**.
3. Keep **stock ROM**, **original `boot`**, **`recovery`**, **`NVRAM/EFS`**, **`persist`**, **`system`**, **`userdata`**, **`modem`** copies separate.
4. Use matching recovery, not random `TWRP`.
5. Wipe cache/dalvik; wipe data only after backup; follow source exactly; **don't flash incompatible `boot/system/modem/NVRAM`**.
6. Test WiFi, Bluetooth, hotspot, mobile data, SMS, VoLTE, sleep drain, bootloop.
7. Restore stock known-good if anything breaks.

## “Modify” options ringan

- Launcher/theme; app debloat after backup; permissions; `build.prop`; init scripts; SELinux policy; `hostapd`/`wpa_supplicant`/`netd`/tethering service; `persist` WiFi fix **only from matching source**; stock + root; custom ROM matching; recovery; network unlock. **All need backup + recovery.**

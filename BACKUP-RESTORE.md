# Backup + Restore

**Jangan root/flash sebelum backup.** Kalau eMMC Hynix sudah degradasi, backup sekarang. Jangan publish IMEI/NVRAM/EFS/secret. Kalau sudah root + ROG, backup **sistem sekarang** + stock matching kalau ada.

## Backup minimal

- **Physical**: `IMEI`, `IMEI2`, `IMSI`, `serial`, `Android ID`, `SIM lock`, `network lock`, `baseband`, `firmware version`, `ROM version`, `recovery`, `kernel`, `partition layout`, `eMMC model`; simpan aman/offline.
- **NVRAM / radio**: `NVRAM`, `nvdata`, `nvram`, `EFS`, `persist`, `fsg`, `modem`, `baseband`, `proinfo`, `protect`, `protect_s`, `protect_f`, `secro`, `sec_storage`, `param`, `cust`, `fota`; **matching model only; never restore to other unit**.
- **Boot/system**: `boot`, `bootloader`, `recovery`, `system`, `vendor`, `userdata`, `data`, `cache`, `misc`, `metadata`, `keystore`, `tee`, `logo`, `priv`, `factory`; matching partitions.
- **Apps/data**: contacts, SMS, MMS, notes, calendar, WhatsApp chat if backup works, apps list, app data, stock `Backup and Restore`, `Titanium Backup`, `adb backup`, app exports; no secrets in public repo.
- **ROM**: original stock ROM, PAC, custom ROM source, `res.zip`, `update.zip`, `boot.img`, `recovery.img`, `system.img`, `modem`, `NVRAM`, GApps/root package; source links + checksum.
- **microSD**: full raw image + file-level copy; original max stock source 32GB, some reports 64GB; separate from internal eMMC.
- **Settings**: APN, WiFi saved networks, Bluetooth pairings, hotspot settings, FM, apps, custom ROM settings; no passwords in public.
- **Recovery**: backup via matching recovery; test restore to known-good; keep separate copy offsite.

## Stock tools

- Stock **Backup and Restore**.
- **OTA/FOTA update system** + sideload APK + custom recovery + network unlock route pada sumber utama.
- **ADB** `adb backup` on compatible builds; no secrets.
- Matching recovery backup.
- Stock ROM source + checksum.
- Own microSD raw image + file copy.

## Community tools link only

- `Andromax Prime Tools` fix bootloop + backup-ish tools; not verified `https://martview-forum.com/threads/andromax-prime-tools-v2-2-after-sales-tool-free-released.87435/latest`.
- `ota_f17a1h_injector` `https://github.com/thefirefox12537/ota_f17a1h_injector`.
- `TWRP` matching recovery `https://xdaforums.com/t/twrp-root.4328611/`.
- `MIUI recovery mod` `https://www.youtube.com/watch?v=gTDUPdNSIz4`.
- SourceForge `AndromaxPrime` `https://sourceforge.net/projects/andromaxprime/files`.
- HardReset `https://www.hardreset.info/devices/haier/haier-andromax-prime/faq/firmware/haier-firmware`.
- AndroidFileHost `https://www.androidfilehost.com/?w=files&flid=335139`.

## Restore order

1. Verify target is correct `F17A1H`, not another phone; backup target first.
2. Battery + stable power; no secrets in logs; `adb devices`.
3. Enter matching recovery; wipe cache; wipe dalvik; wipe data only after backup.
4. Restore matching **stock/custom ROM**, **kernel**, **recovery**, **modem/baseband/NVRAM** only if source says matching. **Never restore NVRAM/EFS/IMEI from another unit.**
5. Flash partitions in order source says; no random `dd`.
6. Reboot; test bootloop; test `su`, WiFi, Bluetooth, hotspot, USB/BT tethering, mobile data, SMS, VoLTE, sleep drain, FM, camera, apps.
7. Restore apps/data; restore microSD separately; keep original untouched until verified.

## Hard reset

Stock hard reset source `https://www.youtube.com/watch?v=A4X3TPHqC-k`, `https://www.youtube.com/watch?v=5sQtItVItYA`, `Hard reset Andromax Prime F17A1H` etc; community `WIPE DATA` source for WiFi/BT `https://www.youtube.com/watch?v=Kqmj7cKwJ20`. **Hard reset erases user data; source says eMMC degradation + hard reset can brick; no NVRAM recovery guarantee.** Backup first; not a WiFi/BT hardware guarantee; not substitute stock ROM.

## NVRAM / IMEI / EFS safety

**Never invent IMEI; never restore another unit's NVRAM; never flash unknown `modem`; never patch band/operator restrictions without backup + matching source + recovery.** Can cause no signal, no data, no hotspot, no VoLTE, brick, legal issues. Keep secure backup separate.

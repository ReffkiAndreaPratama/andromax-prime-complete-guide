# Legal + Safety + Honesty

## Risiko hardware/software

- **Root** can void warranty; **custom ROM** can break WiFi/Bluetooth/hotspot/VoLTE/sleep; **wipe data** erases user data; **hard reset** can trigger `eMMC` issue; **NVRAM/EFS/IMEI** modifications can brick; **unknown flashing** can brick; **no recovery** = no restore. 
- **Don't use random scripts**, especially `NVRAM`, `EFS`, `IMEI`, `modem`, `baseband`, `boot`, `recovery`, `system`, `persist`, `SELinux`, `netd`, `hostapd`, `wpa_supplicant`, `build.prop`, `init.rc`. Use matching source + backup + recovery.
- **Don't share** `IMEI`, `IMSI`, `serial`, `Android ID`, `network lock`, `SIM lock`, `SSID`, `WiFi password`, `Bluetooth pairing`, `APN password`, `NVRAM`, `EFS`, `keystore`, `tee`, `persist`, app secrets, GitHub token. Public repo only docs + links.
- **Don't flash restore NVRAM/IMEI from another unit.** No inventing IMEI. No fake band unlock. No operator bypass. No hotspot abuse; check operator terms.
- **Opening phone**, reseating antenna, `BGA` solder, `SC2342A`, `SC2342`, battery replacement can damage hardware; only service skill. No safe hardware hack without schematics + backup + soldering skills. **No hardware additions**: no USB-C, no touchscreen, no 5G, no RF band, no modern app, no full Linux guarantee.
- **No stable production use**; old Android, old eMMC, battery, RAM, no touchscreen, custom ROM issues. No official modern Android, no official root guarantee. **Not a secure server/router**. 
- **No guaranteed WiFi/Bluetooth/hotspot**; hardware/ROM/operator/ROM/kernel issues. **No guaranteed internet**; APN/operator/band/mobile data; **SIM unlock isn't band unlock**. 
- **No copyrighted content**; no ROM, firmware, tutorial, APK, app, song, game, ROM dump rehost. Link only. **ROM/game/ROM legal ownership** user responsibility. No piracy. **GameStick M8 vs Andromax Prime separate**; no cross-model images. `DirtyWave M8Firmware` unrelated; not for this phone.

## Lisensi / sumber

- This repo's original docs are practical notes; linked sources retain their own licenses. 
- Legacy Portable Computing Wiki source **CC BY-SA 4.0**; attribution `Smartfren Andromax Prime`, `Legacy Portable Computing Wiki`, `oldid=70643`, no implication endorsement. 
- SourceForge/XDA/YouTube/Facebook/AndroidFileHost/HiPoin/Pojok Cerita/HardReset/Google docs are not rehosted; **no verification**; no claim official. 
- If you add your own backups, don't commit huge ROM/NVRAM/personal data; use private storage + `.gitignore` + no secrets. Public repo not for backup of sensitive hardware identity.

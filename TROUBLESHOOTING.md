# Troubleshooting

## Bootloop / brick

- Keep recovery + stock + backup. `Andromax Prime Tools` `fix bootloop` is community; not guaranteed.
- Wipe cache/dalvik; wipe data after backup; restore stock matching; restore `boot/recovery` matching; restore `modem/NVRAM` only with matching source; check `eMMC`.
- Hard reset + source says possible brick on degraded eMMC; no NVRAM guarantee.
- Hardware no boot after ROM + hardware reset; service.

## WiFi/Bluetooth/hotspot

See [WIFI-BLUETOOTH-FIX.md](WIFI-BLUETOOTH-FIX.md). Summary:

- `SC2342A` overheating + charging + extended WiFi/tethering source; `SC2342` dummy community; `WiFi/BT/FM` stop; `SC2342A` hardware; `BGA` cracked solder community; no root fix.
- `Wipe data` + restore stock + matching kernel + `persist` + `netd` + `hostapd` + `SELinux`; no blind NVRAM.
- `WiFi Tether for Root Users`; `USB tethering`; `Bluetooth tethering`; operator block; no hardware add.
- `SC2342A` power; no charging during test; cool; stable power; stock ROM.

## Sleep drain custom ROM

Source says custom ROM sleep issue battery drain. Try stock, matching kernel, wakelock checks, app checks, `logcat`, restore backup; **not guaranteed**. Hardware not always cause.

## eMMC degradation

Source says eMMC issues random crashes, weird issues, bootloop after hard reset; Hynix common. Backup; restore; no repair guarantee; don't trust as permanent backup; service/new phone. 

## No APK / apps

Stock limited + old Android 4.4.4 + no touchscreen + 512MB. Root/custom recovery/sideload; no modern app guarantee; no Play Store guarantee. Use old APK versions + trusted source. No malware. 

## No network / SIM

- Nano-SIM, single SIM, no airplane, data, APN, roaming, `LTE 850/2300`, operator, signal, VoLTE; no 5G; no touchscreen.
- Original Smartfren restriction + network unlock source; no band unlock; no operator permission; no guarantee Telkom.
- no hotspot operator allowed; `WiFi station + hotspot` conflict.
- no internet di HP itself means no hotspot.

## No FM/Bluetooth etc

- FM + Bluetooth + WiFi can stop hardware; stock restore; hardware check; no root fix.
- FM radio often needs headset antenna kalau ROM requires; not guaranteed.
- Bluetooth 3.0 no BLE guarantee; modern device compatibility no guarantee.

## Read-only diagnostics

See [WIFI-BLUETOOTH-FIX.md](WIFI-BLUETOOTH-FIX.md#commands-read-only-untuk-diagnosa). No NVRAM writes; no IMEI output in public.

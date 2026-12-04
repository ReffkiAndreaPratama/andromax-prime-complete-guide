# Perbaikan WiFi + Bluetooth + Hotspot + Internet

Kalau WiFi, Bluetooth, FM, hotspot, dan radio off bersama-sama, **hardware `SC2342A`/WiFi-BT module** tidak boleh diabaikan. Source utama menyebut WiFi + Bluetooth inside same module, overheating after extended WiFi/tethering, worsened while charging; Facebook community menyebut tidak selalu IC rusak + dummy. **No root/ROM can fix broken hardware.**

## Pisahkan masalahnya

- **WiFi station tidak connect**: tidak ada WiFi sama sekali / connect no internet / salah password / AP restriction.
- **Mobile data tidak jalan**: SIM/APN/operator/band/modem; hotspot tidak akan jalan.
- **Hotspot tidak aktif**: WiFi AP/tethering service/ROM; test USB/BT.
- **Hotspot aktif no internet**: mobile data/APN/operator; WiFi station conflict; DHCP/NAT/netd; perangkat tujuan.
- **Bluetooth off**: Bluetooth hardware/service; pairing; battery; power; ROM.
- **WiFi + Bluetooth + FM + hotspot bersamaan mati**: hardware `SC2342A`, power, overheating, ROM, eMMC; restore stock + hardware check.
- **Unlock SIM Telkom** only removes SIM lock; not APN, operator data, band, hotspot permission, WiFi/BT hardware.
- **Frequency lock**: check supported bands vs Telkom local; source `LTE 850/2300`; don't assume custom ROM adds bands.

## WiFi checklist

1. **WiFi OFF/ON**, reboot, battery not extreme, not overheating, don't charge during test.
2. Check WiFi isn't disabled by custom ROM; restore stock matching F17A1H; wipe cache/dalvik; wipe data after backup.
3. Forget network; reconnect; simple password; correct SSID; 2.4GHz known network; not hidden/5GHz only; no MAC filter; no captive portal; no DHCP issue; try other network.
4. Reset **WiFi, mobile & Bluetooth** pada sumber Android/source; can lose saved settings but not system.
5. Check `WiFi + hotspot` conflict; disable WiFi when hotspot active.
6. If after custom ROM, restore stock + matching kernel + `persist`; community source says sometimes `persist` lines removal for stock WiFi fix — **link/source only, not executed**.
7. If after hard reset, check `NVRAM/EFS`, `persist`, `modem`, `eMMC`, `SC2342A`, `SC2342`, recovery. **Don't patch NVRAM blindly.**
8. If hardware suspect, disable WiFi/BT to avoid reboots per source; use mobile data; warranty/service; **opening phone + reseat antenna/BGA risky**; source community says cracked BGA solder joints under same module; **not a guaranteed fix**.

## Hotspot checklist

1. Mobile data works inside HP first.
2. Hotspot ON, **WiFi OFF**, no airplane, no overheating.
3. Reboot + hotspot off/on + reset WiFi/mobile/BT.
4. Simple SSID/password; test one device; forget old hotspot on target; correct password; no same SSID conflict.
5. APN correct; no operator hotspot block; no tethering plan restriction; no data cap.
6. Try **USB tethering** and **Bluetooth tethering** separately; stock source says all three types. USB needs compatible cable/device; BT pairing.
7. Custom ROM hotspot issue: restore stock matching; test **WiFi Tether for Root Users** root app only from safe source; not guaranteed; `hostapd`, `netd`, tethering service, SELinux, WiFi AP mode, kernel `wlan`.
8. **No band/NVRAM patch** unless matching + backup + source.
9. Pojok Cerita source `Cara Menjadikan HP Andromax Prime 4G LTE sebagai Perangkat Wifi Hotspot` says update OTA first then `Ekstra – Pembaruan Sistem`, etc; **link only** `https://www.pojokcerita.com/2018/07/cara-menjadikan-hp-andromax-prime-4g.html`.
10. HiPoin source says reboot, no airplane, correct settings; old software/hardware; suggests buy new for intensive use; **link only** `https://hipoin.com/artikel/andromax-prime-tidak-bisa-mengaktifkan-hotspot/`.

## Bluetooth checklist

1. Bluetooth OFF/ON; reboot; no overheating; battery; not airplane.
2. Pair anew; forget old pair; remove pair on other device; accept prompt; compatible device; no range interference; no too many paired devices.
3. Bluetooth tethering needs paired compatible device + mobile data; not same as WiFi hotspot.
4. Custom ROM BT broken: restore stock matching + matching kernel; `Bluetooth` service; `SC2342A`; hardware; firmware matching.
5. Generic Android Bluetooth fix source `https://support.google.com/android/answer/9769184`.
6. Community `WIPE DATA` + test IC + `RADIO OFF` videos; **not verified**; backup before wipe `https://www.youtube.com/watch?v=Kqmj7cKwJ20`, `https://www.youtube.com/watch?v=hnqplAddtBw`.
7. Source `wifi/bluetooth problem after install custom rom` says root + custom recovery + latest stock firmware; **not guaranteed** `https://xdaforums.com/t/wifi-bluetooth-problem-after-install-custom-rom.2451438/`.
8. Community says WiFi/BT/FM not always broken IC + dummy `https://www.facebook.com/groups/1585814974809508/posts/24331773959786953/`.
9. Hardware `Bluetooth not turning on` source says remove antenna + reseat; **not recommended first**; only with service skill + backup `https://xdaforums.com/t/bluetooth-not-turning-on-consistently.2596949/`.
10. XDA source `What to do if your Wifi/Bluetooth fails causing reboots` says disable WiFi/BT or warranty; **not guaranteed** `https://xdaforums.com/t/what-to-do-if-your-wifi-bluetooth-fails-causing-reboots.1800786/`.

## Mobile internet / APN / operator

- Check SIM, nano-SIM, no airplane, mobile data, roaming kalau perlu, signal, **LTE 850/2300**, operator, **APN**.
- Telkom SIM unlocked still needs correct APN + data + coverage; **not guaranteed hotspot permission**.
- Original Smartfren restriction + custom ROM + network unlock separate; source says network unlock via custom recovery; not same as band unlock.
- `LTE only`, no 5G; modern apps not issue for hotspot if data works but can be slow.
- VoLTE separate from data; no VoLTE guarantee after ROM.
- `WiFi no internet` on target can still mean APN/operator/NAT/captive portal; test phone itself + target.
- **Custom ROM source might include APN templates; not verified.**

## Advanced fix only with matching source

- Restore **stock ROM** + `kernel` + `baseband/modem` matching F17A1H.
- Wipe cache/dalvik; wipe data after backup.
- `persist` fix for WiFi source; **not execute here**.
- `SELinux` policy; `netd`; `hostapd`; `wpa_supplicant`; `wlan`; `WiFi AP`; `tethering service`; `USB tethering`.
- `WiFi Tether for Root Users`.
- `GooManager` + `TWRP` + custom recovery; not blind.
- `Andromax Prime Tools` `fix bootloop`; not WiFi guarantee.

## Commands read-only untuk diagnosa

Kalau ADB tersedia, jalankan kamu sendiri; **jangan upload output dengan IMEI/IMSI/password/SSID**:

```bash
adb devices
adb shell getprop ro.build.version.release
adb shell getprop ro.build.fingerprint
adb shell getprop ro.product.model
adb shell getprop ro.product.device
adb shell getprop gsm.version.baseband
adb shell getprop ro.baseband
adb shell getprop persist.sys.usb.config
adb shell dumpsys connectivity
adb shell dumpsys wifi
adb shell dumpsys bluetooth_manager
adb shell ip addr
adb shell ip route
adb shell logcat -d -v time | grep -Ei 'wlan|wifi|bluetooth|hostapd|tether|netd|ril|selinux|sc2342'
```

Cari `wlan`, `hostapd`, `tether`, `netd`, `Bluetooth`, `RIL`, `modem`, `SELinux`, `permission`, `SC2342`, `power`, `hal`. Read-only first; **no NVRAM/EFS writes**.

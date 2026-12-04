# Cara Root + Recovery Andromax Prime

Kalau kamu **sudah root + ROG ROM**, langkah root mungkin tidak perlu diulang. Cek `su`, root manager, SELinux, dan backup. Jangan flash root/ROM baru kalau tujuannya hanya memperbaiki WiFi/Bluetooth tanpa backup + diagnosis.

## Stock root reality

- Stok **Mocordroid Android 4.4.4**.
- Legacy wiki menyebut rootability via **critical flaw in Firmware Over-The-Air (FOTA) update system**; from there can **sideload APK**, **install custom recovery**, **network unlock**, **custom ROM**. It doesn't mean modern tools guarantee root.
- **FOTA** update system exists stock; `Extra / Pembaruan Sistem` or `Ekstra / Pembaruan Sistem` may show `Andromax F17A1H V3.2`/`V5.1` etc; check actual screen.
- **No APK install stock caveat**: source says limited stock apps/no stock APK bypass; root/custom recovery path can enable sideload; no modern app guarantee.

## Jalur root yang ditemukan

**Tidak ada prosedur eksak yang saya rehost.** Ini daftar sumber + ringkasan aman; ikuti tutorial source matching model.

### Jalur A — custom recovery + root package matching

1. Backup semua.
2. Install matching **custom recovery** (`TWRP`, `MIUI recovery mod`, custom recovery, FOTA) dari source matching `F17A1H`.
3. Flash root package matching (`SuperSU`, `Magisk`, rooted ROM, `res.zip`, `update.zip`, root built into custom ROM, etc) **only if source says matching**.
4. Reboot, verify `su`, test apps, test WiFi/BT/hotspot/sleep.
5. Keep stock backup for restore.

### Jalur B — `Andromax Prime Tools`

Search result found **`Andromax Prime Tools`** (`v2.1`, `v2.2`) described as **all-in-one** for **root**, **MIUI recovery**, **custom ROM**, **ROG**, **Play Store**, **fix bootloop**, **install driver**, **ADB**, **network unlock**, `res.zip`, `update.zip`, etc. **Not verified safe; not rehosted.** If using, prefer original source + no `softwarecrackguru` random copies; backup first; read scripts; no blind `dd`.

Sources:

- `https://www.youtube.com/watch?v=6eNSL6Kj80s`
- `https://martview-forum.com/threads/andromax-prime-tools-v2-2-after-sales-tool-free-released.87435/latest`
- `https://www.youtube.com/watch?v=gTDUPdNSIz4`
- `https://xdaforums.com/t/roms-and-rooting-for-the-prime.1642718/`
- `https://newyork.odkblog.com/new/how-to-unlock-andromax-prime-all-types-root`

### Jalur C — OTA injector `ota_f17a1h_injector`

**GitHub `thefirefox12537/ota_f17a1h_injector`**. Described for **Haier F17A1H / Andromax Prime** offline OTA update + root injection via **ADB**. **Not rehosted**. Source says script works if extension zip etc; **read source + backup first**.

- `https://github.com/thefirefox12537/ota_f17a1h_injector`
- `https://github.com/thefirefox12537/ota_f17a1h_injector/blob/main/README.md`

### Jalur D — root tutorial V5.4 `res.zip/update.zip`

Search result found **Tutorial Root Andromax Prime V5.4** using `res.zip` + `update.zip` + USB debugging. **Link only**; no exact steps copied; verify version matching + source.

- `https://id.scribd.com/document/417610701/Tutorial`

### Jalur E — already rooted custom ROM

ROG/rooted custom ROM may have root built in. Don't re-root blindly; `Magisk`, `SuperSU`, `KingRoot`, `Framaroot`, `GooManager` names are not guarantee. Check `su`, SELinux, apps. Hotspot issue can still persist.

## Root tools known from search

- **Magisk**: no verified modern support guaranteed on Android 4.4.4 Spreadtrum; old `Magisk` version may be needed if source says; don't flash random.
- **SuperSU**.
- **KingRoot**.
- **Framaroot**.
- **GooManager**: source mentions install custom recovery/open script recovery/TWRP.
- **Andromax Prime Tools**.
- **`ota_f17a1h_injector`**.
- **Custom rooted ROM**.
- **`TWRP`** + root package.
- **`MIUI recovery mod`** + root package.
- **FOTA + ADB injection**.

**No random `adb root` stock claim.** `adb root` restarts `adbd` as root on `userdebug` builds only if build allows; stock `user` Android 4.4.4 not guaranteed. It is not full `su` root for apps.

## Network unlock vs root vs band

- **Network unlock** removes operator SIM restriction; original phone exclusive Smartfren + carrier restrictions; source says possible from custom recovery; **not guaranteed**.
- **SIM unlock** kamu sebut unlocked Sim Telkom = kartu/operator; still need **APN**, **Telkom band coverage**, **LTE 850/2300**, **operator allows data**, **modem working**, **hotspot allowed**.
- **Band unlock/frequency lock** tidak disebut aman; hardware supports source `LTE 850/2300`; don't patch `NVRAM` to add nonexistent RF.
- **Root** tidak menambah RF; **custom ROM** tidak memperbaiki baseband hardware; **operator** bisa tetap blokir tethering.

## Checklist sebelum root/flash

- [ ] Full backup + recovery tested.
- [ ] IMEI/NVRAM/EFS/`persist` saved securely; not uploaded.
- [ ] Stock ROM + original `boot`/`recovery`/`system`/`modem`/`NVRAM`.
- [ ] Model `F17A1H` + board + baseband + recovery + partitions match.
- [ ] Battery >50%, stable power, not charging during risky flash unless source says, no `Sleep/drain` unknown.
- [ ] USB debugging + driver + `adb devices`.
- [ ] No secrets in logs.
- [ ] WiFi/BT/hotspot/SMS/data test after.

## Sumber recovery generic

- XDA `TWRP + Root` `https://xdaforums.com/t/twrp-root.4328611/`
- XDA `hotspot not working after flashing custom rom` `https://xdaforums.com/t/hotspot-not-working-after-flashing-custom-rom.2236430/`
- XDA `fix WiFi after coming back from custom roms to stock` `https://xdaforums.com/t/guide-how-to-fix-wifi-after-come-back-from-custom-roms-to-stock-rom.3779040/`

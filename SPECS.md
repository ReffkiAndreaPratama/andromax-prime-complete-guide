# Spesifikasi Andromax Prime / Haier F17A1H

Sumber utama disarankan: **Legacy Portable Computing Wiki — Smartfren Andromax Prime**, `https://lpcwiki.miraheze.org/wiki/Smartfren_Andromax_Prime`, halaman permalink `oldid=70643`, konten **CC BY-SA 4.0**. Spesifikasi juga bisa berbeda antar unit; **cek perangkat aktual + recovery + baseband kamu**.

## Identitas

- Brand/manufacturer: **Smartfren / Haier**
- Model: **Andromax Prime**
- Model alternatif: **F17A1H**, **Smartfren F17A1H**
- Rilis: **2017**, Indonesia, original exclusive **Smartfren**
- Jenis: Android candybar / feature phone basic Android
- Board/platform: **Spreadtrum**
- Chipset: **Spreadtrum SC9820A**
- CPU: **1.25 GHz ARM Cortex-A7 dual-core**
- GPU/Media DSP: **Mali-400 MP**
- SW platform: **Mocordroid**, based on **Android 4.4.4 KitKat**
- Original apps: WhatsApp, Facebook shortcut, Opera Mini, YouTube shortcut, MySmartfren, Smart Pulsa, Smart Music, Smart Tone, Smart Clip, Music Player, Video Player, FM Radio, games, calculator, call blacklist, notes, voice recorder, SOS message, backup/restore, memory cleaner
- Additional apps stock: limited; no stock APK limitation can be assumed bypassed without root/custom recovery route; modern app compatibility not guaranteed
- **No touchscreen** pada sumber utama; input **12-key keypad + soft keys**, **T9 EN/ID**, **no side keys**, **no volume keys** pada sumber utama
- Price historical: not relevant for restoration; don't use outdated price for decisions

## Display

- **240 × 320 TFT**
- **2.4 inch**
- **32-bit color depth**
- No touchscreen pada sumber utama

## Memory / storage

- **RAM:** **512 MB LPDDR2**
- **Internal flash:** **4 GB eMMC 4.5**
- eMMC examples pada sumber utama: SK Hynix `H9TP32A4GDDC`, Kingston `04EMCP04-NL2DM627`
- **microSDHC** slot
- microSD max stock source: **up to 32 GB**
- Some unofficial sources report 64 GB; **not guaranteed**
- USB mass storage requires microSD pada sumber utama
- Connector data: **microUSB**
- PC link: **USB Mass Storage**, **MTP**, **PTP**

## Connectivity

- **4G LTE + VoLTE**
- **LTE only** pada sumber utama
- **LTE bands:** **850 / 2300** pada sumber utama; **check actual network + area + ROM/baseband**
- **Original network restriction:** original exclusive Smartfren; carrier restrictions; **network unlock** can exist via custom recovery/custom ROM/FOTA route but **not guaranteed**
- **SIM size:** **Nano-SIM**
- **Single SIM** pada sumber utama
- **WiFi:** yes; **no separate WiFi power issue guarantee**
- **WiFi tethering:** up to **3 devices** pada sumber utama; **custom ROM/hardware/operator can break it**
- **Bluetooth:** **3.0**
- **Bluetooth tethering:** yes pada sumber utama
- **USB tethering:** yes pada sumber utama
- **IrDA:** no
- **FM radio:** yes
- **GPS location:** not explicitly verified in source used; check device

## Camera / audio

- Rear camera **2.0 MP**
- Front camera **0.3 MP / VGA**
- Video recording: **144p QCIF**, **240p QVGA**, **480p SD**, **720p HD** pada sumber utama
- Image formats: BMP, GIF, JPEG, PNG
- Audio: AAC, AMR, MID, XMF, MXMF, MP3, M4A, OGG, WAV
- Video: 3GP, MP4, MKV
- Speaker: ear speaker + loudspeaker
- 3.5 mm headphone jack
- SONiVOX Common with Reverb synthesizer pada sumber utama

## Messaging

- SMS, EMS, MMS, IM, email
- Original WhatsApp preloaded pada sumber utama; modern WhatsApp needs checking on old Android/custom ROM

## Battery / charging

- Battery **2000 mAh Li-ion 3.7 V**
- Battery model **Haier H15449** pada sumber utama
- Charger **5.0 V / 1000 mA (1A) microUSB**; any reputable **1A microUSB** charger pada sumber utama
- Dimensions: 127 x 53.2 x 14.25 mm pada sumber tambahan
- Weight: check unit; don't invent

## Known issues pada sumber utama

- Stock lacks **volume keys**, limited apps, limited hotspot, Smartfren restrictions.
- **WiFi + Bluetooth + FM** can stop after extended use.
- Community/source notes **Spreadtrum SC2342A overheating** during WiFi/tethering, worsened while charging; source says WiFi/BT inside same module; **not all units have same root cause**.
- **eMMC degradation**, especially Hynix flash; random app/process crashes, weird issues, bootloop after hard reset.
- Custom ROM can cause **sleep mode battery drain**.
- Hardware issue can persist after stock restore; don't assume root/ROM fault.

## Partisi / storage untuk backup

Sumber resmi Android berbeda per build; **jangan asumsi partisi sama**. Backup minimal:

- `IMEI`, `IMSI`, `serial`, `Android ID`, `network lock`, `SIM lock` notes kalau relevan (simpan aman, jangan publish);
- `NVRAM`, `nvdata`, `nvram`, `EFS`, `persist`, `fsg`, `modem`, `baseband`, `boot`, `bootloader`, `recovery`, `system`, `vendor`, `userdata`, `cache`, `misc`, `data`, `metadata`, `keystore`, `tee`, `cust`, `protect`, `protect_s`, `protect_f`, `secro`, `sec_storage`, `fota`, `logo`, `param`, `proinfo`, `priv`;
- original **stock ROM** + `MD5/SHA256`;
- microSD contents.

**Jangan restore NVRAM/EFS/IMEI dari unit lain.** Jangan upload secret/IMEI ke GitHub.

# Andromax Prime Complete Guide

Panduan lengkap untuk **Smartfren Andromax Prime / Haier F17A1H**, termasuk spesifikasi, apa saja yang bisa dilakuin, **ROM**, **root/recovery**, perbaikan **WiFi/Bluetooth/hotspot**, backup/restore, modifikasi aman, dan sumber eksternal.

Model ini juga disebut **Smartfren F17A1H**. Board/chipset disebut **Spreadtrum SC9820A** pada sumber Legacy Portable Computing Wiki. Stok sistemnya **Mocordroid** berbasis **Android 4.4.4 KitKat**. Kalau kamu sudah memakai **custom ROM ROG**, hasil kompatibilitas bisa berbeda.

## Isi repo

- [SPECS.md](SPECS.md) — spesifikasi lengkap
- [WHAT-CAN-DO.md](WHAT-CAN-DO.md) — semua opsi pemakaian + modifikasi
- [ROM-OPTIONS.md](ROM-OPTIONS.md) — stock ROM, custom ROM, recovery, “roomnya apa aja”
- [ROOT-RECOVERY.md](ROOT-RECOVERY.md) — cara root + recovery + checklist
- [WIFI-BLUETOOTH-FIX.md](WIFI-BLUETOOTH-FIX.md) — WiFi, Bluetooth, hotspot, internet, fix
- [BACKUP-RESTORE.md](BACKUP-RESTORE.md) — backup IMEI/NVRAM/EFS/system/userdata/ROM/kartu
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — bootloop, WiFi/BT, sleep drain, hardware, commands read-only
- [TOOLS.md](TOOLS.md) — tool yang relevan
- [SOURCES.md](SOURCES.md) — link sumber; tidak rehost ROM/firmware/tool/tutorial orang lain
- [LEGAL-SAFETY.md](LEGAL-SAFETY.md) — risiko, lisensi, hak pakai, hardware

## Kesimpulan singkat

Andromax Prime bisa dipakai sebagai:

- ponsel sekunder 4G/LTE + VoLTE kalau operator/band cocok;
- ponsel basic WhatsApp/chatting kalau APN & internet benar;
- hotspot WiFi/Bluetooth/USB sampai 3 perangkat **kalau fitur tidak rusak**;
- offline device: musik, radio FM, MP3, kamera, catatan, kontak, kalender, baca, game ringan;
- perangkat Android lama untuk testing app lama;
- perangkat root/custom ROM/emulator/offline gaming ringan;
- **bukan** smartphone modern, **bukan** PC pengganti, **bukan** router internet stabil secara garansi, **bukan** server stabil.

## Jika hotspot tidak bisa

Karena kamu sudah root + custom ROM ROG, paling aman:

1. pastikan **mobile data di dalam HP jalan**;
2. cek **APN/operator**;
3. **WiFi OFF saat hotspot aktif**;
4. reboot + hotspot off/on + reset WiFi/mobile/BT;
5. test **USB tethering** atau **Bluetooth tethering**;
6. restore **ROM stock matching F17A1H + kernel matching**;
7. coba root tether app hanya kalau sumbernya aman;
8. kalau WiFi/BT/hardware rusak atau `SC2342A` overheating, perbaiki/servis hardware; root/ROM tidak bisa memperbaiki hardware.

**Unlock SIM + custom ROM + root tidak menambah band RF, tidak membuka operator restrictions, dan tidak memperbaiki WiFi IC.** Jangan main `NVRAM`, `EFS`, `IMEI`, `modem`, `baseband`, atau band locking tanpa backup + panduan matching.

## Tidak rehost konten pihak ketiga

Repo ini menulis panduan sendiri + **link ke sumber yang sudah ada**. Tidak mengunduh atau menyalin ROM, firmware, recovery, root tool, script flashing, APK, atau tutorial hak pakai orang lain. Kalau sumber luar melanggar aturan, gunakan **link** ke source aslinya dan periksa lisensinya; jangan rehost.

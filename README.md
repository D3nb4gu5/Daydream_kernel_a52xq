# Daydream Kernel — Galaxy A52 5G (`a52xq` / SM7225)

Custom kernel berbasis Linux `4.19` non-GKI untuk Samsung Galaxy A52 5G (`a52xq`),
dikompilasi otomatis lewat GitHub Actions memakai Clang + GNU `ld` (Binutils `2.36.1`).

> **Catatan versi:** Label `uname -r` menampilkan `4.19.212-Daydream+` (`SUBLEVEL = 212`),
> sedangkan basis kode kernel aslinya tetap Linux `4.19.152`.

## Fitur & Perbaikan Utama
- Dukungan **EROFS** lengkap (`CONFIG_EROFS_FS*`) untuk ROM modern
- *Backport* inti Android 17 (`0048` SELinux & `0049` `sdFAT 2.8.1`)
- `CONFIG_SND_SOC_TAS2562=y` dan perbaikan `audio_jack_state_show` (mencegah `panic("sound card is not registered")`)
- **KernelSU-Next** *built-in* (`branch legacy`) dengan kompatibilitas `app_profile` versi `3` untuk Manager `v3.2.0` (`33129`)
- Dikemas langsung memakai template AnyKernel3 khusus `a52xq` (format `Image` mentah)

## Cara Pasang
1. Cadangkan `boot.img` atau ZIP kernel lama yang terbukti jalan di penyimpanan aman (disarankan microSD eksternal).
2. Unduh file `kernel-a52xq-build*-*.zip` terbaru dari halaman **Releases** (tag `Kernel_A52xq`).
3. *Flash* langsung lewat TWRP tanpa perlu *wipe*, lalu *reboot*.
4. Pasang APK **KernelSU-Next Manager `v3.2.0` (`33129`)**.

## Kredit & Referensi Sumber
- **Basis *source* kernel `a52xq` & Touchgrass Kernel:** `micr0softstore:OneUI8-dev` dan *source* `A52xq_KSU`
- **Referensi *patch* inti Linux `4.19` (`a52q` / SM7125):** paket *source changes* One UI 9.0 Galaxy A52 4G oleh `ocanan` di XDA Forums (`0048` SELinux & `0049` `sdFAT 2.8.1`)
- **Root *built-in*:** [KernelSU-Next](https://github.com) (*branch* `legacy`)
- **Pembungkus *flashable* ZIP:** AnyKernel3 (dengan template skrip dan `tools/` bawaan Touchgrass `a52xq`)

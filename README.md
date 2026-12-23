# Daydream Kernel — Galaxy A52 5G (`a52xq` / SM7225)

Custom kernel berbasis Linux `4.19` non-GKI untuk Samsung Galaxy A52 5G (`a52xq`),
dikompilasi otomatis lewat GitHub Actions memakai Clang + GNU `ld` (Binutils `2.36.1`).

## Fitur & Perbaikan Utama
- Dukungan **EROFS** lengkap (`CONFIG_EROFS_FS*`) untuk ROM modern
- *Backport* inti Android 17 (`0048` SELinux & `0049` `sdFAT 2.8.1`)
- `CONFIG_SND_SOC_TAS2562=y` dan perbaikan `audio_jack_state_show` (mencegah `panic("sound card is not registered")`)
- **KernelSU-Next** *built-in* (`branch legacy`) dengan kompatibilitas `app_profile` versi `3` untuk Manager `v3.2.0` (`33129`)


- **Basis *source* kernel `a52xq` & Touchgrass Kernel:** `micr0softstore:OneUI8-dev` dan *source* `A52xq_KSU`

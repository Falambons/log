# NFSU2 Android Diagnostic Report

**Tanggal:** 28 November 2026

**Versi aplikasi:** 1.0.7

**Perangkat:** Xiaomi 23021RAA2Y

**Android:** 14 (API 34)

**SoC / GPU:** Qualcomm SM6225 / Adreno

**Arsitektur:** `arm64-v8a`, `armeabi-v7a`, `armeabi`

**Graphics API:** Vulkan

## Ringkasan

Aplikasi dapat membuka launcher, tetapi proses game mengalami crash berulang pada native bridge. Sinyal paling penting adalah `UnsatisfiedLinkError` untuk method native resolusi dan beberapa pustaka `.so` yang tidak ditemukan atau tidak dicakup oleh APK.

## Daftar Prioritas Fix

### P1 - Harus segera diperbaiki

1. **Tambahkan implementasi native untuk resolusi game**
   - Error: `No implementation found for void com.nfsu2.androidevolved.GameActivity.nativeResolution(int, int)`
   - Lokasi pemanggilan: `GameActivity.java:282` dari `onCreate` di baris `550`
   - Dampak: proses `io.mininxd.nfsu2:game` crash saat startup
   - Perbaikan: sesuaikan nama/JNI signature, registrasi native method, dan pemuatan library pembungkus

2. **Perbaiki packaging native library**
   - Pastikan library berikut tersedia untuk ABI `arm64-v8a` dalam `lib/arm64-v8a`:
     - `libnfsu2_android.so`
     - `libgame_core.so`
     - `libgraphics_cache.so`
     - `libnfsu2_roam.so`
     - `libroam_rs.so`
     - `libperf_cores.so`
   - Gunakan `aapt2 dump badging` atau inspeksi APK untuk memastikan nama dan path library benar
   - Bukti log: beberapa library dilaporkan gagal `dlopen`

3. **Perbaiki `nativeSyncSettings`**
   - Error: `No implementation found for int io.mininxd.nfsu2.GameOptions.nativeSyncSettings(String, String)`
   - Dampak: sinkronisasi `NFSU2ExtraOptionsSettings.ini` berjalan tetapi native bagian belum terhubung
   - Perbaikan: implementasikan JNI entry point atau gunakan fallback Java dengan penanganan error yang jelas

4. **Perbaiki native bridge Roam**
   - `RoamNativeBridge.nativeSetGameDataDir(String)` tidak menemukan implementasi
   - `libnfsu2_roam.so` tidak dimuat
   - Dampak: penyimpanan atau konfigurasi direktori data game dapat gagal pada beberapa jalur

### P2 - Penting untuk stabilitas

1. **Jangan memanggil method native sebelum library berhasil dimuat**
   - Tambahkan validasi library dan Java fallback
   - Jangan teruskan startup jika fungsi inti resolusi tidak tersedia
   - Tampilkan pesan error yang dapat ditindaklanjuti, bukan hanya error native

2. **Pastikan SELinux/JNI executable policy kompatibel**
   - Log menyebut `avc: denied { execstack }`
   - Hapus executable stack pada library native; build native library sebagai `non-executable-stack`
   - Tes dengan ABI dan Android 14 yang sesuai

3. **Perbaiki akses penyimpanan eksternal**
   - Log menampilkan gagal memastikan folder `/storage/<volume>/Android/data/io.mininxd.nfsu2/files`
   - Gunakan Storage Access Framework atau API scoped storage yang sesuai
   - Tambahkan pemeriksaan izin dan fallback ke direktori aplikasi yang tersedia

4. **Hindari refleksi hidden API**
   - `preferredMinDisplayRefreshRate` ditolak oleh hidden API
   - Ganti penggunaan hidden field dengan API publik untuk refresh rate
   - Sumber: Android framework, bukan penyebab crash utama

### P3 - Peningkatan performa dan monitoring

1. **Kurangi work pada main thread saat startup**
   - Beberapa frame terlewat dan `LauncherActivity.onResume` sempat lambat
   - Pindahkan pekerjaan I/O dan inisialisasi berat ke worker/background thread

2. **Tambahkan startup self-check native library**
   - Catat library yang berhasil/gagal dimuat
   - Validasi ekspektasi ABI dan method native
   - Singkirkan panggilan library opsional saat belum tersedia

3. **Pertahankan pencatatan regional/region auto-detect**
   - `GLOBALTEXTURESROW.BIN` tidak ditemukan dan aplikasi menggunakan nilai default `-1`
   - Jika region dapat memengaruhi aset, pastikan file regional tersedia atau beri fallback yang terdokumentasi

## Kondisi yang Terlihat Sehat

- Launcher dapat dibuka dan jaringan polling `/players` berhasil
- Server API mengembalikan data player pada sesi terbaru
- Native library utama `libnfsu2_android.so` berhasil dimuat
- Grafik OpenGL/Vulkan memulai proses renderer pada perangkat target

## Catatan Bukan Penyebab Utama

- Warning MIUI, AppDarkMode, dan `initFreeFormResolutionArgs` umumnya merupakan log vendor
- `Unknown dataspace`, swap behavior, dan `Skipped frames` perlu dites, tetapi belum terbukti sebagai penyebab crash native
- `Failed to mkdir /data/miuilog/...` berasal dari sistem MIUI dan bukan milik aplikasi
- Vendor properties yang ditolak karena SELinux tidak otomatis mengindikasikan bug aplikasi

## Hasil Pengujian yang Disarankan

1. Rebuild APK dan verifikasi semua file `.so` ada untuk ABI yang didukung
2. Jalankan game pertama kali pada Xiaomi Android 14 dan ambil logcat dengan filter:
   ```bash
   adb logcat | grep -E "nfsu2|AndroidRuntime|UnsatisfiedLinkError|dlopen failed"
   ```
3. Pastikan game tidak crash pada `onCreate(GameActivity.java:550)`
4. Validasi resolusi, sinkronisasi extra options, penyimpanan game, dan Roam secara terpisah
5. Ulangi tes setelah crash-recovery, restart aplikasi, dan perubahan orientasi layar

## File Diagnostik

- [report.txt](report.txt) - ringkasan perangkat dan konfigurasi
- [crashes.txt](crashes.txt) - riwayat crash Android
- [logcat.txt](logcat.txt) - log runtime dan stack trace utama
- [game_log.txt](game_log.txt) - log lifecycle game
- [network_log.txt](network_log.txt) - status polling dan koneksi server

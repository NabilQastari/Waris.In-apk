# 📱 Panduan Pengujian & Instalasi Aplikasi BagiHarta

Dokumen ini berisi panduan bagi para penguji (*tester*) untuk mengunduh dan menginstal file APK aplikasi **BagiHarta** yang dirilis di GitHub.

---

## 📦 File APK yang Tersedia

Saat Anda mengunduh dari rilis GitHub atau folder pengujian ini, Anda akan melihat 3 varian file APK:

| Nama File APK | Ukuran | Diperuntukkan Untuk Perangkat | Rekomendasi |
| :--- | :--- | :--- | :---: |
| **`app-arm64-v8a-release.apk`** | **~18.5 MB** | HP Android modern 64-bit (Samsung, Xiaomi, OPPO, Vivo, Realme, POCO, Infinix, dll. keluaran 2017 ke atas) | ⭐ **Sangat Direkomendasikan** |
| **`app-armeabi-v7a-release.apk`** | **~16.2 MB** | HP Android tipe lama (32-bit) | 🟢 Untuk HP Lama |
| **`app-x86_64-release.apk`** | **~19.8 MB** | Emulator Android di PC/Laptop (Android Studio, LDPlayer, Nox, dll.) | 💻 Untuk Emulator PC |

> [!TIP]
> Jika Anda bingung memilih, **unduh file `app-arm64-v8a-release.apk`** karena 90%+ smartphone Android saat ini menggunakan arsitektur ARM 64-bit.

---

## 🛠️ Langkah-Langkah Cara Instalasi di HP Android

1. **Unduh File APK**
   - Masuk ke halaman **Releases** di repositori GitHub ini (atau unduh langsung dari folder ini).
   - Unduh file `app-arm64-v8a-release.apk`.

2. **Buka File APK**
   - Setelah selesai mengunduh, buka aplikasi **File Manager** atau ketuk notifikasi unduhan di HP Anda.

3. **Izinkan Instalasi dari Sumber Tidak Dikenal (*Unknown Sources*)**
   - Jika muncul peringatan keamanan seperti *"Diizinkan menginstal aplikasi tidak dikenal dari sumber ini?"*, masuk ke **Pengaturan (Settings)** dan aktifkan opsi **Izinkan dari sumber ini (Allow from this source)**.

4. **Proses Instalasi**
   - Ketuk tombol **Install / Pasang**.
   - Tunggu hingga proses instalasi selesai.

5. **Buka Aplikasi**
   - Ketuk **Open / Buka** untuk menjalankan aplikasi **BagiHarta**.

---

## ⚠️ Catatan Penting & Solusi Kendala (Troubleshooting)

> [!WARNING]
> **Penting Sebelum Menginstal Versi Baru:**
> Jika di HP Anda sudah terpasang aplikasi **BagiHarta** versi lama (versi debug/fase pengembangan), **harap HAPUS (UNINSTALL) terlebih dahulu** aplikasi versi lama tersebut sebelum memasang APK *release* ini agar tidak terjadi bentrok tanda tangan digital (*signature conflict*).

> [!NOTE]
> **Muncul Peringatan Google Play Protect / "Blocked by Play Protect"?**
> Peringatan ini wajar muncul pada file APK yang didistribusikan secara mandiri di luar Google Play Store.
> - Klik **"Detail Selengkapnya" (More Details)**.
> - Pilih **"Tetap Install" (Install Anyway)**.

---

## 🐞 Pelaporan Bug / Feedback

Jika Anda menemukan bug, error, atau memiliki saran saat melakukan pengujian:
1. Buat **Issue Baru** pada tab [GitHub Issues](../../issues) repositori ini.
2. Lampirkan tangkapan layar (*screenshot*) dan deskripsi singkat kendala yang dialami.

Terima kasih atas partisipasi Anda dalam menguji aplikasi **BagiHarta**! 🎉

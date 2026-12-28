# Praktikum 05 Pemrograman Mobile — WargaHub P05

Aplikasi pengelolaan laporan warga secara lokal (**CRUD**) pada perangkat Android menggunakan **Kotlin**, **Room/SQLite**, **Repository**, **ViewModel + StateFlow**, dan **SharedPreferences** untuk preferensi urutan daftar.

## Identitas

| Atribut | Keterangan |
| :--- | :--- |
| Nama | Zakiah Khairani |
| NIM | 240104040161 |
| Kelas | TI 24 B |
| Mata Kuliah | Praktikum Pemrograman Mobile (PTI23043 1 SKS) |
| Dosen Pengampu | Muhayat, M.IT |
| Proyek / Package | `WargaHubP05` (`id.antasari.p05.wargahub`) |
| Lingkungan Uji | Android Studio Rabbit 2 (2026.2.2 Patch 1), JDK 17, Gradle Wrapper 8.13, AGP 8.13.1, Kotlin 2.2.21, KSP 2.3.12, Room `androidx.room3` 3.0.3 |
| Perangkat Uji | Emulator Pixel 8 (`emulator-5554`), Android 14.0 (API 34), `compileSdk/targetSdk/minSdk`: `36/36/26` |

## Ringkasan Fitur & Batasan

- **CRUD Laporan Lokal:** Tambah, baca, ubah, dan hapus laporan pada tabel `laporan` (`id`, `judul`, `kategori`, `deskripsi`).
- **Validasi & Normalisasi:** Dilakukan di `LaporanRepository` (trim spasi tepi, judul minimal 5 karakter, kategori wajib dipilih selain placeholder, deskripsi minimal 20 karakter).
- **Preferensi Urutan:** Key `urut_terbaru` (boolean) disimpan di `SharedPreferences` melalui `PengaturanPreferences` (commit di `Dispatchers.IO`).
- **Penyimpanan Lokal Saja:** Database dimulai kosong, belum terhubung ke server/API kelurahan, dan tidak memiliki fitur login.
- **Konvensi ID:** `id == 0L` untuk mode tambah (auto-generate); `id > 0L` untuk mode ubah/hapus.

## Alur Data

```text
Daftar (MainActivity)
  -> Form Tambah/Ubah (FormActivity)
  -> Validasi & Normalisasi (LaporanRepository)
  -> DAO (LaporanDao)
  -> Room / SQLite (WargaHubDatabase)
  -> StateFlow (MainViewModel / FormViewModel)
  -> Render UI
```

## Struktur Proyek (Ringkas)

```text
P05_240104040161_Zakiah_Khairani/
├── WargaHubP05/
│   ├── app/
│   │   ├── schemas/id.antasari.p05.wargahub.data.WargaHubDatabase/1.json
│   │   └── src/main/
│   │       ├── java/id/antasari/p05/wargahub/
│   │       │   ├── adapter/LaporanAdapter.kt
│   │       │   ├── data/ (LaporanDao, LaporanEntity, LaporanRepository, PengaturanPreferences, WargaHubDatabase)
│   │       │   ├── ui/ (ViewModel & Factory)
│   │       │   ├── FormActivity.kt
│   │       │   ├── MainActivity.kt
│   │       │   └── WargaHubApp.kt
│   │       └── res/ (layout, values, themes, colors, strings)
│   ├── build.gradle.kts
│   ├── gradlew / gradlew.bat
│   └── gradle/wrapper/
├── docs/
├── screenshots/
└── README.md
```

## Cara Membuka, Build, dan Menjalankan

1. Buka folder `WargaHubP05` di **Android Studio** dan tunggu **Gradle Sync** selesai.
2. Jalankan emulator **Pixel 8 (API 34)** atau perangkat Android dengan `minSdk >= 26`.
3. Build APK debug via terminal proyek (opsional, juga mengekspor skema Room):
   ```bash
   .\gradlew.bat assembleDebug
   ```
4. Jalankan aplikasi melalui tombol **Run** di Android Studio.

## Ringkasan Hasil Pengujian & Catatan

- Rangkaian skenario **T01–T19** dan **T21** lulus pada emulator Pixel 8 (API 34), termasuk persistensi CRUD dan preferensi urutan setelah **Force stop** (bukan *Clear storage*) serta operasi dalam **Airplane mode**.
- **T20 (Database Inspector):** Belum teruji karena keterbatasan panel *App Inspection* (`No Process Selected` / loading); verifikasi jumlah dan ID dilakukan melalui UI dan ekspor skema `1.json`.
- **Catatan Aksesibilitas & Layout:** Fokus TalkBack (T19) dan tampilan landscape/font besar (T16) teramati; ucapan TalkBack dan pencapaian tombol di bawah keyboard belum terdokumentasi pada screenshot.
- **Perbaikan Build:** File tema `styles.xml` yang sempat berada di `res/layout` dipindahkan ke `res/values` sehingga `assembleDebug` berhasil.

## Refleksi Singkat

- **SharedPreferences vs Room:** `SharedPreferences` cocok untuk satu boolean kecil (`urut_terbaru`), sedangkan Room menangani data relasional/daftar yang memerlukan query dan identitas primary key (`id`) terpisah dari posisi baris di `RecyclerView`.
- **Rotasi vs Force stop:** Rotasi membuat ulang `Activity` dengan proses tetap hidup, sedangkan *Force stop* mematikan proses sehingga membuktikan persistensi di disk.
- **Migrasi Skema:** Perubahan struktur tabel di masa depan perlu menaikkan versi database dan menyediakan migrasi teruji dengan acuan ekspor skema di `app/schemas/`, bukan *destructive migration*.
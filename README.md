# MyNotesAppContentProvider

Demo ContentProvider di Android (Java): aplikasi catatan yang datanya bisa dipakai oleh aplikasi lain.

## Yang bisa dicoba

- Jalankan modul `app`, lalu tambah beberapa catatan.
- Jalankan modul `codelabsnotesapp`: aplikasi kedua ini membaca dan mengubah catatan yang sama.

## Isi proyek

- `app/`: aplikasi catatan yang menyimpan data di SQLite
- `app/.../provider/NoteProvider.java`: ContentProvider yang membuka data untuk aplikasi lain
- `codelabsnotesapp/`: aplikasi kedua yang mengakses data lewat ContentProvider

## Kebutuhan

- Android Studio 3.1 sampai Arctic Fox (2020.3.1), bisa diunduh dari [arsip Android Studio](https://developer.android.com/studio/archive)
- JDK 8
- Android SDK Platform 27
- Ponsel atau emulator Android 4.0.3 (API 15) ke atas

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/MyNotesAppContentProvider.git
   ```

2. Buka foldernya di Android Studio, lalu pilih JDK 8 di **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
3. Tunggu sinkronisasi Gradle selesai, pilih modul `app` dan emulator atau ponsel, lalu tekan **Run**. Ulangi untuk modul `codelabsnotesapp`.

Dari terminal, dengan JDK 8 dan perangkat yang sudah tersambung:

```bash
cd MyNotesAppContentProvider
./gradlew installDebug
```

Di Windows, pakai `gradlew.bat installDebug`.

## Catatan

- Pasang modul `app` lebih dulu, karena aplikasi kedua bergantung pada data dan izin dari sana.
- Proyek ini dibuat pada 2018 dengan Android Gradle Plugin 3.1.4. Android Studio yang lebih baru dari versi di atas meminta plugin itu diperbarui dulu, dan kodenya mungkin perlu disesuaikan.

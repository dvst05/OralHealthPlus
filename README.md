# OralHealth+

Aplikasi Android untuk **deteksi awal** kondisi gigi dan mulut dari foto, dilengkapi triase tingkat urgensi, chatbot kesehatan gigi, pencarian klinik terdekat, dan konten edukasi. Dibuat oleh Kelompok 4.

> [!IMPORTANT]
> OralHealth+ adalah prototipe tugas kuliah, **bukan alat diagnosis medis**. Hasil deteksi, tingkat urgensi, dan jawaban chatbot tidak menggantikan pemeriksaan dokter gigi.

## Fitur

### 1. Deteksi penyakit dan triase
- Foto diambil dari kamera atau galeri, lalu dianalisis di perangkat dengan model MobileNetV2 (LiteRT).
- Enam kelas: Calculus, Caries, Gingivitis, Hypodontia, Mouth Ulcer, dan Tooth Discoloration.
- Hasil dengan confidence di bawah 60% ditolak dan pengguna diminta mengulang foto.
- Hasil yang diterima disimpan ke riwayat, dengan pintasan ke edukasi, chatbot, klinik, dan dokter.

| Kondisi | Confidence 60% sampai < 80% | Confidence ≥ 80% |
| --- | --- | --- |
| Calculus | Kontrol Rutin | Kontrol Rutin |
| Caries | Kontrol Rutin | Segera ke Dokter |
| Gingivitis | Edukasi Mandiri | Kontrol Rutin |
| Mouth Ulcer | Edukasi Mandiri | Kontrol Rutin |
| Tooth Discoloration | Edukasi Mandiri | Edukasi Mandiri |
| Hypodontia | Kontrol Rutin | Kontrol Rutin |

Aturan triase ini disusun untuk prototipe dan perlu divalidasi dokter gigi sebelum dipakai di luar tugas.

### 2. Chatbot kontekstual, akun, dan riwayat
- Chatbot memakai Google Gemini API, dengan hasil deteksi terbaru (atau riwayat yang dipilih) sebagai konteks.
- Pertanyaan di luar topik gigi dan mulut ditolak oleh filter kata kunci.
- Peringatan muncul bila keluhan atau hasil deteksi terindikasi mendesak.
- Daftar dan masuk dengan akun lokal, atau Google Sign-In (opsional).
- Pengelolaan profil (nama, email, nomor WhatsApp, foto), ganti kata sandi, dan hapus akun.
- Riwayat pemeriksaan: catatan keluhan, hapus satu atau semua, dan konsultasikan ke chatbot.
- Mode tamu dibatasi 1 kali scan, 1 kali analisis, dan 3 pertanyaan chatbot.

### 3. Klinik dan dokter gigi
- Mencari klinik gigi dari data OpenStreetMap (Overpass API) dalam radius 5, 10, atau 15 km.
- Menampilkan peta (osmdroid), membuka rute di Google Maps, dan menghubungi nomor telepon bila tersedia.
- Klinik diurutkan dengan skor berbobot:

  ```
  skor        = 0,5 × skorJarak + 0,3 × (rating / 5) + 0,2 × statusBuka
  skorJarak   = maks(0, 1 − jarakKm / 5)
  ```

  Jarak dihitung dengan rumus Haversine.
- Daftar dokter gigi dengan tautan konsultasi WhatsApp.

### 4. Edukasi, ensiklopedia, dan onboarding
- Artikel (NewsAPI) dan video YouTube direkomendasikan sesuai hasil deteksi terakhir.
- Peringkat memakai *weighted zone scoring*: cocok di judul bernilai 3, di deskripsi 1, ditambah bonus kebaruan (+2 untuk ≤ 7 hari, +1 untuk ≤ 30 hari). Judul duplikat dibuang dan diambil 5 teratas.
- Ensiklopedia untuk keenam kelas penyakit.
- Onboarding beranimasi (Lottie) saat aplikasi pertama kali dibuka.

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Bahasa dan UI | Kotlin 2.2.10, Jetpack Compose (BOM 2026.02.01), Material 3 |
| Arsitektur | MVVM (Model-View-ViewModel) + Unidirectional Data Flow (StateFlow) |
| Penyimpanan lokal | Room 2.8.5, SharedPreferences |
| Machine learning | TensorFlow/Keras (pelatihan), LiteRT 1.4.2 (inferensi) |
| Jaringan | OkHttp 4.12.0, Gson |
| Peta dan lokasi | osmdroid 6.1.20, Google Play Services Location |
| Autentikasi Google | Credential Manager |
| Build | Android Gradle Plugin 9.4.1, Gradle 9.6.0 |

## Menjalankan proyek

### Prasyarat
- Android Studio yang mendukung Android Gradle Plugin 9.4.1.
- Android SDK 37.
- Perangkat atau emulator Android 7.0 (API 24) ke atas.
- Koneksi internet. Gradle memakai JDK 25 untuk daemon (lihat `gradle/gradle-daemon-jvm.properties`).

### Langkah

1. Clone repo.

   ```bash
   git clone https://github.com/dvst05/OralHealthPlus.git
   ```

2. Buka folder proyek di Android Studio.
3. Tambahkan kunci berikut ke `local.properties` di folder utama (file ini tidak ikut di-commit).

   ```properties
   GEMINI_API_KEY=isi_kunci_gemini
   NEWS_API_KEY=isi_kunci_newsapi
   GOOGLE_WEB_CLIENT_ID=isi_web_client_id
   ```

   | Kunci | Jika dikosongkan |
   | --- | --- |
   | `GEMINI_API_KEY` | Chatbot menampilkan pesan layanan belum tersedia |
   | `NEWS_API_KEY` | Artikel diambil dari data contoh di `assets/newsapi_sample.json` (bukan berita nyata) |
   | `GOOGLE_WEB_CLIENT_ID` | Google Sign-In tidak bisa dipakai, akun lokal tetap berfungsi |

4. Sync Gradle, lalu jalankan modul `app`.

Model `.tflite` sudah ada di `app/src/main/assets/`, jadi tidak perlu diunduh terpisah.

> [!WARNING]
> Kunci API dimasukkan ke aplikasi lewat `BuildConfig` dan bisa diekstrak dari APK. Jangan sebarkan APK yang berisi kunci pribadi secara publik.

### Build dan test lewat terminal

```bash
./gradlew assembleDebug        # APK: app/build/outputs/apk/debug/
./gradlew testDebugUnitTest    # unit test
```

Di Windows PowerShell, gunakan `.\gradlew.bat` sebagai pengganti `./gradlew`.

## Model

| Item | Keterangan |
| --- | --- |
| Dataset | [Oral Diseases (Kaggle)](https://www.kaggle.com/datasets/salmansajid05/oral-diseases), 12.320 gambar yang dipakai |
| Pembagian data | 90% latih (11.088), 10% validasi (1.232) |
| Arsitektur | MobileNetV2 (bobot ImageNet), dilatih dua fase: lapisan klasifikasi, lalu fine-tuning 30 lapisan terakhir |
| Input | 224 × 224 RGB, float32, piksel dibagi 255 |
| Output | Probabilitas 6 kelas, urutan sesuai `labels.txt` |
| Ukuran TFLite | 2,54 MB (kuantisasi *dynamic range*) |
| Akurasi validasi (Keras) | 88,64% (loss 0,2718) |

### Hasil per kelas (model Keras, data validasi)

| Kelas | Precision | Recall | F1 | Jumlah |
| --- | --- | --- | --- | --- |
| Calculus | 0,646 | 0,589 | 0,616 | 124 |
| Caries | 0,965 | 0,902 | 0,933 | 245 |
| Gingivitis | 0,759 | 0,861 | 0,807 | 245 |
| Hypodontia | 0,977 | 0,921 | 0,949 | 140 |
| Mouth Ulcer | 0,969 | 0,981 | 0,975 | 258 |
| Tooth Discoloration | 0,936 | 0,932 | 0,934 | 220 |

<img src="ml/colab/confusion_matrix.png" alt="Confusion matrix model pada data validasi" width="520">

### Pengaruh ambang confidence

| Ambang | Foto diterima | Akurasi pada yang diterima |
| --- | --- | --- |
| 0,50 | 97,5% | 89,8% |
| **0,60** (dipakai) | 91,5% | 92,4% |
| 0,70 | 85,8% | 94,0% |
| 0,80 | 78,1% | 95,9% |
| 0,90 | 69,0% | 97,5% |

Pelatihan ada di `ml/colab/oralhealth_baseline_colab.ipynb`. Skrip `ml/colab/ekspor_dan_verifikasi.py` dipakai untuk mengekspor ulang TFLite dan membandingkannya dengan model Keras pada seluruh data validasi.

## Keterbatasan

**Model**
- Angka di atas diukur pada model Keras. Pada uji 50 foto, TFLite menghasilkan kelas yang sama untuk 46 foto, dengan selisih probabilitas maksimum 0,2128.
- Tidak ada test set terpisah. Dataset memuat gambar hasil augmentasi yang dibagi secara acak, sehingga akurasi validasi bisa lebih tinggi dari kinerja nyata.
- Calculus sering tertukar dengan Gingivitis.
- Tidak ada kelas "gigi sehat" atau "bukan foto mulut". Gambar yang tidak relevan tetap bisa mendapat confidence tinggi (gambar acak pernah terdeteksi sebagai Calculus dengan 87–95%).

**Aplikasi**
- Akun disimpan hanya di perangkat. Kata sandi di-hash dengan SHA-256 dan salt.
- Verifikasi email masih simulasi: kode ditampilkan di layar, tidak dikirim lewat email.
- Riwayat deteksi belum dipisah per akun di satu perangkat.
- Pembatas frekuensi pesan dan pemblokiran pengguna chatbot sedang dinonaktifkan.
- Data dokter gigi dan nomor WhatsApp adalah data contoh (*dummy*).
- Jika OpenStreetMap tidak menyediakan rating atau jumlah ulasan, aplikasi mengisinya dengan angka buatan. Angka tersebut **bukan ulasan asli** dan ikut memengaruhi peringkat.
- Status buka klinik berupa perkiraan (Senin–Sabtu, 08.00–19.59), kecuali data peta menyebut 24/7 atau tutup.
- Klinik berjarak lebih dari 5 km mendapat skor jarak 0, termasuk pada radius 10 dan 15 km.

## Izin dan data

| Izin | Kegunaan |
| --- | --- |
| Internet | Chatbot, artikel, video, peta, dan pencarian klinik |
| Lokasi (presisi dan perkiraan) | Mencari klinik terdekat |

- Foto mulut dianalisis di perangkat dan tidak diunggah oleh aplikasi.
- Pesan chat beserta konteks hasil deteksi (termasuk catatan keluhan) dikirim ke Google Gemini API.
- Koordinat lokasi pengguna dikirim ke server Overpass untuk mencari klinik, termasuk server cadangan pihak ketiga bila server utama gagal.

## Struktur proyek

```
OralHealthPlus/
├── app/src/main/
│   ├── assets/                 # model .tflite, labels.txt, data ensiklopedia dan artikel contoh
│   └── java/com/kelompok4/oralhealthplus/
│       ├── data/               # Room, repository, model bersama, klien Gemini
│       ├── feature/
│       │   ├── auth/           # akun dan profil
│       │   ├── chatbot/        # chatbot Gemini
│       │   ├── clinic/         # pencarian klinik
│       │   ├── detection/      # klasifikasi dan triase
│       │   ├── doctor/         # daftar dokter gigi
│       │   ├── education/      # artikel dan video
│       │   ├── encyclopedia/   # ensiklopedia penyakit
│       │   ├── history/        # riwayat pemeriksaan
│       │   ├── home/           # beranda
│       │   └── onboarding/     # layar pengenalan
│       ├── ui/                 # tema dan komponen bersama
│       └── MainActivity.kt     # navigasi utama
├── app/src/test/               # unit test
└── ml/colab/                   # notebook pelatihan dan skrip ekspor
```

## Tim

| Anggota | Peran | Tanggung jawab utama |
| --- | --- | --- |
| Muhammad Azza Arsyada Roziqi | Machine Learning Engineer | Deteksi penyakit dan triase |
| Achmad Yusuf Hamdani Firmansyah | Backend Engineer | Chatbot, login, dan riwayat |
| Benedictus Giri Cahya Saputra | Mobile Developer dan Tech Lead integrasi | Klinik terdekat dan integrasi |
| Latifah Puti Alifya | UI/UX Engineer dan Pimpinan Dokumentasi | Edukasi, ensiklopedia, onboarding, dan tema |

## Referensi

- Manning, Raghavan, dan Schütze (2008), *Introduction to Information Retrieval*, bab 6.1 (weighted zone scoring).
- [kbdp1305/Oral-Health-Plus](https://github.com/kbdp1305/Oral-Health-Plus), rujukan data pasta gigi dan video.
- Data peta © kontributor [OpenStreetMap](https://www.openstreetmap.org/copyright).

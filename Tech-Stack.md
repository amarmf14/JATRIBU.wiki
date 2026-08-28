# Arsitektur & Teknologi (Tech Stack) Aplikasi JATRIBU

Aplikasi **JATRIBU (Jawara Maca Tritangtu Dibuana)** dibangun menggunakan arsitektur *Client-Server* modern yang memisahkan antara aplikasi seluler (*Frontend*) dan peladen (*Backend*), serta mengintegrasikan layanan Kecerdasan Buatan (AI) pihak ketiga. 

Berikut adalah rincian lengkap *Tech Stack* (Tumpukan Teknologi) yang digunakan untuk keperluan penyusunan spesifikasi sistem pada tesis:

---

## 1. Frontend (Aplikasi Seluler / Mobile App)
Aplikasi seluler yang berinteraksi langsung dengan siswa dibangun menggunakan teknologi lintas platform (*cross-platform*).

- **Framework Utama:** **React Native** yang dibalut dengan *toolchain* **Expo** (menggunakan *Expo Managed Workflow*). Ini memungkinkan aplikasi dikompilasi ke sistem operasi Android maupun iOS dari satu basis kode tunggal.
- **Bahasa Pemrograman:** **TypeScript**. Dipilih karena pengetikan statisnya (*static typing*) yang ketat, meminimalisir *bug* saat *runtime*, dan mempermudah pengelolaan struktur data yang kompleks.
- **Modul Native (Audio & Suara):**
  - `expo-audio` / `expo-av`: Menangani perekaman suara siswa (*Microphone Input*). Modul ini dikonfigurasi khusus dengan rasio kompresi tinggi (format m4a, 16kHz, Mono) agar ukuran file audio sangat kecil dan proses unggah ke server menjadi efisien.
  - `expo-speech`: Menangani fitur *Text-to-Speech* (TTS) bawaan sistem operasi (Google TTS pada Android / Siri TTS pada iOS) untuk membacakan soal, huruf, dan memberikan umpan balik (suara maskot Si Prabu).
- **Manajemen Antarmuka (UI/UX):** Menggunakan React *Hooks* (`useState`, `useEffect`) untuk manajemen *state*, React Navigation / Expo Router untuk transisi halaman, dan `lucide-react-native` untuk ikonografi.

---

## 2. Backend (API Server & Dasbor Administrator)
Server bertugas sebagai pusat penyimpanan data (progres belajar siswa, papan peringkat/ *leaderboard*, bank soal cerita) serta jembatan penghubung (*API Gateway*) menuju layanan AI eksternal.

- **Framework Utama:** **Laravel**. Kerangka kerja berbasis arsitektur *Model-View-Controller* (MVC) yang menawarkan keamanan dan skalabilitas tinggi.
- **Bahasa Pemrograman:** **PHP**.
- **Antarmuka Web Administrator:** Dibangun menggunakan mesin *templating* **Laravel Blade dengan tailwindcss v4**.
- **Protokol Komunikasi Data:** Menggunakan arsitektur **RESTful API**. Aplikasi bertukar data menggunakan format *payload* JSON untuk teks dasar dan *Multipart Form-Data* untuk mentransmisikan *file* audio rekaman dari aplikasi seluler ke server.

---

## 3. Artificial Intelligence (Kecerdasan Buatan / STT Engine)
Sebagai inti dari inovasi penelitian (mengevaluasi kemampuan membaca lisan anak secara otomatis), aplikasi menggunakan model AI *Speech-to-Text* (STT) tercanggih yang diproses terpusat di sisi server.

- **Mesin AI Utama:** **Google Gemini API** Administrator dapat melakukan peralihan (switch) mesin AI mana yang aktif secara dinamis langsung dari Dasbor Laravel tanpa perlu memperbarui ulang kode aplikasi seluler.
- **Mesin AI Alternatif:** **ElevenLabs API**. (menggunakan model Scribe V2 / teknologi turunan Whisper AI).
- **Logika Penilaian (Natural Language Processing Dasar):** Backend Laravel diprogram menggunakan algoritma evaluasi toleransi kesalahan. Untuk huruf tunggal digunakan metode *string matching* yang memperhitungkan variasi pelafalan. Untuk pengucapan kata/kalimat menggunakan metode jarak kemiripan fonetik (*Levenshtein distance* via fungsi `similar_text()` bawaan PHP) yang memaklumi *typo* pelafalan anak hingga persentase kecocokan 75% sebelum dinyatakan benar(Khusus Evenlabs).

---

## 4. Database (Basis Data)
- **Sistem Manajemen Basis Data (DBMS):** **MySQL / MariaDB**. Database relasional ini digunakan untuk memetakan dan menyimpan seluruh entitas relasional secara persisten, mulai dari tingkat konfigurasi API, modul pembelajaran, bank soal, tingkat level, hingga rekam jejak historis hasil tes lisan (*Speech Recognition Results*) dari setiap siswa.

---

## 5. Perangkat Lunak Pengembangan (Development Tools)
Untuk mendukung keseluruhan siklus pengembangan (*software development life cycle*), proyek ini memanfaatkan beberapa perangkat lunak standar industri:

- **Lingkungan Server Lokal (Local Environment):** **XAMPP**. Menyediakan *stack* Apache Server dan MySQL/MariaDB yang dibutuhkan oleh *backend* Laravel selama tahap pengembangan secara luring (*offline*).
- **Package Manager (Manajer Paket):** 
  - **npm / yarn**: Digunakan untuk mengelola dependensi pustaka (*library*) pada ekosistem React Native/Node.js.
  - **Composer**: Digunakan untuk mengelola paket dan ekstensi inti pada framework PHP Laravel.
- **Pengujian Aplikasi (Testing & Debugging):**
  - **Expo Go**: Aplikasi pratinjau pengembangan untuk menjalankan dan menguji aplikasi React Native secara *real-time* langsung di perangkat ponsel pintar.
  - **Postman**: Perangkat pengujian API (API *Tester*) yang digunakan untuk memvalidasi *endpoint* STT, manajemen sesi, dan distribusi *payload* sebelum diintegrasikan ke *frontend*.
- **Integrated Development Environment (IDE):** *Code Editor* berbasis teks (seperti VS Code atau AI Assistant) yang dilengkapi perangkat validasi sintaks (*Linter*) dan pratinjau TypeScript dalam hal ini menggunakan ANTIGRAVITY IDE.

---

## 6. Alur Sistem Pengenalan Suara (System Workflow)
Proses pengiriman audio dari mulut siswa hingga menjadi sebuah penilaian otomatis dirancang menggunakan arsitektur **Proxy Gateway** di sisi peladen guna menjamin keamanan kunci rahasia (*API Key*) dan efisiensi pemrosesan data.

```mermaid
sequenceDiagram
    participant Anak as Siswa (Aplikasi JATRIBU)
    participant RN as Aplikasi React Native
    participant Backend as Peladen Laravel
    participant AI as ElevenLabs / Gemini AI

    Anak->>RN: Menekan tombol mikrofon & berbicara
    RN->>RN: Merekam & kompresi audio (16kHz, m4a)
    RN->>Backend: POST (Kirim audio & konteks modul)
    Backend->>Backend: Validasi API Key & rangkai parameter AI
    Backend->>AI: Forward Request STT (Server-to-Server)
    AI-->>Backend: Kembalikan transkripsi teks (JSON)
    Backend->>Backend: Evaluasi NLP (String Matching / Levenshtein)
    Backend-->>RN: Status Benar/Salah, Skor, & Alasan AI
    RN->>Anak: Tampilkan animasi sukses & pujian maskot
```

### Tahapan Detail Proses:
1. **Perekaman Klien (Frontend Capture):** Saat mikrofon diaktifkan, modul `expo-audio` merekam suara anak menggunakan pengaturan *Custom Preset* (m4a, 16kHz, Mono) agar ukuran berkas sangat kecil dan tidak membebani lebar pita (*bandwidth*).
2. **Pengiriman Payload (Data Transmission):** Aplikasi React Native mengemas berkas audio beserta data modul yang sedang dikerjakan ke dalam bentuk *Multipart Form-Data*, lalu mengirimkannya via protokol HTTP POST ke backend aplikasi laravel.
3. **Jembatan (Backend Proxy Gateway):** aplikasi Laravel menerima *file*, menyembunyikan API Key sesungguhnya dari publik, membuat konteks parameter AI berdasarkan modul ujian, dan mengirimkannya ke titik akhir (*endpoint*) API Pihak Ketiga (Gemini Api / ElevenLabs ) melalui jaringan terenkripsi *Server-to-Server*.
4. **Proses Kecerdasan Buatan (AI Engine):** Mesin *Speech-to-Text* menyaring suara (*noise cancellation*) dan menerjemahkan audio menjadi teks (*transcription*).
5. **Algoritma Penilaian (Scoring):** backend tidak menelan teks AI mentah-mentah. Ia menjalankan algoritma toleransi kesalahan (*Levenshtein distance* untuk kemiripan kata, atau pemetaan variasi untuk huruf tunggal) khusus untuk evenlabs api karena evenlabs hanya menerjemahkan audio ke teks. Jika akurasi kemiripan fonetik memenuhi batas minimal 75%, jawaban dianggap valid. tetapi gemini hanya mengirimkan prompt dan mengoreksi audio siswa berdasarkan prompt yang kita buat dan menghasilkan json sesuai permintaan kita.
6. **Umpan Balik Instan (Realtime Feedback):** Hasil penilaian dikirim kembali ke aplikasi untuk segera direspons dengan efek visual (konfeti) dan audio panduan (Text-to-Speech) dalam hitungan waktu nyata (*real-time*).

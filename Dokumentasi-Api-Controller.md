# API Documentation — Voice Assessment Transcription Controller

**File sumber:** `App\Http\Controllers\Api\ApiController`

**Framework:** Laravel

**Fungsi utama:** Menerima rekaman suara anak, mentranskripsikannya, lalu mengevaluasi kecocokannya dengan jawaban target pada modul asesmen literasi (mengeja, nama huruf, bunyi huruf, kata, kalimat, dsb).

---

## Daftar Isi

1. [Ringkasan](#1-ringkasan)
2. [Alur Proses (High-Level Flow)](#2-alur-proses-high-level-flow)
3. [Endpoint](#3-endpoint)
4. [Konfigurasi & Settings](#4-konfigurasi--settings)
5. [Provider AI](#5-provider-ai)
   - [5.1 ElevenLabs](#51-elevenlabs-processelevenlabs)
   - [5.2 Google Gemini](#52-google-gemini-processgemini)
6. [Modul Asesmen (`getModuleConfig`)](#6-modul-asesmen-getmoduleconfig)
7. [Logika Evaluasi Kecocokan (`evaluateElevenLabsMatch`)](#7-logika-evaluasi-kecocokan-evaluateelevenlabsmatch)
8. [Variasi Fonetik (`getPhoneticVariations`)](#8-variasi-fonetik-getphoneticvariations)
9. [Format Respons](#9-format-respons)
10. [Fungsi Helper Lainnya](#10-fungsi-helper-lainnya)
11. [Contoh Request & Response](#11-contoh-request--response)
12. [Catatan Teknis & Potensi Perbaikan](#12-catatan-teknis--potensi-perbaikan)

---

## 1. Ringkasan

Controller ini adalah jembatan antara aplikasi (mobile/web) dengan layanan **Speech-to-Text / Speech Understanding** untuk keperluan asesmen membaca anak. Sistem mendukung dua provider AI yang bisa dipilih lewat pengaturan aplikasi:

| Provider | Cara kerja | Fungsi handler |
|---|---|---|
| **ElevenLabs** | Transkripsi audio → teks, lalu dicocokkan secara manual (string matching, Levenshtein, fonetik) di sisi server | `processElevenLabs()` |
| **Google Gemini** | Audio dikirim langsung ke model multimodal, AI yang menilai kecocokan sekaligus mengembalikan transkripsi | `processGemini()` |

Modul asesmen yang didukung antara lain: **PSF** (mengeja), **LNF** (nama huruf), **ISF** (bunyi huruf depan), **NWF** (membaca kata), **SKK** (merangkai kalimat), **CERITA**, dan **MENYIMAK** — istilah-istilah ini umum dipakai dalam asesmen literasi awal (mirip kerangka DIBELS/AKM Kelas Awal).

---

## 2. Alur Proses (High-Level Flow)

```mermaid
flowchart TD
    A[Client POST /transcribe] --> B{Validasi request}
    B -- gagal --> Z[HTTP 422]
    B -- sukses --> C[Ambil settings dari Cache / tabel settings]
    C --> D{opsi_ai == 'evenlabs'?}
    D -- ya --> E[processElevenLabs]
    D -- tidak / default --> F[processGemini]

    E --> E1[Kirim audio ke ElevenLabs Speech-to-Text]
    E1 --> E2[evaluateElevenLabsMatch: Levenshtein / fonetik / similar_text]
    E2 --> G[Response JSON]

    F --> F1[Encode audio ke Base64]
    F1 --> F2[Kirim ke Gemini generateContent + response_schema]
    F2 --> F3[Parse JSON hasil Gemini]
    F3 --> G
```

Poin penting:
- Pemilihan provider **ditentukan sepenuhnya oleh pengaturan aplikasi** (`opsi_ai`), bukan oleh parameter request.
- Pengaturan (`settings`) diambil dari database lalu **di-cache permanen** (`Cache::rememberForever`) dengan key `app_settings`. Artinya, jika admin mengubah pengaturan di database, cache perlu dibersihkan secara manual agar perubahan efektif.

---

## 3. Endpoint

### `POST /api/transcribe`

Entry point tunggal (`transcribe()`) yang mendelegasikan ke salah satu dari dua provider.

**Parameter Request**

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `target_module` | string | ✅ | Kode modul asesmen, lihat [tabel modul](#6-modul-asesmen-getmoduleconfig) |
| `jawaban_benar` | string \| array | ✅ | Jawaban/target yang benar. Bisa berupa string tunggal, JSON string array, atau array langsung |
| `audio` | file | digunakan secara internal | File rekaman suara anak. **Catatan:** field ini tidak masuk dalam aturan `validate()`, lihat [bagian catatan teknis](#12-catatan-teknis--potensi-perbaikan) |

**Validasi otomatis Laravel** hanya mencakup `target_module` (string, wajib) dan `jawaban_benar` (wajib, tipe bebas).

---

## 4. Konfigurasi & Settings

Pengaturan diambil dari tabel `settings` (key-value) dan di-cache selamanya:

```php
$settings = Cache::rememberForever('app_settings', function () {
    return DB::table('settings')->pluck('value', 'key')->toArray();
});
```

| Key di tabel `settings` | Fungsi |
|---|---|
| `opsi_ai` | Menentukan provider aktif. Default: `gemini` |
| `evenlabs_apikey` | API key untuk ElevenLabs (perhatikan penulisan key ini, lihat catatan teknis) |
| `gemini_apikey` | API key untuk Google Gemini |

---

## 5. Provider AI

### 5.1 ElevenLabs (`processElevenLabs`)

**Endpoint eksternal:** `POST https://api.elevenlabs.io/v1/speech-to-text`

**Alur:**
1. Validasi API key tersedia, jika tidak → respons `400`.
2. Ambil konfigurasi modul via `getModuleConfig()`.
3. Kirim file audio (binary) ke ElevenLabs dengan header `xi-api-key`, beserta parameter:
   - `model_id`: `scribe_v2`
   - `timestamps_granularity`: mengikuti konfigurasi modul (`character` atau `word`)
   - `language_code`: `id` (Bahasa Indonesia)
4. Ambil teks hasil transkripsi (`text`) dari respons.
5. Parse jawaban benar menjadi array (`parseValidAnswers`).
6. Evaluasi kecocokan lewat `evaluateElevenLabsMatch()`.
7. Kembalikan JSON hasil evaluasi.

Jika ElevenLabs merespons gagal, exception dilempar dan ditangkap oleh blok `catch` → respons `500`.

### 5.2 Google Gemini (`processGemini`)

**Endpoint eksternal:** `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.6-flash:generateContent`

**Alur:**
1. Validasi API key tersedia, jika tidak → respons `400`.
2. Encode file audio ke **Base64**, deteksi `mimeType` file.
3. Susun `promptText` dalam Bahasa Indonesia yang menjelaskan konteks modul dan menanyakan apakah anak mengucapkan jawaban target.
4. Kirim request ke Gemini dengan:
   - `system_instruction`: menginstruksikan model berperan sebagai "pakar analisis fonetik" dan memakai ambang **akurasi > 80%** untuk menentukan `true`/`false`.
   - `generationConfig.response_schema`: memaksa output berbentuk JSON terstruktur dengan field `result` (boolean), `reason` (string), `transcribe` (string).
   - Retry otomatis 3 kali, delay 2 detik, timeout 60 detik (`Http::retry(3, 2000, throw: false)->timeout(60)`).
5. Parse teks JSON dari `candidates[0].content.parts[0].text`.
6. Bersihkan hasil transkripsi (uppercase, hilangkan karakter non-alfanumerik) untuk `normalizedSpoken`.
7. Kembalikan JSON hasil evaluasi.

> Berbeda dengan alur ElevenLabs, pada Gemini **penilaian kecocokan (`isMatch`) dilakukan oleh model AI itu sendiri**, bukan oleh logika string-matching di server.

---

## 6. Modul Asesmen (`getModuleConfig`)

Fungsi ini memetakan kode modul ke konfigurasi granularitas timestamp (untuk ElevenLabs) dan deskripsi konteks (untuk prompt Gemini).

| Kode Modul | `words` (granularity) | `keyterm` | Deskripsi Modul |
|---|---|---|---|
| `PSF` | `character` | anak mengeja kata | Mengeja kata huruf per huruf |
| `LNF` | `word` | anak mengucapkan hanya 1 huruf | Menyebut nama satu huruf |
| `ISF` | `word` | anak menjawab hanya 1 huruf depan | Menyebut bunyi huruf awal |
| `NWF` | `word` | anak membaca 1 kata | Membaca satu kata |
| `SKK` | `word` | anak merangkai kata menjadi 1 kalimat | Menyusun kalimat dari kata |
| `CERITA` | `word` | anak mengucapkan kalimat pendek atau cerita pendek | Bercerita singkat |
| `MENYIMAK` | `word` | menjawab pertanyaan lisan cerita pendek | Menjawab pertanyaan dari cerita yang didengar |

Jika `target_module` tidak dikenali, fungsi mengembalikan default `['words' => 'word', 'keyterm' => '']`.

---

## 7. Logika Evaluasi Kecocokan (`evaluateElevenLabsMatch`)

Fungsi ini **hanya dipakai pada jalur ElevenLabs** (Gemini menilai sendiri). Prosesnya:

**Normalisasi teks hasil transkripsi:**
- `$rawCleanWithSpace`: uppercase, hanya huruf/angka/spasi, di-trim.
- `$rawCleanNoSpace`: uppercase, hanya huruf/angka, tanpa spasi.

Setiap jawaban target dalam `$validAnswers` dievaluasi dengan tiga jalur logika berbeda, tergantung `target_module`:

### Logika 1 — Modul Huruf Tunggal (`LNF`, `ISF`)
1. Ambil daftar variasi pelafalan fonetik huruf target lewat `getPhoneticVariations()`.
2. Cocokkan jika hasil ucapan **sama persis** dengan salah satu variasi, atau **mengandung** variasi tersebut.
3. Jika tidak, cek kecocokan persis huruf target tanpa variasi fonetik.

### Logika 2 — Modul Pengejaan (`PSF`)
1. Cocok jika ejaan **sama persis**.
2. Jika target ≥ 3 karakter, toleransi **Levenshtein distance ≤ 2** (maksimal 2 huruf typo/selisih ejaan).

### Logika 3 — Modul Kata & Kalimat (selain di atas: `NWF`, `SKK`, `CERITA`, `MENYIMAK`)
1. Cocok jika ucapan **mengandung** kalimat target atau sama persis.
2. Jika tidak, gunakan `similar_text()` — cocok jika **kemiripan ≥ 95%**.
3. Jika tidak, dan target ≥ 3 karakter: toleransi **Levenshtein ≤ 15% dari panjang kalimat target** (toleransi typo proporsional).

Jika salah satu jawaban pada `$validAnswers` cocok, evaluasi berhenti (`break`) dan `isMatch = true`.

**Nilai balik:**

```php
[
    'isMatch' => bool,
    'reason'  => string,   // alasan singkat kecocokan/ketidakcocokan
    'normalizedSpoken' => string // versi bersih dari teks hasil transkripsi
]
```

---

## 8. Variasi Fonetik (`getPhoneticVariations`)

Kamus ini menampung kemungkinan cara pengucapan nama huruf dalam Bahasa Indonesia (misal huruf "B" bisa terdengar/tertranskripsi sebagai "BE", "BEH", atau "BI"). Dipakai khusus pada Logika 1 (modul `LNF`/`ISF`) agar toleran terhadap variasi pelafalan.

Contoh sebagian isi kamus:

| Huruf | Variasi yang Diterima |
|---|---|
| A | A, AH, EY, EI |
| B | B, BE, BEH, BI |
| G | G, GE, JI, GEE, JE |
| Q | Q, KI, KIU, QI, KYU, KUE |
| W | W, WE, DABELYU, DOBELVE |
| Y | Y, WAI, YAI, YE, WE |

*(Daftar lengkap mencakup seluruh huruf A–Z; lihat kode sumber untuk detail penuh.)* Jika huruf tidak terdaftar, fungsi mengembalikan huruf itu sendiri sebagai satu-satunya variasi.

---

## 9. Format Respons

### Respons sukses (`200`)

```json
{
    "success": true,
    "data": {
        "isMatch": true,
        "confidence": 1.0,
        "normalizedSpoken": "BUKU",
        "targetLetter": "BUKU",
        "reason": "Ucapan cocok persis dengan target!",
        "raw_transcription": "buku"
    }
}
```

| Field | Tipe | Keterangan |
|---|---|---|
| `isMatch` | boolean | Apakah ucapan dianggap cocok dengan target |
| `confidence` | float | Bernilai statis: `1.0` jika cocok, `0.2` jika tidak — bukan skor probabilitas aktual dari model |
| `normalizedSpoken` | string | Hasil transkripsi yang sudah dibersihkan/dinormalisasi |
| `targetLetter` | string | Daftar jawaban benar (digabung dengan koma) |
| `reason` | string | Penjelasan singkat alasan cocok/tidak cocok |
| `raw_transcription` | string | Hasil transkripsi asli sebelum dibersihkan |

### Respons gagal — API key kosong (`400`)

```json
{
    "success": false,
    "message": "API Key ElevenLabs belum diatur."
}
```

### Respons gagal — error server (`500`)

```json
{
    "success": false,
    "message": "Terjadi kesalahan saat memproses suara (ElevenLabs).",
    "error": "pesan exception di sini"
}
```

---

## 10. Fungsi Helper Lainnya

### `parseValidAnswers($input)`
Menstandarkan input `jawaban_benar` agar selalu berbentuk array, mendukung tiga bentuk input:
1. Sudah berupa array → dikembalikan langsung.
2. String JSON valid berbentuk array (misal `'["A","B"]'`) → di-decode.
3. String biasa (misal `"BUKU"`) → dibungkus jadi array satu elemen `["BUKU"]`.

---

## 11. Contoh Request & Response

### Contoh request (multipart/form-data)

```bash
curl -X POST https://domain-anda.com/api/transcribe \
  -F "target_module=LNF" \
  -F "jawaban_benar=B" \
  -F "audio=@rekaman_anak.wav"
```

### Contoh response — modul huruf (LNF), cocok via variasi fonetik

```json
{
    "success": true,
    "data": {
        "isMatch": true,
        "confidence": 1.0,
        "normalizedSpoken": "BE",
        "targetLetter": "B",
        "reason": "Ucapan cocok (variasi pelafalan).",
        "raw_transcription": "be"
    }
}
```

### Contoh response — modul kalimat (SKK), via toleransi typo

```json
{
    "success": true,
    "data": {
        "isMatch": true,
        "confidence": 1.0,
        "normalizedSpoken": "SAYA MAKAN NASI",
        "targetLetter": "Saya makan nasi",
        "reason": "Ucapan hampir cocok (toleransi typo 15%).",
        "raw_transcription": "saya makan nasi"
    }
}
```

---



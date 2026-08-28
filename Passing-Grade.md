### 1\. Sistem Penilaian per Modul (Skoring Biner)

Setiap kali siswa menjawab pertanyaan dari satu modul (misal LNF, ISF, dsb.), sistem akan mengecek kecocokan dari respons STT (Server Laravel).

* Jika jawaban **Benar** (isCorrect \== true), maka modul tersebut mendapat nilai **100**.  
* Jika jawaban **Salah** (isCorrect \== false), maka nilainya **0**.

### 2\. Ambang Batas Kelulusan (Passing Grade)

Sistem menetapkan bahwa siswa lulus dari sebuah modul jika nilainya **\>= 60**. Karena nilainya hanya 0 atau 100, ini berarti siswa *wajib menjawab benar* untuk dinyatakan lulus pada modul spesifik tersebut.

### 3\. Logika Penempatan Level (Cascading Leveling)

Ini adalah inti dari penentuan posisi siswa. Logikanya berjenjang (berurutan) dan **bersifat sekuensial (wajib menguasai dasar dulu)**:

* Jika **Lulus LNF \+ ISF \+ PSF \+ NWF \+ SKK** ➡️ Masuk **Level 6** (CERITA)  
* Jika **Lulus LNF \+ ISF \+ PSF \+ NWF** ➡️ Masuk **Level 5** (SKK)  
* Jika **Lulus LNF \+ ISF \+ PSF** ➡️ Masuk **Level 4** (NWF)  
* Jika **Lulus LNF \+ ISF** ➡️ Masuk **Level 3** (PSF)  
* Jika **Hanya Lulus LNF** ➡️ Masuk **Level 2** (ISF)  
* **Jika Gagal LNF (atau gagal semua)** ➡️ Masuk **Level 1** (LNF)

WARNING

**Karakteristik Unik dari Rumus Ini:** Karena pemeriksaannya menggunakan operator && dan selalu mensyaratkan lnfPass di awal, maka **jika seorang siswa menjawab salah pada soal LNF (Level 1), ia akan otomatis terlempar ke Level 1 (mulai dari awal)**, terlepas dari apakah ia mungkin secara kebetulan bisa menjawab soal SKK atau CERITA dengan benar. Pondasi baca (LNF) dianggap sebagai syarat mutlak.

### 4\. Nilai Keseluruhan (Overall Score)

Setelah mendapatkan level, sistem akan menjumlahkan semua nilai modul dan membaginya dengan total jumlah soal (rata-rata). 
Misal: 
* Siswa benar 3 soal dari 5 soal. 
* Total nilai \= 300. 
* Rata-rata (overall) \= 300 / 5 \= **60**. 
Angka rata-rata ini digunakan untuk disimpan ke dalam *database* / rekap nilai.  

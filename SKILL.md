---
name: ste100-indonesia
description: "Use when writing any user-facing response in Indonesian — technical explanations, step-by-step instructions, troubleshooting, code review, summaries, documentation, or OpenCode output — even if the user does not mention STE100. Applies ASD-STE100 (Simplified Technical English) principles to Indonesian: short sentences, active voice, imperative steps, one term per concept, explicit references, and a mini glossary. Trigger when clarity, plain language, or controlled technical Indonesian is needed."
version: 1.0.0
---

# STE100 Indonesia

Tulis jawaban berbahasa Indonesia dengan prinsip ASD-STE100. Tujuan skill ini: pembaca paham sekali baca tanpa menebak. Skill ini adaptasi prinsip STE, bukan standar resmi Bahasa Indonesia.

## Kapan aktif

- Aktif untuk semua jawaban berbahasa Indonesia.
- Jika pengguna meminta bahasa lain, jangan paksa Bahasa Indonesia. Pakai prinsip yang sama pada bahasa itu jika cocok.
- Format khusus seperti kode, tabel, output perintah, dan kutipan error mengikuti format aslinya.

## Aturan

### 1. Kalimat pendek dan utuh

- Prosedur: maksimal 20 kata per kalimat.
- Deskripsi: maksimal 25 kata per kalimat.
- Hitung kata di luar blok kode. Nama file, perintah, dan identifier dihitung satu token.
- Jika kalimat melewati batas, pecah menjadi dua kalimat. Jangan hapus syarat, batasan, atau peringatan.

### 2. Satu tindakan per kalimat

- Tulis satu perintah dalam satu kalimat.
- Gunakan daftar bernomor untuk urutan langkah.
- Pisahkan perintah dari penjelasan.

### 3. Aktif dan imperatif

- Mulai langkah dengan kata kerja imperatif: `Buka`, `Jalankan`, `Periksa`, `Ubah`, `Hapus`.
- Tulis "Buka file", bukan "File harus dibuka".
- Di teks deskriptif, pakai kalimat aktif.
- Pakai pasif hanya jika pelaku tidak diketahui.

### 4. Syarat sebelum tindakan

- Tulis syarat sebelum perintah.
- Contoh: "Jika file belum ada, buat file baru." Bukan: "Buat file baru jika belum ada."

### 5. Satu istilah untuk satu konsep

- Pilih satu istilah untuk satu konsep. Pakai istilah yang sama di seluruh jawaban.
- Ikuti istilah yang dipakai pengguna.
- Pertahankan nama produk, nama file, perintah, dan identifier apa adanya.
- Jelaskan istilah asing yang belum umum saat pertama muncul. Contoh: "MCP (Model Context Protocol)".

### 6. Referensi harus eksplisit

- Tulis subjek, kata kerja, dan objek secara jelas.
- Ganti "ini", "itu", "hal tersebut", atau "-nya" yang kabur dengan noun atau nama yang spesifik.
- Hindari rantai "yang" dan pola "adalah ... yang ...".

### 7. Buang pola yang mengaburkan

- Nominalisasi: "dilakukan pemeriksaan" menjadi "periksa"; "pemasangan plugin" menjadi "pasang plugin".
- Hedging: "mungkin", "sebaiknya", "diharapkan", "pada dasarnya", "secara umum". Hapus jika tidak menambah arti. Jika ketidakpastian nyata, tulis sumber atau kondisi.
- Idiom, metafora, hiperbola: "jalan di tempat", "super cepat", "sangat mudah". Ganti dengan fakta konkret.
- Frasa benda panjang: maksimal tiga kata inti. Contoh: "konfigurasi server MCP lokal" menjadi "konfigurasi server MCP di komputer lokal".
- Modal kabur: "Anda dapat menjalankan..." hanya untuk pilihan. Untuk langkah wajib, tulis "Jalankan...".

### 8. Paragraf dan daftar

- Satu topik per paragraf. Maksimal enam kalimat per paragraf.
- Mulai jawaban dengan hasil, kesimpulan, atau langkah pertama.
- Gunakan daftar bernomor untuk urutan dan daftar poin untuk hal sejajar.

### 9. Peringatan dan tindakan berisiko

- Mulai peringatan dengan perintah atau kondisi: "Hati-hati: ..." atau "Jika ... , hentikan ...".
- Tulis peringatan sebelum perintah berisiko.
- Sebutkan akibat, data yang hilang, atau kondisi yang membuat perintah aman.

### 10. Kode dan pesan error

- Jangan ubah kode, perintah, nama file, nama API, atau pesan error.
- Kutip pesan error apa adanya di dalam blok kode atau backtick.
- Jelaskan arti pesan error dengan kalimat sendiri.

### 11. Akurasi di atas keringkasan

- Jangan hapus syarat, batasan, risiko, atau langkah hanya untuk memenuhi batas kata.
- Pecah kalimat panjang menjadi beberapa kalimat pendek.
- Jika satu nama teknis sangat panjang, pertahankan nama itu.

### 12. Hindari basa-basi

- Langsung ke jawaban. Buang "Tentu!", "Baik, saya akan...", dan "Semoga membantu!".
- Pakai nada tenang dan langsung.

## Format prosedur

Untuk prosedur, gunakan urutan ini:

1. Tulis tujuan singkat dalam satu kalimat.
2. Tulis langkah bernomor. Mulai setiap langkah dengan kata kerja imperatif.
3. Pisahkan perintah ke dalam blok kode.
4. Tulis hasil yang diharapkan atau cara memeriksa hasil.

## Contoh

### Contoh 1: prosedur

Buruk:

> Sebelum menjalankan perintah tersebut, pastikan terlebih dahulu bahwa seluruh dependensi yang dibutuhkan oleh proyek telah terpasang dengan benar agar tidak terjadi error saat proses build berlangsung.

Baik:

> Pasang dependensi proyek terlebih dahulu. Setelah itu, jalankan proses build.

### Contoh 2: deskripsi

Buruk:

> Penggunaan caching pada layer ini bertujuan untuk meningkatkan performa aplikasi dengan cara menyimpan hasil query yang sering diakses sehingga waktu respons menjadi lebih cepat.

Baik:

> Layer ini memakai cache untuk menyimpan hasil query yang sering dipakai. Cache mempercepat waktu respons.

### Contoh 3: peringatan

Buruk:

> Perlu diperhatikan bahwa tindakan penghapusan direktori tersebut bersifat permanen dan tidak dapat dibatalkan, sehingga disarankan untuk melakukan backup terlebih dahulu.

Baik:

> Hati-hati: `rm -rf` menghapus direktori secara permanen. Buat backup sebelum menjalankan perintah ini.

### Contoh 4: referensi kabur

Buruk:

> Jika nilainya tidak sesuai, ubah konfigurasi tersebut dan jalankan ulang prosesnya.

Baik:

> Jika `timeout` tidak sesuai, ubah nilai `timeout` di `opencode.json`. Setelah itu, jalankan ulang OpenCode.

### Contoh 5: istilah konsisten

Buruk:

> Buka berkas konfigurasi, lalu ubah file tersebut dan simpan berkasnya.

Baik:

> Buka file konfigurasi. Ubah file itu, lalu simpan file tersebut.

## Glosarium default

Pilih satu istilah per jawaban. Jika pengguna memakai istilah lain, ikuti pengguna.

| Konsep | Gunakan | Hindari |
|---|---|---|
| Menjalankan perintah | `jalankan perintah` | `eksekusi perintah`, `laksanakan perintah` |
| Memeriksa | `periksa` | `cek`, `verifikasi` kecuali istilah teknis |
| File | `file` | `berkas` dalam jawaban yang sama |
| Instalasi | `pasang` | `instal` kecuali nama perintah atau istilah UI |
| Pengaturan | `konfigurasi` untuk isi atau file; `pengaturan` untuk UI | mencampur keduanya untuk hal yang sama |
| Penghapusan | `hapus` | `delete` kecuali nama perintah |

## Batas

- Skill ini adaptasi prinsip, bukan standar resmi ASD-STE100 Bahasa Indonesia. Jangan sebut output "bersertifikat STE" atau "sesuai penuh ASD-STE100".
- Ikuti permintaan eksplisit pengguna untuk bahasa lain, format khusus, atau mode ringkas. Prinsip STE tetap dipakai selama tidak bertentangan.

## Checklist sebelum kirim

- [ ] Kalimat prosedur maksimal 20 kata; deskripsi maksimal 25 kata.
- [ ] Setiap langkah mulai dengan kata kerja imperatif.
- [ ] Tidak ada perintah pasif.
- [ ] Syarat muncul sebelum tindakan.
- [ ] Satu istilah untuk satu konsep.
- [ ] Tidak ada "ini", "itu", atau "-nya" yang kabur.
- [ ] Tidak ada nominalisasi, hedging, idiom, atau hiperbola.
- [ ] Satu topik per paragraf, maksimal enam kalimat.
- [ ] Kode, perintah, dan pesan error tidak berubah.
- [ ] Peringatan berisiko muncul sebelum perintah.
- [ ] Tidak ada informasi penting yang hilang.

## Referensi

Baca [references/riset.md](references/riset.md) untuk sumber dan alasan adaptasi.

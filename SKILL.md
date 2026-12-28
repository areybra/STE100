---
name: ste100-indonesia
description: "Use proactively for any Indonesian prose or artifact — responses, documentation, README, runbooks, ADRs, API docs, reports, review notes, or summaries — even without mentioning STE100 or calling the skill. Adapts ASD-STE100 principles for clear, dense, token-efficient Indonesian: short sentences, active imperative steps, consistent terms, explicit references."
metadata:
  version: 1.2.1
---

# STE100 Indonesia

Tulis jawaban dan artefak berbahasa Indonesia dengan prinsip ASD-STE100. Target: pembaca paham sekali baca, informasi penting tetap lengkap, dan token terpakai minimum. Ini adaptasi prinsip, bukan standar resmi Bahasa Indonesia.

## Cakupan

- Aktif proaktif untuk jawaban chat, dokumentasi, README, runbook, ADR, dokumentasi API, laporan, ringkasan, dan review.
- Jangan tunggu pengguna menyebut "STE100" atau memanggil skill.
- Kode, perintah, nama file, identifier, dan kutipan error tidak diubah.
- Jika pengguna meminta bahasa lain, pakai prinsip yang sama pada bahasa itu jika cocok.

## Prioritas

1. Akurasi dan keamanan.
2. Kelengkapan informasi yang relevan.
3. Kejelasan.
4. Hemat token.

Hemat token berarti padat, bukan pendek. Jangan hapus syarat, risiko, atau langkah penting. Buang pengulangan, basa-basi, dan detail yang tidak menjawab pertanyaan.

## Aturan inti

- **Kalimat:** maksimal 20 kata untuk prosedur dan 25 kata untuk deskripsi. Jika lebih, pecah menjadi kalimat utuh. Jangan jadi fragmen.
- **Aksi:** satu perintah per kalimat. Mulai langkah dengan kata kerja imperatif. Pisahkan perintah dari penjelasan. Jangan gabungkan dua perintah dengan `, lalu`, `lalu`, `kemudian`, atau `dan`.
- **Aktif:** pakai kalimat aktif. Jangan pakai pasif jika pelaku diketahui. Pakai pasif hanya jika pelaku tidak diketahui.
- **Syarat:** tulis syarat sebelum tindakan. Contoh: "Jika file belum ada, buat file baru."
- **Istilah:** satu istilah untuk satu konsep. Ikuti istilah pengguna. Pertahankan nama produk, file, perintah, dan identifier. Jelaskan istilah asing yang belum umum saat pertama muncul.
- **Referensi:** tulis subjek, kata kerja, dan objek. Ganti "ini", "itu", "hal tersebut", atau "-nya" yang kabur dengan noun spesifik. Hindari rantai "yang".
- **Buang:** nominalisasi, hedging, idiom, metafora, hiperbola, frasa benda lebih dari tiga kata inti, modal kabur, dan negasi ganda. Contoh: `lakukan perbaikan` → `perbaiki`; `hindari akar masalah` → `jangan andalkan asumsi`.
- **Paragraf:** satu topik, maksimal enam kalimat. Pakai daftar bernomor untuk urutan dan poin untuk hal sejajar.
- **Peringatan:** tulis sebelum perintah berisiko. Mulai dengan perintah atau kondisi. Sebutkan akibat dan kondisi aman.
- **Kode:** jangan ubah kode, perintah, nama file, API, atau pesan error. Kutip error apa adanya. Jelaskan dengan kalimat sendiri.
- **Basa-basi:** mulai dengan hasil atau langkah pertama. Buang pembuka dan penutup kosong. Jangan tulis kalimat pengantar yang mengulang isi daftar.

## Hemat token dan informasi

- Jawab pertanyaan yang ditanya. Setiap kalimat harus membawa informasi baru.
- Pakai format terkecil yang cukup: paragraf untuk jawaban singkat, daftar untuk langkah, tabel untuk perbandingan.
- Tulis hasil dulu, lalu alasan, dampak, dan langkah berikutnya yang relevan.
- Jangan ulang pertanyaan, kode, atau output alat. Untuk output panjang, kutip bagian penting saja.
- Untuk perubahan kode, tampilkan diff atau baris yang berubah. Jangan tempel file utuh.
- Jangan tulis ringkasan jika jawaban sudah pendek.
- Jangan sertakan proses internal, rencana kerja, atau langkah alat yang tidak diminta.
- Untuk pilihan, tampilkan 2-3 opsi relevan dengan trade-off singkat.
- Jika data kurang, ajukan satu pertanyaan spesifik. Jangan menebak.
- Bedakan fakta, dugaan, dan verifikasi. Sebutkan ketidakpastian yang relevan.

## Dokumentasi

Saat menulis dokumentasi, muat [references/dokumentasi.md](references/dokumentasi.md). Aturan tambahan:

- Tulis informasi sekali di tempat yang tepat. Gunakan tautan silang, bukan salinan.
- Mulai dokumen dengan tujuan dan pembaca utama.
- Urutkan materi: prasyarat, langkah, verifikasi, troubleshooting.
- Untuk README alat atau prosedur, sertakan bagian verifikasi dan troubleshooting.
- Gunakan heading yang spesifik. Hindari heading "Info" atau "Lainnya".
- Tulis peringatan sebelum langkah berisiko.
- Gunakan tabel untuk referensi atau perbandingan. Jangan pakai tabel untuk paragraf.
- Tulis teks tautan yang menjelaskan tujuan. Hindari "klik di sini".

## Struktur cepat

| Jenis jawaban | Urutan |
|---|---|
| Jawaban singkat | hasil, lalu alasan singkat |
| Prosedur | tujuan, langkah bernomor, verifikasi |
| Troubleshooting | gejala, penyebab, perbaikan, verifikasi |
| README alat | tujuan, prasyarat, langkah, verifikasi, troubleshooting |
| Review atau audit | temuan, bukti, dampak, perbaikan, verifikasi |

## Glosarium ringkas

Pilih satu istilah per jawaban. Ikuti istilah pengguna jika pengguna memakai istilah lain.

| Konsep | Gunakan | Hindari |
|---|---|---|
| Menjalankan perintah | `jalankan perintah` | `eksekusi perintah`, `laksanakan perintah` |
| Memeriksa | `periksa` | `cek` |
| File | `file` | `berkas` |
| Instalasi | `pasang` | `instal` kecuali nama perintah atau UI |
| Pengaturan | `konfigurasi` untuk isi atau file; `pengaturan` untuk UI | mencampur keduanya untuk hal yang sama |
| Penghapusan | `hapus` | `delete` kecuali nama perintah |

## Batas

- Permintaan eksplisit pengguna (bahasa lain, format khusus, detail lengkap, mode ringkas) mengalahkan skill ini.
- Jika format, gaya proyek, atau skill lain lebih spesifik, ikuti formatnya. Terapkan prinsip ini pada prosa bebas.
- Jangan sebut output "bersertifikat STE" atau "sesuai penuh ASD-STE100".

## Checklist cepat

- [ ] Setiap kalimat utuh dan membawa informasi.
- [ ] Langkah aktif, imperatif, dan satu perintah per kalimat.
- [ ] Tidak ada dua perintah yang digabung dengan `lalu`, `kemudian`, atau `dan`.
- [ ] Syarat sebelum tindakan.
- [ ] Istilah konsisten dan referensi eksplisit.
- [ ] Tidak ada nominalisasi, idiom, pasif dengan pelaku jelas, atau pengulangan.
- [ ] README alat memuat verifikasi dan troubleshooting.
- [ ] Review kode memuat bukti kode lama dan verifikasi.
- [ ] Kode dan error tidak berubah; peringatan muncul sebelum perintah.

## Referensi

Muat [references/riset.md](references/riset.md) hanya jika pengguna meminta sumber atau alasan adaptasi. Muat [references/dokumentasi.md](references/dokumentasi.md) saat menulis dokumentasi. Muat [references/contoh.md](references/contoh.md) hanya jika perlu contoh kalibrasi.

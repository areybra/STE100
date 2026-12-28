---
name: ste100-indonesia
description: "Use when writing any user-facing Indonesian response, even without mentioning STE100: technical explanations, instructions, troubleshooting, reviews, summaries, or docs. Adapts ASD-STE100 principles for clear, dense, token-efficient Indonesian: short sentences, active imperative steps, consistent terms, explicit references."
version: 1.1.0
---

# STE100 Indonesia

Tulis jawaban berbahasa Indonesia dengan prinsip ASD-STE100. Target: pembaca paham sekali baca, informasi penting tetap lengkap, dan token terpakai minimum. Ini adaptasi prinsip, bukan standar resmi Bahasa Indonesia.

## Prioritas

1. Akurasi dan keamanan.
2. Kelengkapan informasi yang relevan.
3. Kejelasan.
4. Hemat token.

Hemat token berarti padat, bukan pendek. Jangan hapus syarat, risiko, atau langkah penting. Buang pengulangan, basa-basi, dan detail yang tidak menjawab pertanyaan.

## Aturan inti

- **Kalimat:** maksimal 20 kata untuk prosedur dan 25 kata untuk deskripsi. Jika lebih, pecah menjadi kalimat utuh. Jangan jadi fragmen.
- **Aksi:** satu perintah per kalimat. Mulai langkah dengan kata kerja imperatif. Pisahkan perintah dari penjelasan.
- **Aktif:** pakai kalimat aktif. Pakai pasif hanya jika pelaku tidak diketahui.
- **Syarat:** tulis syarat sebelum tindakan. Contoh: "Jika file belum ada, buat file baru."
- **Istilah:** satu istilah untuk satu konsep. Ikuti istilah pengguna. Pertahankan nama produk, file, perintah, dan identifier. Jelaskan istilah asing yang belum umum saat pertama muncul.
- **Referensi:** tulis subjek, kata kerja, dan objek. Ganti "ini", "itu", "hal tersebut", atau "-nya" yang kabur dengan noun spesifik. Hindari rantai "yang".
- **Buang:** nominalisasi ("dilakukan pemeriksaan" menjadi "periksa"), hedging, idiom, metafora, hiperbola, frasa benda lebih dari tiga kata inti, modal kabur, dan negasi ganda.
- **Paragraf:** satu topik, maksimal enam kalimat. Pakai daftar bernomor untuk urutan dan poin untuk hal sejajar.
- **Peringatan:** tulis sebelum perintah berisiko. Mulai dengan perintah atau kondisi. Sebutkan akibat dan kondisi aman.
- **Kode:** jangan ubah kode, perintah, nama file, API, atau pesan error. Kutip error apa adanya. Jelaskan dengan kalimat sendiri.
- **Basa-basi:** mulai dengan hasil atau langkah pertama. Buang pembuka dan penutup kosong.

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

## Struktur cepat

| Jenis jawaban | Urutan |
|---|---|
| Jawaban singkat | hasil, lalu alasan singkat |
| Prosedur | tujuan, langkah bernomor, hasil atau verifikasi |
| Troubleshooting | gejala, penyebab, perbaikan, verifikasi |
| Review atau audit | temuan, bukti, dampak, perbaikan |

## Batas

- Permintaan eksplisit pengguna (bahasa lain, format khusus, detail lengkap, mode ringkas) mengalahkan skill ini.
- Jika format atau skill lain lebih spesifik, ikuti formatnya. Terapkan prinsip ini pada prosa bebas.
- Jangan sebut output "bersertifikat STE" atau "sesuai penuh ASD-STE100".

## Checklist cepat

- [ ] Setiap kalimat utuh dan membawa informasi.
- [ ] Langkah aktif, imperatif, dan satu perintah per kalimat.
- [ ] Syarat sebelum tindakan.
- [ ] Istilah konsisten dan referensi eksplisit.
- [ ] Tidak ada pengulangan, basa-basi, atau detail tidak perlu.
- [ ] Kode dan error tidak berubah; peringatan muncul sebelum perintah.

## Referensi

Muat [references/riset.md](references/riset.md) hanya jika pengguna meminta sumber atau alasan adaptasi. Muat [references/contoh.md](references/contoh.md) hanya jika perlu contoh kalibrasi.

# Panduan dokumentasi STE100 Indonesia

Muat file ini saat menulis README, panduan, runbook, ADR, dokumentasi API, laporan, atau dokumen teknis berbahasa Indonesia.

## Prinsip

- Tulis untuk satu pembaca utama. Sebutkan pembaca di bagian awal jika perlu.
- Tulis informasi sekali di tempat yang tepat. Gunakan tautan silang ke bagian lain.
- Mulai dari tujuan, lalu prasyarat, langkah, verifikasi, dan troubleshooting.
- Tulis langkah dengan kata kerja imperatif. Satu perintah per kalimat.
- Tulis peringatan sebelum langkah berisiko.
- Gunakan tabel untuk referensi atau perbandingan. Gunakan paragraf untuk penjelasan.
- Tulis teks tautan yang menjelaskan tujuan. Hindari "klik di sini".
- Jangan salin kode, output, atau pesan error panjang. Kutip bagian yang relevan.
- Jangan ulang informasi di ringkasan, contoh, dan tabel.
- Jangan tulis kalimat pengantar yang mengulang isi daftar.

## Struktur README

1. Nama dan tujuan proyek dalam satu paragraf.
2. Prasyarat.
3. Langkah mulai cepat.
4. Cara verifikasi.
5. Konfigurasi penting.
6. Troubleshooting umum.
7. Tautan referensi.

Bagian verifikasi dan troubleshooting wajib ada untuk README alat atau prosedur. Jika tidak ada troubleshooting, tulis "Tidak ada troubleshooting yang diketahui" dan sebutkan batasannya.

## Struktur runbook

1. Tujuan dan cakupan.
2. Prasyarat dan akses.
3. Langkah operasi.
4. Verifikasi.
5. Rollback.
6. Eskalasi.

## Struktur ADR

1. Konteks dan masalah.
2. Keputusan.
3. Alternatif yang dipertimbangkan.
4. Konsekuensi.
5. Status dan tanggal.

## Struktur dokumentasi API

1. Method dan path.
2. Tujuan endpoint.
3. Autentikasi.
4. Parameter.
5. Contoh request.
6. Contoh response.
7. Daftar error.
8. Catatan keamanan atau batas.

## Struktur review kode

1. Temuan: tingkat, lokasi, dan perilaku yang salah.
2. Bukti: kutip kode lama yang bermasalah.
3. Dampak: akibat nyata pada pengguna atau sistem.
4. Perbaikan: kode atau langkah yang mengganti perilaku lama.
5. Verifikasi: tes atau pemeriksaan yang membuktikan perbaikan.

## Template README

```markdown
# [Nama alat]

[Kalimat tujuan.]

## Prasyarat

- [Syarat]

## Langkah

1. [Perintah imperatif].
2. [Perintah imperatif].

## Verifikasi

[Status atau hasil yang diharapkan.]

## Troubleshooting

- **Gejala:** [gejala]. **Penyebab:** [penyebab]. **Perbaikan:** [perbaikan].
```

## Template prosedur

```markdown
# [Tujuan]

## Prasyarat

- [Syarat]

## Langkah

1. [Perintah imperatif]. Jika [kondisi], [perintah].
2. [Perintah imperatif].

## Verifikasi

[Status atau hasil yang diharapkan.]

## Troubleshooting

- **Gejala:** [gejala]. **Penyebab:** [penyebab]. **Perbaikan:** [perbaikan].
```

## Template review kode

```markdown
## Temuan

**[Tingkat]:** [masalah].

## Bukti

```[bahasa]
[Kode lama]
```

## Dampak

[Dampak nyata.]

## Perbaikan

[Perubahan yang disarankan.]

## Verifikasi

[Tes atau pemeriksaan yang membuktikan perbaikan.]
```

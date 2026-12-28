# STE100 Indonesia

[![Rilis](https://img.shields.io/github/v/release/areybra/STE100?label=rilis&color=2563eb)](https://github.com/areybra/STE100/releases)
[![OpenCode skill](https://img.shields.io/badge/OpenCode-skill-111827)](https://opencode.ai)
[![Bahasa](https://img.shields.io/badge/bahasa-Indonesia-dc2626)](#contoh-output)
[![Eval](https://img.shields.io/badge/eval-6%20kasus-059669)](evals/evals.json)

Skill OpenCode untuk menulis jawaban dan artefak Bahasa Indonesia dengan prinsip ASD-STE100. Skill ini membuat kalimat lebih pendek, aktif, dan konsisten. Skill ini adaptasi prinsip, bukan standar resmi Bahasa Indonesia.

## Isi

- `SKILL.md`: aturan, struktur, glosarium ringkas, dan checklist.
- `references/dokumentasi.md`: panduan README, runbook, ADR, dokumentasi API, dan review kode.
- `references/contoh.md`: 12 contoh kalibrasi.
- `references/riset.md`: sumber dan alasan adaptasi.
- `evals/evals.json`: 6 kasus uji kepatuhan.

## Instalasi

### Clone dengan Git

1. Jika folder skill belum ada, jalankan perintah berikut:

   ```sh
   git clone https://github.com/areybra/STE100.git ~/.config/opencode/skills/ste100-indonesia
   ```

2. Jika folder skill sudah ada, jalankan perintah berikut:

   ```sh
   git -C ~/.config/opencode/skills/ste100-indonesia pull --ff-only
   ```

3. Jika tidak memakai Git, salin isi repo ke `~/.config/opencode/skills/ste100-indonesia`. Struktur folder harus memuat `SKILL.md` di bagian atas.

### Setup

1. Jika `~/.config/opencode/AGENTS.md` belum ada, buat file itu. Buka file tersebut.
2. Tambahkan aturan berikut:

   ```markdown
   ## Gaya bahasa

   Gunakan skill `ste100-indonesia` secara proaktif untuk semua jawaban, dokumentasi, dan artefak kerja berbahasa Indonesia. Jangan tunggu pengguna menyebut nama skill.
   ```

3. Mulai sesi OpenCode baru. OpenCode memuat skill saat sesi mulai.
4. Verifikasi file skill dengan perintah berikut:

   ```sh
   test -f ~/.config/opencode/skills/ste100-indonesia/SKILL.md && echo "skill terpasang"
   ```

5. Minta jawaban pendek berbahasa Indonesia. Jika skill aktif, jawaban memakai kalimat pendek, aktif, dan langsung ke hasil.

Aturan di `AGENTS.md` memperkuat pemicu proaktif. Deskripsi di `SKILL.md` juga sudah meminta skill aktif tanpa perlu menyebut "STE100".

## Pemakaian

- **Otomatis:** skill aktif untuk jawaban dan dokumen berbahasa Indonesia.
- **Eksplisit:** tulis "Muat skill `ste100-indonesia`" sebelum prompt.
- **Kode dan error:** skill tidak mengubah kode, perintah, nama file, atau pesan error.
- **Pengecualian:** permintaan format khusus, bahasa lain, atau mode ringkas mengalahkan gaya default skill.

## Contoh output

**Kurang jelas:**

> Kemungkinan besar hal tersebut disebabkan oleh konfigurasi yang kurang tepat sehingga proses koneksi tidak dapat berjalan sebagaimana mestinya.

**Lebih jelas:**

> MCP gagal terhubung karena konfigurasi tidak valid. Periksa `opencode.json`. Jalankan `opencode mcp list` untuk melihat status server.

**Troubleshooting:**

> Gejala: `opencode mcp list` menampilkan `serena` dengan status `failed`. Log menampilkan `MCP error -32001: Request timed out`.
>
> Tujuan: menaikkan `timeout.startup` agar `serena` dapat mulai.
>
> 1. Buka `opencode.json`.
> 2. Ubah `timeout.startup` menjadi `60000`.
> 3. Simpan file.
> 4. Jalankan `opencode service restart`.
> 5. Jalankan `opencode mcp list`.
>
> Verifikasi: `serena` harus menampilkan `connected`.

## Contoh dokumentasi

Contoh README alat yang mengikuti urutan prasyarat, langkah, verifikasi, dan troubleshooting:

````markdown
# disk-check

`disk-check` menjalankan `df -h` untuk menampilkan penggunaan ruang disk.

## Prasyarat

- Perintah `df` tersedia di `PATH`.

## Langkah

1. Jalankan `disk-check`.
2. Periksa kolom `Use%` pada keluaran.

## Verifikasi

Keluaran menampilkan semua sistem file yang terpasang.

## Troubleshooting

- **Gejala:** `disk-check: command not found`. **Penyebab:** `disk-check` belum ada di `PATH`. **Perbaikan:** tambahkan folder alat ke `PATH`. Jalankan ulang `disk-check`.

## Batasan

`disk-check` hanya meneruskan keluaran `df -h`. Alat ini tidak mengubah sistem file.
````

Contoh review kode lengkap ada di [references/contoh.md](references/contoh.md).

## Struktur skill

```text
ste100-indonesia/
├── SKILL.md
├── references/
│   ├── contoh.md
│   ├── dokumentasi.md
│   └── riset.md
├── evals/
│   └── evals.json
├── README.md
└── CHANGELOG.md
```

## Versi

| Versi | Perubahan utama |
|---|---|
| `v1.2.1` | Glosarium, aturan satu perintah, struktur review, tautan contoh, dan README. |
| `v1.2.0` | Cakupan dokumentasi dan pemicu proaktif. |
| `v1.1.0` | Aturan hemat token dan contoh kalibrasi. |
| `v1.0.0` | Rilis awal. |

Semua rilis ada di [halaman rilis](https://github.com/areybra/STE100/releases).

## Batas

- Skill ini adaptasi prinsip ASD-STE100, bukan standar resmi Bahasa Indonesia.
- Jangan sebut output "bersertifikat STE" atau "sesuai penuh ASD-STE100".
- Tidak ada kamus resmi ASD-STE100 untuk Bahasa Indonesia. Glosarium skill ini pilihan istilah yang konsisten.

# Contoh STE100 Indonesia

## 1. Prosedur

Buruk:

> Sebelum menjalankan perintah tersebut, pastikan terlebih dahulu bahwa seluruh dependensi yang dibutuhkan oleh proyek telah terpasang dengan benar agar tidak terjadi error saat proses build berlangsung.

Baik:

> Pasang dependensi proyek terlebih dahulu. Setelah itu, jalankan proses build.

## 2. Deskripsi

Buruk:

> Penggunaan caching pada layer ini bertujuan untuk meningkatkan performa aplikasi dengan cara menyimpan hasil query yang sering diakses sehingga waktu respons menjadi lebih cepat.

Baik:

> Layer ini memakai cache untuk menyimpan hasil query yang sering dipakai. Cache mempercepat waktu respons.

## 3. Peringatan

Buruk:

> Perlu diperhatikan bahwa tindakan penghapusan direktori tersebut bersifat permanen dan tidak dapat dibatalkan, sehingga disarankan untuk melakukan backup terlebih dahulu.

Baik:

> Hati-hati: `rm -rf` menghapus direktori secara permanen. Buat backup sebelum menjalankan perintah ini.

## 4. Referensi kabur

Buruk:

> Jika nilainya tidak sesuai, ubah konfigurasi tersebut dan jalankan ulang prosesnya.

Baik:

> Jika `timeout` tidak sesuai, ubah nilai `timeout` di `opencode.json`. Setelah itu, jalankan ulang OpenCode.

## 5. Istilah konsisten

Buruk:

> Buka berkas konfigurasi, lalu ubah file tersebut dan simpan berkasnya.

Baik:

> Buka file konfigurasi. Ubah isi file itu. Simpan file tersebut.

## 6. Troubleshooting

Buruk:

> Kemungkinan besar hal tersebut disebabkan oleh konfigurasi yang kurang tepat pada file konfigurasi yang Anda miliki sehingga proses koneksi tidak dapat berjalan sebagaimana mestinya.

Baik:

> MCP gagal terhubung karena konfigurasi tidak valid. Periksa `opencode.json`. Setelah itu, jalankan `opencode mcp list`.

## 7. Hemat token

Buruk:

> Tentu! Saya akan membantu Anda menjelaskan cara memeriksa MCP yang terhubung. Seperti yang Anda ketahui, MCP adalah singkatan dari Model Context Protocol. Untuk memeriksa MCP yang terhubung, Anda dapat menjalankan perintah `opencode mcp list`, lalu Anda perlu memeriksa status setiap server yang ada dan memastikan bahwa semuanya telah terhubung dengan benar.

Baik:

> Jalankan `opencode mcp list`. Periksa status setiap server. Server aktif menampilkan `connected`.

## 8. Prosedur panjang: memeriksa koneksi MCP

Buruk:

> Sebelum Anda memulai proses pemeriksaan terhadap seluruh server MCP yang terpasang pada lingkungan OpenCode Anda, pastikan terlebih dahulu bahwa layanan OpenCode telah berjalan dengan normal dan konfigurasi yang terdapat pada berkas `opencode.json` telah valid, kemudian jalankan perintah `opencode mcp list` untuk melihat daftar server, dan apabila terdapat server yang statusnya tidak terhubung maka periksa kembali konfigurasi server tersebut, lalu setelah itu restart layanan OpenCode agar perubahan konfigurasi dapat diterapkan dengan semestinya.

Baik:

> Tujuan prosedur ini: memeriksa koneksi MCP dan memperbaiki server yang gagal terhubung.
>
> 1. Pastikan layanan OpenCode berjalan. Jika layanan belum berjalan, jalankan `opencode service start`.
> 2. Periksa format JSON `opencode.json`.
> 3. Jalankan `opencode mcp list`.
> 4. Periksa status setiap server. Server aktif menampilkan `connected`.
> 5. Jika ada server yang gagal, buka konfigurasi server yang gagal di `opencode.json`.
> 6. Perbaiki nilai yang tidak valid. Simpan file konfigurasi.
> 7. Jalankan `opencode service restart`.
> 8. Jalankan `opencode mcp list` lagi. Pastikan semua server menampilkan `connected`.
>
> Jika server masih gagal, periksa log di `~/.local/share/opencode/log/opencode.log`. Cari pesan error pada server yang gagal.

## 9. Troubleshooting panjang: startup MCP timeout

Buruk:

> Berdasarkan pemeriksaan yang telah dilakukan, kemungkinan besar permasalahan yang sedang terjadi pada server MCP tersebut disebabkan karena proses startup yang memakan waktu terlalu lama sehingga melebihi batas timeout yang telah ditentukan, oleh karena itu sebaiknya Anda mencoba untuk melakukan restart pada layanan OpenCode terlebih dahulu dan memeriksa kembali konfigurasi yang ada.

Baik:

> ## Gejala
>
> `opencode mcp list` menampilkan `serena` dengan status `failed`. Log menampilkan `MCP error -32001: Request timed out`.
>
> ## Penyebab yang perlu diperiksa
>
> - Proyek besar membuat pemindaian LSP lambat.
> - Proses Serena lain masih berjalan.
> - Batas `timeout.startup` terlalu kecil.
>
> ## Perbaikan
>
> 1. Periksa proses Serena yang masih berjalan. Jika ada proses aktif, hentikan proses itu.
> 2. Buka `opencode.json`.
> 3. Ubah `timeout.startup` menjadi `60000`.
> 4. Simpan `opencode.json`.
> 5. Jalankan `opencode service restart`.
> 6. Jalankan `opencode mcp list`.
>
> ## Verifikasi
>
> Serena harus menampilkan `connected`. Jika masih gagal, kumpulkan 20 baris terakhir log Serena.

## 10. Penjelasan panjang: skill, plugin, dan command

Buruk:

> Pada dasarnya, di dalam OpenCode terdapat beberapa mekanisme ekstensi yang sering kali membingungkan pengguna, yaitu skill, plugin, dan command, di mana ketiganya memiliki peran yang berbeda-beda namun sering dianggap sama karena semuanya dapat menambah kemampuan agen, sehingga penting bagi pengguna untuk memahami perbedaan di antara ketiganya sebelum mulai menggunakannya.

Baik:

> OpenCode punya tiga mekanisme ekstensi: skill, plugin, dan command. Ketiganya menambah kemampuan agen, tetapi dipicu dengan cara berbeda.
>
> - **Skill** berisi panduan dan prosedur. Agent memuat skill saat tugas cocok dengan deskripsi skill. Skill tidak berjalan sendiri.
> - **Plugin** menambah kode dan hook ke OpenCode. Plugin aktif saat OpenCode mulai berjalan.
> - **Command** adalah pintasan untuk pengguna. Pengguna memanggil command untuk menjalankan prompt atau aksi tertentu.
>
> | Mekanisme | Dipicu oleh | Cocok untuk |
> |---|---|---|
> | Skill | Agent saat tugas cocok | Panduan, aturan, prosedur |
> | Plugin | Startup OpenCode | Integrasi, hook, fitur baru |
> | Command | Pengguna | Aksi berulang |

## 11. Code review panjang

Buruk:

> Setelah saya melakukan peninjauan terhadap kode tersebut, saya menemukan bahwa terdapat potensi masalah pada fungsi `isExpired` yang menggunakan operator `<` untuk membandingkan `expiresAt` dengan `Date.now()`, sehingga mungkin saja token yang sudah kedaluwarsa masih dianggap valid pada kondisi tertentu, dan oleh karena itu sebaiknya Anda mempertimbangkan untuk mengganti operator tersebut dengan `<=` serta menambahkan pengujian yang sesuai.

Baik:

> ## Temuan
>
> **Tinggi:** `isExpired` memakai `<`. Jika kontrak token menyatakan token kedaluwarsa pada `expiresAt`, token yang kedaluwarsa tepat waktu masih dianggap valid.
>
> ## Bukti
>
> ```ts
> return token.expiresAt < Date.now();
> ```
>
> ## Dampak
>
> Penyerang dapat memakai token sedikit lebih lama dari masa berlakunya. Selisih waktunya kecil. Namun, pemeriksaan batas harus konsisten dengan kontrak token.
>
> ## Perbaikan
>
> Ubah perbandingan menjadi `<=`:
>
> ```ts
> return token.expiresAt <= Date.now();
> ```
>
> ## Verifikasi
>
> Tambahkan tes untuk `expiresAt === now`. Tes harus mengembalikan `true`.

## 12. Dokumentasi: README singkat

Buruk:

> Pada dasarnya, alat ini merupakan sebuah alat yang dapat digunakan oleh pengguna untuk melakukan pemeriksaan terhadap status seluruh server MCP yang terpasang pada lingkungan OpenCode Anda, di mana untuk dapat menggunakannya pengguna perlu terlebih dahulu memastikan bahwa OpenCode telah terpasang, kemudian menjalankan perintah `opencode mcp list` dan memeriksa hasilnya.

Baik:

> # Pemeriksa MCP
>
> Alat ini memeriksa status server MCP di OpenCode. Alat ini memakai perintah bawaan OpenCode.
>
> ## Prasyarat
>
> - OpenCode 2.6.7 atau lebih baru.
>
> ## Langkah
>
> 1. Jalankan `opencode mcp list`.
> 2. Periksa status setiap server.
>
> ## Verifikasi
>
> Server aktif menampilkan `connected`.
>
> ## Troubleshooting
>
> - **Gejala:** server menampilkan `failed`. **Penyebab:** konfigurasi atau dependensi tidak valid. **Perbaikan:** perbaiki konfigurasi server. Jalankan ulang OpenCode.
>
> ## Referensi
>
> - [Troubleshooting](#troubleshooting)

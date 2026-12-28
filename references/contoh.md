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

# Petualangan Melewati Labirin Beracun

Game pembelajaran Biologi kelas X/Fase E tentang **daur lisogenik bakteriofag**. Dibuat sebagai web statis menggunakan HTML, CSS, dan JavaScript dalam satu file.

## Menjalankan di komputer

1. Unduh atau clone repositori ini.
2. Buka `index.html` menggunakan browser modern (Chrome, Edge, Firefox, atau Safari).
3. Tidak perlu instalasi, server, maupun koneksi internet.

## Deploy ke GitHub Pages

1. Buat repositori baru di GitHub.
2. Unggah `index.html` dan `README.md` ke direktori utama (root) repositori.
3. Buka **Settings → Pages**.
4. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses publikasi selesai. GitHub akan menampilkan alamat situs pada halaman Pages.

## Cara bermain

- Masukkan nama dua kelompok.
- Kelompok pertama bermain, kemudian kelompok kedua mendapat giliran.
- Setiap kelompok memiliki waktu maksimal 2 menit per giliran.
- Gerakkan karakter dengan tombol panah atau WASD. Pada HP, gunakan tombol arah di layar.
- Ambil simbol DNA 🧬, hindari ranjau ☣, lalu dekati pintu keluar untuk membuka tantangan.
- Jawaban benar menambah skor. Setelah enam level, giliran kelompok berakhir.
- Kelompok dengan skor tertinggi menjadi pemenang.

## Materi yang dicakup

1. Adsorpsi
2. Penetrasi
3. Integrasi DNA virus menjadi profag
4. Replikasi profag dan pewarisan saat pembelahan bakteri
5. Induksi menuju daur litik
6. Bonus: sintesis, perakitan, dan lisis pada daur litik

**Catatan konsep:** sintesis, perakitan, dan lisis adalah tahapan daur litik, bukan tahapan utama fase lisogenik. Pada daur lisogenik, DNA virus terintegrasi sebagai profag dan ikut digandakan ketika DNA bakteri bereplikasi.

## Berkas

- `index.html` — seluruh kode game (HTML, CSS, dan JavaScript).
- `README.md` — petunjuk penggunaan dan deployment.

## Kustomisasi

Untuk mengubah pertanyaan, skor, dan penjelasan, edit array `levels` di dalam bagian JavaScript pada `index.html`. Untuk mengubah tata letak labirin, edit array `maps`.

# Bahan Presentasi Acumalaka Tracker

## Slide 1 — Judul

**Acumalaka Tracker: Aplikasi Pencatat Pengeluaran Mahasiswa**

- Mata kuliah: Dasar Pemrograman
- Nama kelompok: [isi nama kelompok]
- Anggota: [isi nama anggota]

## Slide 2 — Latar Belakang

- Mahasiswa memiliki berbagai kebutuhan rutin, seperti makanan, transportasi, internet, tempat tinggal, dan keperluan kuliah.
- Pengeluaran yang tidak dicatat dapat menyulitkan mahasiswa mengetahui jumlah uang yang telah digunakan.
- Catatan manual dapat menyulitkan pengguna saat menghitung total dan melihat kembali pengeluaran bulan sebelumnya.
- Diperlukan aplikasi yang membantu pencatatan dan pemantauan anggaran secara lebih teratur.

## Slide 3 — Tujuan dan Manfaat

**Tujuan**

- Membantu mahasiswa mencatat pengeluaran berdasarkan kategori.
- Membantu pengguna menentukan batas anggaran bulanan dan memantau penggunaannya.
- Menyediakan riwayat pengeluaran bulan sebelumnya.
- Menerapkan pemrograman Python dalam pembuatan program berbasis web.

**Manfaat**

- Pengguna dapat melihat total pengeluaran dan sisa anggaran.
- Catatan transaksi tersusun berdasarkan kategori dan tanggal.
- Riwayat pengeluaran dapat ditinjau dan dicetak.
- Kelompok mendapat pengalaman menghubungkan backend, antarmuka web, dan basis data.

## Slide 4 — Gambaran Umum Aplikasi

- Acumalaka Tracker adalah aplikasi pencatat pengeluaran berbasis web.
- Pengguna membuat akun atau masuk menggunakan username dan password.
- Data anggaran dan transaksi disimpan berdasarkan akun pengguna.
- Halaman ringkasan menampilkan anggaran, total pengeluaran, sisa anggaran, dan progres pemakaian.
- Transaksi hanya dapat dicatat untuk bulan berjalan; transaksi bulan sebelumnya tersedia di menu Riwayat.

## Slide 5 — Fitur Utama

- **Akun pengguna:** pendaftaran, login, dan logout.
- **Anggaran bulanan:** pengguna dapat menentukan atau mengubah batas pengeluaran.
- **Pencatatan transaksi:** mencatat nama, nominal, kategori, dan tanggal transaksi.
- **Kategori:** makanan, internet dan pulsa, transportasi, hiburan, tempat tinggal, kuliah, belanja, kesehatan, dan lainnya.
- **Ringkasan progres:** status aman, hati-hati, atau melebihi batas.
- **Riwayat bulanan:** melihat ringkasan, rincian kategori, dan daftar transaksi serta mencetak laporan.
- **Tema dan tampilan responsif:** pilihan tema terang/gelap dan tata letak yang menyesuaikan ukuran layar.

## Slide 6 — Teknologi yang Digunakan

- **Python:** bahasa pemrograman backend.
- **Flask:** framework Python untuk menangani halaman dan permintaan aplikasi.
- **HTML:** menyusun struktur halaman.
- **CSS:** mengatur tampilan dan tata letak, termasuk untuk perangkat mobile.
- **JavaScript:** menangani interaksi halaman dan komunikasi dengan backend.
- **SQLite:** basis data saat aplikasi dijalankan secara lokal.
- **PostgreSQL:** basis data untuk konfigurasi deployment yang menggunakan `DATABASE_URL`.

## Slide 7 — Alur Kerja Program

1. Pengguna mendaftar atau login.
2. Backend memeriksa data akun dan membuat sesi login jika berhasil.
3. Aplikasi mengambil anggaran dan transaksi milik pengguna untuk bulan berjalan.
4. Pengguna dapat menambahkan transaksi atau memperbarui anggaran.
5. Backend memvalidasi data sebelum menyimpannya ke basis data.
6. Aplikasi memperbarui ringkasan pengeluaran berdasarkan data yang tersimpan.
7. Pengguna dapat membuka riwayat untuk meninjau bulan sebelumnya.

## Slide 8 — Logika Perhitungan

- Total pengeluaran = jumlah nominal semua transaksi pada bulan berjalan.
- Sisa anggaran = anggaran bulanan − total pengeluaran.
- Persentase pemakaian = total pengeluaran ÷ anggaran bulanan × 100%.
- Status:
  - **Aman:** pemakaian kurang dari 75%.
  - **Hati-hati:** pemakaian sekurang-kurangnya 75% dan kurang dari 100%.
  - **Melebihi batas:** pemakaian mencapai atau melebihi 100%.
- Jika sisa anggaran bernilai negatif, berarti pengeluaran sudah melebihi batas.

## Slide 9 — Validasi dan Pengelolaan Data

- Username dibatasi pada format dan panjang tertentu.
- Password harus memenuhi panjang minimum dan disimpan sebagai hash.
- Nominal transaksi dan anggaran harus berupa rupiah bulat yang lebih besar dari nol.
- Kategori transaksi harus berasal dari daftar kategori yang tersedia.
- Backend menolak transaksi dengan tanggal di luar bulan berjalan.
- Data transaksi dan anggaran dikaitkan dengan pengguna yang sedang login.

## Slide 10 — Contoh Pseudocode Transaksi

```text
INPUT nama, nominal, kategori, tanggal

JIKA data tidak lengkap atau nominal tidak valid
    TAMPILKAN pesan kesalahan
SELAIN JIKA kategori tidak tersedia
    TAMPILKAN pesan kesalahan kategori
SELAIN JIKA tanggal bukan bulan berjalan
    TAMPILKAN pesan kesalahan tanggal
LAINNYA
    SIMPAN transaksi untuk pengguna yang sedang login
    PERBARUI ringkasan pengeluaran
    TAMPILKAN pesan berhasil
AKHIR JIKA
```

## Slide 11 — Rencana Demonstrasi

- Tampilkan halaman login dan pendaftaran.
- Masuk ke akun demonstrasi.
- Tunjukkan ringkasan anggaran dan progres pengeluaran.
- Tambahkan transaksi dengan kategori dan nominal.
- Tunjukkan perubahan total pengeluaran dan status anggaran.
- Buka menu Riwayat dan tunjukkan opsi cetak jika tersedia datanya.

**Catatan:** gunakan akun demonstrasi dan jangan tampilkan password, connection string, atau informasi rahasia lainnya saat presentasi.

## Slide 12 — Kesimpulan dan Pengembangan

**Kesimpulan**

- Acumalaka Tracker membantu mencatat dan memantau pengeluaran mahasiswa melalui aplikasi web.
- Proyek menerapkan Python dan Flask sebagai backend serta HTML, CSS, dan JavaScript sebagai antarmuka.
- Validasi data dan penyimpanan berbasis akun membantu menjaga agar catatan pengguna terkelola dengan baik.

**Pengembangan selanjutnya**

- Menambahkan fitur mengubah dan menghapus transaksi.
- Menambahkan grafik dan filter periode pengeluaran.
- Mengembangkan pengaturan profil yang tersimpan bersama akun.
- Menambahkan pengingat ketika pengeluaran mendekati batas anggaran.

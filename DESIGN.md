# DESIGN.md — Acumalaka Tracker

## 1. Tujuan & Batasan Desain
Dokumen ini menjadi acuan penyempurnaan antarmuka **Acumalaka Tracker** (aplikasi pencatatan anggaran dan pengeluaran bulanan mahasiswa berbasis Flask + HTML/CSS/JS).

Prinsip utama:
- **Pertahankan identitas warna biru yang ada** agar selaras dengan materi presentasi dan dokumentasi proyek.
- **Tingkatkan karakter finansial, kontras, dan hierarki visual** tanpa menambah elemen dekoratif berlebihan atau efek visual generik.
- **Gunakan copywriting yang ringkas, lugas, dan profesional** (hindari sapaan berlebihan atau kalimat *filler* yang terasa seperti template AI).
- **Fokus pada lapisan UI (`index.html`, `styles.css`, serta penyesuaian rendering/atribut UI di `app.js` jika diperlukan).** Jangan mengubah route API, logika validasi, skema database, atau pengujian di `tests/test_app.py` kecuali benar-benar dibutuhkan untuk menghubungkan elemen UI yang sama fungsinya.

---

## 2. Identitas Warna & Kontras
Warna utama tetap berbasis biru dengan penyesuaian nilai kontras, permukaan (*surface*), dan garis batas (*border*) agar nyaman di *Light Mode* maupun *Dark Mode*.

### Light Mode
- **Latar belakang aplikasi:** netral terang keabu-abuan lembut (bukan putih menyilaukan) agar kartu putih menonjol secara halus.
- **Permukaan kartu / panel:** putih bersih dengan *border* tipis netral yang konsisten.
- **Aksen biru utama:** biru tegas untuk tombol aksi utama (`+ Tambah pengeluaran`), indikator aktif, dan progres anggaran. Pastikan teks putih di atas tombol biru memiliki rasio kontras yang jelas dan mudah dibaca.
- **Teks:** abu-abu arang/gelap untuk judul dan angka utama; abu-abu sedang untuk label dan metadata.

### Dark Mode
- **Latar belakang aplikasi:** *slate/navy* gelap yang tenang dan konsisten antara *sidebar*, *topbar*, dan area konten.
- **Permukaan kartu / panel:** sedikit lebih terang dari latar belakang utama dengan *border* halus agar batas antar-kartu jelas.
- **Aksen biru utama di Dark Mode:** hindari biru pastel pucat yang membuat teks putih di dalamnya kurang kontras. Gunakan biru yang cukup pekat/terukur atau atur warna teks/border tombol agar kontrasnya tegas dan konsisten dengan *Light Mode*.
- **Teks:** putih gading/terang untuk angka dan judul; abu-abu muda terukur untuk label sekunder.

### Status Anggaran (Makna Finansial)
Gunakan pembedaan status yang tegas dan konsisten di kedua tema:
- **Aman (< 75%):** nada netral/tenang yang informatif.
- **Hati-hati (75% – < 100%):** nada peringatan terukur (amber/kuning-oranye) agar pengguna sadar batas anggaran mendekati habis.
- **Melebihi batas (>= 100%):** nada kritis/peringatan tegas (merah/coral) untuk menunjukkan kelebihan pengeluaran secara jelas.

---

## 3. Tipografi & Karakter Angka Finansial
- **Angka selalu menggunakan `font-variant-numeric: tabular-nums`:** terapkan pada seluruh nominal Rupiah (`Rp ...`), persentase (`0%`, `53%`, `80%`, `105%`), jumlah transaksi, dan tanggal agar angka sejajar rapi secara vertikal.
- **Hierarki angka:** nominal utama (`Rp 1.500.000`, `Rp 0`, sisa anggaran) tampil paling dominan dengan bobot tebal dan ukuran jelas; label dan satuan pendukung berukuran lebih kecil dan lebih redup.
- **Konsistensi label:** gunakan istilah finansial yang seragam di seluruh halaman (misalnya `Batas anggaran`, `Terpakai`, `Sisa anggaran`, `Persentase pemakaian`).

---

## 4. Gaya Bahasa (Copywriting)
Gunakan bahasa Indonesia yang singkat, jelas, dan fungsional:
- **Hindari** frasa sapaan berlebihan atau kalimat motivasi panjang (seperti `"SELAMAT DATANG KEMBALI"`, `"Halo, marcel!"`, `"Atur uang, jalani kuliah dengan tenang"`, atau `"Sedikit demi sedikit..."`).
- **Gunakan** label dan deskripsi singkat yang langsung menjelaskan fungsi bagian tersebut, contohnya:
  - Ringkasan keuangan -> *"Ringkasan pengeluaran dan batas anggaran bulan berjalan."*
  - Riwayat transaksi -> *"Daftar transaksi pada bulan berjalan."*
  - Anggaran bulanan -> *"Atur batas pengeluaran dan pantau sisa dana bulan ini."*
  - Kategori pengeluaran -> *"Rincian pengeluaran berdasarkan 9 kategori."*
  - Riwayat bulanan -> *"Arsip dan cetak laporan bulan sebelumnya."*

---

## 5. Layout, Navigasi & Responsivitas (Desktop & Mobile)

### Desktop
- **Sidebar kiri:** berisi identitas brand `Acumalaka Tracker.`, daftar menu utama (`Ringkasan`, `Transaksi`, `Anggaran`, `Kategori`, `Riwayat`), serta blok info akun & tombol keluar yang rapi tanpa kartu tip tambahan yang memecah fokus.
- **Topbar:** tetap bersih dan tidak menumpuk terlalu banyak elemen padat. Kelompokkan navigasi bulan/periode, info pengguna, kontrol tema, dan aksi utama secara teratur dengan jarak yang cukup.
- **Grid Ringkasan:** tiga kartu metrik utama di baris atas, diikuti bagian progres/ritme anggaran dan rincian kategori, lalu transaksi terakhir di bawah.

### Mobile & Drawer Sidebar
Perbaikan utama yang wajib diterapkan pada tampilan *mobile*:
1. **Hapus duplikasi logo di menu mobile:** saat *drawer* / menu *mobile* terbuka, ikon huruf `A` hanya muncul sekali di *header* atas, tidak muncul ganda di dalam panel menu.
2. **Rapikan header & kontrol mobile:** pastikan nama pengguna, label bulan, tombol navigasi bulan, tombol tema, dan notifikasi tidak saling berdesakan atau terpotong; rapikan posisi tombol panah agar tidak terlihat janggal di sebelah teks bulan.
3. **Backdrop & overlay menu mobile:** saat menu navigasi *mobile* dibuka, tampilkan *backdrop* gelap semi-transparan di atas konten utama dan panel navigasi yang terstruktur rapi (bukan kotak mengambang yang menumpuk bagian bawah kartu tanpa fokus yang jelas).
4. **Akses navigasi mobile yang nyaman:** gunakan *slide-over drawer* yang bersih dengan tombol tutup (`X`) yang jelas dan/atau navigasi yang mudah dijangkau satu tangan tanpa membuat *layout* meluber ke samping (`overflow-x: hidden`).

---

## 6. Aturan Keamanan Implementasi Bertahap
- Kerjakan perubahan **satu fase per sesi**.
- Setelah setiap fase selesai, pastikan halaman tetap dapat dimuat tanpa error konsol dan seluruh fitur yang sudah ada tetap berfungsi.
- Jangan mengubah endpoint `/api/...`, struktur JSON, logika autentikasi, atau berkas pengujian.
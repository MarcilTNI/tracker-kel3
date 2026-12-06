# PERSIAPAN PRESENTASI ACUMALAKA TRACKER

Dokumen ini disusun agar dapat menjelaskan aplikasi secara utuh, tidak hanya membaca isi slide. Penjelasan mengacu pada implementasi aktual di `app.py`, `index.html`, `app.js`, `styles.css`, `requirements.txt`, dan `tests/test_app.py`.

## 1. Pembuka singkat

**Kalimat pembuka yang direkomendasikan:**

"Acumalaka Tracker adalah aplikasi pencatatan keuangan mahasiswa yang kami bangun dengan Python dan Flask. Aplikasi ini membantu mencatat pengeluaran, mengatur batas anggaran bulanan, melihat penggunaan anggaran, mengelompokkan transaksi berdasarkan kategori, serta membuka dan mencetak riwayat bulan sebelumnya. Kami menggabungkan frontend HTML, CSS, dan JavaScript dengan API Flask dan basis data SQLite atau PostgreSQL."

**Tujuan 30 detik:**

Masalah utama yang diselesaikan adalah mahasiswa sering tidak mengetahui ke mana uangnya digunakan dan berapa sisa dana yang masih tersedia. Aplikasi menyediakan satu tempat untuk mencatat transaksi, menetapkan anggaran, melihat status penggunaan anggaran, dan meninjau kebiasaan pengeluaran.

---

## 2. Penjelasan setiap slide

### Slide 1 - Latar Belakang & Masalah

Mahasiswa memiliki kebutuhan rutin yang beragam, misalnya:

- makanan;
- transportasi;
- internet dan pulsa;
- tempat tinggal;
- kebutuhan kuliah;
- hiburan, belanja, dan kesehatan.

Masalahnya, pencatatan yang tidak teratur membuat pengguna sulit mengetahui total pengeluaran dan sisa dana. Literasi keuangan sejak dini membantu pengguna membentuk kebiasaan mencatat, mengevaluasi pengeluaran, dan menyusun anggaran berikutnya.

Acumalaka Tracker menjawab kebutuhan itu dengan menyediakan pencatatan transaksi, pengaturan batas bulanan, ringkasan penggunaan dana, filter kategori, dan riwayat bulanan dalam satu aplikasi.

**Satu kalimat penutup:**

"Dengan kata lain, aplikasi ini tidak hanya mencatat pengeluaran, tetapi juga memberi informasi apakah kondisi keuangan pengguna masih aman atau sudah mendekati batas."

### Slide 2 - Tujuan & Manfaat Proyek

Tujuan utama aplikasi:

1. memudahkan pencatatan pengeluaran;
2. menetapkan batas anggaran bulanan;
3. menampilkan total terpakai, sisa anggaran, persentase, dan status;
4. mengelompokkan transaksi ke sembilan kategori;
5. menampilkan dan mencetak riwayat bulan sebelumnya.

Manfaat bagi pengguna:

- membentuk kebiasaan mencatat;
- mengenali kategori pengeluaran terbesar;
- mengevaluasi pola belanja;
- menyusun batas anggaran bulan berikutnya.

Manfaat bagi tim:

- mempraktikkan logika Python;
- mempraktikkan framework Flask;
- melatih validasi input;
- menghubungkan frontend, backend, dan database;
- bekerja dalam pembagian tugas dan integrasi.

Teknologi yang digunakan:

- Python sebagai bahasa pemrograman backend;
- Flask sebagai web framework dan penyedia API;
- HTML untuk struktur halaman;
- CSS untuk tampilan dan responsivitas;
- JavaScript untuk interaksi dan pemanggilan API;
- SQLite untuk data lokal;
- PostgreSQL sebagai pilihan database deployment.

### Slide 3 - Gambaran Umum & Arsitektur Teknologi

Alur arsitektur aplikasi:

```text
Browser
  -> HTML/CSS/JavaScript
  -> permintaan HTTP/API
  -> Flask di app.py
  -> validasi dan logika
  -> SQLite atau PostgreSQL
  -> JSON kembali ke browser
  -> tampilan diperbarui oleh JavaScript
```

Frontend `index.html` membuat struktur UI, `styles.css` mengatur responsivitas dan tema, sedangkan `app.js` mengatur interaksi, pemanggilan endpoint, dan penyajian data.

Backend `app.py` mengatur route API, validasi, autentikasi, sesi, perhitungan ringkasan, serta akses database.

Database lokal adalah `instance/rapi.sqlite3`. Jika environment variable `DATABASE_URL` tersedia, aplikasi menggunakan PostgreSQL. Pada Vercel, aplikasi mengharuskan `DATABASE_URL` dan `RAPI_SECRET_KEY`.

Isolasi data dilakukan melalui `user_id`. Setiap transaksi dan anggaran disimpan dengan pemilik akun. Endpoint dilindungi oleh pemeriksaan session sebelum data dapat diakses.

### Slide 4 - Fitur Utama & Kategori Pengeluaran

Fitur akun:

- daftar akun;
- masuk dan keluar;
- username unik;
- password disimpan sebagai hash;
- sesi login;
- data terpisah antarapengguna.

Aturan anggaran:

- berupa angka bulat rupiah;
- harus bernilai lebih besar dari nol;
- nilai default Rp1.500.000;
- jika bulan baru belum memiliki anggaran, aplikasi mencari anggaran bulan terdekat sebelumnya;
- jika belum ada anggaran sebelumnya, digunakan nilai default;
- pengguna dapat mengubah anggaran bulan berjalan.

Aturan transaksi:

- nama wajib diisi dan maksimal 60 karakter;
- nominal berupa bilangan bulat positif;
- kategori harus termasuk daftar resmi;
- tanggal harus valid;
- tanggal hanya boleh berada pada bulan berjalan.

Kategori yang tersedia:

1. Makanan - `food`
2. Internet & Pulsa - `internet`
3. Transportasi - `transport`
4. Hiburan - `entertainment`
5. Tempat Tinggal - `housing`
6. Kuliah - `college`
7. Belanja - `shopping`
8. Kesehatan - `health`
9. Lainnya - `other`

Status anggaran dihitung berdasarkan persentase pemakaian:

- Aman: persentase `< 75%`;
- Hati-hati: persentase `>= 75%` dan `< 100%`;
- Melebihi batas: persentase `>= 100%`.

### Slide 5 - Alur Logika Utama

**1. Daftar akun**

Username dinormalisasi menjadi huruf kecil. Format username harus:

- 3 sampai 30 karakter;
- hanya huruf, angka, titik, garis bawah, atau tanda hubung.

Password harus 8 sampai 128 karakter. Password tidak disimpan langsung, melainkan dibuat menjadi hash menggunakan `generate_password_hash(..., method="scrypt")`.

**2. Login**

Username dicari dengan hasil lowercase dan strip. Password diverifikasi dengan `check_password_hash()`. Jika cocok, session menyimpan `user_id`.

**3. Muat ringkasan**

Backend menghitung:

- jumlah transaksi bulan berjalan;
- total pengeluaran dengan `COUNT(*)` dan `COALESCE(SUM(amount), 0)`;
- anggaran bulan berjalan;
- daftar transaksi bulan berjalan;
- daftar bulan riwayat yang memiliki transaksi.

**4. Tambah transaksi**

Frontend memeriksa kelengkapan form dan bulan tanggal. Backend tetap memvalidasi payload agar data tidak bisa disisipkan langsung melalui API.

**5. Ubah anggaran**

Anggaran disimpan sebagai satu record untuk kombinasi `user_id` dan `month`. SQL menggunakan `ON CONFLICT ... DO UPDATE` agar satu akun hanya memiliki satu anggaran untuk bulan yang sama.

**6. Riwayat**

Riwayat hanya mencakup bulan yang lebih awal dari bulan berjalan. Aplikasi mengelompokkan transaksi berdasarkan kategori dan menampilkan detail transaksi.

### Slide 6 - Implementasi Autentikasi & Validasi

Endpoint autentikasi:

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/session`

Login mencari akun berdasarkan username yang sudah dinormalisasi. Password tidak diperiksa melalui SQL atau dibandingkan sebagai teks biasa; password diverifikasi terhadap hash yang tersimpan.

Session Flask menyimpan `user_id`, bukan menyimpan seluruh data akun di browser. Cookie session ditandai HTTPOnly dan SameSite=Lax. Pada Vercel atau konfigurasi secure, cookie juga ditandai secure.

`parse_transaction()` melakukan validasi backend:

- payload harus berupa objek JSON;
- nama harus teks, tidak kosong, dan maksimal 60 karakter;
- kategori harus ada di `CATEGORIES`;
- tanggal harus dalam format ISO `YYYY-MM-DD`;
- tanggal harus benar-benar valid;
- bulan tanggal harus sama dengan bulan berjalan;
- nominal harus bilangan bulat dan lebih besar dari nol.

Validasi frontend dan backend sama-sama diperlukan. Validasi frontend memperbaiki pengalaman pengguna, sedangkan validasi backend melindungi API dari permintaan yang dibuat tidak melalui formulir.

### Slide 7 - Implementasi Transaksi, Anggaran & Riwayat

Endpoint utama:

- `GET /api/dashboard`
- `POST /api/transactions`
- `PUT /api/budget`
- `GET /api/history`
- `GET /api/history/<month>`

Saat transaksi ditambahkan:

1. session memastikan pengguna sudah login;
2. payload divalidasi oleh `parse_transaction`;
3. transaksi disimpan beserta `user_id`;
4. database mengembalikan `id`;
5. respons JSON dikirim ke frontend;
6. JavaScript menambahkan transaksi ke state dan memperbarui tampilan.

Saat dashboard dibuka:

1. bulan berjalan diperoleh dari `date.today()`;
2. ringkasan dihitung;
3. daftar transaksi bulan berjalan dimuat;
4. daftar bulan riwayat dimuat;
5. respons JSON ditampilkan oleh JavaScript.

Saat riwayat dibuka:

1. backend mencari bulan yang mempunyai transaksi dan lebih kecil dari bulan berjalan;
2. detail bulan dipilih melalui dropdown;
3. transaksi dibaca dan dikelompokkan berdasarkan kategori;
4. laporan ditampilkan;
5. tombol cetak memanggil `window.print()`.

### Slide 8 - Riwayat Bulanan & Cetak Laporan

Transaksi tidak dapat dibuat untuk bulan yang sudah lewat atau bulan berikutnya. Dengan demikian, riwayat terbentuk secara alami setelah bulan berganti.

Riwayat menampilkan:

- bulan laporan;
- batas anggaran;
- total pengeluaran;
- jumlah transaksi;
- sisa atau kelebihan anggaran;
- total per kategori;
- daftar transaksi lengkap.

Cetak memakai fitur dialog cetak browser. CSS `@media print` menyembunyikan sidebar, topbar, tombol aksi, ringkasan dashboard, dan komponen lain yang tidak relevan, kemudian menampilkan konten riwayat sebagai laporan.

Pengguna dapat memilih:

- printer untuk mencetak kertas;
- "Save as PDF" untuk menyimpan laporan digital.

### Slide 9 - Kesimpulan & Saran Pengembangan

Kesimpulan:

"Acumalaka Tracker membantu mahasiswa mencatat pengeluaran, menentukan batas anggaran, memantau status penggunaan dana, dan meninjau riwayat pengeluaran. Di sisi pembelajaran, proyek ini mengintegrasikan Python, Flask, HTML, CSS, JavaScript, session, validasi, dan basis data."

Pengembangan berikutnya:

- tambah fitur ubah dan hapus transaksi;
- tampilkan grafik visualisasi;
- tambahkan rentang waktu mingguan atau tahunan;
- simpan profil pada database agar lintas perangkat;
- tambahkan notifikasi atau pengingat anggaran;
- lakukan pengujian keamanan dan usability;
- uji responsivitas pada perangkat yang lebih beragam;
- tambahkan backup dan pemulihan data.

---

## 3. Alur demo presentasi

Urutan demo yang direkomendasikan:

1. Jalankan aplikasi dengan `python app.py`.
2. Buka `http://127.0.0.1:5000`.
3. Daftar akun baru.
4. Tunjukkan bahwa dashboard awal memiliki transaksi kosong dan anggaran default Rp1.500.000.
5. Ubah anggaran, misalnya Rp2.000.000.
6. Tambah beberapa transaksi pada bulan berjalan dengan kategori berbeda.
7. Tunjukkan perubahan:
   - total pengeluaran;
   - persentase;
   - sisa anggaran;
   - pengeluaran per kategori;
   - status Aman/Hati-hati/Melebihi batas.
8. Tunjukkan filter pada halaman Transaksi.
9. Tunjukkan tema terang dan gelap.
10. Ubah ukuran layar untuk menunjukkan responsivitas.
11. Keluar, masuk dengan akun lain, dan tunjukkan data tidak tercampur.
12. Tunjukkan pengujian melalui `python -m unittest discover -s tests`.
13. Jelaskan bahwa bulan sebelumnya akan muncul pada menu Riwayat saat aplikasi dijalankan pada bulan yang berbeda.

### Contoh skenario angka

Anggaran Rp2.000.000 dengan pengeluaran:

- Makanan Rp300.000
- Transportasi Rp200.000
- Internet & Pulsa Rp150.000
- Kuliah Rp400.000

Total pengeluaran = Rp1.050.000.  
Persentase = Rp1.050.000 / Rp2.000.000 x 100 = 52,5%, dibulatkan menjadi 53%.  
Status = Aman karena di bawah 75%.

Contoh Hati-hati:

- Pengeluaran Rp1.600.000 dari anggaran Rp2.000.000;
- Persentase = 80%;
- Status = Hati-hati.

Contoh Melebihi batas:

- Pengeluaran Rp2.100.000 dari anggaran Rp2.000.000;
- Persentase = 105%;
- Sisa ditampilkan sebagai kelebihan Rp100.000;
- Status = Melebihi batas.

---

## 4. Penjelasan komponen proyek

### `app.py`

Berisi:

- konfigurasi Flask;
- konstanta kategori;
- validasi transaksi;
- konfigurasi SQLite/PostgreSQL;
- pembuatan tabel;
- fungsi ringkasan;
- fungsi daftar transaksi;
- route API;
- autentikasi;
- migrasi data lama.

Bagian yang penting untuk dijelaskan:

- `create_app()` membuat instance Flask;
- `connect_db()` memilih SQLite atau PostgreSQL;
- `initialize_database()` membuat tabel;
- `budget_for_month()` menentukan anggaran baru;
- `month_summary()` menghitung ringkasan;
- `parse_transaction()` memvalidasi transaksi;
- `require_authenticated_api()` melindungi endpoint.

### `index.html`

Berisi:

- halaman autentikasi;
- sidebar dan navigasi;
- ringkasan dashboard;
- halaman transaksi;
- halaman anggaran;
- halaman kategori;
- halaman riwayat;
- modal tambah transaksi;
- modal ubah anggaran;
- modal profil.

### `app.js`

Berisi:

- penyimpanan state frontend;
- pemanggilan API dengan `fetch`;
- perhitungan dan rendering;
- pengaturan tema;
- pengaturan profil lokal;
- navigasi antarview;
- modal;
- filter transaksi;
- migrasi data lama;
- cetak riwayat;
- inisialisasi autentikasi.

### `styles.css`

Berisi:

- desain responsif;
- variabel warna;
- tema gelap;
- layout sidebar;
- kartu ringkasan;
- progress bar;
- tabel;
- modal;
- toast;
- aturan cetak.

### `tests/test_app.py`

Berisi pengujian untuk:

- akses endpoint tanpa login;
- register dan login;
- pencegahan username duplikat;
- kredensial dengan karakter SQL;
- isolasi data antarakun;
- anggaran default;
- tambah transaksi;
- ubah anggaran;
- riwayat bulan sebelumnya;
- penolakan transaksi di luar bulan berjalan;
- migrasi data lama hanya satu kali;
- pengaturan Vercel.

---

## 5. Rumus teknis

### Total pengeluaran

```text
total = COALESCE(SUM(amount), 0)
```

Jika tidak ada transaksi, hasil penjumlahan digunakan sebagai 0, bukan `NULL`.

### Jumlah transaksi

```text
jumlah = COUNT(*)
```

### Sisa anggaran

```text
sisa = anggaran - total_pengeluaran
```

Tampilan membatasi sisa tampilan agar tidak negatif pada kartu sisa:

- jika nilai negatif, ditampilkan sebagai kelebihan anggaran;
- nilai abs diperlukan untuk menampilkan besarnya kelebihan.

### Persentase

```text
persentase = (total_pengeluaran / anggaran) * 100
```

Pada progress bar, persentase dibatasi maksimal 100% agar lebar visual tidak melampaui track. Persentase teks tetap bisa melebihi 100%.

### Status

```text
if persentase >= 100: Melebihi batas
elif persentase >= 75: Hati-hati
else: Aman
```

---

## 6. Penjelasan database

Tabel `users`:

- `id`;
- `username`;
- `password_hash`.

Tabel `budgets`:

- `user_id`;
- `month`;
- `amount`;
- kombinasi `user_id + month` sebagai primary key.

Tabel `transactions`:

- `id`;
- `user_id`;
- `name`;
- `category`;
- `amount`;
- `date`.

Relasi:

- satu user dapat memiliki banyak transaksi;
- satu user dapat memiliki banyak anggaran per bulan;
- transaksi dan anggaran dihapus apabila akun induk dihapus melalui `ON DELETE CASCADE`.

SQLite digunakan secara lokal dan PostgreSQL dipilih saat environment `DATABASE_URL` tersedia.

---

## 7. Pertanyaan umum dan jawaban

### Mengapa memakai Python?

Python memiliki sintaks yang relatif mudah dibaca dan cukup umum dipakai untuk logika backend pembelajaran. Python juga menyediakan library dan framework seperti Flask untuk membangun API dan mengelola HTTP.

### Mengapa memakai Flask?

Flask dipilih karena ringan, sederhana, dan mudah dipelajari untuk proyek skala kecil. Flask menyediakan routing, request, response, JSON, session, dan error handler tanpa memaksa struktur framework yang terlalu kompleks.

Alternatif lain bisa Django atau Express.js, tetapi untuk kebutuhan aplikasi ini Flask sudah mencukupi.

### Mengapa memakai SQLite?

SQLite tidak memerlukan server database terpisah. Cukup berupa file lokal sehingga mudah dijalankan saat pengembangan. Ini sesuai jika aplikasi dijalankan di perangkat sendiri atau untuk presentasi lokal.

### Mengapa menyediakan PostgreSQL juga?

SQLite cocok untuk pengembangan lokal, tetapi deployment ke server membutuhkan database yang lebih sesuai untuk data bersama dan perubahan environment. Karena itu aplikasi mendukung `DATABASE_URL` untuk PostgreSQL, terutama pada Vercel.

### Apakah aplikasi bisa langsung dibuka dari file HTML?

Tidak disarankan. Frontend harus dipanggil melalui Flask agar `/api/...` dapat dijangkau dengan benar. Jalankan `python app.py`, kemudian buka URL yang ditampilkan, umumnya `http://127.0.0.1:5000`.

### Bagaimana cara menjalankan aplikasi?

1. Aktifkan virtual environment.
2. Instal `requirements.txt`.
3. Jalankan `python app.py`.
4. Buka alamat server lokal di browser.

### Bagaimana frontend berkomunikasi dengan backend?

JavaScript menggunakan `fetch()` ke endpoint Flask. Backend mengembalikan JSON. JavaScript membaca respons, memperbarui state, lalu memperbarui elemen HTML.

### Apakah frontend bisa mengubah database langsung?

Tidak. Frontend tidak berkomunikasi langsung ke SQLite atau PostgreSQL. Semua perubahan melalui API Flask agar validasi dan autentikasi tetap berada di backend.

### Mengapa perlu dua lapis validasi, frontend dan backend?

Validasi frontend memberikan pesan cepat kepada pengguna. Validasi backend tetap diperlukan karena pengguna atau alat lain dapat memanggil API secara langsung.

### Apa yang terjadi jika form transaksi dikosongkan?

Browser tidak akan mengirim formulir karena atribut `required`. Pada submit JavaScript, fungsi kembali mengecek apakah nama, jumlah, kategori, dan tanggal lengkap. Jika lewat dengan permintaan manual, backend `parse_transaction()` akan menolak data yang tidak valid.

### Bagaimana jika nominal negatif, nol, desimal, atau teks?

Backend menolak karena nominal harus bilangan bulat positif. Frontend juga membatasi input `number` dengan `min="1"` dan `step="1"` serta mengecek `Number.isSafeInteger()`.

### Bagaimana jika tanggal bulan lalu atau bulan depan?

Backend menolak dengan pesan bahwa transaksi hanya dapat dicatat untuk bulan berjalan. Frontend juga mengecek bagian `YYYY-MM` dari tanggal dengan bulan state dashboard.

### Apa yang terjadi jika kategori dipilih tetapi tidak ada dalam daftar?

Baik frontend maupun backend harus memastikan kategori termasuk sembilan kategori. Backend mengecek membership terhadap set `CATEGORIES`.

### Apakah nama transaksi boleh panjang?

Maksimum 60 karakter setelah spasi pinggir dibersihkan. Frontend memiliki `maxlength="60"` dan backend mengecek panjang hasil strip.

### Apakah username boleh memakai spasi atau simbol lain?

Tidak. Username harus 3–30 karakter dan hanya huruf, angka, titik, garis bawah, atau tanda hubung. Ini dibatasi dengan regex `USERNAME_PATTERN`.

### Apakah username besar dan kecil dianggap sama?

Ya. Saat registrasi dan login, username diubah menjadi lowercase. Jadi `Mahasiswa` dan `mahasiswa` diperlakukan sebagai username yang sama.

### Mengapa password tidak disimpan sebagai teks biasa?

Password disimpan sebagai hash supaya data asli tidak langsung tersedia jika database bocor atau dibaca pihak tidak berwenang. Saat login, hash diverifikasi menggunakan `check_password_hash`.

### Apa batasan keamanan aplikasi ini?

Aplikasi sudah memiliki hash password, parameter pengganti SQL, pembatas akses session, validasi input, dan cookie HTTPOnly. Namun belum memiliki proteksi lanjutan seperti rate limiting, autentikasi dua faktor, kebijakan account recovery, atau audit log. Pengembangan produksi perlu mematangkan seluruh aspek tersebut.

### Apakah query rentan SQL injection?

Query menggunakan placeholder `?`, lalu pada PostgreSQL placeholder dikonversi menjadi `%s`. Nilai dimasukkan sebagai parameter, bukan digabungkan sebagai teks query. Pengujian juga memverifikasi bahwa kredensial mirip SQL tetap diperlakukan sebagai teks.

### Bagaimana isolasi data antarakun?

Setiap akun mendapatkan `id`. Transaksi dan anggaran disimpan dengan `user_id`. Query dashboard dan riwayat menyertakan `user_id` session, sehingga akun tidak dapat melihat data akun lain melalui endpoint normal.

### Bagaimana jika dua pengguna memakai username yang sama?

Registrasi kedua ditolak dengan kode 409 dan pesan "Username tersebut sudah digunakan." Database juga memiliki constraint unik pada username.

### Bagaimana jika pengguna tidak login lalu membuka API dashboard?

`before_request` memeriksa session `user_id`. Jika tidak ada, endpoint dilindungi mengembalikan status 401.

### Bagaimana anggaran bulan baru ditentukan?

Sistem mencari anggaran bulan yang paling baru sebelum bulan berjalan untuk user yang sama. Jika ditemukan, nilainya disalin ke record bulan baru. Jika tidak ada, digunakan Rp1.500.000.

### Apakah pengubahan anggaran bulan baru juga mengubah bulan lalu?

Tidak. Anggaran disimpan per kombinasi `user_id` dan `month`. Mengubah anggaran bulan berjalan hanya memperbarui record bulan tersebut.

### Apakah anggaran bisa bernilai nol atau negatif?

Tidak. Anggaran harus berupa rupiah bulat lebih besar dari nol.

### Apa yang terjadi jika pengeluaran melebihi anggaran?

Persentase bisa lebih dari 100%. Status menjadi Melebihi batas, progress bar dibatasi 100%, dan kartu sisa menampilkan besarnya kelebihan.

### Bagaimana format mata uang?

JavaScript menggunakan `Intl.NumberFormat("id-ID")` dengan mata uang `IDR` dan tanpa angka desimal. Hasil ditampilkan dalam format rupiah sesuai lokal Indonesia.

### Mengapa riwayat bulan belum ada meskipun data sudah ditambah?

Riwayat hanya berisi bulan yang lebih awal dari bulan berjalan dan hanya bulan yang memiliki transaksi. Transaksi bulan berjalan berada di dashboard dan halaman Transaksi.

### Bagaimana riwayat terbentuk saat bulan berganti?

Transaksi lama tetap tersimpan beserta tanggalnya. Fungsi riwayat memilih data dengan `substr(date, 1, 7) < bulan_sekarang`, kemudian mengelompokkannya sebagai bulan arsip.

### Apakah riwayat masih ada anggarannya?

Ya. `month_summary()` memanggil `budget_for_month()`. Jika bulan lama tidak memiliki record anggaran, sistem mencoba anggaran bulan sebelumnya atau fallback Rp1.500.000.

### Bagaimana fitur cetak bekerja?

Tombol Cetak memanggil `window.print()`. CSS `@media print` menyembunyikan komponen luar laporan dan hanya menampilkan bagian Riwayat.

### Apakah laporan bisa diekspor PDF?

Ya. Pada dialog cetak browser, pengguna dapat memilih printer atau opsi Save as PDF, tergantung browser dan sistem operasi.

### Bagaimana responsivitas dicapai?

CSS memakai media query. Pada layar menengah, sidebar mengecil. Pada layar kecil, sidebar menjadi menu pop-up. Konten ringkasan dan tabel juga menyesuaikan ukuran layar.

### Bagaimana tema terang dan gelap disimpan?

Pilihan tema disimpan di `localStorage` menggunakan `rapi-theme`. Saat halaman dimuat, JavaScript membaca nilai tersebut dan menerapkan atribut `data-theme`.

### Apakah profil tersimpan lintas akun?

Tidak sepenuhnya. Nama dan keterangan profil disimpan di `localStorage` browser untuk akun tertentu. Jadi profil dapat hilang jika browser atau perangkat berubah. Pengembangan berikutnya dapat menyimpannya di tabel database.

### Mengapa ada sistem migrasi data lama?

Sebelum sistem akun diterapkan, aplikasi memiliki data versi browser. Sistem `POST /api/migrate` membawa anggaran dan transaksi lama ke akun yang baru didaftarkan. Migrasi hanya dijalankan jika database user masih kosong.

### Apa yang terjadi pada data lama yang tanpa pemilik akun?

Pada inisialisasi migrasi database lama, tabel lama yang belum memiliki `user_id` akan dibuang agar tidak dipetakan sembarang ke akun tertentu. Tidak ada cara aman untuk menentukan pemilik data tersebut.

---

## 8. Pertanyaan pengujian dan demonstrasi

### Cara menjalankan tes

```powershell
python -m unittest discover -s tests
```

### Pertanyaan: “Coba hapus form input”

Hapus isi nama, nominal, tanggal, atau kategori lalu klik Simpan. Diharapkan:

- browser menolak form dengan field kosong;
- pesan atau validasi terkait ditampilkan;
- tidak ada transaksi baru tersimpan.

Untuk pengujian backend langsung, kirim request API tanpa nama atau nominal. Backend akan mengembalikan status 400 beserta pesan error JSON.

### Pertanyaan: “Coba masukkan nominal 0 atau desimal”

Diharapkan frontend menolak atau backend mengembalikan 400. Nominal tidak boleh nol, negatif, desimal, atau string.

### Pertanyaan: “Coba masukkan tanggal bulan lalu”

Diharapkan ditolak. Form mungkin membolehkan tanggal browser, tetapi backend memeriksa bahwa bulan sama dengan bulan berjalan.

### Pertanyaan: “Coba login akun lain”

Buat akun kedua dan buka dashboard. Anggaran harus mengikuti default Rp1.500.000 dan transaksi akun pertama tidak boleh terlihat.

### Pertanyaan: “Coba hapus atau ubah transaksi”

Jawaban jujur: fitur ubah dan hapus belum ada pada implementasi saat ini. Fitur yang tersedia adalah tambah transaksi, ubah anggaran, filter, dan riwayat. Fitur ini masuk saran pengembangan berikutnya.

### Pertanyaan: “Coba ganti nilai anggaran menjadi kecil”

Masukkan nilai positif, misalnya Rp100.000. Tambahkan transaksi sehingga persentase melewati 75% atau 100%, lalu tunjukkan perubahan status Aman menjadi Hati-hati atau Melebihi batas.

### Pertanyaan: “Coba ganti dari SQLite ke PostgreSQL”

Sistem dapat beralih dengan mengatur `DATABASE_URL` PostgreSQL dan menjalankan kembali aplikasi. Pada deployment Vercel, `DATABASE_URL` dan `RAPI_SECRET_KEY` wajib tersedia. `execute()` akan mengubah placeholder SQL SQLite `?` menjadi `%s` untuk PostgreSQL.

Namun file SQLite dan PostgreSQL memiliki data yang terpisah. Migrasi data antarjenis database memerlukan proses ekspor dan impor terpisah.

### Pertanyaan: “Coba ganti sistem frontend”

Jawaban: frontend saat ini dapat diganti dengan framework lain seperti React atau Vue jika API Flask dipertahankan. Endpoint dan format JSON menjadi kontrak integrasi. Jika backend juga diganti, route, respons, autentikasi, dan validasi perlu disesuaikan agar kompatibel.

### Pertanyaan: “Coba ganti Flask dengan Django atau Node.js”

Secara konsep masih mungkin. Django atau Express dapat menggantikan Flask, tetapi perlu:

- memindahkan route dan middleware;
- mempertahankan endpoint API;
- memindahkan validasi;
- menyambungkan model atau query database;
- mempertahankan session;
- menguji kembali seluruh endpoint.

Pilihannya tidak otomatis; harus melalui refactoring dan pengujian.

### Pertanyaan: “Apa hasil jika backend mati?”

Frontend saat inisialisasi memanggil `/api/auth/session`. Jika backend tidak tersedia, halaman autentikasi tetap ditampilkan dan pesan menyatakan backend belum tersedia. Data tidak dapat dimuat atau disimpan sampai server berjalan kembali.

### Pertanyaan: “Apakah aplikasi aman untuk penggunaan publik?”

Aplikasi memiliki lapisan dasar, tetapi untuk penggunaan publik masih perlu penguatan tambahan seperti:

- rate limiting untuk login;
- HTTPS wajib;
- secret key persist yang aman;
- kebijakan password yang lebih kuat;
- CSRF protection yang sesuai;
- proteksi account enumeration;
- backup dan pemulihan;
- logging dan monitoring;
- pengujian keamanan.

Pada Vercel, cookie session otomatis secure dan secret key harus disediakan sebagai environment variable.

---

## 9. Jawaban untuk pertanyaan teknis mendalam

### Apa perbedaan session dan database?

Database menyimpan data permanen seperti user, transaksi, dan anggaran. Session menyimpan status login user di browser melalui cookie yang ditandatangani, sedangkan Flask menyimpan atau membaca `user_id` dari session.

### Apa arti HTTP 400, 401, 404, 409, dan 201?

- 400: request tidak valid;
- 401: belum login atau login gagal;
- 404: data atau endpoint tidak tersedia;
- 409: konflik, misalnya username duplikat;
- 201: resource baru berhasil dibuat.

### Apa itu API?

API adalah antarmuka untuk pertukaran data. Dalam proyek ini, endpoint Flask menerima request HTTP dan mengembalikan JSON.

### Apa itu JSON?

JSON adalah format data teks berbasis pasangan key-value yang digunakan untuk berkomunikasi antara JavaScript dan Flask.

Contoh respons transaksi:

```json
{
  "id": 1,
  "name": "Makan siang",
  "category": "food",
  "amount": 25000,
  "date": "2026-12-06"
}
```

### Apa itu COALESCE?

`COALESCE(SUM(amount), 0)` mengganti hasil `NULL` menjadi nol ketika tidak ada transaksi.

### Apa itu ON CONFLICT?

Jika kombinasi `user_id` dan `month` sudah ada, `ON CONFLICT DO NOTHING` atau `DO UPDATE` menentukan tindak lanjut. Untuk anggaran, record diperbarui jika sudah ada.

### Apa itu foreign key dan cascade?

Foreign key menghubungkan data transaksi atau anggaran dengan user. `ON DELETE CASCADE` membuat record terkait terhapus otomatis jika akun induk dihapus.

### Apa itu parameterized query?

Query tidak menggabungkan input pengguna secara langsung. Nilai dikirim sebagai parameter terpisah kepada database sehingga nilai biasa seperti tanda kutip tidak ditafsirkan sebagai perintah SQL.

### Apa itu hash password?

Hash adalah representasi satu arah dari password. Scrypt menghasilkan nilai hash yang disimpan di database. Login memverifikasi password input terhadap hash tanpa menyimpan password asli.

### Apa itu environment variable?

Environment variable adalah konfigurasi yang berasal dari lingkungan aplikasi, bukan dari source code. Proyek menggunakan:

- `DATABASE_URL`;
- `RAPI_SECRET_KEY`;
- `RAPI_DATABASE`;
- `RAPI_COOKIE_SECURE`;
- `VERCEL`.

### Mengapa secret key tidak disimpan di kode?

Pada deployment, secret harus tetap rahasia. Jika disalin ke Git, siapa pun yang memiliki repository dapat memalsukan session atau cookie. Karena itu secret disediakan sebagai environment variable.

### Apakah data lokal aman?

Data SQLite tersimpan di `instance/rapi.sqlite3`, tetapi aplikasi lokal bukan perlindungan penuh terhadap akses fisik atau pengguna lain pada perangkat. Pengguna dan administrator perangkat tetap dapat mengakses file sesuai hak akses sistem operasi.

### Apa kelemahan aplikasi saat ini?

Jawaban yang jujur:

- belum ada edit dan hapus transaksi;
- profil masih tersimpan di browser;
- belum ada grafik interaktif;
- belum ada notifikasi pengingat yang berfungsi;
- belum ada backup dan pemulihan;
- belum ada pengujian keamanan otomatis penuh;
- belum ada pagination untuk data dalam jumlah sangat besar.

Kelemahan ini dapat menjadi rencana pengembangan lanjutan.

---

## 10. Contoh jawaban singkat saat ditanya dosen/penguji

**“Apa inti proyek ini?”**

"Intinya adalah aplikasi pengelolaan anggaran mahasiswa yang menggabungkan pencatatan transaksi, status anggaran, kategori pengeluaran, autentikasi, dan riwayat bulanan."

**“Kenapa memilih fitur akun?”**

"Supaya data transaksi dan anggaran tidak dicampur antarpengguna. Setiap record dikaitkan dengan `user_id`."

**“Apa perbedaan frontend dan backend?”**

"Frontend adalah tampilan dan interaksi browser. Backend adalah API dan logika server yang memvalidasi serta menyimpan data."

**“Apa peran database?”**

"Database menyimpan akun, password dalam bentuk hash, anggaran per bulan, dan transaksi dengan pemilik masing-masing."

**“Apa bukti aplikasi bekerja?”**

"Ada pengujian unit API untuk login, isolasi akun, transaksi, anggaran, riwayat, validasi, dan migrasi."

**“Apa kekurangan dari proyek ini?”**

"Belum ada edit dan hapus transaksi, profil lintas perangkat, grafik, serta sistem backup dan keamanan lanjutan."

**“Apa rencana pengembangan?”**

"Fitur CRUD lengkap, grafik, profil lintas perangkat, notifikasi anggaran, testing lanjutan, dan backup berkala."

---

## 11. Checklist sebelum presentasi

- Jalankan `python app.py` dan pastikan halaman dapat dibuka.
- Siapkan satu akun demo dan satu akun kedua.
- Siapkan anggaran contoh Rp2.000.000.
- Siapkan transaksi pada kategori berbeda.
- Pastikan satu transaksi cukup membuat status Hati-hati atau Melebihi batas.
- Tes tombol tambah, ubah anggaran, filter, tema, riwayat, dan cetak.
- Pastikan screenshot atau backup demo tersedia jika laptop tidak dapat memulai server.
- Uji `python -m unittest discover -s tests`.
- Siapkan jawaban untuk fitur belum tersedia secara jujur.
- Jangan menyebut password atau session sebagai penyimpanan aman 100%.
- Jika ditanya data lintas perangkat, jelaskan profil saat ini lokal browser dan transaksi berada pada database.

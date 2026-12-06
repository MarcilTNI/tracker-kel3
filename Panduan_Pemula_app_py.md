# Panduan Pemula untuk `app.py`

Dokumen ini menjelaskan kode Python di `app.py` pada proyek Acumalaka Tracker. Aplikasi ini adalah backend: bagian yang menerima permintaan dari browser, memeriksa data, mengelola akun dan transaksi, lalu membaca atau menyimpan data ke database.

Antarmuka yang terlihat di browser dibuat oleh file lain, terutama `index.html`, `app.js`, dan `styles.css`. File `app.py` menghubungkan antarmuka tersebut ke database melalui Flask.

## Gambaran alur aplikasi

1. Pengguna membuka halaman aplikasi di browser.
2. Browser mengirim permintaan ke alamat API, misalnya untuk masuk atau menambah transaksi.
3. Flask di `app.py` menerima permintaan dan menjalankan fungsi yang sesuai.
4. Backend memeriksa sesi pengguna dan memvalidasi data.
5. Backend membaca atau mengubah database, lalu mengirim jawaban dalam format JSON.
6. JavaScript di browser menggunakan jawaban tersebut untuk memperbarui tampilan.

## 1. Pustaka yang digunakan

Di bagian awal file terdapat perintah `import`, yaitu cara Python menggunakan kode dari pustaka. Pustaka adalah kumpulan fitur siap pakai.

| Pustaka atau nama | Kegunaan di `app.py` |
|---|---|
| `os` | Membaca environment variable, yaitu pengaturan yang diberikan dari luar kode, seperti `DATABASE_URL`. |
| `re` | Membuat dan menjalankan pola teks (regular expression), misalnya memeriksa format bulan atau username. |
| `secrets` | Membuat kunci acak untuk melindungi sesi jika kunci khusus belum diberikan. |
| `sqlite3` | Menghubungkan Python ke database SQLite lokal. |
| `Iterator` dari `collections.abc` | Memberi keterangan tipe pada nilai yang dihasilkan oleh pengelola koneksi database. |
| `contextmanager` | Membuat fungsi koneksi database yang bisa dipakai dengan `with` dan otomatis dibersihkan. |
| `date` | Mendapatkan tanggal hari ini serta memeriksa dan memformat tanggal transaksi. |
| `Path` | Mengolah lokasi file dan folder dengan cara yang sesuai dengan sistem operasi. |
| `Any` | Keterangan tipe untuk nilai yang tipenya dapat beragam. |
| `Flask` | Membuat aplikasi web dan server backend. |
| `abort` | Menghentikan pemrosesan dan mengirim status error HTTP. |
| `jsonify` | Mengubah data Python menjadi jawaban JSON untuk browser. |
| `request` | Membaca permintaan yang dikirim browser, termasuk data JSON. |
| `send_from_directory` | Mengirim file halaman atau file frontend dari folder proyek. |
| `session` | Menyimpan informasi sesi pengguna, seperti ID akun yang sedang masuk. |
| `psycopg` dan `dict_row` | Menghubungkan ke PostgreSQL dan mengembalikan baris hasil sebagai objek mirip dictionary. |
| `check_password_hash` dan `generate_password_hash` | Membuat hash password dan memeriksa password tanpa menyimpan password asli. |

Baris `from __future__ import annotations` membuat Python menunda evaluasi keterangan tipe. Keterangan tipe membantu menjelaskan bentuk data, tetapi bukan pengganti validasi data saat aplikasi berjalan.

## 2. Pengaturan dan konstanta

Konstanta adalah nilai yang ditetapkan untuk digunakan di banyak bagian kode.

- `BASE_DIR` menyimpan lokasi folder tempat `app.py` berada.
- `DEFAULT_BUDGET` adalah anggaran awal, yaitu Rp1.500.000.
- `CATEGORIES` adalah kumpulan kategori yang diperbolehkan: makanan, internet, transportasi, hiburan, tempat tinggal, kuliah, belanja, kesehatan, dan lainnya.
- `MONTH_PATTERN` adalah pola teks untuk bulan dengan format `YYYY-MM`, contohnya `2026-11`.
- `USERNAME_PATTERN` mengizinkan username 3–30 karakter yang terdiri dari huruf, angka, titik, garis bawah, dan tanda hubung.
- `PASSWORD_MIN_LENGTH` menetapkan panjang minimal password, yaitu 8 karakter. Pendaftaran juga membatasi panjang maksimalnya menjadi 128 karakter.

Contoh pola username:

```python
USERNAME_PATTERN = re.compile(r"^[A-Za-z0-9_.-]{3,30}$")

if not USERNAME_PATTERN.fullmatch(username):
    abort(400, description="Username tidak valid.")
```

`re.compile` menyiapkan pola, sedangkan `fullmatch` memeriksa apakah seluruh teks sesuai pola. `abort(400, ...)` menghentikan permintaan dengan status HTTP 400, yang berarti data dari peminta tidak valid.

## 3. Menentukan bulan dan memeriksa transaksi

### `current_month()`

Fungsi ini mengambil tanggal hari ini dan mengembalikan tahun-bulan dalam format `YYYY-MM`. Contohnya, untuk tanggal 30 November 2026, hasilnya `2026-11`.

```python
def current_month() -> str:
    return date.today().strftime("%Y-%m")
```

`def` digunakan untuk membuat fungsi. `-> str` adalah keterangan bahwa fungsi mengembalikan teks.

### `parse_transaction(payload)`

Fungsi ini memeriksa data transaksi sebelum disimpan. Data yang diterima harus berupa dictionary (pasangan kunci dan nilai) dengan informasi:

- `name`: nama transaksi yang tidak kosong dan maksimal 60 karakter.
- `category`: salah satu kategori dalam `CATEGORIES`.
- `date`: tanggal yang benar dengan format `YYYY-MM-DD` dan harus berada di bulan berjalan.
- `amount`: nominal rupiah berupa bilangan bulat yang lebih besar dari nol.

Jika ada data yang salah, fungsi menghentikan permintaan dengan `abort(400, ...)`. Jika valid, fungsi mengembalikan dictionary baru dengan nama yang sudah dibuang spasi di awal/akhir dan nominal bertipe bilangan bulat.

```python
if not isinstance(name, str) or not name.strip() or len(name.strip()) > 60:
    abort(400, description="Nama transaksi wajib diisi dan maksimal 60 karakter.")
```

`isinstance` memeriksa tipe data, `strip()` membuang spasi di awal dan akhir, dan `len()` menghitung panjang teks. Pemeriksaan nominal juga secara khusus menolak nilai `True` atau `False`, karena dalam Python nilai boolean dianggap turunan dari angka.

## 4. Membuat aplikasi Flask dan membaca konfigurasi

### `create_app(test_config=None)`

Fungsi ini membuat dan menyiapkan objek aplikasi Flask. Pola ini disebut **application factory** (pabrik aplikasi). Dengan membuat aplikasi dalam fungsi, pengaturan pengujian bisa diberikan melalui `test_config`.

Fungsi membaca beberapa environment variable:

- `DATABASE_URL`: jika tersedia, aplikasi menggunakan PostgreSQL; jika tidak, aplikasi menggunakan SQLite.
- `RAPI_DATABASE`: lokasi file SQLite opsional. Jika tidak diberikan, file database berada di `instance/rapi.sqlite3`.
- `RAPI_SECRET_KEY`: kunci rahasia sesi. Jika tidak diberikan saat berjalan lokal, kunci acak dibuat otomatis.
- `VERCEL`: menandakan aplikasi berjalan di Vercel. Dalam kondisi ini, `RAPI_SECRET_KEY` dan `DATABASE_URL` wajib ada.
- `RAPI_COOKIE_SECURE`: jika nilainya `"1"`, cookie sesi ditandai hanya untuk koneksi HTTPS. Pengaturan ini juga otomatis aktif di Vercel.

Pengaturan cookie lain:

- `SESSION_COOKIE_HTTPONLY=True` mencegah JavaScript browser membaca cookie sesi secara langsung.
- `SESSION_COOKIE_SAMESITE="Lax"` memberi pembatasan pengiriman cookie lintas situs.

Pengaturan tersebut berkaitan dengan perlindungan sesi. Password juga tidak disimpan sebagai teks biasa: aplikasi menyimpan hasil `generate_password_hash(..., method="scrypt")`.

## 5. Koneksi dan transaksi database

### `connect_db()`

Fungsi kecil di dalam `create_app` ini mengelola koneksi database. Kata `@contextmanager` menjadikannya dapat dipakai seperti berikut:

```python
with connect_db() as connection:
    # jalankan perintah database
```

Di dalamnya:

1. Dibuka koneksi PostgreSQL jika `DATABASE_URL` tersedia; jika tidak, dibuka koneksi SQLite.
2. Perintah berhasil diakhiri dengan `commit()`, yaitu menyimpan perubahan.
3. Jika terjadi error, perubahan dibatalkan dengan `rollback()`, lalu error diteruskan.
4. Koneksi selalu ditutup dengan `close()`.

SQLite juga mengaktifkan `PRAGMA foreign_keys = ON`, supaya aturan hubungan antartabel benar-benar dijalankan.

### `execute(connection, query, parameters=())`

Fungsi ini menjalankan SQL untuk kedua jenis database. SQLite memakai placeholder `?`, sedangkan PostgreSQL memakai `%s`, sehingga fungsi mengganti placeholder jika koneksinya PostgreSQL.

Contoh pemanggilan:

```python
execute(connection, "SELECT username FROM users WHERE id = ?", (user_id,))
```

Nilai `user_id` dikirim terpisah sebagai parameter, bukan ditempel langsung ke teks SQL. Cara ini membantu menghindari kesalahan format dan memastikan input diperlakukan sebagai nilai data, bukan kode SQL.

### `initialize_database()`

Fungsi ini menyiapkan database saat aplikasi dibuat:

- Membuat folder database SQLite jika belum ada.
- Membuat tabel `users`, `budgets`, dan `transactions` jika belum ada.
- Membuat indeks pada kolom pengguna dan tanggal transaksi agar pencarian lebih efisien.
- Pada SQLite, memeriksa tabel `budgets` dan `transactions` lama. Jika tabel lama belum memiliki kolom `user_id`, tabel itu dihapus karena datanya belum terhubung ke akun pengguna.

**Perhatian:** penghapusan tabel lama tersebut berarti data lama di tabel itu tidak dipertahankan. Ini adalah perilaku yang memang tertulis di kode saat database SQLite versi lama ditemukan.

### Isi tabel

| Tabel | Kolom penting | Artinya |
|---|---|---|
| `users` | `id`, `username`, `password_hash` | Akun dan hash password pengguna. |
| `budgets` | `user_id`, `month`, `amount` | Anggaran per pengguna per bulan. Pasangan pengguna-bulan harus unik. |
| `transactions` | `id`, `user_id`, `name`, `category`, `amount`, `date` | Catatan transaksi milik pengguna. |

Kolom `user_id` pada anggaran dan transaksi merujuk ke akun di `users`. Aturan `ON DELETE CASCADE` berarti data terkait ikut dihapus jika akun dihapus. Aturan `CHECK (amount > 0)` di database juga melarang nominal nol atau negatif.

## 6. Menghitung anggaran, ringkasan, dan daftar transaksi

### `budget_for_month(connection, user_id, month)`

Fungsi ini memastikan anggaran untuk bulan yang diminta tersedia:

1. Jika anggaran bulan itu sudah ada, nilainya tetap digunakan.
2. Jika belum ada, aplikasi menyalin anggaran dari bulan sebelumnya yang paling baru.
3. Jika belum pernah ada anggaran sebelumnya, aplikasi memakai `DEFAULT_BUDGET` (Rp1.500.000).

`ON CONFLICT ... DO NOTHING` berarti jangan mengubah baris yang sudah ada.

### `month_summary(connection, user_id, month)`

Fungsi ini menghitung jumlah transaksi dan total uang yang dipakai dalam satu bulan. Hasilnya berbentuk dictionary seperti:

```json
{
  "month": "2026-11",
  "budget": 1500000,
  "spent": 250000,
  "transaction_count": 3
}
```

`COUNT(*)` menghitung transaksi; `SUM(amount)` menjumlahkan nominal; `COALESCE(..., 0)` membuat jumlah menjadi nol jika belum ada transaksi.

### `transaction_list(connection, user_id, month)`

Mengambil transaksi milik satu pengguna pada bulan yang dipilih. Hasilnya diurutkan dari tanggal terbaru ke terlama. Jika tanggal sama, ID yang lebih besar ditampilkan lebih dahulu.

## 7. Pemeriksaan login dan format error

### `require_authenticated_api()`

Fungsi dengan dekorator `@app.before_request` dijalankan sebelum setiap permintaan masuk.

- Endpoint login, daftar, pemeriksaan sesi, dan logout boleh diakses tanpa login.
- Endpoint API lain memerlukan `user_id` bertipe integer dalam `session`.
- Jika pengguna belum masuk, server mengembalikan JSON error dengan status `401` (belum terautentikasi).

### `handle_http_error(error)`

Dekorator `@app.errorhandler(400)` dan `@app.errorhandler(404)` mendaftarkan fungsi untuk menangani error 400 dan 404. Pesan error dikirim sebagai JSON, misalnya:

```json
{"error": "Halaman tidak ditemukan."}
```

`404` berarti halaman atau data yang diminta tidak tersedia.

## 8. Halaman frontend yang dikirim server

- `GET /` menjalankan fungsi `index()` untuk mengirim `index.html`.
- `GET /app.js` dan `GET /styles.css` mengirim file JavaScript dan CSS.
- Nama file lain pada rute ini ditolak dengan error 404.

`GET` berarti browser meminta atau membaca data. Rute ini melayani file antarmuka; proses transaksi dilakukan lewat rute `/api/...`.

## 9. Fitur akun dan autentikasi

### `GET /api/auth/session` — periksa sesi

Memeriksa apakah sesi memiliki akun yang masih ada di database. Jawabannya menyatakan `authenticated: true` beserta username, atau `authenticated: false`. Jika ID sesi tidak lagi memiliki akun, sesi dibersihkan.

### `POST /api/auth/register` — membuat akun

Menerima JSON berisi `username` dan `password`. Backend memeriksa format username dan panjang password, membuat hash password, menyimpan akun, lalu memasukkan `user_id` ke sesi.

- Berhasil: status `201` (data baru dibuat).
- Username sudah dipakai: status `409` (konflik).
- Data pendaftaran tidak valid: status `400`.

Username disimpan dalam huruf kecil agar pembedaan huruf besar-kecil tidak membuat nama akun ganda.

### `POST /api/auth/login` — masuk

Mencari username, lalu membandingkan password yang diberikan dengan hash yang tersimpan menggunakan `check_password_hash`. Jika benar, ID pengguna ditaruh di sesi. Jika username atau password salah, server mengembalikan status `401`.

### `POST /api/auth/logout` — keluar

Menghapus isi sesi dengan `session.clear()` dan menjawab `authenticated: false`.

## 10. Fitur dashboard dan transaksi

### `GET /api/dashboard` — ringkasan bulan ini

Mengambil bulan berjalan, lalu menggabungkan:

- anggaran bulan ini,
- jumlah dan total transaksi,
- daftar transaksi bulan ini,
- ringkasan bulan-bulan sebelumnya yang memiliki transaksi.

Hasil akhirnya dikirim sebagai satu objek JSON.

### `POST /api/transactions` — menambahkan transaksi

Menerima JSON transaksi (`name`, `category`, `amount`, dan `date`). Data diperiksa oleh `parse_transaction`, kemudian disimpan dengan `user_id` akun yang sedang masuk. Transaksi hanya boleh dicatat untuk bulan berjalan. Jika berhasil, server mengembalikan transaksi beserta ID baru dengan status `201`.

Contoh bentuk data yang diminta browser:

```json
{
  "name": "Makan siang",
  "category": "food",
  "amount": 25000,
  "date": "2026-11-30"
}
```

Nama kategori yang diterima backend harus sesuai nilai kategori di `CATEGORIES`, misalnya `food`, `transport`, atau `health`.

### `PUT /api/budget` — mengubah anggaran

Menerima JSON seperti `{"amount": 2000000}`. Nominal harus bilangan bulat positif. Anggaran yang diubah adalah anggaran bulan berjalan untuk akun yang sedang masuk. Jika sudah ada, nilainya diperbarui; jika belum ada, baris baru dibuat.

`PUT` digunakan di sini untuk memperbarui nilai anggaran. Jawaban memuat bulan dan nilai anggaran yang disimpan.

## 11. Fitur riwayat bulanan

### `GET /api/history` — daftar ringkasan riwayat

Mengembalikan ringkasan bulan-bulan sebelum bulan ini yang memiliki transaksi.

### `GET /api/history/<month>` — detail satu bulan

Contoh alamat: `/api/history/2026-10`.

Backend memeriksa format bulan, memastikan bulan itu bukan bulan berjalan atau masa depan, lalu mengambil transaksi bulan tersebut. Jawaban mencakup ringkasan, daftar transaksi, dan jumlah pengeluaran per kategori. Kategori diurutkan dari nominal terbesar ke terkecil.

Jika format bulan salah atau tidak ada transaksi untuk bulan itu, server mengembalikan 404.

## 12. Memindahkan data lama dari browser

### `POST /api/migrate`

Endpoint ini menerima data lama dari browser berupa daftar `transactions` dan satu `budget`. Backend memeriksa anggaran serta setiap transaksi, lalu:

- tidak mengimpor jika akun sudah memiliki transaksi (jawaban berisi `imported: false` dan alasan `database_not_empty`);
- jika database transaksi akun masih kosong, menyimpan anggaran bulan ini dan mengimpor semua transaksi;
- mengembalikan jumlah transaksi yang diimpor.

Data transaksi tetap melewati `parse_transaction`, jadi tanggal impor juga harus berada pada bulan berjalan.

## 13. Cara membaca sintaks Python yang sering muncul

| Sintaks | Arti sederhana |
|---|---|
| `def nama_fungsi(...):` | Membuat fungsi. |
| `nama: str` atau `-> int` | Keterangan tipe parameter atau nilai kembalian. |
| `if`, `else` | Menjalankan bagian kode sesuai kondisi. |
| `for item in daftar:` | Mengulang kode untuk setiap item. |
| `try` / `except` | Menjalankan kode yang mungkin gagal dan menangani error tertentu. |
| `with ... as ...:` | Memakai sumber daya dan membantu memastikan sumber daya ditutup setelah selesai. |
| `@decorator` | Menambahkan perilaku pada fungsi, misalnya mendaftarkan fungsi sebagai rute Flask. |
| `{"key": value}` | Dictionary untuk menyimpan pasangan kunci dan nilai. |
| `[item for item in daftar]` | Membentuk daftar baru dari daftar yang sudah ada. |
| `None` | Tidak ada nilai. |
| `return` | Mengirim nilai hasil dari fungsi. |

Contoh daftar transaksi yang dibentuk dengan list comprehension (cara ringkas membuat daftar):

```python
return [dict(row) for row in rows]
```

Artinya: untuk setiap `row` di `rows`, ubah baris database menjadi dictionary, lalu kumpulkan hasilnya sebagai sebuah daftar.

## 14. Bagian akhir file

```python
app = create_app()

if __name__ == "__main__":
    app.run(debug=True)
```

`app = create_app()` membuat aplikasi dan menyiapkan database. Kondisi `if __name__ == "__main__":` menjalankan server hanya ketika file `app.py` dijalankan langsung, misalnya dengan `python app.py`. `debug=True` berguna saat pengembangan karena menampilkan informasi debugging; gunakan konfigurasi deployment yang sesuai saat aplikasi dipasang untuk pengguna.

## Ringkasan

`app.py` bertanggung jawab atas akun dan sesi, validasi input, komunikasi dengan SQLite atau PostgreSQL, perhitungan anggaran dan pengeluaran, daftar transaksi, riwayat bulanan, serta API yang digunakan frontend. Tampilan halaman tidak seluruhnya berada di Python: HTML, CSS, dan JavaScript dikelola di file frontend.

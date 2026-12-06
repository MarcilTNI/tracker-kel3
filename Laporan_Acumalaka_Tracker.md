# LAPORAN ACUMALAKA TRACKER

# BAB I

# PENDAHULUAN

## 1.1 Latar Belakang

Mahasiswa memiliki berbagai kebutuhan yang perlu dipenuhi setiap bulan, seperti makanan, transportasi, internet dan pulsa, tempat tinggal, keperluan kuliah, kesehatan, serta hiburan. Banyaknya jenis pengeluaran dan aktivitas yang beragam dapat membuat seseorang kesulitan mengetahui ke mana uangnya digunakan dan berapa dana yang masih tersedia. Apabila pengeluaran tidak dicatat dengan teratur, pengeluaran dapat melebihi rencana sebelum bulan berakhir.

Pencatatan secara manual, misalnya pada buku atau catatan terpisah, dapat menyulitkan pengguna ketika ingin menghitung total pengeluaran dan meninjau catatan bulan sebelumnya. Karena itu, diperlukan sebuah program yang membantu pencatatan pengeluaran secara lebih teratur dan menyajikan ringkasan yang mudah dipahami.

Berdasarkan kebutuhan tersebut, kelompok kami mengembangkan **Acumalaka Tracker**, sebuah aplikasi pencatat pengeluaran berbasis web yang ditujukan untuk membantu mahasiswa mengelola anggaran pribadi. Pengguna dapat menentukan batas pengeluaran bulanan, mencatat transaksi berdasarkan kategori, dan melihat perbandingan antara jumlah pengeluaran dengan anggaran melalui indikator progres. Aplikasi juga menyediakan riwayat pengeluaran bulan sebelumnya yang dapat ditinjau dan dicetak.

Proyek ini dibuat sebagai penerapan materi Dasar Pemrograman menggunakan Python sebagai bahasa pemrograman backend dengan framework Flask. Antarmuka web dibangun menggunakan HTML, CSS, dan JavaScript, sedangkan data disimpan menggunakan SQLite saat dijalankan secara lokal atau PostgreSQL pada konfigurasi deployment tertentu. Melalui proyek ini, konsep pemrograman diterapkan dalam sebuah program yang memiliki masukan, pengolahan data, penyimpanan, dan keluaran yang dapat digunakan melalui browser.

## 1.2 Tujuan

Tujuan pembuatan Acumalaka Tracker adalah:

1. Membuat aplikasi berbasis web untuk membantu mahasiswa mencatat pengeluaran sehari-hari.
2. Menyediakan fitur pengaturan batas anggaran bulanan dan ringkasan progres pengeluaran.
3. Mengelompokkan transaksi ke dalam kategori yang dekat dengan kebutuhan mahasiswa.
4. Menyediakan riwayat transaksi bulanan agar pengguna dapat meninjau dan mencetak catatan pengeluarannya.
5. Menerapkan penggunaan Python dan Flask dalam pengembangan program, serta menghubungkannya dengan antarmuka HTML, CSS, JavaScript, dan basis data.

## 1.3 Manfaat

Manfaat yang diharapkan dari pembuatan Acumalaka Tracker adalah sebagai berikut.

### 1.3.1 Bagi Pengguna

1. Memudahkan pencatatan dan pengelompokan pengeluaran.
2. Membantu pengguna mengetahui total pengeluaran dan sisa anggaran bulanan.
3. Membantu pengguna mengenali kondisi pengeluaran melalui indikator progres anggaran.
4. Memudahkan peninjauan kembali riwayat pengeluaran bulan sebelumnya.

### 1.3.2 Bagi Mahasiswa Pengembang

1. Menjadi sarana untuk menerapkan konsep dasar pemrograman Python dalam program yang memiliki kegunaan praktis.
2. Menambah pengalaman dalam menghubungkan backend dengan antarmuka web dan basis data.
3. Melatih kemampuan merancang, mengembangkan, dan menguji aplikasi secara berkelompok.

### 1.3.3 Bagi Pembelajaran

Proyek ini dapat menjadi contoh penerapan pemrograman untuk mengolah data masukan pengguna, melakukan validasi, menyimpan data, dan menampilkan hasil pengolahan dalam bentuk informasi yang mudah dipahami.

# BAB II

# PEMBAHASAN

## 2.1 Gambaran Umum Program

Acumalaka Tracker merupakan aplikasi web untuk mencatat dan memantau pengeluaran pribadi. Program terdiri atas antarmuka yang digunakan melalui browser dan backend yang memproses permintaan serta berkomunikasi dengan basis data.

Antarmuka program dibuat menggunakan HTML, CSS, dan JavaScript. Backend dibuat dengan Python menggunakan Flask. Data disimpan dalam basis data SQLite ketika program dijalankan secara lokal, atau PostgreSQL apabila aplikasi dikonfigurasi menggunakan `DATABASE_URL`.

Pengguna dapat membuat akun menggunakan username dan password, masuk ke akun, mengatur anggaran bulanan, serta menambahkan transaksi. Setiap transaksi berisi nama pengeluaran, nominal, kategori, dan tanggal. Kategori yang tersedia antara lain makanan, internet dan pulsa, transportasi, hiburan, tempat tinggal, kuliah, belanja, kesehatan, dan lainnya.

Pada halaman ringkasan, program menghitung jumlah pengeluaran pada bulan berjalan, membandingkannya dengan anggaran, lalu menampilkan persentase pemakaian dan sisa anggaran. Status ditampilkan sebagai aman, hati-hati ketika pengeluaran mencapai sekurang-kurangnya 75% dari anggaran, atau melebihi batas ketika pengeluaran mencapai atau melampaui anggaran. Transaksi hanya dapat dicatat untuk bulan berjalan. Transaksi dari bulan sebelumnya dapat dilihat pada menu riwayat, termasuk rincian kategori dan opsi untuk mencetak laporan.

## 2.2 Pembahasan Proses Program

### 2.2.1 Pendaftaran dan Login

Pada saat pendaftaran, program memeriksa format username dan panjang password. Username harus terdiri atas 3–30 karakter yang diizinkan, sedangkan password harus terdiri atas 8–128 karakter. Password disimpan dalam bentuk hash, bukan sebagai teks biasa. Setelah pendaftaran atau login berhasil, identitas pengguna disimpan dalam sesi agar permintaan berikutnya dapat dikaitkan dengan akun tersebut.

### 2.2.2 Pengaturan Anggaran

Pengguna memasukkan batas pengeluaran bulanan dalam nilai rupiah bulat yang lebih besar dari nol. Backend memvalidasi nilai tersebut sebelum menyimpan atau memperbarui anggaran bulan berjalan. Jika belum ada anggaran untuk bulan yang diminta, program menggunakan anggaran bulan terakhir yang tersedia. Jika belum pernah ada anggaran sebelumnya, program menggunakan nilai awal Rp1.500.000.

### 2.2.3 Pencatatan Transaksi

Sebelum transaksi disimpan, program memeriksa kelengkapan nama, nominal, kategori, dan tanggal. Nominal harus berupa bilangan bulat positif, kategori harus termasuk kategori yang tersedia, dan tanggal harus berada pada bulan berjalan. Jika validasi berhasil, transaksi disimpan dengan identitas pengguna yang sedang login.

### 2.2.4 Ringkasan dan Status Anggaran

Program mengambil anggaran dan transaksi milik pengguna untuk bulan berjalan. Total pengeluaran diperoleh dengan menjumlahkan nominal semua transaksi pada bulan tersebut. Sisa anggaran dihitung dengan mengurangi total pengeluaran dari batas anggaran. Persentase pemakaian dihitung dengan membagi total pengeluaran dengan batas anggaran, kemudian dikalikan 100.

### 2.2.5 Riwayat Pengeluaran

Program mengelompokkan transaksi berdasarkan bulan. Bulan-bulan sebelum bulan berjalan ditampilkan pada menu riwayat. Ketika pengguna memilih salah satu bulan, program menampilkan ringkasan anggaran, total pengeluaran, jumlah transaksi, total berdasarkan kategori, dan daftar transaksi. Laporan tersebut dapat dicetak melalui fitur cetak browser.

## 2.3 Cuplikan Kode Program dan Penjelasannya

Bagian ini menampilkan beberapa cuplikan kode Python yang digunakan dalam backend Acumalaka Tracker. Setiap cuplikan diambil dari berkas `app.py` dan diikuti penjelasan mengenai fungsinya.

### 2.3.1 Proses Login

```python
@app.post("/api/auth/login")
def login() -> Any:
    payload = request.get_json(silent=True)
    if not isinstance(payload, dict):
        abort(400, description="Data login tidak valid.")
    username = payload.get("username")
    password = payload.get("password")
    if not isinstance(username, str) or not isinstance(password, str):
        abort(400, description="Username dan password wajib diisi.")
    with connect_db() as connection:
        user = execute(
            connection,
            "SELECT id, username, password_hash FROM users WHERE username = ?",
            (username.strip().lower(),),
        ).fetchone()
    if user is None or not check_password_hash(user["password_hash"], password):
        return jsonify(error="Username atau password salah."), 401
    session.clear()
    session["user_id"] = int(user["id"])
    return jsonify(authenticated=True, username=user["username"])
```

Kode tersebut menangani permintaan login dari pengguna. Backend memeriksa data yang dikirim, mencari akun berdasarkan username, lalu mencocokkan password dengan hash yang tersimpan di basis data. Jika data tidak cocok, backend mengirim respons kesalahan. Jika berhasil, ID pengguna disimpan dalam sesi agar permintaan berikutnya dapat dikaitkan dengan akun tersebut.

### 2.3.2 Validasi Data Transaksi

```python
def parse_transaction(payload: Any) -> dict[str, Any]:
    if not isinstance(payload, dict):
        abort(400, description="Data transaksi harus berupa objek.")

    name = payload.get("name")
    category = payload.get("category")
    transaction_date = payload.get("date")
    amount = payload.get("amount")

    if not isinstance(name, str) or not name.strip() or len(name.strip()) > 60:
        abort(400, description="Nama transaksi wajib diisi dan maksimal 60 karakter.")
    if category not in CATEGORIES:
        abort(400, description="Kategori transaksi tidak valid.")
    if not isinstance(transaction_date, str):
        abort(400, description="Tanggal transaksi tidak valid.")
    try:
        parsed_date = date.fromisoformat(transaction_date)
    except ValueError:
        abort(400, description="Tanggal transaksi harus menggunakan format YYYY-MM-DD.")
    if parsed_date.isoformat() != transaction_date:
        abort(400, description="Tanggal transaksi tidak valid.")
    if parsed_date.strftime("%Y-%m") != current_month():
        abort(400, description="Transaksi hanya dapat dicatat untuk bulan berjalan.")
    if isinstance(amount, bool) or not isinstance(amount, (int, float)) or int(amount) != amount or amount < 1:
        abort(400, description="Nominal transaksi harus berupa rupiah bulat lebih besar dari nol.")

    return {
        "name": name.strip(),
        "category": category,
        "amount": int(amount),
        "date": transaction_date,
    }
```

Fungsi `parse_transaction()` memeriksa data transaksi sebelum disimpan. Nama harus diisi dan panjangnya tidak lebih dari 60 karakter, kategori harus tersedia, tanggal harus valid dan berada pada bulan berjalan, serta nominal harus berupa rupiah bulat positif. Jika ada data yang tidak sesuai, fungsi menghentikan permintaan dengan pesan kesalahan. Jika seluruh pemeriksaan berhasil, fungsi mengembalikan data yang sudah dirapikan untuk diproses lebih lanjut.

### 2.3.3 Menghitung Ringkasan Bulanan

```python
def month_summary(
    connection: sqlite3.Connection, user_id: int, month: str
) -> dict[str, Any]:
    row = execute(
        connection,
        """
        SELECT COUNT(*) AS transaction_count, COALESCE(SUM(amount), 0) AS spent
        FROM transactions
        WHERE user_id = ? AND substr(date, 1, 7) = ?
        """,
        (user_id, month),
    ).fetchone()
    return {
        "month": month,
        "budget": budget_for_month(connection, user_id, month),
        "spent": int(row["spent"]),
        "transaction_count": int(row["transaction_count"]),
    }
```

Fungsi `month_summary()` mengambil transaksi milik seorang pengguna pada bulan yang dipilih, lalu menghitung jumlah transaksi dan total nominal pengeluaran. Fungsi ini juga mengambil anggaran untuk bulan tersebut. Hasilnya dikembalikan sebagai data ringkasan yang digunakan backend untuk mengisi informasi pada halaman aplikasi.

### 2.3.4 Menambahkan Transaksi

```python
@app.post("/api/transactions")
def add_transaction() -> Any:
    user_id = int(session["user_id"])
    transaction = parse_transaction(request.get_json(silent=True))
    with connect_db() as connection:
        row = execute(
            connection,
            """
            INSERT INTO transactions (user_id, name, category, amount, date)
            VALUES (?, ?, ?, ?, ?)
            RETURNING id
            """,
            (
                user_id,
                transaction["name"],
                transaction["category"],
                transaction["amount"],
                transaction["date"],
            ),
        ).fetchone()
        transaction["id"] = int(row["id"])
    return jsonify(transaction), 201
```

Endpoint `add_transaction()` menerima data transaksi dari antarmuka web. Data terlebih dahulu diperiksa oleh `parse_transaction()`, kemudian disimpan ke tabel transaksi bersama ID pengguna yang sedang login. Setelah berhasil, backend mengembalikan data transaksi beserta ID-nya dengan status respons `201`.

### 2.3.5 Memperbarui Anggaran

```python
@app.put("/api/budget")
def update_budget() -> Any:
    user_id = int(session["user_id"])
    payload = request.get_json(silent=True)
    if not isinstance(payload, dict):
        abort(400, description="Data anggaran tidak valid.")
    amount = payload.get("amount")
    if isinstance(amount, bool) or not isinstance(amount, (int, float)) or int(amount) != amount or amount < 1:
        abort(400, description="Anggaran harus berupa rupiah bulat lebih besar dari nol.")

    month = current_month()
    with connect_db() as connection:
        execute(
            connection,
            """
            INSERT INTO budgets (user_id, month, amount) VALUES (?, ?, ?)
            ON CONFLICT(user_id, month) DO UPDATE SET amount = excluded.amount
            """,
            (user_id, month, int(amount)),
        )
    return jsonify({"month": month, "budget": int(amount)})
```

Endpoint `update_budget()` menerima anggaran baru, memastikan nilainya berupa rupiah bulat yang lebih besar dari nol, lalu menyimpan anggaran untuk bulan berjalan. Jika pengguna sudah memiliki anggaran pada bulan tersebut, nilai lama diperbarui. Respons yang dikirim kembali berisi bulan dan nilai anggaran yang tersimpan.

### 2.3.6 Menampilkan Riwayat Bulanan

```python
@app.get("/api/history/<month>")
def history_detail(month: str) -> Any:
    user_id = int(session["user_id"])
    if not MONTH_PATTERN.fullmatch(month) or month >= current_month():
        abort(404, description="Riwayat bulan tersebut tidak tersedia.")
    with connect_db() as connection:
        transactions = transaction_list(connection, user_id, month)
        if not transactions:
            abort(404, description="Belum ada transaksi pada bulan tersebut.")
        summary = month_summary(connection, user_id, month)
        totals: dict[str, int] = {}
        for transaction in transactions:
            category = transaction["category"]
            totals[category] = totals.get(category, 0) + int(transaction["amount"])
        summary["transactions"] = transactions
        summary["categories"] = [
            {"category": category, "amount": amount}
            for category, amount in sorted(totals.items(), key=lambda item: item[1], reverse=True)
        ]
        return jsonify(summary)
```

Endpoint `history_detail()` menampilkan riwayat untuk bulan yang dipilih. Backend memastikan format bulan valid dan bulan tersebut sudah berlalu, kemudian mengambil transaksi milik pengguna. Nominal transaksi dijumlahkan berdasarkan kategori dan digabungkan dengan ringkasan bulanan. Data tersebut dikirim ke antarmuka untuk ditampilkan sebagai rincian riwayat.

# BAB III

# PENUTUP


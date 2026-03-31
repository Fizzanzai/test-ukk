# 📊 QUICK REFERENCE - ASPIRASI SISWA

## Alur Sistem Aspirasi Siswa

```
┌─────────────────────────────────────────────────────────────────┐
│                      HALAMAN PUBLIK                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  index.php (Beranda)                                             │
│  ↓ (klik "Ayo Berikan Aspirasi")                                │
│  aspirasi-siswa.php (Lihat semua aspirasi)                      │
│  ↓ (klik "+ Kirim Aspirasi")                                   │
│  kirim-aspirasi.php (Form input aspirasi)                       │
│  ↓ (set $_POST['kirim'])                                       │
│  ✓ INSERT tb_input_aspirasi                                     │
│  ✓ INSERT tb_aspirasi (status="Menunggu")                       │
│  ↓ (success message)                                            │
│  aspirasi-siswa.php (refresh, lihat aspirasi baru)             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                      HALAMAN ADMIN                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  login.php (Input username & password)                          │
│  ↓ (set $_POST['login'])                                       │
│  ✓ Query tb_admin dengan WHERE username & password               │
│  ✓ Jika ditemukan: SET $_SESSION['status_login']=true          │
│  ✓ Redirect ke dashboard-admin.php                              │
│  ↓                                                               │
│  dashboard-admin.php (Dashboard overview)                       │
│  ├─ Statistik aspirasi (total, menunggu, proses, selesai)      │
│  └─ Menu ke halaman lain                                        │
│      ↓                                                            │
│      ┌─────────────────────────────────────────────┐             │
│      │                                             │             │
│      | aspirasi-admin.php (Lihat & filter aspirasi)             │
│      | ├─ Filter by: tanggal, kategori, NIS, kelas             │
│      | ├─ Tabel dengan action: Balas (→ balas-aspirasi.php)    │
│      | └─ Delete aspirasi                                       │
│      |    └─ DELETE dari tb_aspirasi & tb_input_aspirasi        │
│      |                                                            │
│      | balas-aspirasi.php (Update status & feedback)            │
│      | ├─ GET id dari URL (?id=5)                              │
│      | ├─ Show detail aspirasi (read-only)                      │
│      | └─ Form: status dropdown & feedback textarea             │
│      |    └─ UPDATE tb_aspirasi SET status, feedback            │
│      |                                                            │
│      | siswa-admin.php (Kelola data siswa)                      │
│      | ├─ Tambah siswa (NIS, kelas)                             │
│      | │  └─ INSERT INTO tb_siswa                               │
│      | ├─ Filter & lihat daftar siswa                           │
│      | └─ Delete siswa                                           │
│      |    └─ DELETE dari tb_input_aspirasi, tb_aspirasi,        │
│      |       tb_siswa (cascade)                                  │
│      |                                                            │
│      | kategori-admin.php (Kelola kategori)                     │
│      | ├─ Tambah kategori                                       │
│      | │  └─ INSERT INTO tb_kategori                            │
│      | ├─ Lihat daftar kategori                                 │
│      | └─ Delete kategori                                        │
│      |    └─ DELETE kasuing aspirasi terkait                    │
│      │                                                            │
│      └─ logout.php                                               │
│         ├─ session_destroy()                                     │
│         └─ Redirect ke login.php                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🗂️ FILE MAPPING

| File | Fungsi | Akses | Include |
|------|--------|-------|---------|
| `db.php` | Koneksi DB | Semua file | ✓ |
| `index.php` | Beranda | Public | ✗ |
| `login.php` | Form login | Public | ✓ |
| `logout.php` | Exit session | Admin only | ✓ |
| `dashboard-admin.php` | Dashboard | Admin only | ✓ |
| `aspirasi-siswa.php` | Lihat aspirasi | Public | ✓ |
| `kirim-aspirasi.php` | Form input | Public | ✓ |
| `aspirasi-admin.php` | Manajemen aspirasi | Admin only | ✓ |
| `balas-aspirasi.php` | Update status | Admin only | ✓ |
| `siswa-admin.php` | Kelola siswa | Admin only | ✓ |
| `kategori-admin.php` | Kelola kategori | Admin only | ✓ |
| `css/style.css` | Styling | Semua file | ✓ |

---

## 🗄️ DATABASE RELATIONSHIPS

```
tb_admin
  └─ username (String)
  └─ password (MD5 encrypted)

tb_siswa
  └─ nis (PK)
  └─ kelas (String)
     ││
     │└─→ tb_input_aspirasi.nis (FK)

tb_kategori
  └─ id_kategori (PK)
  └─ ket_kategori (String)
     │
     └─→ tb_input_aspirasi.id_kategori (FK)

tb_input_aspirasi
  └─ id_pelaporan (PK)
  ├─ nis (FK) → tb_siswa.nis
  ├─ id_kategori (FK) → tb_kategori.id_kategori
  ├─ lokasi (String)
  ├─ ket (Text)
  └─ created_at (Timestamp)
     │
     └─→ tb_aspirasi.id_pelaporan (FK)

tb_aspirasi
  └─ id_pelaporan (PK/FK)
  ├─ status (Enum: Menunggu, Proses, Selesai)
  └─ feedback (Text)
```

---

## 🔧 FUNGSI UTAMA PHP

### Database Functions
```php
mysqli_connect($host, $user, $pass, $db)     // Koneksi DB
mysqli_query($conn, $sql)                     // Jalankan query
mysqli_fetch_array($result)                   // Ambil 1 baris (array)
mysqli_fetch_assoc($result)                   // Ambil 1 baris (assoc)
mysqli_num_rows($result)                      // Hitung baris
mysqli_insert_id($conn)                       // Dapat ID insert terakhir
```

### String Functions
```php
isset($var)                  // Cek variabel ada?
empty($var)                  // Cek variabel kosong?
md5($string)                 // Enkripsi MD5
htmlspecialchars($string)   // Escape HTML (keamanan XSS)
```

### Array Functions
```php
$_GET['name']               // Dari URL (?name=value)
$_POST['name']              // Dari form (POST method)
$_SESSION['name']           // Session variable
$_FILES['name']             // File upload
```

### Date Functions
```php
date("format", $timestamp)  // Format tanggal
strtotime($datestring)      // String → Unix timestamp
```

### Session Functions
```php
session_start()             // Mulai session
session_destroy()           // Hapus session
```

---

## 🔐 SECURITY CHECK

| Aspek | Status | Catatan |
|-------|--------|---------|
| Login | ✓ Baik | Pakai $_SESSION |
| Password | ⚠️ Could be better | Pakai MD5 (sudah deprecated) |
| Input Validation | ✗ Kurang | Tidak ada sanitasi input |
| SQL Injection | ✗ Rentan | Pakai prepared statement lebih baik |
| XSS Protection | ⚠️ Partial | Output tidak ter-escape |
| CSRF Token | ✗ Tidak ada | Tambahkan token di form |
| Access Control | ✓ Baik | Mengecek $_SESSION['status_login'] |

---

## 📝 TEMPLATE UNTUK UJIAN

### Saat ditanya "Jelaskan file X"

1. **Fungsi file** → "File ini berfungsi untuk..."
2. **Include/Library** → "File ini include 'db.php' untuk koneksi database"
3. **Login Check** → (jika ada) "Ada pengecekan session untuk memastikan user sudah login"
4. **Main Logic** → "Logika utamanya:..."
5. **Database Operation** → "Query yang digunakan: INSERT/SELECT/UPDATE/DELETE"
6. **Error Handling** → "Jika error, tampilkan pesan: alert()"
7. **Alur Kontrol** → "Flow-nya: input form → proses → database → redirect"
8. **Tampilan** → "Menampilkan HTML dengan styling dari css/style.css"

---

## 💾 MySQL Commands Reference

```sql
-- INSERT (CREATE)
INSERT INTO table (col1, col2) VALUES ('value1', 'value2');

-- SELECT (READ)
SELECT * FROM table WHERE kondisi;
SELECT col1, col2 FROM table WHERE kondisi;
SELECT * FROM table1 JOIN table2 ON relasi WHERE kondisi;

-- UPDATE (UPDATE)
UPDATE table SET col1='value1' WHERE kondisi;

-- DELETE (DELETE)
DELETE FROM table WHERE kondisi;

-- COUNT
SELECT COUNT(*) AS total FROM table WHERE kondisi;

-- DATE FUNCTIONS
DATE(column)                    -- Ambil tanggal saja (Y-m-d)
MONTH(column)                   -- Ambil bulan (1-12)
BETWEEN date1 AND date2         -- Range tanggal
DATE_FORMAT(column, '%Y-%m-%d') -- Format custom
```

---

## 🎯 POIN PENTING UNTUK UJIAN

1. **Struktur Database**: Pahami 5 tabel dan foreign key relationships
2. **Alur Login**: Session → Cek DB → Set SESSION → Redirect
3. **CRUD**: Create (INSERT), Read (SELECT), Update (UPDATE), Delete (DELETE)
4. **JOIN**: Untuk relasi antar tabel mengambil data dari multiple table
5. **Filter/Search**: Dynamic WHERE clause berdasarkan user input
6. **Status & Badge**: Conditional CSS class berdasar nilai status
7. **Cascade Delete**: Hapus parent juga hapus child (relasi)
8. **Session Management**: Gunakan $_SESSION untuk auth & permission

---

## 🚨 Common Mistakes (Hindari!)

```php
// ❌ JANGAN: Direct input ke query (SQL Injection!)
$username = $_GET['username'];
$query = "SELECT * FROM tb_admin WHERE username='$username'";

// ✓ HARUS: Pakai prepared statement
$stmt = $conn->prepare("SELECT * FROM tb_admin WHERE username=?");
$stmt->bind_param("s", $username);

// ❌ JANGAN: Direct output (XSS!)
echo $row['ket'];

// ✓ HARUS: Escape HTML
echo htmlspecialchars($row['ket']);

// ❌ JANGAN: Password plain text
$password = $_POST['password'];  // Simpan langsung!

// ✓ HARUS: Hash password
$password = password_hash($_POST['password'], PASSWORD_DEFAULT);

// ❌ JANGAN: DELETE tanpa WHERE
DELETE FROM tb_aspirasi;  // Hapus SEMUA data!

// ✓ HARUS: Spesifik ID
DELETE FROM tb_aspirasi WHERE id_pelaporan='$id';

// ❌ JANGAN: Form tanpa CSRF token
<form method="POST">...

// ✓ HARUS: Ada token validation
<input type="hidden" name="csrf_token" value="<?= $_SESSION['token'] ?>">
```

---

## 📚 Dokumentasi Terkait

Lihat file `DOKUMENTASI_LENGKAP.md` untuk penjelasan detail setiap file.

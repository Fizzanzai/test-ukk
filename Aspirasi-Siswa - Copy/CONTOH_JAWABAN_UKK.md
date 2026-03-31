# 🎓 TEMPLATE JAWABAN UKK - SISTEM ASPIRASI SISWA

Gunakan template ini untuk menjawab pertanyaan ujian tentang project Aspirasi Siswa

---

## TEMPLATE JAWABAN PERTANYAAN UMUM

### Pertanyaan 1: "Jelaskan alur sistem aspirasi siswa dari awal!"

**JAWAB:**

Sistem Aspirasi Siswa memiliki 2 alur utama: **Alur Siswa** dan **Alur Admin**.

#### **ALUR SISWA:**

1. Siswa membuka website di halaman `index.php` (beranda)
2. Siswa melihat deskripsi dan fitur sistem
3. Siswa mengklik tombol "🚀 Ayo Berikan Aspirasi" 
4. Diarahkan ke `aspirasi-siswa.php` yang menampilkan:
   - Statistik aspirasi (total, menunggu, proses, selesai) dalam bentuk card
   - Tabel semua aspirasi dengan kolom NIS, Kelas, Kategori, Status, Feedback, dan tanggal
5. Siswa mengklik "+ Kirim Aspirasi" → ke halaman `kirim-aspirasi.php`
6. Di form ini, siswa mengisi:
   - NIS (dropdown dari tabel tb_siswa)
   - Kategori (dropdown dari tabel tb_kategori)
   - Lokasi (textbox)
   - Keterangan (textarea)
7. Siswa mengklik "Kirim" → form di-submit dengan method POST
8. Sistem melakukan proses:
   - **INSERT ke tb_input_aspirasi** dengan data nis, id_kategori, lokasi, ket
   - Ambil **id_pelaporan** yang baru dibuat menggunakan `mysqli_insert_id()`
   - **INSERT ke tb_aspirasi** dengan status otomatis "Menunggu" dan id_pelaporan
9. Muncul pesan alert "Aspirasi berhasil dikirim"
10. Siswa di-redirect ke `aspirasi-siswa.php` dan dapat melihat aspirasi mereka di tabel

#### **ALUR ADMIN:**

1. Admin membuka `login.php`
2. Input username dan password, diklik tombol "Login"
3. Form di-submit dengan method POST ke `login.php`
4. Sistem memproses:
   - Ambil username dari form: `$username = $_POST['username']`
   - Enkripsi password dengan MD5: `$password = md5($_POST['password'])`
   - Query tabel tb_admin: `SELECT * FROM tb_admin WHERE username='$username' AND password='$password'`
   - Cek hasil dengan `mysqli_num_rows()` > 0 (ditemukan)
5. Jika login berhasil:
   - Set **session**: `$_SESSION['status_login'] = true` dan `$_SESSION['admin'] = $data`
   - Redirect ke `dashboard-admin.php`
6. Di dashboard, admin melihat:
   - 4 card statistik: Total, Menunggu, Proses, Selesai
   - Tabel aspirasi terbaru (5 data terakhir)
   - Menu navigasi ke fitur lain
7. Admin dapat:
   - **Manajemen Aspirasi** (`aspirasi-admin.php`):
     - Filter aspirasi by tanggal, kategori, NIS, kelas, bulan
     - Klik "Balas" → ke `balas-aspirasi.php` untuk update status & feedback
     - Klik "Hapus" → DELETE dari tb_aspirasi dan tb_input_aspirasi
   - **Manajemen Siswa** (`siswa-admin.php`):
     - Tambah siswa baru (NIS, kelas) → INSERT ke tb_siswa
     - Lihat daftar siswa dengan filter by kelas
     - Hapus siswa → CASCADE delete dari tb_input_aspirasi, tb_aspirasi, tb_siswa
   - **Manajemen Kategori** (`kategori-admin.php`):
     - Tambah kategori → INSERT ke tb_kategori
     - Hapus kategori → CASCADE delete aspirasi terkait
8. Saat logout (`logout.php`):
   - Jalankan `session_destroy()` untuk hapus session
   - Redirect ke `login.php`

---

### Pertanyaan 2: "Jelaskan proses login! Bagaimana sistem memvalidasi?"

**JAWAB:**

Proses login terdiri dari 3 tahap:

**TAHAP 1: INPUT DATA**
```php
// File: login.php
<form method="POST">
    <input type="text" name="username" placeholder="Username">
    <input type="password" name="password" placeholder="Password">
    <input type="submit" name="login" value="Login">
</form>
```
- Form menggunakan method POST untuk keamanan (data tidak terlihat di URL)
- Input username dan password dikirim ke server

**TAHAP 2: VALIDASI DATABASE**
```php
if (isset($_POST['login'])) {  // Cek form sudah di-submit
    
    $username = $_POST['username'];           // Ambil username
    $password = md5($_POST['password']);      // Enkripsi password dengan MD5
    
    // Query database untuk cari admin dengan username & password cocok
    $cek = mysqli_query($conn, "
        SELECT * FROM tb_admin 
        WHERE username='$username' 
        AND password='$password'
    ");
```
**PENJELASAN:**
- `isset($_POST['login'])` = Cek apakah tombol "Login" diklik
- `md5($_POST['password'])` = Enkripsi password user dengan MD5, harus cocok dengan password yang sudah tersimpan di database
- Query SELECT dengan WHERE 2 kondisi (username AND password harus cocok)

**TAHAP 3: CHECK HASIL & SET SESSION**
```php
    if (mysqli_num_rows($cek) > 0) {
        // JIKA DITEMUKAN (LOGIN BERHASIL)
        
        $data = mysqli_fetch_object($cek);    // Ambil data admin
        
        $_SESSION['status_login'] = true;     // Flag status login
        $_SESSION['admin'] = $data;           // Simpan obj admin
        
        // Redirect ke dashboard
        echo "<script>window.location='dashboard-admin.php'</script>";
        
    } else {
        // JIKA TIDAK DITEMUKAN (LOGIN GAGAL)
        echo "<script>alert('Login gagal!');</script>";
    }
}
```

**PENJELASAN:**
- `mysqli_num_rows($cek) > 0` = Ada hasil query berarti username & password cocok
- Jika cocok: set SESSION yang akan digunakan di halaman admin lainnya
- Jika tidak cocok: tampilkan alert "Login gagal!"

**KEAMANAN:**
- Password di-enkripsi dengan MD5 sebelum disimpan & dicek
- Menggunakan session untuk mencatat status login
- Setiap halaman admin mengecek: `if ($_SESSION['status_login'] != true) { redirect login }`

---

### Pertanyaan 3: "Jelaskan structure database! Berapa tabel & relasi?"

**JAWAB:**

Sistem Aspirasi Siswa menggunakan **5 tabel** dengan relasi sebagai berikut:

**TABEL 1: tb_admin**
```
Menyimpan data login admin
┌─ id_admin (PK) = ID unik admin
├─ username (String) = Username untuk login
└─ password (String) = Password ter-enkripsi MD5
```

**TABEL 2: tb_siswa**
```
Menyimpan data siswa
┌─ nis (PK) = Nomor Induk Siswa (Primary Key)
└─ kelas (String) = Kelas siswa (10A, 11B, 12C, dst)
```

**TABEL 3: tb_kategori**
```
Menyimpan kategori aspirasi
┌─ id_kategori (PK) = ID unik kategori
└─ ket_kategori (String) = Nama kategori (Fasilitas, Guru, Lingkungan, dst)
```

**TABEL 4: tb_input_aspirasi**
```
Menyimpan data aspirasi yang dikirim siswa
┌─ id_pelaporan (PK) = ID unik aspirasi
├─ nis (FK) → tb_siswa.nis = Siswa pemilik aspirasi
├─ id_kategori (FK) → tb_kategori.id_kategori = Kategori aspirasi
├─ lokasi (String) = Lokasi keluhan (Ruang Kelas, Kamar Mandi, dst)
├─ ket (Text) = Detail/keterangan keluhan
└─ created_at (Timestamp) = Waktu pengiriman aspirasi
```

**TABEL 5: tb_aspirasi**
```
Menyimpan status & feedback aspirasi
┌─ id_pelaporan (PK/FK) → tb_input_aspirasi.id_pelaporan = ID aspirasi
├─ status (Enum) = Status aspirasi (Menunggu/Proses/Selesai)
└─ feedback (Text) = Tanggapan/penyelesaian dari admin
```

**RELASI ANTAR TABEL:**

```
tb_siswa ←1:N→ tb_input_aspirasi
  ↑              ↓
  via nis    via id_pelaporan
                  ↓
              tb_aspirasi
                  ↑
              (1:1 relation)

tb_kategori ←1:N→ tb_input_aspirasi
  ↑              ↓
via id_kategori  (already shown above)
```

**PENJELASAN RELASI:**
- 1 siswa (NIS) bisa punya banyak aspirasi (1:N relation)
- 1 kategori bisa ada di banyak aspirasi (1:N relation)
- 1 aspirasi di input_aspirasi harus punya 1 status di aspirasi (1:1 relation)

**DATA FLOW SAAT SISWA KIRIM ASPIRASI:**
```
Siswa fill form (NIS, kategori, lokasi, ket)
    ↓
INSERT Into tb_input_aspirasi (nis='001', id_kategori='1', lokasi='...', ket='...')
    ↓ (dapat id_pelaporan = 5)
INSERT INTO tb_aspirasi (id_pelaporan='5', status='Menunggu')
    ↓
Aspirasi tersimpan dengan relasi ke siswa, kategori, & status
```

---

### Pertanyaan 4: "Apa perbedaan SELECT, INSERT, UPDATE, DELETE?"

**JAWAB:**

**1. SELECT (READ) - Membaca Data**

**Syntax:**
```sql
SELECT * FROM table;                          -- Ambil semua data
SELECT col1, col2 FROM table;                 -- Ambil kolom tertentu
SELECT * FROM table WHERE kondisi;           -- Ambil dengan filter
SELECT * FROM table1 JOIN table2 ON relasi;  -- Ambil dari 2 tabel
```

**Contoh di project:**
```php
// Ambil semua aspirasi
$query = mysqli_query($conn, "SELECT * FROM tb_input_aspirasi");

// Ambil dengan JOIN (4 tabel)
$query = mysqli_query($conn, "
    SELECT i.*, a.status, k.ket_kategori, s.kelas
    FROM tb_input_aspirasi i
    JOIN tb_aspirasi a ON i.id_pelaporan = a.id_pelaporan
    JOIN tb_kategori k ON i.id_kategori = k.id_kategori
    JOIN tb_siswa s ON i.nis = s.nis
");

// Ambil dengan filter
$query = mysqli_query($conn, "
    SELECT * FROM tb_aspirasi 
    WHERE status='Menunggu'
");
```

**Gunakan dalam PHP:**
```php
$result = mysqli_query($conn, "SELECT ...");
while ($row = mysqli_fetch_array($result)) {
    echo $row['nama'];  // Akses setiap data
}
```

---

**2. INSERT (CREATE) - Menambah Data**

**Syntax:**
```sql
INSERT INTO table (col1, col2, col3) VALUES ('val1', 'val2', 'val3');
```

**Contoh di project:**
```php
// Tambah aspirasi baru
mysqli_query($conn, "
    INSERT INTO tb_input_aspirasi (nis, id_kategori, lokasi, ket) 
    VALUES ('001', '1', 'Ruang Kelas', 'AC rusak')
");

// Ambil ID yang baru dibuat
$id_pelaporan = mysqli_insert_id($conn);

// Insert status dengan ID tadi
mysqli_query($conn, "
    INSERT INTO tb_aspirasi (id_pelaporan, status) 
    VALUES ('$id_pelaporan', 'Menunggu')
");
```

**Penjelasan:**
- INSERT menambah baris baru ke tabel
- `mysqli_insert_id()` = Ambil ID auto-increment yang baru dibuat
- Berguna saat perlu relasi antar tabel

---

**3. UPDATE (UPDATE) - Mengubah Data**

**Syntax:**
```sql
UPDATE table SET col1='value1', col2='value2' WHERE kondisi;
```

**Contoh di project:**
```php
// Update status dan feedback aspirasi
mysqli_query($conn, "
    UPDATE tb_aspirasi 
    SET status='Proses', 
        feedback='Akan dicek segera'
    WHERE id_pelaporan='5'
");
```

**Penjelasan:**
- UPDATE mengubah data yang sudah ada
- SET = Tentukan kolom mana & nilai baru
- WHERE = Tentukan baris mana yg diubah (berdasarkan ID/PK)
- ⚠️ JANGAN lupa WHERE! Kalau tidak ada WHERE, semua baris akan ter-update!

---

**4. DELETE (DELETE) - Menghapus Data**

**Syntax:**
```sql
DELETE FROM table WHERE kondisi;
```

**Contoh di project:**
```php
// Hapus aspirasi
mysqli_query($conn, "DELETE FROM tb_aspirasi WHERE id_pelaporan='5'");
mysqli_query($conn, "DELETE FROM tb_input_aspirasi WHERE id_pelaporan='5'");

// Hapus siswa beserta aspirasinya (CASCADE)
// 1. Ambil ID aspirasi siswa
$q = mysqli_query($conn, "SELECT id_pelaporan FROM tb_input_aspirasi WHERE nis='001'");
while ($d = mysqli_fetch_array($q)) {
    // 2. Hapus status aspirasi
    mysqli_query($conn, "DELETE FROM tb_aspirasi WHERE id_pelaporan='".$d['id_pelaporan']."'");
}
// 3. Hapus aspirasi
mysqli_query($conn, "DELETE FROM tb_input_aspirasi WHERE nis='001'");
// 4. Hapus siswa
mysqli_query($conn, "DELETE FROM tb_siswa WHERE nis='001'");
```

**Penjelasan:**
- DELETE menghapus baris dari tabel
- WHERE = Tentukan baris mana yg dihapus
- ⚠️ JANGAN lupa WHERE! Kalau tidak ada, semua data akan dihapus!!
- Jika ada relasi (Foreign Key), harus delete child dulu baru delete parent

---

**PERBANDINGAN:**

| Operation | Fungsi | Contoh SQL | Hasil |
|-----------|--------|------------|-------|
| SELECT | Membaca data | SELECT * FROM tb_siswa | Tampilkan semua siswa |
| INSERT | Tambah data | INSERT INTO tb_siswa ... | Tambah siswa baru |
| UPDATE | Ubah data | UPDATE tb_siswa SET kelas='11A' WHERE nis='001' | Ubah kelas siswa 001 |
| DELETE | Hapus data | DELETE FROM tb_siswa WHERE nis='001' | Hapus siswa 001 |

---

### Pertanyaan 5: "Apa itu JOIN? Mengapa digunakan?"

**JAWAB:**

**Pengertian JOIN:**

JOIN adalah syntax SQL untuk menggabungkan data dari 2 atau lebih tabel berdasarkan relasi (foreign key). Digunakan saat data tersebar di beberapa tabel tapi perlu ditampilkan bersama.

**Mengapa digunakan?**

Dalam sistem aspirasi, data aspirasi tersimpan di beberapa tabel:
- Nama siswa & kelas → tb_siswa
- Kategori aspirasi → tb_kategori  
- Detail aspirasi → tb_input_aspirasi
- Status & feedback → tb_aspirasi

Kalau hanya query tb_input_aspirasi, kita dapat id_kategori=1 (ID saja, bukan nama kategori). Dengan JOIN, kita bisa tampilkan "Fasilitas" langsung.

**Syntax:**
```sql
SELECT * FROM table1 
JOIN table2 ON table1.fk = table2.pk
WHERE kondisi;
```

**Contoh di project:**

```php
// Query tanpa JOIN (kurang informatif)
$query = "SELECT * FROM tb_input_aspirasi";
// Hasil: id_pelaporan, nis, id_kategori, lokasi, ket
// Masalah: id_kategori='1' (tidak tahu nama kategorinya)

// Query dengan JOIN (lebih informatif)
$query = "
    SELECT i.*, a.status, k.ket_kategori, s.kelas
    FROM tb_input_aspirasi i
    JOIN tb_aspirasi a ON i.id_pelaporan = a.id_pelaporan
    JOIN tb_kategori k ON i.id_kategori = k.id_kategori
    JOIN tb_siswa s ON i.nis = s.nis
";
// Hasil: semua kolom dari tb_input_aspirasi PLUS
//        status, feedback (dari tb_aspirasi)
//        ket_kategori (dari tb_kategori) → "Fasilitas" bukan '1'
//        kelas (dari tb_siswa) → "10A" bukan hanya NIS
```

**Penjelasan Query:**

```
FROM tb_input_aspirasi i          ← Table utama (aliased 'i')
  ↓
JOIN tb_aspirasi a                ← Join table aspirasi (aliased 'a')
  ON i.id_pelaporan = a.id_pelaporan    ← Relasi: PK input = PK aspirasi
  ↓
JOIN tb_kategori k                ← Join table kategori (aliased 'k')
  ON i.id_kategori = k.id_kategori      ← Relasi: FK = PK kategori
  ↓
JOIN tb_siswa s                   ← Join table siswa (aliased 's')
  ON i.nis = s.nis                      ← Relasi: FK = PK siswa
```

**Alias (i, a, k, s):**
- Singkatan nama tabel untuk penulisan lebih singkat
- `i.id_pelaporan` = kolom id_pelaporan dari tb_input_aspirasi
- `k.ket_kategori` = kolom ket_kategori dari tb_kategori

**Hasil JOIN:**
```
Row setelah JOIN memiliki all columns:
id_pelaporan | nis | id_kategori | lokasi | ket | status | feedback | ket_kategori | kelas
5            | 001 | 1           | Ruang  | AC  | Proses | Akan ... | Fasilitas    | 10A
```

Sekarang kita bisa tampilkan text yang lebih readable (Fasilitas bukan 1, 10A bukan hanya NIS)

---

### Pertanyaan 6: "Jelaskan SESSION dalam login! Apa fungsinya?"

**JAWAB:**

**Fungsi SESSION:**

SESSION adalah cara PHP untuk menyimpan data user di server selama mereka browse website. Digunakan untuk mengingat user sudah login atau belum tanpa perlu login ulang setiap halaman.

**Flow SESSION:**

```
1. User login di login.php
   ↓
2. Username & password valid
   ↓
3. Set SESSION:
   $_SESSION['status_login'] = true;
   $_SESSION['admin'] = $data_admin;
   ↓
4. Server kirim SESSION ID ke browser (cookie)
   ↓
5. User akses halaman lain (aspirasi-admin.php)
   ↓
6. Browser kirim SESSION ID balik ke server
   ↓
7. Server cek: $_SESSION['status_login'] ada & true?
   ↓
8. YA → Tampilkan halaman
   TIDAK → Redirect ke login.php
```

**Kode di project:**

**Saat Login (login.php):**
```php
if (mysqli_num_rows($cek) > 0) {
    $data = mysqli_fetch_object($cek);
    
    // SET SESSION
    $_SESSION['status_login'] = true;
    $_SESSION['admin'] = $data;
    
    // Redirect ke dashboard
    echo "<script>window.location='dashboard-admin.php'</script>";
}
```

**Mengecek Session di halaman admin (dashboard-admin.php):**
```php
session_start();  // Mulai session, ambil data dari server

// Cek: status_login sudah true?
if ($_SESSION['status_login'] != true) {
    // Jika tidak, redirect ke login
    echo '<script>window.location="login.php"</script>';
}
// Jika yes, lanjutkan tampil halaman ✓
```

**Saat Logout (logout.php):**
```php
session_start();
session_destroy();  // Hapus session data
echo "<script>window.location='login.php'</script>";  // Redirect login
```

**Keuntungan SESSION:**

| Keuntungan | Penjelasan |
|-----------|-----------|
| Private | Data tersimpan di server, tidak terlihat di browser |
| Secure | Hanya session ID (random) yang dikirim ke client |
| Persistent | User tetap login sampai session expired atau logout |
| Easy to use | Syntax sederhana: `$_SESSION['key'] = value` |

**Vs Cookie (berbeda):**

| SESSION | COOKIE |
|---------|--------|
| Tersimpan di server | Tersimpan di browser/client |
| Secure (data tidak visible) | Less secure (data bisa dilihat) |
| Expired saat close browser | Bisa set expiration time |
| Untuk data sensitif | Untuk data non-sensitif (preferensi) |

---

## KONTEKS JARINGAN & INFRASTRUCTURE

Saat user login, ini yang terjadi secara teknis:

```
USER BROWSER                           SERVER
    │                                    │
    │─── Login form (POST) auth data ───→│
    │                                    │
    │                         Cek database tb_admin
    │                         username & password valid?
    │                                    │
    │                         YES: $_SESSION['status_login']=true
    │                         Simpan session di memory server
    │                                    │
    │←─── Response + Set-Cookie header ──│ (Session ID)
    │     Redirect: dashboard-admin.php  │
    │                                    │
    │─── GET dashboard-admin.php ───────→│
    │     + Cookie: PHPSESSID=abc123    │
    │                                    │
    │                         session_start();
    │                         Ambil $_SESSION['status_login']
    │                         Check: true?
    │                                    │
    │←─── HTML halaman dashboard ───────│
    │                                    │
```

**Kesimpulan:**
- SESSION digunakan untuk track "siapa user yang sedang browse"
- Setiap halaman admin mengecek session sebelum tampil
- Kalau session tidak ada/invalid, redirect ke login
- Saat logout, session dihapus, user harus login ulang

---

## TEMPLATE UNTUK SOAL ESSAY

### Jika ditanya: "Jelaskan secara garis besar cara kerja sistem ini!"

**JAWAB STRUKTUR:**

1. **Pendahuluan (1-2 kalimat)**
   - "Sistem Aspirasi Siswa adalah aplikasi web untuk menampung aspirasi/saran dari siswa dengan admin yang mengelola."

2. **Architecture (2-3 kalimat)**
   - "Sistem terdiri dari 2 bagian: halaman publik (untuk siswa) dan halaman admin."
   - "Database memiliki 5 tabel: tb_admin, tb_siswa, tb_kategori, tb_input_aspirasi, tb_aspirasi."

3. **Alur Siswa (3-4 poin)**
   - Siswa input aspirasi di form
   - Data disimpan ke database
   - Siswa bisa lihat status aspirasi di halaman aspirasi-siswa.php

4. **Alur Admin (3-4 poin)**
   - Login dengan session authentication
   - Kelola aspirasi, siswa, kategori
   - Update status & feedback aspirasi

5. **Teknologi (1-2 kalimat)**
   - "Menggunakan PHP, MySQL, HTML, CSS"
   - "Framework: Native PHP (tanpa framework)"

6. **Kesimpulan (1 kalimat)**
   - "Sistem ini memudahkan komunikasi antara siswa dan pihak sekolah."

---

### Review Dokumen Sebelum Ujian

✓ Baca DOKUMENTASI_LENGKAP.md (penjelasan detail)
✓ Baca QUICK_REFERENCE.md (ringkasan & cheat sheet)
✓ Baca file ini (template jawaban)
✓ Pahami setiap file PHP (lihat logic flow)
✓ Pahami database relationships
✓ Hafal main functions (mysqli_query, isset, session_start, dll)
✓ Siap untuk berbagai pertanyaan ujian!

---

**GOOD LUCK! 🚀**

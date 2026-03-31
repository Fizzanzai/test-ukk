# 📚 DOKUMENTASI LENGKAP SISTEM ASPIRASI SISWA
## Untuk Ujian Kompetensi Keahlian (UKK)

---

## 📋 DAFTAR ISI
1. [Struktur Database](#struktur-database)
2. [db.php - Koneksi Database](#dbphp)
3. [index.php - Halaman Utama](#indexphp)
4. [login.php - Login Admin](#loginphp)
5. [logout.php - Keluar](#logoutphp)
6. [dashboard-admin.php - Dashboard Admin](#dashboard-adminphp)
7. [aspirasi-siswa.php - Daftar Aspirasi](#aspirasi-siswaphp)
8. [kirim-aspirasi.php - Form Input](#kirim-aspirasiph)
9. [aspirasi-admin.php - Manajemen Aspirasi](#aspirasi-adminphp)
10. [balas-aspirasi.php - Balas Aspirasi](#balas-aspirasiph)
11. [siswa-admin.php - Manajemen Siswa](#siswa-adminphp)
12. [kategori-admin.php - Manajemen Kategori](#kategori-adminphp)
13. [style.css - Styling](#stylecss)

---

## 🗄️ STRUKTUR DATABASE

### Tabel 1: `tb_admin`
```
Menyimpan data login admin
- id_admin (Primary Key)
- username (Username admin)
- password (Password ter-enkripsi MD5)
```

### Tabel 2: `tb_siswa`
```
Menyimpan data siswa
- nis (Primary Key - Nomor Induk Siswa)
- kelas (Kelas siswa: 10A, 11B, 12C, dll)
```

### Tabel 3: `tb_kategori`
```
Menyimpan kategori aspirasi/keluhan
- id_kategori (Primary Key)
- ket_kategori (Nama kategori: Fasilitas, Guru, Lingkungan, dll)
```

### Tabel 4: `tb_input_aspirasi`
```
Menyimpan data aspirasi yang dikirim siswa
- id_pelaporan (Primary Key)
- nis (Foreign Key ke tb_siswa)
- id_kategori (Foreign Key ke tb_kategori)
- lokasi (Lokasi detail keluhan: Ruang Kelas, Kamar Mandi, dll)
- ket (Keterangan/detail keluhan)
- created_at (Waktu pengiriman)
```

### Tabel 5: `tb_aspirasi`
```
Menyimpan status dan feedback aspirasi
- id_pelaporan (Primary Key)
- status (Status: Menunggu, Proses, Selesai)
- feedback (Tanggapan/penyelesaian dari admin)
```

---

## 📄 PENJELASAN SETIAP FILE

---

### db.php
**FUNGSI**: Koneksi ke Database MySQL

```php
<?php
$host = "localhost";      // Alamat server database
$user = "root";           // Username MySQL
$pass = "";               // Password MySQL (kosong untuk default)
$db = "db_aspirasi_siswa"; // Nama database

// mysqli_connect() = Fungsi PHP untuk koneksi ke MySQL
// $conn = Variable yang menyimpan koneksi
$conn = mysqli_connect($host, $user, $pass, $db);

// if(!$conn) = Jika koneksi gagal
// die() = Hentikan program dan tampilkan error
if (!$conn) {
    die("Koneksi gagal: " . mysqli_connect_error());
}
?>
```

**LOGIKA**:
- Mnyambung ke MySQL dengan kredensial yang ditentukan
- Jika gagal, tampilkan pesan error dan hentikan program
- `$conn` digunakan di semua file lain untuk melakukan query ke database

---

### index.php
**FUNGSI**: Halaman Utama/Beranda Website

**LOGIKA KONTEN:**
1. **Header** - Menu navigasi dengan logo
2. **Hero Section** - Penjelasan tujuan website dengan CTA button
3. **Fitur Section** - 4 kotak yang menjelaskan keunggulan sistem:
   - Mudah Digunakan
   - Proses Cepat
   - Transparan
   - Ada Feedback
4. **Footer** - Copyright text

**NAVIGASI MENU**:
- Beranda (index.php)
- Aspirasi (aspirasi-siswa.php) - untuk melihat semua aspirasi
- Login Admin (login.php) - untuk masuk ke area admin

**KETERANGAN HTML**:
```html
<!DOCTYPE html> = Deklarasi tipe dokumen HTML5
<head> = Bagian metadata (judul, CSS, dll)
<body> = Bagian konten utama
<header> = Bagian header/navigasi
<div class="hero"> = Sektion hero dengan tulisan besar
<div class="section fitur"> = Bagian fitur dengan 4 kotak
<footer> = Bagian footer
```

---

### login.php
**FUNGSI**: Halaman Login Admin untuk akses area admin

**CARA KERJA:**

#### 1. **CEK LOGIN (Baris 3-19)**
```php
if (isset($_POST['login'])) {
    // Jika form login di-submit
    
    $username = $_POST['username'];           // Ambil username dari form
    $password = md5($_POST['password']);      // Ambil password & enkripsi MD5
    
    // Query untuk cari admin dengan username & password tersebut
    $cek = mysqli_query($conn, "
        SELECT * FROM tb_admin 
        WHERE username='$username' 
        AND password='$password'
    ");
    
    // mysqli_num_rows() = Hitung berapa baris hasil query
    if (mysqli_num_rows($cek) > 0) {
        // Jika ditemukan (login berhasil)
        
        $data = mysqli_fetch_object($cek);    // Ambil data admin
        
        // Simpan data ke SESSION
        $_SESSION['status_login'] = true;     // Tandai sudah login
        $_SESSION['admin'] = $data;           // Simpan data admin
        
        // Arahkan ke dashboard
        echo "<script>window.location='dashboard-admin.php'</script>";
        
    } else {
        // Jika tidak ditemukan (login gagal)
        echo "<script>alert('Login gagal!');</script>";
    }
}
```

**KEAMANAN ENKRIPSI**:
- Password di-enkripsi menggunakan MD5 sebelum disimpan dan dicek
- Contoh: "123456" → "e10adc3949ba59abbe56e057f20f883e" (MD5)

#### 2. **FORM LOGIN (Baris 21-48)**
```html
<form method="POST">
    <!-- Menggunakan POST agar data rahasia tidak terlihat di URL -->
    <input type="text" name="username" placeholder="Username">
    <input type="password" name="password" placeholder="Password">
    <!-- type="password" menyembunyikan karakter password -->
    <input type="submit" name="login" value="Login">
</form>
```

---

### logout.php
**FUNGSI**: Keluar dari akun admin

```php
<?php
session_start();           // Mulai session
session_destroy();         // Hapus semua data session
echo "<script>window.location='login.php'</script>"; 
// Arahkan balik ke login
?>
```

**LOGIKA SEDERHANA**:
1. Mulai session
2. Hapus semua data session (status_login, data admin)
3. Arahkan ke halaman login

---

### dashboard-admin.php
**FUNGSI**: Halaman utama admin dengan statistik

**FITUR CEK LOGIN (Baris 3-5)**:
```php
session_start();
include 'db.php';

// CEK apakah user sudah login
if ($_SESSION['status_login'] != true) {
    // Jika belum login, arahkan ke login.php
    echo '<script>window.location="login.php"</script>';
}
```
**⚠️ CEK INI DIGUNAKAN DI SEMUA HALAMAN ADMIN**

**STATISTIK DASHBOARD (Baris 7-44)**:

Menghitung jumlah aspirasi dengan status berbeda:

```php
// Hitung TOTAL aspirasi
$total = mysqli_fetch_assoc(mysqli_query($conn, "
    SELECT COUNT(*) AS total FROM tb_input_aspirasi
"))['total'];

// Hitung aspirasi dengan status MENUNGGU
$menunggu = mysqli_fetch_assoc(mysqli_query($conn, "
    SELECT COUNT(*) AS total 
    FROM tb_input_aspirasi i
    JOIN tb_aspirasi a ON i.id_pelaporan = a.id_pelaporan
    WHERE a.status='Menunggu'
"))['total'];

// Sama seperti di atas untuk Proses & Selesai
```

**PENJELASAN QUERY**:
- `COUNT(*)` = Menghitung jumlah baris
- `AS total` = Beri nama kolom hasil dengan 'total'
- `['total']` = Ambil nilai 'total' dari hasil
- `JOIN` = Menggabung data dari 2 tabel untuk relasi

**TAMPILAN DASHBOARD**:
```html
<!-- Menampilkan 4 kartu statistik dengan warna berbeda -->
<div class="card card-biru">
    <h4>Total Aspirasi</h4>
    <h2><?= $total ?></h2>
</div>
<!-- Warna merah untuk Menunggu, kuning untuk Proses, hijau Selesai -->
```

**TABEL ASPIRASI TERBARU**:
- Query ambil 5 aspirasi terakhir (ORDER BY created_at DESC LIMIT 5)
- Tampilkan dalam tabel dengan format tanggal: dd-mm-yyyy HH:mm:ss

---

### aspirasi-siswa.php
**FUNGSI**: Halaman publik untuk melihat semua aspirasi dengan statistik

**MIRIP DENGAN dashboard-admin.php** tetapi:
- TIDAK ada pengecekan login (bisa diakses siapa saja)
- Menampilkan aspirasi kepada semua orang
- Ada tombol "+ Kirim Aspirasi" untuk mengirim aspirasi baru

**QUERY DATA**:
```php
$query = mysqli_query($conn, "
    SELECT i.*, a.status, a.feedback, k.ket_kategori, s.kelas
    FROM tb_input_aspirasi i
    JOIN tb_aspirasi a ON i.id_pelaporan = a.id_pelaporan
    JOIN tb_kategori k ON i.id_kategori = k.id_kategori
    JOIN tb_siswa s ON i.nis = s.nis
    ORDER BY i.created_at DESC
");
```

**PENJELASAN JOIN TABEL**:
- Ambil dari 4 tabel sekaligus:
  - tb_input_aspirasi (data aspirasi)
  - tb_aspirasi (status & feedback)
  - tb_kategori (nama kategori)
  - tb_siswa (kelas siswa)

**TAMPILAN TABEL ASPIRASI**:
```
No | NIS | Kelas | Kategori | Lokasi | Keterangan | Status | Feedback | Tanggal
1  | 001 | 10A   | Fasilitas| Ruang Kelas | AC rusak | Proses | Akan diperbaiki | 01-04-2026 ...
```

---

### kirim-aspirasi.php
**FUNGSI**: Form untuk siswa mengirim aspirasi baru

#### 1. **PROSES SUBMIT FORM (Baris 3-42)**

```php
if (isset($_POST['kirim'])) {
    // JIKA FORM DIKLIK TOMBOL KIRIM
    
    // Ambil data dari form
    $nis = $_POST['nis'];
    $kategori = $_POST['id_kategori'];
    $lokasi = $_POST['lokasi'];
    $ket = $_POST['ket'];
    
    // INSERT DATA KE TABEL tb_input_aspirasi
    mysqli_query($conn, "
        INSERT INTO tb_input_aspirasi (nis, id_kategori, lokasi, ket) 
        VALUES ('$nis', '$kategori', '$lokasi', '$ket')
    ");
    
    // AMBIL ID PELAPORAN YANG BARU DIBUAT
    $id_pelaporan = mysqli_insert_id($conn);
    // mysqli_insert_id() = Ambil ID auto-increment terakhir yang dimasukkan
    
    // INSERT STATUS MENUNGGU KE TABEL tb_aspirasi
    // Setiap aspirasi baru otomatis berstatus MENUNGGU
    mysqli_query($conn, "
        INSERT INTO tb_aspirasi (status, id_pelaporan) 
        VALUES ('Menunggu', '$id_pelaporan')
    ");
    
    // Tampilkan pesan sukses dan arahkan
    echo "<script>
        alert('Aspirasi berhasil dikirim');
        window.location='aspirasi-siswa.php';
    </script>";
}
```

**LOGIKA ALUR**:
```
Siswa isi form → Klik kirim → 
Tab 1: Insert ke tb_input_aspirasi → 
Dapat id_pelaporan → 
Tab 2: Insert status MENUNGGU ke tb_aspirasi → 
Berhasil!
```

#### 2. **FORM INPUT (Baris 44-100)**

```html
<select name="nis" id="nis" class="input-control" required>
    <!-- Dropdown memilih NIS siswa -->
    <!-- onchange="setKelas()" = Fungsi JS (belum ada di file ini!) -->
    <!-- data-kelas = Atribut custom untuk menyimpan kelas -->
</select>

<select name="id_kategori" class="input-control" required>
    <!-- Dropdown memilih kategori keluhan -->
    <?php
    $kat = mysqli_query($conn, "SELECT * FROM tb_kategori");
    while ($k = mysqli_fetch_array($kat)) {
    ?>
        <option value="<?= $k['id_kategori'] ?>">
            <?= $k['ket_kategori'] ?>
        </option>
    <?php } ?>
</select>

<input type="text" name="lokasi" placeholder="Lokasi">
<!-- Contoh: Ruang Kelas, Kamar Mandi, Halaman Depan -->

<textarea name="ket" placeholder="Keterangan">
<!-- Textarea = Input text multi-baris untuk penjelasan detail -->
</textarea>
```

---

### aspirasi-admin.php
**FUNGSI**: Halaman admin untuk mengelola aspirasi (CRUDL)

#### 1. **CEK LOGIN (Baris 3-5)** ✅ Sudah explain di dashboard

#### 2. **FILTER DATA (Baris 7-37)**

```php
// TANGKAP NILAI FILTER DARI GET (URL)
$tgl1 = isset($_GET['tgl1']) ? $_GET['tgl1'] : '';
// isset() = Cek apakah variabel ada
// ?: (ternary operator) = Jika ada gunakan nilai, jika tidak gunakan string kosong

$tgl2 = isset($_GET['tgl2']) ? $_GET['tgl2'] : '';
$kategori = isset($_GET['kategori']) ? $_GET['kategori'] : '';
$nis = isset($_GET['nis']) ? $_GET['nis'] : '';
$kelas = isset($_GET['kelas']) ? $_GET['kelas'] : '';
$bulan = isset($_GET['bulan']) ? $_GET['bulan'] : '';

// BANGUN WHERE CLAUSE DINAMIS
$where = "";

if ($tgl1 && $tgl2) {
    // Jika ada rentang tanggal, filter berdasarkan tanggal
    $where .= " AND DATE(i.created_at) BETWEEN '$tgl1' AND '$tgl2'";
    // DATE() = Fungsi MySQL untuk ambil bagian tanggal saja
    // BETWEEN = Antara tanggal1 dan tanggal2
}

if ($kategori) {
    $where .= " AND i.id_kategori='$kategori'";
    // Jika pilih kategori, tampilkan hanya aspirasi kategori itu
}

// Dan seterusnya untuk NIS, Kelas, Bulan...
```

**CONTOH FILTER DINAMIS**:
- User pilih: Kategori = Fasilitas, Bulan = April
- `$where` = " AND i.id_kategori='1' AND MONTH(i.created_at)='4'"
- Query akan ditambah WHERE clause ini

#### 3. **UPDATE STATUS & FEEDBACK (Baris 39-56)**

```php
if (isset($_POST['update'])) {
    // JIKA ADMIN SUBMIT FORM UPDATE STATUS
    
    $status = $_POST['status'];      // Ambil status (Menunggu/Proses/Selesai)
    $feedback = $_POST['feedback'];  // Ambil feedback/penyelesaian
    $id = $_POST['id'];              // ID pelaporan yang diupdate
    
    // UPDATE tabel tb_aspirasi
    mysqli_query($conn, "
        UPDATE tb_aspirasi 
        SET status='$status',
            feedback='$feedback'
        WHERE id_pelaporan='$id'
    ");
    // UPDATE = Mengubah data yang sudah ada
    // SET = Tentukan kolom mana yg diubah
    // WHERE = Syarat ID mana yg diubah
    
    // Refresh halaman
    echo "<script>window.location='aspirasi-admin.php'</script>";
}
```

#### 4. **HAPUS ASPIRASI (Baris 58-68)**

```php
if (isset($_GET['hapus'])) {
    // JIKA ADMIN KLIK TOMBOL HAPUS
    
    $id = $_GET['hapus'];  // Ambil ID dari URL (?hapus=5)
    
    // HAPUS dari tb_aspirasi dulu
    mysqli_query($conn, "DELETE FROM tb_aspirasi WHERE id_pelaporan='$id'");
    
    // HAPUS dari tb_input_aspirasi
    mysqli_query($conn, "DELETE FROM tb_input_aspirasi WHERE id_pelaporan='$id'");
    
    // DELETE = Hapus data dari tabel
    // WHERE = Hanya hapus yang ID-nya cocok
    
    echo "<script>window.location='aspirasi-admin.php'</script>";
}
```

⚠️ **CATATAN PENTING**: Jika field ada relasi (Foreign Key), 
DELETE tabel parent dulu sebelum DELETE tabel child!

#### 5. **QUERY TAMPIL DATA (Baris 70-79)**

```php
$query = mysqli_query($conn, "
SELECT i.*, a.status, a.feedback, k.ket_kategori, s.kelas
FROM tb_input_aspirasi i
JOIN tb_aspirasi a ON i.id_pelaporan = a.id_pelaporan
JOIN tb_kategori k ON i.id_kategori = k.id_kategori
JOIN tb_siswa s ON i.nis = s.nis
WHERE 1=1 $where         <!-- WHERE 1=1 = Selalu true, biar bisa add WHERE dinamis -->
ORDER BY i.created_at DESC  <!-- Urutkan dari terbaru ke terlama -->
");
```

#### 6. **FORM FILTER DI HTML**

```html
<form method="GET" class="filter-box">
    <!-- Semua filter menggunakan GET (bukan POST) -->
    <!-- Data akan muncul di URL: ?tgl1=2026-04-01&tgl2=2026-04-30&kategori=1 -->
    
    <input type="date" name="tgl1" value="<?= $tgl1 ?>">
    <!-- value="<?= $tgl1 ?>" = Tampilkan nilai yg sudah difilter -->
    
    <select name="kategori" class="input-control">
        <option value="">Semua</option>
        <?php
        // Generate dropdown kategori dari database
        $kat = mysqli_query($conn, "SELECT * FROM tb_kategori");
        while ($k = mysqli_fetch_array($kat)) {
        ?>
            <option value="<?= $k['id_kategori'] ?>"
                <?= $kategori == $k['id_kategori'] ? 'selected' : '' ?>>
                <!-- 'selected' = Tandai option yg dipilih sebelumnya -->
                <?= $k['ket_kategori'] ?>
            </option>
        <?php } ?>
    </select>
</form>
```

#### 7. **TABEL ASPIRASI DENGAN UPDATE (Baris bagian HTML)**

```html
<table>
    <tr>
        <th>No</th>
        <th>NIS</th>
        <th>Status</th>  <!-- dengan badge warna -->
        <th>Tanggal</th>
        <th>Aksi</th>
    </tr>
    
    <?php $no = 1; ?>
    <?php while ($row = mysqli_fetch_array($query)) { ?>
    
        <tr>
            <td><?= $no++ ?></td>  <!-- $no++ = increment nomor -->
            <td><?= $row['nis'] ?></td>
            
            <td>
                <!-- Badge status dengan warna -->
                <span class="badge 
                    <?= $row['status'] == 'Menunggu' ? 'badge-merah' : '' ?>
                    <?= $row['status'] == 'Proses' ? 'badge-kuning' : '' ?>
                    <?= $row['status'] == 'Selesai' ? 'badge-hijau' : '' ?>
                ">
                    <?= $row['status'] ?>
                </span>
            </td>
            
            <td><?= date("d-m-Y H:i:s", strtotime($row['created_at'])) ?></td>
            <!-- date() = Format tanggal
                 strtotime() = Konversi string ke Unix timestamp -->
            
            <td>
                <!-- Tombol BALAS untuk update aspirasi -->
                <a href="balas-aspirasi.php?id=<?= $row['id_pelaporan'] ?>"
                    class="btn-aksi btn-view">Balas</a>
                
                <!-- Tombol HAPUS dengan konfirmasi -->
                <a href="?hapus=<?= $row['id_pelaporan'] ?>"
                    onclick="return confirm('Yakin hapus?')"
                    class="btn-aksi btn-hapus">Hapus</a>
            </td>
        </tr>
    
    <?php } ?>
</table>
```

---

### balas-aspirasi.php
**FUNGSI**: Update status dan feedback untuk aspirasi tertentu

#### 1. **AMBIL DATA ASPIRASI (Baris 3-11)**

```php
session_start();
include 'db.php';

$id = $_GET['id'];  // Ambil ID dari URL (?id=5)

// QUERY JOIN untuk ambil data lengkap aspirasi
$data = mysqli_fetch_assoc(mysqli_query($conn, "
    SELECT i.*, a.status, a.feedback
    FROM tb_input_aspirasi i
    JOIN tb_aspirasi a ON i.id_pelaporan = a.id_pelaporan
    WHERE i.id_pelaporan='$id'
"));
// mysqli_fetch_assoc() = Ambil 1 baris sebagai array asosiatif
// $data['nis'], $data['status'], dll
```

#### 2. **PROSES UPDATE (Baris 13-28)**

```php
if (isset($_POST['simpan'])) {
    // JIKA ADMIN SUBMIT FORM
    
    $status = $_POST['status'];      // Ambil status baru
    $feedback = $_POST['feedback'];  // Ambil feedback/penyelesaian
    
    // UPDATE tb_aspirasi
    mysqli_query($conn, "
        UPDATE tb_aspirasi 
        SET status='$status',
            feedback='$feedback'
        WHERE id_pelaporan='$id'
    ");
    
    echo "<script>
        alert('Berhasil diupdate');
        window.location='aspirasi-admin.php';
    </script>";
}
```

#### 3. **FORM DETAIL & UPDATE (Baris HTML)**

```html
<form method="POST">
    <!-- Tampilkan detail aspirasi (READ ONLY) -->
    <div class="detail-box">
        <div class="detail-row">
            <span class="label">NIS</span>
            <span class="value"><?= $data['nis'] ?></span>
        </div>
        <!-- Hanya menampilkan, bukan input -->
    </div>
    
    <!-- Form untuk ubah status -->
    <label>Status</label>
    <select name="status" class="input-control" required>
        <!-- Tampilkan status saat ini sebagai selected -->
        <option value="Menunggu" 
            <?= $data['status'] == 'Menunggu' ? 'selected' : '' ?>>
            Menunggu
        </option>
        <option value="Proses" 
            <?= $data['status'] == 'Proses' ? 'selected' : '' ?>>
            Proses
        </option>
        <option value="Selesai" 
            <?= $data['status'] == 'Selesai' ? 'selected' : '' ?>>
            Selesai
        </option>
    </select>
    
    <!-- Form untuk ubah feedback -->
    <label>Penyelesaian</label>
    <textarea name="feedback" class="input-control">
        <?= $data['feedback'] ?>
    </textarea>
    
    <button type="submit" name="simpan" class="btn">Simpan</button>
</form>
```

---

### siswa-admin.php
**FUNGSI**: Manajemen data siswa (CRUD)

#### 1. **FILTER DATA (Baris 7-15)**

```php
$nis_filter = isset($_GET['nis']) ? $_GET['nis'] : '';
$kelas_filter = isset($_GET['kelas']) ? $_GET['kelas'] : '';

$where = "";
if ($nis_filter) {
    $where .= " AND nis='$nis_filter'";
}
if ($kelas_filter) {
    $where .= " AND kelas='$kelas_filter'";
}
```

#### 2. **TAMBAH SISWA (Baris 17-45)**

```php
if (isset($_POST['tambah'])) {
    // JIKA FORM TAMBAH DIKLIK
    
    $nis = $_POST['nis'];
    $kelas = $_POST['kelas'];
    
    // CEK APAKAH NIS SUDAH ADA
    $cek = mysqli_query($conn, "SELECT * FROM tb_siswa WHERE nis='$nis'");
    
    if (mysqli_num_rows($cek) > 0) {
        // JIKA SUDAH ADA
        echo "<script>alert('NIS sudah terdaftar!');</script>";
    } else {
        // JIKA BELUM ADA
        mysqli_query($conn, "
            INSERT INTO tb_siswa (nis, kelas)
            VALUES ('$nis', '$kelas')
        ");
        
        echo "<script>
            alert('Siswa berhasil ditambahkan');
            window.location='siswa-admin.php';
        </script>";
    }
}
```

**PENJELASAN LOGIC**:
- Cek NIS sudah ada atau belum sebelum insert
- Ini untuk mencegah duplikat data

#### 3. **HAPUS SISWA (Baris 47-73)**

```php
if (isset($_GET['hapus'])) {
    // JIKA KLIK TOMBOL HAPUS
    
    $nis = $_GET['hapus'];
    
    // AMBIL SEMUA ID PELAPORAN DARI SISWA INI
    $q = mysqli_query($conn, "
        SELECT id_pelaporan FROM tb_input_aspirasi WHERE nis='$nis'
    ");
    
    // HAPUS SEMUA ASPIRASI DI tb_aspirasi
    while ($d = mysqli_fetch_array($q)) {
        $id = $d['id_pelaporan'];
        mysqli_query($conn, "DELETE FROM tb_aspirasi WHERE id_pelaporan='$id'");
    }
    
    // HAPUS SEMUA ASPIRASI DI tb_input_aspirasi
    mysqli_query($conn, "DELETE FROM tb_input_aspirasi WHERE nis='$nis'");
    
    // HAPUS SISWA
    mysqli_query($conn, "DELETE FROM tb_siswa WHERE nis='$nis'");
    
    echo "<script>
        alert('Siswa dan semua aspirasinya berhasil dihapus');
        window.location='siswa-admin.php';
    </script>";
}
```

**LOGIKA HAPUS CASCADE** (Menghapus data terkait):
```
Hapus Siswa NIS=001 →
  1. Cari aspirasi milik siswa 001
  2. Hapus dari tb_aspirasi setiap aspirasi
  3. Hapus dari tb_input_aspirasi
  4. Hapus dari tb_siswa
```

#### 4. **TABEL DAFTAR SISWA (Baris HTML)**

```html
<table>
    <tr>
        <th>No</th>
        <th>NIS</th>
        <th>Kelas</th>
        <th>Aksi</th>
    </tr>
    
    <?php
    // Query dengan WHERE dinamis (filter)
    $q = mysqli_query($conn, "SELECT * FROM tb_siswa WHERE 1=1 $where");
    $no = 1;
    while ($r = mysqli_fetch_array($q)) {
    ?>
        <tr>
            <td><?= $no++ ?></td>
            <td><?= $r['nis'] ?></td>
            <td><?= $r['kelas'] ?></td>
            <td>
                <a href="?hapus=<?= $r['nis'] ?>"
                    onclick="return confirm('PERINGATAN! Aspirasi siswa juga akan dihapus!')"
                    class="btn-aksi btn-hapus">Hapus</a>
            </td>
        </tr>
    <?php } ?>
</table>
```

---

### kategori-admin.php
**FUNGSI**: Manajemen kategori aspirasi (CRUD)

#### 1. **TAMBAH KATEGORI (Baris 7-30)**

```php
if (isset($_POST['tambah'])) {
    // JIKA FORM SUBMIT
    
    $nama = $_POST['kategori'];
    
    // CEK APAKAH KATEGORI SUDAH ADA
    $cek = mysqli_query($conn, "
        SELECT * FROM tb_kategori 
        WHERE ket_kategori='$nama'
    ");
    
    if (mysqli_num_rows($cek) > 0) {
        // SUDAH ADA
        echo "<script>alert('Kategori sudah ada!');</script>";
    } else {
        // BELUM ADA
        mysqli_query($conn, "
            INSERT INTO tb_kategori (ket_kategori)
            VALUES ('$nama')
        ");
        
        echo "<script>
            alert('Kategori berhasil ditambahkan');
            window.location='kategori-admin.php';
        </script>";
    }
}
```

#### 2. **HAPUS KATEGORI (Baris 32-70)**

```php
if (isset($_GET['hapus'])) {
    // JIKA KLIK TOMBOL HAPUS
    
    $id = $_GET['hapus'];
    
    // 1. AMBIL SEMUA ASPIRASI DENGAN KATEGORI INI
    $q = mysqli_query($conn, "
        SELECT id_pelaporan 
        FROM tb_input_aspirasi 
        WHERE id_kategori='$id'
    ");
    
    // 2. HAPUS ASPIRASI DARI tb_aspirasi
    while ($d = mysqli_fetch_array($q)) {
        $id_pelaporan = $d['id_pelaporan'];
        mysqli_query($conn, "
            DELETE FROM tb_aspirasi 
            WHERE id_pelaporan='$id_pelaporan'
        ");
    }
    
    // 3. HAPUS ASPIRASI DARI tb_input_aspirasi
    mysqli_query($conn, "
        DELETE FROM tb_input_aspirasi 
        WHERE id_kategori='$id'
    ");
    
    // 4. HAPUS KATEGORI
    mysqli_query($conn, "
        DELETE FROM tb_kategori 
        WHERE id_kategori='$id'
    ");
    
    echo "<script>
        alert('Kategori dan aspirasi terkait dihapus');
        window.location='kategori-admin.php';
    </script>";
}
```

#### 3. **TABEL DAFTAR KATEGORI (Baris HTML)**

```html
<table>
    <tr>
        <th>No</th>
        <th>Nama Kategori</th>
        <th>Aksi</th>
    </tr>
    
    <?php
    $no = 1;
    $q = mysqli_query($conn, "SELECT * FROM tb_kategori");
    while ($r = mysqli_fetch_array($q)) {
    ?>
        <tr>
            <td><?= $no++ ?></td>
            <td><?= $r['ket_kategori'] ?></td>
            <td>
                <a href="?hapus=<?= $r['id_kategori'] ?>"
                    onclick="return confirm('Aspirasi terkait juga akan dihapus!')"
                    class="btn-aksi btn-hapus">Hapus</a>
            </td>
        </tr>
    <?php } ?>
</table>
```

---

### style.css
**FUNGSI**: Styling/desain tampilan website

#### 1. **RESET & FONT (Baris 1-10)**
```css
* {
    padding: 0;      /* Hapus padding default */
    margin: 0;       /* Hapus margin default */
    font-family: 'Quicksand', sans-serif;  /* Font dari Google */
}

body {
    background-color: #f0f0f0;  /* Warna background abu-abu terang */
}
```

#### 2. **LOGIN PAGE (Baris 13-22)**
```css
#bd-login {
    display: flex;           /* Tata letak flexbox */
    height: 100vh;           /* Tinggi penuh viewport (100 viewport height) */
    justify-content: center; /* Posisi horizontal di tengah */
    align-items: center;     /* Posisi vertikal di tengah */
}

.box-login {
    width: 300px;
    min-height: 200px;
    border: 1px solid #ccc;      /* Border abu-abu terang */
    background-color: #fff;       /* Background putih */
    padding: 15px;
    box-sizing: border-box;       /* Hitung padding dalam width */
}
```

#### 3. **BUTTON STYLING (Baris 40-70)**
```css
.btn {
    padding: 8px 15px;
    background: linear-gradient(90deg, #4A90E2, #357ABD);  /* Gradient blue */
    color: #fff;
    border: none;
    cursor: pointer;       /* Ubah cursor jadi pointer saat hover */
    border-radius: 6px;    /* Sudut bulat */
    transition: 0.3s;      /* Animasi smooth 0.3 detik */
}

.btn:hover {
    opacity: 0.9;          /* Transparansi 90% saat hover */
    transform: scale(1.05); /* Perbesar 5% saat hover */
}
```

#### 4. **HEADER STYLING (Baris 100-119)**
```css
header {
    background: linear-gradient(90deg, #4A90E2, #357ABD);
    color: #fff;
}

header h1 {
    float: left;  /* Logo ke kiri */
}

header ul {
    float: right; /* Menu ke kanan */
}

header ul li {
    display: inline-block; /* Menu items sejajar horizontal */
}

header ul li a {
    padding: 20px 0 20px 15px;  /* Menu item spacing */
    color: #fff;
}
```

#### 5. **CONTAINER & LAYOUT (Baris 121-137)**
```css
.container {
    width: 80%;        /* Lebar konten 80% dari viewport */
    margin: 0 auto;    /* Tengah horizontal (auto margin kiri kanan) */
}

.section {
    padding: 25px 0;   /* Spasi atas bawah section */
}

.box {
    background-color: #fff;
    padding: 15px;
    margin: 10px 0 25px 0;
    border-radius: 10px;
    box-shadow: 0 3px 10px rgba(0,0,0,0.05);  /* Shadow lembut */
}
```

#### 6. **TABLE STYLING (Baris 139-159)**
```css
table {
    width: 100%;
    border-collapse: collapse;  /* Merge border antar cell */
}

table th {
    background-color: #4A90E2;  /* Header background blue */
    color: #fff;
    padding: 10px;
}

table td {
    padding: 12px 10px;
}

table tr:nth-child(even) {
    background-color: #f2f7ff;  /* Row genap light blue */
}

table tr:hover {
    background-color: #e6f0ff;  /* Row hover lebih biru */
}

.table-center th,
.table-center td {
    text-align: center;  /* Alignment center */
}
```

#### 7. **CARD STYLING (Baris 161-180)**
```css
.card-container {
    display: flex;  /* Tata letak flexbox */
}

.card {
    flex: 1;                    /* Ambil space sama rata */
    margin: 10px;
    padding: 20px;
    border-radius: 8px;
    color: #fff;
    text-align: center;
}

.card-biru {
    background: linear-gradient(135deg, #4A90E2, #357ABD);  /* Blue gradient */
}

.card-merah {
    background: linear-gradient(135deg, #E74C3C, #C0392B);  /* Red gradient */
}

.card-kuning {
    background: linear-gradient(135deg, #F39C12, #D68910);  /* Orange gradient */
}

.card-hijau {
    background: linear-gradient(135deg, #27AE60, #1E8449);  /* Green gradient */
}
```

#### 8. **BADGE STATUS (Baris 182-199)**
```css
.badge {
    display: inline-block;
    padding: 5px 10px;
    border-radius: 4px;
    font-size: 12px;
    font-weight: bold;
}

.badge-merah {
    background-color: #E74C3C;  /* Merah */
    color: #fff;
}

.badge-kuning {
    background-color: #F39C12;  /* Kuning/Orange */
    color: #fff;
}

.badge-hijau {
    background-color: #27AE60;  /* Hijau */
    color: #fff;
}
```

---

## 🔒 KONSEP KEAMANAN YANG DIGUNAKAN

### 1. **Session untuk Login**
```php
$_SESSION['status_login'] = true;  // Flag login
$_SESSION['admin'] = $data;         // Data admin
```
- Digunakan untuk memastikan user sudah login sebelum akses area admin

### 2. **Enkripsi Password MD5**
```php
$password = md5($_POST['password']);
```
- Password di-hash sebelum disimpan di database
- **CATATAN**: MD5 sekarang sudah dianggap tidak aman, lebih baik gunakan `password_hash()`

### 3. **Konfirmasi Delete**
```html
onclick="return confirm('Yakin hapus?')"
```
- JavaScript confirm() untuk mencegah delete accident
- TAPI INI STILL CLIENT-SIDE, BUKAN BENAR-BENAR SECURE
- Harus ditambah server-side validation

### 4. **WHERE Clause pada DELETE**
```php
WHERE id_pelaporan='$id'  // Spesifik ID untuk menghindari delete semua
```

---

## ⚠️ KELEMAHAN & SARAN PERBAIKAN (Untuk UKK)

### 1. **SQL Injection**
**Masalah:**
```php
"SELECT * FROM tb_admin WHERE username='$username'"
// Input: ' OR '1'='1
// Query jadi: SELECT * FROM tb_admin WHERE username='' OR '1'='1'
// BAHAYA!
```

**Solusi:**
```php
// Gunakan prepared statement
$stmt = $conn->prepare("SELECT * FROM tb_admin WHERE username=?");
$stmt->bind_param("s", $username);
$stmt->execute();
```

### 2. **Enkripsi Password**
**Saat ini**: Menggunakan MD5 (deprecated)
**Seharusnya**: 
```php
// Insert: 
$password = password_hash($_POST['password'], PASSWORD_DEFAULT);

// Verifikasi:
if (password_verify($_POST['password'], $hashed_password)) { ... }
```

### 3. **Input Validation**
**Masalah**: Tidak ada validasi input dari user
**Solusi**: Gunakan filter:
```php
$nis = filter_var($_POST['nis'], FILTER_SANITIZE_NUMBER_INT);
$nama = htmlspecialchars($_POST['nama']);  // Escape HTML
```

### 4. **XSS Protection**
**Masalah**: Output langsung tanpa escape
**Solusi**:
```php
// Jangan
echo $row['ket'];

// Tapi
echo htmlspecialchars($row['ket']);
```

### 5. **CSRF Token**
**Masalah**: Form tidak punya CSRF protection
**Solusi**:
```php
// Generate token di session
$_SESSION['csrf_token'] = bin2hex(random_bytes(32));

// Masukkan di form
<input type="hidden" name="csrf_token" value="<?= $_SESSION['csrf_token'] ?>">

// Validasi
if ($_POST['csrf_token'] !== $_SESSION['csrf_token']) {
    die("CSRF token invalid!");
}
```

---

## 📋 RINGKASAN ALUR SISTEM

### 1. **Alur Pengguna Siswa**
```
1. Buka index.php (beranda)
   ↓
2. Klik "Ayo Berikan Aspirasi" → ke aspirasi-siswa.php
   ↓
3. Lihat daftar semua aspirasi + statistik
   ↓
4. Klik "+ Kirim Aspirasi" → ke kirim-aspirasi.php
   ↓
5. Isi form (NIS, Kategori, Lokasi, Keterangan)
   ↓
6. Klik Kirim
   → Insert ke tb_input_aspirasi
   → Insert status "Menunggu" ke tb_aspirasi
   → Success message
   ↓
7. Kembali ke aspirasi-siswa.php, lihat aspirasi terbaru
```

### 2. **Alur Admin**
```
1. Buka login.php
   ↓
2. Input username & password
   ↓
3. Validasi di database tb_admin
   ↓
4. Set SESSION → Arahkan ke dashboard-admin.php
   ↓
5. Dashboard → Lihat statistik aspirasi
   ↓
6. Navigasi ke:
   - aspirasi-admin.php: Lihat & balas aspirasi
   - siswa-admin.php: Kelola data siswa
   - kategori-admin.php: Kelola kategori
   ↓
7. Kelola data (CRUD):
   - Create: Tambah siswa/kategori
   - Read: Tampil di tabel
   - Update: Balas aspirasi, ubah status
   - Delete: Hapus aspirasi/siswa/kategori
   ↓
8. Logout → Hapus SESSION → Balik ke login.php
```

---

## ✅ CHECKLIST UNTUK UKK

- [x] Pahami struktur database (5 tabel + relasi)
- [x] Pahami alur login dengan session
- [x] Pahami CRUD operations (Create/Read/Update/Delete)
- [x] Pahami JOIN table untuk relasi data
- [x] Pahami filter/search dynamic query
- [x] Pahami enkripsi password (meski belum best practice)
- [x] Pahami form handling (POST/GET)
- [x] Pahami styling dengan CSS (flexbox, gradient, responsive)
- [x] Pahami validasi & error handling
- [x] Tahu kelemahan & solusi perbaikan

---

## 🎓 TIPS UNTUK UJIAN

1. **Jelaskan Alur Program**: 
   - "User input form → POST → Validasi → INSERT ke DB → Redirect → Success"

2. **Jelaskan Query SQL**:
   - "SELECT ambil data, JOIN menggabung tabel, WHERE filter kondisi, ORDER BY urutkan"

3. **Jelaskan Function PHP**:
   - `mysqli_query()` = Jalankan query
   - `mysqli_fetch_array()` = Ambil 1 baris sebagai array
   - `mysqli_num_rows()` = Hitung berapa baris
   - `isset()` = Cek variabel ada atau tidak
   - `date()` = Format tanggal
   - `md5()` = Enkripsi password

4. **Jelaskan HTML/CSS**:
   - Form elements: input, textarea, select, button
   - CSS flexbox untuk layout responsif
   - Class & ID untuk styling spesifik

5. **Jangan Lupa Keamanan**:
   - Validasi input sudah cukup baik
   - Session untuk otentikasi
   - Prepared statement untuk prevent SQL injection (nilai plus!)

---

**Semoga sukses untuk UKK! 🚀**

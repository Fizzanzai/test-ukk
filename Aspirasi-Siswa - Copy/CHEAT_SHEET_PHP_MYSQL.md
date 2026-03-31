# 📖 CHEAT SHEET - PHP & MySQL FUNCTIONS

Referensi cepat untuk semua function yang ada di project Aspirasi Siswa.
Gunakan saat ujian untuk memudahkan penjelasan!

---

## 🗄️ MYSQL SYNTAX

### SELECT (Membaca Data)

```sql
-- Syntax dasar
SELECT * FROM table;
SELECT col1, col2 FROM table;

-- Dengan kondisi
SELECT * FROM table WHERE kondisi;
SELECT * FROM table WHERE id=5;
SELECT * FROM table WHERE status='Menunggu';
SELECT * FROM table WHERE nis LIKE '00%';  -- Awal dengan 00

-- Dengan LIKE (pencarian)
SELECT * FROM table WHERE nama LIKE '%aji%';  -- Mengandung 'aji'
SELECT * FROM table WHERE nama LIKE 'A%';     -- Dimulai dengan A

-- Menggabung kondisi
SELECT * FROM table WHERE kondisi1 AND kondisi2;
SELECT * FROM table WHERE id=5 AND status='Selesai';
SELECT * FROM table WHERE nis='001' OR nis='002';

-- Urutkan (ORDER BY)
SELECT * FROM table ORDER BY id DESC;      -- Descending (terbesar ke terkecil)
SELECT * FROM table ORDER BY id ASC;       -- Ascending (terkecil ke terbesar)
SELECT * FROM table ORDER BY id DESC LIMIT 5;  -- Ambil 5 data terakhir

-- Hitung jumlah (COUNT)
SELECT COUNT(*) AS total FROM table;
SELECT COUNT(*) AS jumlah FROM table WHERE status='Menunggu';
SELECT COUNT(DISTINCT kelas) FROM tb_siswa;  -- Jumlah kelas unik

-- Limit & Offset
SELECT * FROM table LIMIT 10;              -- Ambil 10 data
SELECT * FROM table LIMIT 5 OFFSET 10;     -- Skip 10, ambil 5
SELECT * FROM table LIMIT 10,5;            -- Sama dengan LIMIT 5 OFFSET 10

-- GROUP BY (kelompokkan)
SELECT status, COUNT(*) AS total FROM tb_aspirasi GROUP BY status;
-- Hasil:
-- status      | total
-- Menunggu    | 5
-- Proses      | 3
-- Selesai     | 8

-- DATE FUNCTIONS
SELECT * FROM table WHERE DATE(created_at) = '2026-04-01';
SELECT * FROM table WHERE MONTH(created_at) = 4;            -- April
SELECT * FROM table WHERE YEAR(created_at) = 2026;
SELECT * FROM table WHERE created_at BETWEEN '2026-01-01' AND '2026-12-31';
SELECT DATE_FORMAT(created_at, '%d-%m-%Y') AS tanggal FROM table;

-- JOIN (Menggabungkan tabel)
SELECT * FROM table1 
JOIN table2 ON table1.fk = table2.pk;

SELECT i.id_pelaporan, i.ket, k.ket_kategori FROM tb_input_aspirasi i
JOIN tb_kategori k ON i.id_kategori = k.id_kategori;

-- Multiple JOIN
SELECT i.*, s.kelas, k.ket_kategori, a.status FROM tb_input_aspirasi i
JOIN tb_siswa s ON i.nis = s.nis
JOIN tb_kategori k ON i.id_kategori = k.id_kategori
JOIN tb_aspirasi a ON i.id_pelaporan = a.id_pelaporan;
```

### INSERT (Menambah Data)

```sql
-- Syntax dasar
INSERT INTO table (col1, col2, col3) VALUES (val1, val2, val3);

-- Contoh
INSERT INTO tb_siswa (nis, kelas) VALUES (001, '10A');
INSERT INTO tb_kategori (ket_kategori) VALUES ('Fasilitas');
INSERT INTO tb_input_aspirasi (nis, id_kategori, lokasi, ket) 
VALUES ('001', '1', 'Ruang Kelas', 'AC rusak');

-- Multiple insert sekaligus
INSERT INTO tb_siswa (nis, kelas) VALUES 
(001, '10A'),
(002, '10A'),
(003, '10B');
```

### UPDATE (Mengubah Data)

```sql
-- Syntax dasar
UPDATE table SET col=value WHERE kondisi;

-- Contoh
UPDATE tb_aspirasi SET status='Proses' WHERE id_pelaporan=5;
UPDATE tb_aspirasi SET status='Selesai', feedback='Sudah diperbaiki' WHERE id_pelaporan=5;

-- Update multiple kolom
UPDATE tb_siswa SET kelas='11A' WHERE nis='001';

-- ⚠️ JANGAN LUPA WHERE! (Akan update semua baris!)
UPDATE tb_aspirasi SET status='Proses';  -- BERBAHAYA! Update semua!
```

### DELETE (Menghapus Data)

```sql
-- Syntax dasar
DELETE FROM table WHERE kondisi;

-- Contoh
DELETE FROM tb_siswa WHERE nis='001';
DELETE FROM tb_aspirasi WHERE id_pelaporan=5;

-- ⚠️ JANGAN LUPA WHERE! (Akan hapus semua baris!)
DELETE FROM tb_siswa;  -- BERBAHAYA! Hapus semua siswa!
```

### Useful Syntax

```sql
-- DISTINCT (nilai unik)
SELECT DISTINCT kelas FROM tb_siswa;  -- Kelas apa saja yang ada?

-- IN (himpunan nilai)
SELECT * FROM tb_siswa WHERE kelas IN ('10A', '10B', '10C');

-- BETWEEN (range)
SELECT * FROM tb_aspirasi WHERE id_pelaporan BETWEEN 1 AND 10;

-- CASE (conditional - IF ELSE)
SELECT id_pelaporan, 
  CASE 
    WHEN status='Menunggu' THEN 'Belum diproses'
    WHEN status='Proses' THEN 'Sedang diproses'
    WHEN status='Selesai' THEN 'Sudah selesai'
  END AS ket_status
FROM tb_aspirasi;

-- NULL check
SELECT * FROM tb_aspirasi WHERE feedback IS NULL;      -- feedback kosong
SELECT * FROM tb_aspirasi WHERE feedback IS NOT NULL;  -- feedback ada isi
```

---

## 🐟 PHP FUNCTIONS (mysqli)

### Koneksi Database

```php
// ✓ Di db.php
$conn = mysqli_connect($host, $user, $pass, $db);
if (!$conn) {
    die("Koneksi gagal: " . mysqli_connect_error());
}
```

**Penjelasan:**
- `mysqli_connect()` = Koneksi ke MySQL
- `mysqli_connect_error()` = Pesan error koneksi

### Query Execution

```php
// Jalankan query SELECT
$result = mysqli_query($conn, "SELECT * FROM tb_siswa");
// Returns: result object (jika SELECT berhasil)

// Jalankan query UPDATE/INSERT/DELETE
mysqli_query($conn, "INSERT INTO tb_siswa (nis, kelas) VALUES ('001', '10A')");
// Returns: true (sukses) atau false (gagal)

// Cek apakah query sukses
if (mysqli_query($conn, "INSERT INTO ...")) {
    echo "Insert sukses!";
} else {
    echo "Insert gagal: " . mysqli_error($conn);
}
```

### Ambil Data dari Result

```php
// Method 1: Ambil 1 baris & gunakan loop
$result = mysqli_query($conn, "SELECT * FROM tb_siswa");
while ($row = mysqli_fetch_array($result)) {
    echo $row['nis'];      // Akses kolom
    echo $row[0];          // Atau akses index
}

// Method 2: Sebagai Associative array (RECOMMENDED)
while ($row = mysqli_fetch_assoc($result)) {
    echo $row['nis'];      // Hanya bisa akses nama kolom
}

// Method 3: Sebagai Object
while ($row = mysqli_fetch_object($result)) {
    echo $row->nis;        // Akses sebagai property object
    echo $row->kelas;
}

// Method 4: Ambil 1 baris (tanpa loop)
$row = mysqli_fetch_assoc($result);
echo $row['nis'];

// Method 5: Ambil semua data dalam array
$all_rows = mysqli_fetch_all($result, MYSQLI_ASSOC);
// $all_rows adalah array of arrays
foreach ($all_rows as $row) {
    echo $row['nis'];
}
```

### Hitung & Cek Hasil

```php
// Hitung berapa baris hasil query
$jumlah = mysqli_num_rows($result);
if ($jumlah > 0) {
    echo "Ada " . $jumlah . " hasil";
} else {
    echo "Tidak ada hasil";
}

// Cek apakah ada data dengan kondisi tertentu
$cek = mysqli_query($conn, "SELECT * FROM tb_siswa WHERE nis='001'");
if (mysqli_num_rows($cek) > 0) {
    echo "Siswa 001 ditemukan";
} else {
    echo "Siswa 001 tidak ditemukan";
}
```

### ID Auto-increment

```php
// Ambil ID yang baru dibuat (auto-increment)
mysqli_query($conn, "INSERT INTO tb_input_aspirasi (nis, id_kategori) VALUES ('001', '1')");
$id_pelaporan = mysqli_insert_id($conn);
// Hasil: 5 (ID baru yang dibuat)

// Gunakan ID itu untuk insert tabel lain
mysqli_query($conn, "INSERT INTO tb_aspirasi (id_pelaporan, status) VALUES ('$id_pelaporan', 'Menunggu')");
```

### Error Handling

```php
// Get error message
$error = mysqli_error($conn);
echo "Error: " . $error;

// Affected rows (INSERT/UPDATE/DELETE)
mysqli_query($conn, "UPDATE tb_siswa SET kelas='11A' WHERE nis='001'");
$affected = mysqli_affected_rows($conn);
echo "$affected baris diperbarui";
```

---

## 🎯 PHP STRING & VARIABLE FUNCTIONS

### String Comparison

```php
// isset() - Cek variabel ada?
if (isset($_POST['username'])) {
    // Form sudah di-submit
}

// empty() - Cek variabel kosong?
if (empty($_GET['id'])) {
    echo "ID tidak ada!";
}

// is_null() - Cek variabel NULL?
if (is_null($data)) {
    echo "Data kosong";
}

// Comparison operators
$a == $b        // Equal (nilai sama, type bisa berbeda)
$a === $b       // Identical (nilai & type sama)
$a != $b        // Not equal
$a !== $b       // Not identical
$a > $b         // Greater than
$a < $b         // Less than
$a >= $b        // Greater or equal
$a <= $b        // Less or equal
$a <=> $b       // Spaceship (PHP 7) : -1, 0, 1
```

### String Manipulation

```php
// Concatenate (gabung string)
$nama = "Aji" . " " . "Supriatna";  // "Aji Supriatna"
$teks = "Nama: $nama";  // Interpolation: "Nama: Aji Supriatna"

// Length
$panjang = strlen("Hello");  // 5

// Upper / Lower case
strtoupper("hello");         // "HELLO"
strtolower("HELLO");         // "hello"
ucfirst("hello world");      // "Hello world"
ucwords("hello world");      // "Hello World"

// Trim whitespace
trim("  hello  ");           // "hello"
ltrim("  hello  ");          // "hello  "
rtrim("  hello  ");          // "  hello"

// Replace
str_replace("world", "dunia", "hello world");  // "hello dunia"
str_ireplace("World", "dunia", "hello world"); // Case insensitive

// Find position
strpos("hello world", "world");      // 6 (index)
strpos("hello world", "xyz");        // false (tidak ditemukan)
strrev("hello");                     // "olleh" (reverse)

// Substring
substr("hello", 0, 3);               // "hel"
substr("hello", 2);                  // "llo"
substr("hello", -3);                 // "llo" (dari belakang)

// Escape HTML (keamanan XSS)
htmlspecialchars("<script>alert('xss')</script>");
// "&lt;script&gt;alert('xss')&lt;/script&gt;"

// Encrypt (hashing)
md5("password");           // "5f4dcc3b5aa765d61d8327deb882cf99"
sha1("password");          // "5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8"
hash("sha256", "password"); // "5e884898da28047151d0e56f8dc629..."
```

### Array Functions

```php
// Access array
$arr = ["nama" => "Aji", "kelas" => "12"];
echo $arr["nama"];  // "Aji"
echo $arr["kelas"]; // "12"

// Count elements
count($arr);        // 2
sizeof($arr);       // 2 (sama dengan count)

// Array operations
array_push($arr, "value");              // Tambah element
array_pop($arr);                        // Hapus element akhir
array_shift($arr);                      // Hapus element awal
array_unshift($arr, "value");           // Tambah di awal
array_merge($arr1, $arr2);              // Merge 2 array
array_keys($arr);                       // Ambil semua keys
array_values($arr);                     // Ambil semua values
in_array("value", $arr);                // Cek value ada?

// Sorting
sort($arr);         // Sort ascending
rsort($arr);        // Sort descending
asort($arr);        // Sort ascending (keep keys)
arsort($arr);       // Sort descending (keep keys)

// Search
array_search("value", $arr);    // Cari value, return key
array_key_exists("key", $arr);  // Cek key ada?
```

---

## 🔑 SESSION & SUPERGLOBAL

### Session Management

```php
// Mulai session
session_start();

// Set session data
$_SESSION['username'] = "admin";
$_SESSION['status'] = true;
$_SESSION['user'] = ["nis" => "001", "kelas" => "10A"];

// Get session data
echo $_SESSION['username'];

// Cek session ada?
if (isset($_SESSION['username'])) {
    echo "Session ada";
}

// Hapus session tertentu
unset($_SESSION['username']);

// Hapus semua session
session_destroy();

// Session ID
session_id();  // Ambil session ID
```

### Superglobal Variables

```php
// $_GET (dari URL parameter)
// URL: page.php?id=5&nama=aji
$_GET['id'];    // "5"
$_GET['nama'];  // "aji"

// $_POST (dari form submit)
// <form method="POST">
// <input name="username">
$_POST['username'];  // nilai dari form

// $_SERVER (info server & request)
$_SERVER['REQUEST_METHOD'];     // "GET" atau "POST"
$_SERVER['PHP_SELF'];           // "index.php"
$_SERVER['REMOTE_ADDR'];        // IP address client
$_SERVER['HTTP_USER_AGENT'];    // Browser info
$_SERVER['SERVER_NAME'];        // Domain

// $_COOKIE (data dari browser)
$_COOKIE['remember'];  // Ambil cookie

// $_FILES (file upload)
// <form method="POST" enctype="multipart/form-data"><input type="file" name="foto">
$_FILES['foto']['name'];       // Nama file
$_FILES['foto']['type'];       // MIME type
$_FILES['foto']['size'];       // Ukuran bytes
$_FILES['foto']['tmp_name'];   // Path temporary
$_FILES['foto']['error'];      // Error code

// $_ENV (environment variables)
// $_REQUEST (GET + POST combined)
```

---

## 📅 DATE & TIME

```php
// Current timestamp
time();         // Unix timestamp sekarang (seconds)
date('Y-m-d H:i:s');  // Format datetime sekarang

// Format date
date('d-m-Y', $timestamp);  // 01-04-2026
date('Y-m-d H:i:s', $timestamp);  // 2026-04-01 14:30:45
date('l, j F Y', $timestamp);  // Wednesday, 1 April 2026

// Format codes
Y  = Tahun 4 digit (2026)
m  = Bulan 2 digit (01-12)
d  = Hari 2 digit (01-31)
H  = Jam 24-hour (00-23)
i  = Menit (00-59)
s  = Detik (00-59)
l  = Nama hari (Monday, Tuesday, dst)
F  = Nama bulan (January, February, dst)

// String to timestamp
strtotime("2026-04-01");  // Konversi ke Unix timestamp
strtotime("+1 day");      // Besok
strtotime("-1 week");     // Minggu lalu

// Extract date components
date("Y", $timestamp);    // Tahun
date("m", $timestamp);    // Bulan
date("d", $timestamp);    // Hari
date("H", $timestamp);    // Jam
```

---

## ♻️ CONTROL STRUCTURES (IF/ELSE/LOOP)

### IF - ELSE

```php
// If
if ($status == 'Menunggu') {
    echo "Menunggu diproses";
}

// If - Else
if ($status == 'Menunggu') {
    echo "Menunggu";
} else {
    echo "Bukan menunggu";
}

// If - Else If - Else
if ($status == 'Menunggu') {
    echo "Merah";
} elseif ($status == 'Proses') {
    echo "Kuning";
} else {
    echo "Hijau";
}

// Ternary operator (shorthand if-else)
$hasil = ($status == 'Selesai') ? 'Hijau' : 'Merah';
// Jika status='Selesai', $hasil='Hijau', else 'Merah'

// Switch
switch ($status) {
    case 'Menunggu':
        echo "Merah";
        break;
    case 'Proses':
        echo "Kuning";
        break;
    case 'Selesai':
        echo "Hijau";
        break;
    default:
        echo "Unknown";
}
```

### LOOP

```php
// While loop
$i = 1;
while ($i <= 5) {
    echo $i;
    $i++;
}

// Do-while (jalankan minimal 1x)
do {
    echo $i;
    $i++;
} while ($i <= 5);

// For loop
for ($i = 1; $i <= 5; $i++) {
    echo $i;
}

// Foreach loop (untuk array)
$arr = ["aji", "budi", "citra"];
foreach ($arr as $nama) {
    echo $nama;
}

// Foreach dengan key
foreach ($arr as $index => $nama) {
    echo "$index: $nama";
}

// Continue & Break
for ($i = 1; $i <= 10; $i++) {
    if ($i == 3) continue;  // Skip 3
    if ($i == 8) break;     // Stop di 8
    echo $i;
}
// Output: 1 2 4 5 6 7
```

---

## 📤 OUTPUT

```php
// Echo (tampilkan output)
echo "Hello";
echo "Hello", " ", "World";  // Multiple parameter
echo "Nama: " . $nama;       // Concatenate

// Print (sama seperti echo, tapi 1 parameter)
print "Hello";

// Var dump (untuk debugging)
var_dump($variable);     // Tampilkan tipe & nilai

// Print R (readable)
print_r($arr);           // Tampilkan array dalam format readable

// Var Export
var_export($arr);        // Export variable sebagai PHP code

// Echo dalam ternary
<?= $variabel ?>         // Shorthand, sama dengan <?php echo $variabel; ?>
```

---

## 🛑 ERROR HANDLING

```php
// Try-Catch
try {
    // Kode yang mungkin error
    throw new Exception("Terjadi error!");
} catch (Exception $e) {
    // Tangkap error
    echo $e->getMessage();
}

// Die/Exit (hentikan program)
die("Program dihentikan");
exit("Keluar");

// @ operator (suppress error)
@mysqli_query($conn, "...");  // Jika error, supress warning

// Error reporting
error_reporting(E_ALL);  // Report semua error
error_reporting(0);      // Tidak report error

// Custom error handler
set_error_handler(function($errno, $errstr) {
    echo "Error: $errstr";
});
```

---

## 🎓 CONVERSION & TYPE

```php
// Casting (konversi tipe)
(int) "123";        // 123 (integer)
(string) 123;       // "123" (string)
(array) "test";     // ["test"] (array)
(bool) 1;           // true

// Type checking
is_string($var);
is_int($var);
is_array($var);
is_null($var);
is_bool($var);
is_numeric($var);   // Cek bisa jadi angka
is_object($var);

// Intval / Floatval / Strval
intval("123.45");   // 123
floatval("123.45"); // 123.45
strval(123);        // "123"
```

---

## 📋 RINGKASAN QUICK ACCESS

### Dalam Project Aspirasi Siswa, Function yang Paling Sering Dipakai:

```php
// 1. Database
mysqli_query($conn, "SQL");
mysqli_fetch_array($result);
mysqli_num_rows($result);
mysqli_insert_id($conn);

// 2. Variable Check
isset($_POST['x']);
isset($_GET['x']);
empty($var);

// 3. Session
session_start();
$_SESSION['key'] = value;
session_destroy();

// 4. String & Output
echo $var;
htmlspecialchars($var);
md5($password);
date("d-m-Y H:i:s", strtotime($date));

// 5. Loop
while ($row = mysqli_fetch_array($query)) { ... }
foreach ($array as $key => $value) { ... }

// 6. Conditional
if (condition) { ... } else { ... }
$var = condition ? true_val : false_val;
```

---

## 🚀 TIPS & TRICKS

### Debug
```php
// Lihat isi variable
var_dump($_POST);    // Lihat semua POST data
var_dump($result);   // Lihat tipe hasil query

// Lihat error SQL
echo mysqli_error($conn);  // Pesan error dari MySQL

// Lihat query sebelum execute (copy-paste ke MySQL)
$sql = "SELECT * FROM tb_siswa WHERE nis='001'";
echo $sql;  // Debug query
mysqli_query($conn, $sql);
```

### Optimization
```php
// Prepared statement (lebih aman & cepat)
$stmt = $conn->prepare("SELECT * FROM tb_siswa WHERE nis=?");
$stmt->bind_param("i", $nis);
$stmt->execute();
$result = $stmt->get_result();

// Index pada kolom yang sering di-filter
CREATE INDEX idx_nis ON tb_siswa(nis);
CREATE INDEX idx_status ON tb_aspirasi(status);

// Limit data besar
SELECT * FROM table LIMIT 10;  // Jangan ambil semua
```

---

**Selamat belajar! Gunakan cheat sheet ini untuk referensi cepat. 🚀**

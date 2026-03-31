# ⚡ SUPER QUICK CHEAT SHEET - 2 MENIT READ

**Print ini & bawa ke ujian (kalau boleh)! Ini ringkasan 1 halaman dari seluruh dokumentasi.**

---

## 🗂️ DATABASE (5 TABEL)

| Tabel | PK | Isi | Relasi |
|-------|----|----|--------|
| tb_admin | id_admin | username, password | Login auth |
| tb_siswa | nis | kelas | Parent dari input_aspirasi |
| tb_kategori | id_kategori | ket_kategori | Parent dari input_aspirasi |
| tb_input_aspirasi | id_pelaporan | nis, id_kategori, lokasi, ket, created_at | Child dari siswa, kategori |
| tb_aspirasi | id_pelaporan | status, feedback | Child dari input_aspirasi |

---

## 🔄 ALUR CEPAT

**SISWA:**
Form → POST kirim-aspirasi.php → INSERT tb_input_aspirasi + tb_aspirasi → aspirasi-siswa.php (lihat status)

**ADMIN:**
Login → SESSION['status_login']=true → dashboard → aspirasi-admin.php (filter+balas) → balas-aspirasi.php (UPDATE) → selesai

---

## 📄 FILE PENTING

| File | Apa | Akses |
|------|-----|-------|
| login.php | Login admin | Public |
| dashboard-admin.php | Dashboard stats | Admin Only |
| aspirasi-admin.php | Kelola aspirasi + filter | Admin Only |
| balas-aspirasi.php | Update status/feedback | Admin Only |
| aspirasi-siswa.php | Lihat aspirasi | Public |
| kirim-aspirasi.php | Form input aspirasi | Public |

---

## 🔐 SECURITY CEK

```php
// LOGIN CHECK (di setiap admin page)
if ($_SESSION['status_login'] != true) {
    echo '<script>window.location="login.php"</script>';
}

// LOGIN PROSES
$password = md5($_POST['password']);  // Enkripsi
$cek = mysqli_query($conn, "SELECT * FROM tb_admin WHERE username=... AND password=...");
if (mysqli_num_rows($cek) > 0) {
    $_SESSION['status_login'] = true;
    $_SESSION['admin'] = $data;
}

// LOGOUT
session_destroy();
```

---

## 🎯 MAIN OPERATIONS

**CREATE (Tambah)**
```sql
INSERT INTO table (col1, col2) VALUES ('val1', 'val2');
```

**READ (Baca)**
```sql
SELECT * FROM table WHERE kondisi;
SELECT a.*, b.nama FROM table1 a JOIN table2 b ON a.id=b.id;
```

**UPDATE (Ubah)**
```sql
UPDATE table SET col='value' WHERE id=5;
```

**DELETE (Hapus)**
```sql
DELETE FROM table WHERE id=5;
```

---

## 🔗 JOIN (Penting!)

```sql
SELECT i.*, k.ket_kategori, s.kelas
FROM tb_input_aspirasi i
JOIN tb_kategori k ON i.id_kategori = k.id_kategori
JOIN tb_siswa s ON i.nis = s.nis
WHERE 1=1 ORDER BY i.created_at DESC;
```

**Hasil:** Data dari 3 tabel dalam 1 baris → Tampilkan kategori nama (bukan ID), kelas siswa

---

## 💾 PHP FUNCTIONS USED

| Function | Guna |
|----------|------|
| `mysqli_query()` | Jalankan SQL |
| `mysqli_fetch_array()` | Ambil 1 baris |
| `mysqli_num_rows()` | Hitung baris |
| `mysqli_insert_id()` | Dapat ID baru |
| `session_start()` | Mulai session |
| `isset()` | Cek variabel ada? |
| `empty()` | Cek kosong? |
| `md5()` | Enkripsi password |
| `date()`, `strtotime()` | Format tanggal |
| `htmlspecialchars()` | Escape XSS |

---

## 📊 QUERY FILTER DINAMIS

```php
// Tangkap dari GET/POST
$kategori = isset($_GET['kategori']) ? $_GET['kategori'] : '';

// Build WHERE clause
$where = "";
if ($kategori) {
    $where .= " AND id_kategori='$kategori'";
}
if ($bulan) {
    $where .= " AND MONTH(created_at)='$bulan'";
}

// Execute query
$query = mysqli_query($conn, "
    SELECT * FROM table 
    WHERE 1=1 $where  ← WHERE clause dinamis!
");
```

---

## 🎨 STATUS BADGE WARNA

```php
<span class="badge 
    <?= $row['status']=='Menunggu' ? 'badge-merah' : '' ?>
    <?= $row['status']=='Proses' ? 'badge-kuning' : '' ?>
    <?= $row['status']=='Selesai' ? 'badge-hijau' : '' ?>
">
    <?= $row['status'] ?>
</span>
```

---

## 🗑️ CASCADE DELETE

```php
// Hapus siswa + aspirasi miliknya
$siswa_aspirasi = mysqli_query($conn, "SELECT id_pelaporan FROM tb_input_aspirasi WHERE nis='001'");
while ($d = mysqli_fetch_array($siswa_aspirasi)) {
    // Hapus dari child table dulu
    mysqli_query($conn, "DELETE FROM tb_aspirasi WHERE id_pelaporan='".$d['id_pelaporan']."'");
}
// Baru hapus dari parent table
mysqli_query($conn, "DELETE FROM tb_input_aspirasi WHERE nis='001'");
mysqli_query($conn, "DELETE FROM tb_siswa WHERE nis='001'");
```

---

## ⚠️ COMMON MISTAKES

| SALAH | BENAR |
|-------|-------|
| `SELECT * FROM table` (tanpa JOIN) | `SELECT * FROM t1 JOIN t2 ON...` (ambil relasi) |
| `UPDATE table SET x='y'` (tanpa WHERE) | `UPDATE table SET x='y' WHERE id=5` |
| `DELETE FROM table` (hapus semua!) | `DELETE FROM table WHERE id=5` |
| Hapus parent dulu | Hapus child dulu, baru parent |
| Password plain text | `password = md5($password)` |
| Tidak cek login | `if ($_SESSION['...'] != true) redirect` |
| Output langsung | `htmlspecialchars($var)` (escape) |

---

## 📝 TEMPLATE JAWABAN CEPAT

**Q: Jelaskan alur sistem!**
A: 
1. Siswa form di kirim-aspirasi.php
2. INSERT ke tb_input_aspirasi + status "Menunggu" ke tb_aspirasi
3. Admin login dengan session
4. Admin lihat & balas aspirasi di aspirasi-admin.php
5. UPDATE status & feedback di balas-aspirasi.php
6. Siswa lihat status di aspirasi-siswa.php

**Q: Jelaskan database!**
A: 
5 tabel: admin (login), siswa (data), kategori (tipe aspirasi), input_aspirasi (detail aspirasi), aspirasi (status+feedback)
Relasi: siswa dan kategori → input_aspirasi → aspirasi (status & balas)

**Q: Jelaskan login!**
A:
1. Check $_POST['login'] submitted
2. Query tb_admin WHERE username & password (encrypted MD5) match
3. Jika match: SET $_SESSION['status_login']=true
4. ELSE: Alert login gagal
5. Setiap admin page: if ($_SESSION['status_login'] != true) redirect login

---

## 🔍 DEBUG TIPS

```php
// Lihat apa yang di-POST/GET
var_dump($_POST);   // Lihat semua data form
var_dump($_GET);    // Lihat semua parameter URL

// Lihat hasil query
var_dump($result);  // Lihat tipe & struktur

// Lihat SQL error
echo mysqli_error($conn);  // Lihat error message

// Debug mode
error_reporting(E_ALL);
ini_set('display_errors', 1);
```

---

## ✅ CHECKLIST PRAKTEK

- [ ] Trace alur login dari login.php sampai dashboard
- [ ] Trace alur kirim aspirasi dari form sampai INSERT 2 tabel
- [ ] Pahami kenapa perlu JOIN untuk ambil kategori nama
- [ ] Pahami filter dinamis WHERE clause
- [ ] Pahami cascade delete (child dulu, parent nanti)  
- [ ] Pahami status badge conditional styling
- [ ] Pratikkan query di phpMyAdmin
- [ ] Modifikasi kode & lihat hasilnya
- [ ] Explain kepada teman tanpa buka dokumentasi

---

## 🎓 JAWAB UKK STRATEGY

1. **Baca soal 2x** - Pastikan paham apa yang ditanya
2. **Cek dokumentasi** - Lihat CONTOH_JAWABAN_UKK.md untuk template
3. **Struktur jawaban:**
   - Intro (apa itu/apa tujuannya)
   - Detail (cara kerja step by step)
   - Conclusion (kesimpulan singkat)
4. **Paraphrase** - Jangan copy paste, gunakan kata sendiri
5. **Kasih contoh** - Kalau bisa, kasih contoh dari code
6. **Diagram** - Kalau perlu, gambar flowchart sederhana

---

## 🚀 GOOD LUCK!

**Reminder:** Sistem ini tidak kompleks kalau DIPAHAMI. Fokus ke alur, bukan detail kode.

Print halaman ini atau screenshot untuk reference instan saat ujian! 📱

---

*Created: April 2026 | For: UKK Aspirasi Siswa Project*

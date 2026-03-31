# 🎨 VISUAL DIAGRAMS & FLOWCHARTS

Representasi visual dari alur sistem Aspirasi Siswa untuk pemahaman lebih mudah.

---

## 1️⃣ ALUR PENGGUNA SISWA

```
┌──────────────────────────────────────────────────────────────┐
│                    SISWA WORKFLOW                            │
└──────────────────────────────────────────────────────────────┘

START (Buka Website)
    │
    ↓
┌─────────────────────────────────┐
│ index.php (Beranda)             │
│ - Deskripsi sistem              │
│ - 4 fitur unggulan              │
│ - Tombol "Ayo Berikan Aspirasi"│
└─────────────────────────────────┘
    │ (Klik tombol)
    ↓
┌─────────────────────────────────┐
│ aspirasi-siswa.php              │
│ - Statistik (4 card)            │
│ - Tabel semua aspirasi          │
│ - Tombol "+ Kirim Aspirasi"     │
└─────────────────────────────────┘
    │ (Klik "+ Kirim Aspirasi")
    ↓
┌─────────────────────────────────┐
│ kirim-aspirasi.php              │
│ - Form input:                   │
│   • NIS dropdown                │
│   • Kategori dropdown           │
│   • Lokasi textbox              │
│   • Keterangan textarea         │
│ - Tombol Kirim                  │
└─────────────────────────────────┘
    │ (Klik Kirim)
    ↓
    │ POST form
    ↓
┌─────────────────────────────────┐
│ PROCESSING di kirim-aspirasi.php│
│                                 │
│ 1. Ambil data dari $_POST       │
│ 2. INSERT tb_input_aspirasi     │
│ 3. Dapat $id_pelaporan          │
│ 4. INSERT tb_aspirasi           │
│    (status='Menunggu')          │
█─────────────────────────────────█
└─────────────────────────────────┘
    │ Sukses
    ↓
  ALERT(:
  "Aspirasi berhasil dikirim"
    │
    ↓
┌─────────────────────────────────┐
│ aspirasi-siswa.php (RELOAD)     │
│ - Lihat aspirasi baru di tabel  │
│ - Status = "Menunggu"           │
│ - Menunggu respon admin         │
└─────────────────────────────────┘
    │
    ↓
Siswa dapat melihat:
- Status: Menunggu → Proses → Selesai
- Feedback dari admin (jika sudah selesai)

END
```

---

## 2️⃣ ALUR LOGIN & ADMIN DASHBOARD

```
┌──────────────────────────────────────────────────────────────┐
│                    ADMIN WORKFLOW                            │
└──────────────────────────────────────────────────────────────┘

START (Buka login.php)
    │
    ↓
┌─────────────────────────────────┐
│ login.php                       │
│ - Form login:                   │
│   • Username input              │
│   • Password input              │
│ - Tombol Login                  │
└─────────────────────────────────┘
    │ (Isi form & klik Login)
    ↓
    │ POST form
    ↓
┌─────────────────────────────────┐
│ VALIDATION di login.php         │
│                                 │
│ 1. Cek $_POST['login'] isset?   │
│ 2. Ambil username & password    │
│ 3. Enkripsi password dengan MD5 │
│ 4. Query tb_admin WHERE         │
│    username & password cocok?   │
█─────────────────────────────────█
└─────────────────────────────────┘
    │
    ├─── DITEMUKAN ───┬─── TIDAK DITEMUKAN ──→ ALERT "Login gagal!"
    │                │
    ↓                └──────→ (Refresh login.php)
    │
SET SESSION:
- $_SESSION['status_login'] = true
- $_SESSION['admin'] = $data_admin

    ↓
┌──────────────────────────────────────────────┐
│ dashboard-admin.php (REDIRECT)               │
│ - Hitung statistik aspirasi                  │
│   • Total                                    │
│   • Menunggu                                 │
│   • Proses                                   │
│   • Selesai                                  │
│ - Tabel aspirasi terbaru (5 data)            │
│ - Menu navigasi ke halaman lain              │
└──────────────────────────────────────────────┘

    │
    ├─────────────────────────────────────────────────┐
    │                                                  │
    ↓                                                  ↓
┌──────────────────────────┐  ┌────────────────────────────┐
│ aspirasi-admin.php       │  │ Halaman Lainnya:           │
│                          │  │                            │
│ Fitur:                   │  │ - siswa-admin.php          │
│ - Filter aspirasi        │  │   (Kelola data siswa)      │
│ - Tabel aspirasi         │  │                            │
│ - Tombol "Balas"         │  │ - kategori-admin.php       │
│ - Tombol "Hapus"         │  │   (Kelola kategori)        │
│                          │  │                            │
└──────────────────────────┘  └────────────────────────────┘
    │ (Klik Balas)
    ↓
┌──────────────────────────┐
│ balas-aspirasi.php       │
│                          │
│ - Detail aspirasi (read) │
│ - Dropdown status        │
│ - Textarea feedback      │
│ - Tombol Simpan          │
└──────────────────────────┘
    │ (Klik Simpan)
    ↓
UPDATE tb_aspirasi:
- Set status baru
- Set feedback baru

    ↓
Redirect ke aspirasi-admin.php
Status aspirasi berubah

    │
    ↓
┌──────────────────────────────────┐
│ logout.php (Setelah Admin keluar)│
│                                  │
│ 1. session_destroy()             │
│ 2. $_SESSION['status_login']     │
│    DIHAPUS                       │
│ 3. Redirect ke login.php         │
└──────────────────────────────────┘

    ↓
Jika coba akses halaman admin:
- Cek: if ($_SESSION['status_login'] != true)
  ↓
- REDIRECT ke login.php
- (Harus login ulang)
```

---

## 3️⃣ DATABASE RELATIONSHIP DIAGRAM

```
┌──────────────────┐
│    tb_admin      │
├──────────────────┤
│ id_admin (PK)    │
│ username         │
│ password (MD5)   │
└──────────────────┘
        │
        │ (Login check)
        │
        ↓
     Admin Access
        │
        ├─→ aspirasi-admin.php
        ├─→ siswa-admin.php
        ├─→ kategori-admin.php
        └─→ dashboard-admin.php


┌──────────────────────────────┐
│      tb_siswa                │
├──────────────────────────────┤
│ nis (PK)                     │
│ kelas                        │
│                              │
│ RELASI: 1 siswa : N aspirasi │
└──────────────────────────────┘
           │
      (Foreign Key)
           │
           ↓
┌───────────────────────────────────────┐
│      tb_input_aspirasi                │
├───────────────────────────────────────┤
│ id_pelaporan (PK)                     │
│ nis (FK) ──────→ tb_siswa.nis         │
│ id_kategori (FK) ──→ tb_kategori.id   │
│ lokasi                                │
│ ket                                   │
│ created_at                            │
│                                       │
│ 1:1 RELASI ke tb_aspirasi             │
└───────────────────────────────────────┘
           │
      (Foreign Key)
           │
           ↓
┌──────────────────────────┐
│    tb_aspirasi           │
├──────────────────────────┤
│ id_pelaporan (PK/FK)     │
│ status                   │
│   ├─ 'Menunggu' (merah)  │
│   ├─ 'Proses' (kuning)   │
│   └─ 'Selesai' (hijau)   │
│ feedback                 │
└──────────────────────────┘

     ↓ (Foreign Key)

┌──────────────────────────┐
│    tb_kategori           │
├──────────────────────────┤
│ id_kategori (PK)         │
│ ket_kategori             │
│  ├─ 'Fasilitas'          │
│  ├─ 'Guru'               │
│  └─ 'Lingkungan'         │
└──────────────────────────┘
           ↑
      (Foreign Key)
           │
┌───────────────────────────────────────┐
│      tb_input_aspirasi                │
│ (relasi db_kategori.id_kategori)     │
└───────────────────────────────────────┘
```

---

## 4️⃣ DATA FLOW SAAT KIRIM ASPIRASI

```
SISWA FORM
  │
  ├─ NIS = 001
  ├─ Kategori = 1 (Fasilitas)
  ├─ Lokasi = Ruang Kelas 10A
  ├─ Ket = AC tidak dingin dan sering mati
  │
  ↓ (SUBMIT → kirim-aspirasi.php)

  ┌──────────────────────────────┐
  │ STEP 1: INSERT tb_input_aspirasi
  └──────────────────────────────┘
  
  SQL:
  INSERT INTO tb_input_aspirasi (nis, id_kategori, lokasi, ket)
  VALUES ('001', '1', 'Ruang Kelas 10A', 'AC tidak dingin')
  
  Database sekarang:
  ┌─────────────────────────────────────────────────────┐
  │ id_pelaporan | nis | id_kategori | lokasi | ket | created_at
  │ 5            | 001 | 1           | Ruang  | AC  | 2026-04-01
  └─────────────────────────────────────────────────────┘
  
  ↓
  
  ┌──────────────────────────────┐
  │ STEP 2: AMBIL ID yang BARU
  └──────────────────────────────┘
  
  PHP: $id_pelaporan = mysqli_insert_id($conn);
  Hasil: $id_pelaporan = 5
  
  ↓
  
  ┌──────────────────────────────┐
  │ STEP 3: INSERT tb_aspirasi
  └──────────────────────────────┘
  
  SQL:
  INSERT INTO tb_aspirasi (id_pelaporan, status)
  VALUES ('5', 'Menunggu')
  
  Database sekarang:
  ┌───────────────────────────────┐
  │ id_pelaporan | status | feedback
  │ 5            | Menunggu | (NULL)
  └───────────────────────────────┘
  
  ↓
  
SUKSES! Alert + Redirect
  
  ↓
  
┌──────────────────────────────────────────────┐
│ ASPIRASI DALAM SISTEM (aspirasi-siswa.php)   │
├──────────────────────────────────────────────┤
│ NIS  | Kelas | Kategori  | Lokasi | Ket     │
│ 001  | 10A   | Fasilitas | Ruang  | AC Tidak│
│      |       |           |        | Dingin  │
│                                              │
│ Status: Menunggu (badge merah)               │
│ Feedback: - (kosong, menunggu respon admin)  │
│ Dikirim: 01-04-2026 14:30:45                │
└──────────────────────────────────────────────┘

WAKTU ADMIN BALAS:
  ↓
┌──────────────────────────────────────┐
│ ADMIN KLIK "BALAS" → balas-aspirasi.php
├──────────────────────────────────────┤
│ Detail Aspirasi:
│ - NIS: 001
│ - Lokasi: Ruang Kelas
│ - Ket: AC tidak dingin
│
│ Form Update:
│ - Status: [Proses]
│ - Feedback: [Akan dicek teknisi]
└──────────────────────────────────────┘
  │
  ↓ (Submit)
  
UPDATE tb_aspirasi
SET status='Proses', feedback='Akan dicek teknisi'
WHERE id_pelaporan='5'

  ↓
  
┌──────────────────────────────────────────────┐
│ ASPIRASI UPDATE (aspirasi-siswa.php REFRESH) │
├──────────────────────────────────────────────┤
│ Status: Proses (badge kuning)                │
│ Feedback: Akan dicek teknisi                 │
└──────────────────────────────────────────────┘

(15 April 2026)
  ↓
Admin update lagi:
- Status: Selesai
- Feedback: AC sudah diperbaiki

  ↓
  
┌──────────────────────────────────────────────┐
│ ASPIRASI FINAL (aspirasi-siswa.php REFRESH) │
├──────────────────────────────────────────────┤
│ Status: Selesai (badge hijau) ✓              │
│ Feedback: AC sudah diperbaiki                │
│ Penyelesaian: 15-04-2026 10:15:30            │
└──────────────────────────────────────────────┘

SELESAI! Siswa melihat masalahnya sudah ditindaklanjuti.
```

---

## 5️⃣ FLOW CHART PROSES FILTER DI aspirasi-admin.php

```
ADMIN MASUK aspirasi-admin.php
  │
  ↓
┌─────────────────────┐
│ Filter Form Muncul  │   
│                     │
│ - Dari Tanggal      │ optional
│ - Sampai Tanggal    │ optional
│ - Kategori dropdown │ optional
│ - NIS dropdown      │ optional
│ - Kelas dropdown    │ optional
│ - Bulan dropdown    │ optional
│                     │
│ Tombol: Filter      │
└─────────────────────┘
  │ (Admin isi filter. Contoh: Kategori=Fasilitas, Bulan=April)
  ↓
  │ SUBMIT (GET method)
  ↓
URL menjadi:
?kategori=1&bulan=4
  │
  ↓
┌────────────────────────────────┐
│ PROCESSING di aspirasi-admin.php
│                                │
│ 1. Tangkap $_GET['kategori']   │
│ 2. Tangkap $_GET['bulan']      │
│                                │
│ Build WHERE clause:            │
│ $where = ""                    │
│ if ($bulan) {                  │
│   $where .= " AND MONTH(...)"  │
│ }                              │
│ if ($kategori) {               │
│   $where .= " AND id_kategori" │
│ }                              │
│                                │
│ Hasil:                         │
│ $where = " AND MONTH(...)='4'" │
│          " AND id_kategori='1'"│
└────────────────────────────────┘
  │
  ↓
Query dijalankan:
SELECT i.*, a.status, k.ket_kategori, s.kelas
FROM tb_input_aspirasi i
JOIN tb_aspirasi a ON ...
JOIN tb_kategori k ON ...
JOIN tb_siswa s ON ...
WHERE 1=1 AND MONTH(...)='4' AND id_kategori='1'
  │
  ↓
┌──────────────────────────────┐
│ DATABASE FILTER              │
│                              │
│ Cari semua aspirasi dengan:  │
│ - Bulan April (4)            │
│ - Kategori Fasilitas (1)     │ 
│ - EXECUTE QUERY              │
└──────────────────────────────┘
  │
  ↓
┌──────────────────────────────────────────┐
│ HASIL TABEL (hanya aspirasi April+Fasilitas)
├──────────────────────────────────────────┤
│ No | NIS | Kategori  | Status | Aksi    │
│ 1  | 001 | Fasilitas | Menunggu | Balas |
│ 2  | 002 | Fasilitas | Proses | Balas   │  
│ 3  | 003 | Fasilitas | Selesai | Balas  │
│ 4  | 004 | Fasilitas | Menunggu | Balas |
│    |     |  ...      |        |        │
│    |     | (Hanya Fasilitas+April)     │
└──────────────────────────────────────────┘

NOTE: Ada tombol "Reset"
  │ (Admin klik Reset)
  ↓
URL kembali: aspirasi-admin.php (tanpa GET param)
$where = "" (kosong)
Tabel menampilkan: SEMUA aspirasi (tidak ada filter)
```

---

## 6️⃣ ALUR HAPUS DENGAN CASCADE

```
ADMIN KLIK HAPUS SISWA NIS=001
  │
  ↓
Konfirmasi dialog JavaScript:
- "Yakin hapus siswa?"
- "PERINGATAN! Aspirasi siswa juga akan dihapus!"
  │
  ├─ Admin klik "Cancel" → Tidak jadi hapus
  │
  └─ Admin klik "OK" → Lanjut hapus
      │
      ↓
    ┌──────────────────────────────────┐
    │ STEP 1: AMBIL SEMUA ASPIRASI     │
    │ MILIK SISWA 001                  │
    └──────────────────────────────────┘
    SQL:
    SELECT id_pelaporan FROM tb_input_aspirasi WHERE nis='001'
    
    Hasil: 
    ┌──────────────────┐
    │ id_pelaporan     │
    │ 3                │
    │ 5                │
    │ 7                │
    └──────────────────┘
      │
      ↓
    ┌──────────────────────────────────┐
    │ STEP 2: LOOP & HAPUS DARI       │
    │ tb_aspirasi (CHILD TABLE DULU)  │
    └──────────────────────────────────┘
    
    while ($d = mysqli_fetch_array($q)) {
        $id = $d['id_pelaporan'];  // 3
        DELETE FROM tb_aspirasi WHERE id_pelaporan='3'
        
        $id = $d['id_pelaporan'];  // 5
        DELETE FROM tb_aspirasi WHERE id_pelaporan='5'
        
        $id = $d['id_pelaporan'];  // 7
        DELETE FROM tb_aspirasi WHERE id_pelaporan='7'
    }
    
    Result:
    ┌─────────────────────────┐
    │ tb_aspirasi             │
    │ (Row 3,5,7 terhapus)    │
    └─────────────────────────┘
      │
      ↓
    ┌──────────────────────────────────┐
    │ STEP 3: HAPUS DARI               │
    │ tb_input_aspirasi (CHILD)        │
    └──────────────────────────────────┘
    
    DELETE FROM tb_input_aspirasi WHERE nis='001'
    
    Result:
    ┌──────────────────────────────────┐
    │ tb_input_aspirasi                │
    │ (semua row dengan nis='001' gone) │
    └──────────────────────────────────┘
      │
      ↓
    ┌──────────────────────────────────┐
    │ STEP 4: HAPUS DARI               │
    │ tb_siswa (PARENT)                │
    └──────────────────────────────────┘
    
    DELETE FROM tb_siswa WHERE nis='001'
    
    Result:
    ┌──────────────────────────────────┐
    │ tb_siswa                         │
    │ (Row nis='001' terhapus)         │
    └──────────────────────────────────┘
      │
      ↓
SUKSES! 
Alert: "Siswa dan semua aspirasinya berhasil dihapus"
Redirect: siswa-admin.php

PERUBAHAN DATABASE:
┌────────────────────────────────────────────┐
│ SEBELUM HAPUS:                             │
│ tb_siswa: [001, 002, 003, ...]             │
│ tb_input_aspirasi: [3(001), 5(001), 7(001)]
│ tb_aspirasi: [3, 5, 7, ...]                │
│                                            │
│ SETELAH HAPUS:                             │
│ tb_siswa: [002, 003, ...]      (001 gone) │
│ tb_input_aspirasi: [8, 9, ...]  (3,5,7 gone)
│ tb_aspirasi: [4, 6, 8, ...]     (3,5,7 gone)
└────────────────────────────────────────────┘
```

---

## 7️⃣ STATUS BADGE WARNA

```
CSS CLASS ASSIGNMENT (di aspirasi-admin.php):

<?= $row['status'] == 'Menunggu' ? 'badge-merah' : '' ?>
<?= $row['status'] == 'Proses' ? 'badge-kuning' : '' ?>
<?= $row['status'] == 'Selesai' ? 'badge-hijau' : '' ?>

HASIL RENDER:
┌──────────────────────────────────────────────────────┐
│ Status         │ Class           │ Background Color   │
├──────────────────────────────────────────────────────┤
│ Menunggu       │ badge-merah     │ #E74C3C (Red)      │
│ Proses         │ badge-kuning    │ #F39C12 (Orange)   │
│ Selesai        │ badge-hijau     │ #27AE60 (Green)    │
└──────────────────────────────────────────────────────┘

VISUAL (dalam tabel):
┌─────────────────────────────────────────────────────┐
│ Status                                              │
├─────────────────────────────────────────────────────┤
│ ┌─────────────┐                                      │
│ │ Menunggu    │  ← Red badge (#E74C3C)              │
│ └─────────────┘                                      │
│                                                      │
│ ┌─────────────┐                                      │
│ │ Proses      │  ← Orange badge (#F39C12)           │
│ └─────────────┘                                      │
│                                                      │
│ ┌─────────────┐                                      │
│ │ Selesai     │  ← Green badge (#27AE60)            │
│ └─────────────┘                                      │
└─────────────────────────────────────────────────────┘
```

---

## 8️⃣ COMPARISON: Perbedaan Halaman Publik vs Admin

```
┌─────────────────────────────────────────────────────────────┐
│                PUBLIK (aspirasi-siswa.php)                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ ✓ Bisa diakses siapa saja (tidak perlu login)              │
│ ✓ Menampilkan statistik aspirasi (4 card)                  │
│ ✓ Menampilkan semua aspirasi dalam tabel                   │
│ ✓ Ada tombol "+ Kirim Aspirasi"                            │
│ ✓ Lihat status & feedback aspirasi                         │
│ ✗ TIDAK bisa filter/search                                 │
│ ✗ TIDAK bisa ubah/hapus data                               │
│ ✗ Hanya READ ONLY (hanya lihat)                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              ADMIN (aspirasi-admin.php)                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ ✗ Hanya bisa diakses yg sudah login                        │
│ ✓ Menampilkan statistik aspirasi (4 card)                  │
│ ✓ Menampilkan semua aspirasi dalam tabel                   │
│ ✗ TIDAK ada tombol "+ Kirim Aspirasi"                      │
│ ✓ Lihat status & feedback aspirasi                         │
│ ✓ BISA filter/search (tanggal, kategori, nis, kelas, bulan)
│ ✓ BISA balas aspirasi (update status & feedback)           │
│ ✓ BISA hapus aspirasi                                      │
│ ✓ CRUD ready (Create via kategori, Read, Update, Delete)   │
│                                                             │
└─────────────────────────────────────────────────────────────┘

FUNGSI AKSES:
Publik:      READ ONLY (Select)
Admin:       CRUD (Create via kategori/siswa, Read, Update, Delete)
```

---

## 9️⃣ SESSION LIFECYCLE

```
┌───────────────────────────────┐
│ Browser User                  │
├───────────────────────────────┤
│ URL: login.php                │
│ $_SESSION = {} (empty)        │
└───────────────────────────────┘
        │
        │ (Fill form & POST)
        │
        ↓
┌───────────────────────────────┐
│ Server Process                │
├───────────────────────────────┤
│ Validasi username & password  │
│ hasil: VALID                  │
│                               │
│ $_SESSION['status_login']=true
│ $_SESSION['admin']=data obj   │
│ (set di server memory)        │
└───────────────────────────────┘
        │
        │ (Response + Set-Cookie header)
        │
        ↓
┌───────────────────────────────┐
│ Browser User                  │
├───────────────────────────────┤
│ Menerima: Set-Cookie          │
│ PHPSESSID = abc123xyz123      │
│ Disimpan di cookie browser    │
│                               │
│ Redirect ke dashboard-admin   │
└───────────────────────────────┘
        │
        │ (GET dashboard-admin.php + Cookie: PHPSESSID)
        │
        ↓
┌───────────────────────────────┐
│ Server Process                │
├───────────────────────────────┤
│ session_start();              │
│ (ambil session dari memory    │
│  berdasarkan PHPSESSID)       │
│                               │
│ $_SESSION['status_login']     │
│ = true (ditemukan!)           │
│                               │
│ if (true) { tampil halaman }  │
└───────────────────────────────┘
        │
        │ (Response: Dashboard HTML)
        │
        ↓
┌───────────────────────────────┐
│ Browser User                  │
├───────────────────────────────┤
│ Lihat: Dashboard + Menu Admin │
│                               │
│ User tetap login (session ok) │
│ sampai:                       │
│ 1. Logout (session_destroy)  │
│ 2. Close browser             │
│ 3. Session timeout           │
└───────────────────────────────┘
        │
        │ (User klik Logout)
        │
        ↓
┌───────────────────────────────┐
│ Server Process (logout.php)   │
├───────────────────────────────┤
│ session_start();              │
│ session_destroy();            │
│ (hapus $_SESSION dari memory) │
│                               │
│ Redirect ke login.php         │
└───────────────────────────────┘
        │
        │ (Response: Redirect + Cookie delete)
        │
        ↓
┌───────────────────────────────┐
│ Browser User                  │
├───────────────────────────────┤
│ $_SESSION dihapus             │
│ Cookie PHPSESSID expired      │
│                               │
│ Kembali ke login.php          │
│ TIDAK bisa akses dashboard    │
│ (akses → cek session FAIL →  │
│  redirect login)              │
└───────────────────────────────┘
```

---

**Diagram-diagram di atas membantu visualisasi alur sistem.
Gunakan untuk memahami flow program lebih baik! 🎨**

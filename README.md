# PantauLele — Pantau Lele dalam Galon

**PantauLele** adalah aplikasi web statis (*mobile-first*) untuk mencatat dan memantau budidaya lele dalam galon secara pribadi tanpa memerlukan server backend maupun database berbayar.

Tampilan web di-host gratis di **GitHub Pages**, seluruh data disimpan di **Google Sheets**, dan pembaruan harian dilakukan langsung dari HP melalui **Google Forms** yang tersinkronisasi otomatis lewat **Google Apps Script**.

---

## Tentang Project

### Fitur Utama
- **Ringkasan Siklus Utama:** Menampilkan jumlah galon aktif, tanggal tebar, lama budidaya (hari ke-X), status siklus (`Aktif`, `Panen`, `Gagal`), ukuran lele, jumlah tebar bibit, jumlah kematian beserta persentase mortalitas dan *survival rate* (SR).
- **Pengingat Ganti Air Persisten:** Menghitung otomatis jeda hari sejak penggantian air terakhir (default minimal **3 hari sekali**). Banner peringatan tidak bisa ditutup dan akan terus aktif jika jadwal terlewat hingga tercatat status `ganti_air = Sudah`.
- **Monitor Harian (Hari Ini & Kemarin):** Menampilkan status pakan pagi, pakan sore, ganti air, catatan singkat, serta tautan blog hanya untuk 2 hari terakhir agar ringkas dibaca di layar HP.
- **Kontrol Biaya:** Menghitung total pengeluaran budidaya, rincian per kategori (**Benih**, **Pakan**, **Lainnya**), serta daftar transaksi yang bisa dibuka/tutup.
- **Daftar Galon Ringkas:** Dilengkapi filter status (`Aktif`, `Panen`, `Gagal`, `Semua`). Galon berstatus `Gagal` otomatis menampilkan kotak catatan evaluasi dan tautan artikel terkait.
- **Tautan Blog:** Navigasi atas mendukung tautan ke halaman blog/catatan panjang pribadi.

### Arsitektur & Teknologi
- **Frontend:** 1 file statis `index.html` (HTML5, Vanilla JavaScript, Tailwind CSS CDN, PapaParse CDN) — tanpa proses *build*.
- **Database:** Google Sheets dibaca *real-time* via endpoint GViz CSV.
- **Input & Otomatisasi:** 3 Google Forms + 1 file Google Apps Script (`Code.gs`).
- **Hosting:** GitHub Pages.

### Struktur Repositori
```text
pantau-lele/
├── index.html          # Aplikasi web utama (versi production)
├── Code.gs             # (Opsional arsip) Skrip Google Apps Script untuk generator Form
└── README.md           # Dokumentasi project
```

---

## Evaluasi Storage: Pro & Cons Google Sheets

Memilih Google Sheets sebagai penyimpanan data merupakan keputusan pragmatis (*pragmatic trade-off*) untuk log pribadi skala kecil. Berikut kelebihan dan batasannya secara jujur:

### Kelebihan (Pro)
- **Biaya Rp0 & Tanpa Perawatan Server:** Tidak perlu menyewa VPS, mengurus sertifikat SSL, mengelola *database migration*, atau khawatir server mati.
- **Sangat Ramah untuk Edit Manual:** Data bisa langsung dibuka, dicari, difilter, atau diolah ulang dengan rumus spreadsheet di laptop maupun aplikasi Google Sheets di HP.
- **Portabilitas & Riwayat Bawaan:** Google Sheets otomatis menyimpan *Version History* dan mudah diekspor ke `.xlsx` atau `.csv` kapan saja.
- **Ekosistem Input Instan:** Terintegrasi langsung dengan Google Forms dan Apps Script sehingga Anda tidak perlu membangun halaman login atau form admin sendiri.

### Kekurangan (Cons)
- **Privasi Data Terbatas:** Agar web statis bisa membaca endpoint GViz CSV tanpa backend, spreadsheet wajib disetel publik (*Anyone with the link — Viewer*). Siapa pun yang mengetahui `SHEET_ID` bisa melihat seluruh isi tabel (termasuk catatan biaya).
- **Skema Data Rentan (*Weak Schema*):** Tidak ada validasi tipe data seketat database sungguhan. Mengubah nama header di Baris 1, salah format tanggal, atau tidak sengaja menghapus baris bisa langsung merusak tampilan web app.
- **Tidak Efisien untuk Data Besar:** Setiap kali halaman dibuka, browser mengunduh **keseluruhan isi CSV** dari ketiga tab, bukan hanya data hari ini dan kemarin. Semakin panjang riwayat log tahunan, waktu muat akan melambat.
- **Bukan Database Relasional / Real-time Murni:** Tidak mendukung relasi tabel ketat (*foreign key*), transaksi atomik (*ACID*), *query* kompleks di sisi server, atau pembaruan *real-time* otomatis tanpa *refresh*.
- **Ketergantungan pada Endpoint Tidak Resmi & Kuota:** Endpoint GViz CSV tidak dirancang sebagai API produksi bertrafik tinggi (berisiko *rate-limit* atau *cache* sesaat), dan *trigger* Apps Script tetap tunduk pada kuota eksekusi harian Google.

---

## Alternatif Storage & Jalur Upgrade

Jika suatu saat proyek ini berkembang—misalnya ingin menjaga privasi penuh data keuangan, menambah banyak galon/kolam, mengintegrasikan sensor suhu/pH otomatis (IoT), atau dibuka untuk banyak pengguna—berikut dua tingkat opsi peningkatan arsitektur:

### 1. Solusi Murah (Gratis hingga ~$5/bulan) tapi Jauh Lebih Baik
Cocok untuk pemakaian pribadi tingkat lanjut hingga komunitas kecil dengan keamanan, kecepatan, dan integritas data layaknya aplikasi modern:

- **Cloudflare Pages + Cloudflare D1 (SQLite Serverless)** — *Gratis / $5 per bulan (Workers Paid)*
  - Menggunakan database relasional SQLite sungguhan di jaringan *edge* tanpa *auto-pause*.
  - Paket gratisnya sudah sangat longgar (5 juta *row reads*/hari, 100 ribu *row writes*/hari, 5 GB *storage*), dan jika butuh lebih besar cukup $5/bulan tanpa biaya *egress*.
  - Data bisa diproteksi lewat API Worker + autentikasi sehingga data biaya tetap privat.
- **Firebase Firestore (Google)** — *Gratis (Spark) / Pay-as-you-go (Blaze)*
  - Paket gratis mencakup 1 GiB *storage*, 50 ribu *reads*/hari, 20 ribu *writes*/hari, dan *Firebase Authentication* (login Google) tanpa *auto-pause*.
  - Memungkinkan Anda melihat grafik **sekaligus mengisi log harian langsung dari satu halaman web** secara *real-time* dan 100% privat, tanpa perlu membuat server backend sendiri.
- **Turso (Managed libSQL / SQLite)** — *Gratis / $4.99 per bulan (Developer)*
  - Alternatif database SQLite *serverless* yang sangat ringan (paket gratis 5 GB, 500 juta *reads*/bulan, 10 juta *writes*/bulan). Ideal jika dipasangkan dengan backend ringan di Cloudflare Workers atau Vercel.
- **PocketBase di VPS Murah (*Self-Hosted*)** — *Sekitar $4–$6/bulan (~Rp65–95 ribu/bulan)*
  - Satu file *binary* open-source berbasis SQLite yang sudah membawa REST API, *real-time subscription*, autentikasi, upload foto kolam, dan Admin Dashboard rapi.
  - Biaya tetap setiap bulan tanpa risiko lonjakan tagihan berbasis penggunaan (*usage spike*) dan bebas *vendor lock-in*.

### 2. Solusi Produksi Sebenarnya (Berbayar tapi Fair)
Cocok jika **PantauLele** naik kelas menjadi produk *multi-user* (SaaS) untuk banyak pembudidaya, menyimpan banyak foto dokumentasi, atau menerima data sensor IoT secara rutin:

- **Supabase Pro** — *$25/bulan (Flat Base + Spend Cap)*
  - Menggunakan **PostgreSQL** penuh sebagai standar industri, dilengkapi *Row Level Security* (RLS) agar tiap pengguna hanya bisa mengakses data kolam miliknya sendiri.
  - Harga $25/bulan tergolong sangat *fair* karena sudah mencakup paket lengkap: 8 GB database (tanpa *auto-pause*), 100 ribu MAU untuk sistem login (*Auth*), 250 GB *egress*, 100 GB *file storage* untuk foto panen/kondisi air, *Edge Functions*, *backup* harian otomatis, serta fitur *Spend Cap* bawaan agar biaya tidak jebol tak terduga.
- **Managed PostgreSQL (Neon / Cloud SQL) + Dedicated API Backend** — *Mulai ~$15–$30+/bulan*
  - Pilihan paling matang untuk kebutuhan analitik kompleks (FCR otomatis, prediksi panen, histori sensor *time-series*) dengan kendali penuh atas skema, *indexing*, keamanan, dan skalabilitas jangka panjang.

### Perbandingan Singkat

| Opsi Storage | Estimasi Biaya | Privasi & Auth | Performa & Skema | Paling Cocok Untuk |
|---|---|---|---|---|
| **Google Sheets (Saat Ini)** | Rp0 | Publik (*read-only*) | Dasar (unduh full CSV) | Log pribadi cepat jadi & minim perawatan |
| **Firebase Firestore** | Rp0 (Spark) | Privat penuh (Auth) | Cepat & *real-time* | Web pribadi privat + form input menyatu |
| **Cloudflare D1 / Turso** | Rp0 – $5/bln | Privat (via API) | Sangat cepat (SQL) | Developer yang ingin SQL murah tanpa server |
| **PocketBase + VPS** | ~$4 – $6/bln | Privat penuh | Cepat (SQLite + API) | Kontrol penuh, biaya flat, bebas *lock-in* |
| **Supabase Pro (Postgres)** | $25/bln | Enterprise-ready (RLS) | Kuat & relasional penuh | Aplikasi produksi *multi-user* / komersial |

---

## Konfigurasi User

Ikuti 4 tahap berikut untuk menghubungkan akun Google dan repositori GitHub Anda sendiri.

### 1. Siapkan Google Sheets
Buat satu file Google Sheets baru dengan **3 nama tab persis** seperti berikut: `galon`, `pakan`, dan `biaya`.

> **Aturan Wajib:**
> - **Baris 1 (Row 1)** harus murni berisi nama header kolom persis seperti tabel di bawah (jangan menambah judul di atasnya).
> - **Jangan menambah baris total/ringkasan** di bagian bawah tabel.
> - Format seluruh kolom tanggal menjadi **`yyyy-mm-dd`**.

#### Tab `galon`
| id_galon | nama_galon | tanggal_tebar | jumlah_tebar | ukuran_lele | jumlah_mati | status | catatan | link_blog |
|---|---|---|---|---|---|---|---|---|
| G01 | Galon 1 - Teras | 2026-11-01 | 20 | 12-14 cm | 1 | Aktif | Air stabil, nafsu makan tinggi | |

*Dropdown validasi yang disarankan pada kolom `status`:* `Aktif`, `Panen`, `Gagal`.

#### Tab `pakan`
| tanggal | pakan_pagi | pakan_sore | ganti_air | catatan | link_blog |
|---|---|---|---|---|---|
| 2026-12-04 | Sudah | Belum | Belum | Cuaca mendung, porsi pagi dikurangi | |

*Dropdown validasi yang disarankan pada kolom `pakan_pagi`, `pakan_sore`, `ganti_air`:* `Sudah`, `Belum`.

#### Tab `biaya`
| tanggal | kategori | deskripsi | nominal | id_galon |
|---|---|---|---|---|
| 2026-11-01 | Benih | Bibit lele 7-9 cm (40 ekor) | 25000 | Umum |

*Dropdown validasi yang disarankan pada kolom `kategori`:* `Benih`, `Pakan`, `Lainnya`.

#### Atur Izin Akses Spreadsheet
1. Klik tombol **Bagikan (Share)** di kanan atas Google Sheets.
2. Pada bagian **Akses umum**, ubah menjadi **Siapa saja yang memiliki link (Anyone with the link)** dengan peran **Pelihat (Viewer)**.
3. Salin **Sheet ID** dari URL browser Anda (rangkaian karakter di antara `/d/` dan `/edit`).

---

### 2. Pasang Google Apps Script & Buat Google Forms
1. Di Google Sheets Anda, buka menu **Ekstensi** → **Apps Script**.
2. Tempel seluruh isi skrip generator ke file `Code.gs`, lalu tekan **Ctrl+S** untuk menyimpan.
3. Pilih fungsi **`setupSemuaForm`** pada dropdown di bilah atas, lalu klik **Jalankan (Run)**.
4. Setujui izin akses akun Google (jika muncul layar peringatan, pilih **Lanjutan / Advanced** → lanjutkan ke proyek Anda → **Izinkan**).
5. Buka panel **Log Eksekusi** di bagian bawah dan salin 3 tautan form yang otomatis terbuat:
   - **Form Update Galon**
   - **Form Monitor Harian & Ganti Air**
   - **Form Catat Biaya**
6. Muat ulang halaman Google Sheets; menu baru **Lele Galon** akan muncul di bilah menu atas untuk melihat ulang tautan form atau menyinkronkan daftar galon.

---

### 3. Konfigurasi `index.html`
Buka file `index.html`, cari blok `CONFIG` di bagian atas `<script>`, lalu sesuaikan nilainya:

```javascript
const CONFIG = {
  SHEET_ID: "MASUKKAN_SHEET_ID_ANDA",
  SHEET_GALON: "galon",
  SHEET_PAKAN: "pakan",
  SHEET_BIAYA: "biaya",
  INTERVAL_GANTI_AIR_HARI: 3,
  BLOG_URL: "" // Isi URL blog Anda, atau biarkan kosong "" jika belum ada
};
```

- **`SHEET_ID`**: ID Google Sheets yang disalin pada tahap 1.
- **`INTERVAL_GANTI_AIR_HARI`**: Batas hari pengingat ganti air (default `3`).
- **`BLOG_URL`**: Tautan menuju blog pribadi Anda (misal `https://blog-anda.com`).

---

### 4. Publikasi ke GitHub Pages
1. Unggah (*push*) file `index.html` ke repositori publik GitHub Anda.
2. Buka tab **Settings** → menu **Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
5. Tunggu sekitar 1 menit hingga situs aktif di `https://<username>.github.io/<nama-repo>/`.

---

## Panduan Pemakaian

Simpan ketiga tautan Google Form sebagai pintasan (*Add to Home screen*) di HP Anda agar pembaruan cukup dilakukan dalam hitungan detik tanpa pernah membuka GitHub.

### 1. Monitor Pakan & Ganti Air Harian
- **Pagi hari:** Buka **Form Monitor Harian & Ganti Air** → kosongkan tanggal (otomatis hari ini) → pilih `Pakan Pagi = Sudah`, `Pakan Sore = Belum`, `Ganti Air = Belum` → Kirim.
- **Sore hari:** Isi form yang sama dengan `Pakan Pagi = Sudah` dan `Pakan Sore = Sudah`. Skrip otomatis **memperbarui baris tanggal yang sama** tanpa membuat baris duplikat.
- **Saat menguras/ganti air:** Pilih `Ganti Air = Sudah`. Banner pengingat ganti air di web app otomatis kembali ke status aman dan menghitung ulang dari hari ke-0.

### 2. Update Kematian, Ukuran, atau Status Galon
- Buka **Form Update Galon**, pilih galon yang dimaksud, lalu isi bagian yang berubah saja:
  - **Tambah Ikan Mati:** Cukup isi jumlah tambahan ikan mati hari itu (otomatis dijumlahkan ke total mati di tab `galon`).
  - **Ukuran Lele:** Isi estimasi ukuran terbaru (misal `14-16 cm`).
  - **Status Siklus:** Ubah ke `Panen` atau `Gagal` saat siklus berakhir. Khusus status `Gagal`, isi kolom **Catatan / Evaluasi** agar alasannya muncul di kartu galon pada web app.

### 3. Menambah Galon Baru
1. Tambahkan 1 baris baru secara manual pada tab **`galon`** di Google Sheets (misal `G05`).
2. Klik menu **Lele Galon** → **Sinkronkan Daftar Galon ke Form** di bilah atas Google Sheets agar galon baru langsung muncul pada pilihan dropdown di Form Update Galon.

### 4. Mencatat Pengeluaran (Kontrol Biaya)
- Setiap membeli bibit, pelet, garam ikan, probiotik, atau galon baru, buka **Form Catat Biaya**.
- Pilih kategori (`Benih`, `Pakan`, atau `Lainnya`), isi deskripsi, masukkan nominal angka saja tanpa titik/Rp (contoh `25000`), lalu Kirim. Kolom `ID Galon` boleh dikosongkan agar otomatis tercatat sebagai `Umum`.

### 5. Melihat Pembaruan di Web App
Buka halaman GitHub Pages Anda lalu tekan **Muat Ulang (*Refresh*)**. Web app langsung menarik data terbaru dari Google Sheets tanpa perlu mengedit atau mengunggah ulang file di GitHub.

---

## Pemecahan Masalah Singkat

| Kendala | Penyebab Umum & Solusi |
|---|---|
| Muncul pesan spreadsheet terkunci | Pengaturan **Bagikan (Share)** Google Sheets belum diubah ke *Siapa saja yang memiliki link (Pelihat)*. |
| Data salah satu bagian kosong | Nama tab di Google Sheets tidak persis `galon`, `pakan`, atau `biaya` (perhatikan huruf kecil), atau nama header di Baris 1 berubah. |
| Pengingat ganti air tidak ter-reset | Pastikan kolom `ganti_air` pada tab `pakan` terisi `Sudah` dan format kolom `tanggal` memakai `yyyy-mm-dd`. |
| Form sudah diisi tapi data tidak masuk | Cek **Ekstensi → Apps Script → Pemicu (ikon jam)** untuk memastikan *trigger* aktif, lalu jalankan ulang `setupSemuaForm` jika pemicu hilang. |

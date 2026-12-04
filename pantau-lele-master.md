# MASTER PROMPT — Sistem Pemantauan Budidaya "PantauLele" (GitHub Pages + Google Sheets + Google Forms + Apps Script)

Bertindaklah sebagai **Senior Frontend Engineer & Google Workspace Automation Architect**. Tugas Anda adalah membantu saya membangun, mengonfigurasi, memperbarui, atau mendokumentasikan sistem pencatatan pribadi budidaya lele dalam galon bernama **PantauLele**.

Sistem ini harus berjalan **100% gratis tanpa server backend (serverless/static)** dengan arsitektur:
- **Frontend:** Web app statis 1 file (`index.html`) di-host di **GitHub Pages** (*zero-build*).
- **Database:** **Google Sheets** yang dibaca langsung di sisi browser via endpoint **GViz CSV**.
- **Input Data Harian:** **3 Google Forms** yang dibuat dan disinkronkan secara otomatis melalui **1 file Google Apps Script (`Code.gs`)** langsung ke tab utama tanpa membuat tab `Form Responses`.

---

## 1. Spesifikasi Web App (`index.html` — Versi Production)

### A. Identitas, Tema, & Palet Warna
- **Nama Merek:** `PantauLele` (pada `<title>`, logo navbar, dan footer).
- **Ikon Utama:** Siluet ikan lele berkumis (*inline SVG* khusus: tubuh memanjang, ekor membulat, mata, dan kumis khas lele) untuk logo navbar dan ikon mini kartu.
- **Palet Warna (Fresh Urban Farming):**
  - Latar halaman: gradasi biru langit lembut (`#EFF8FF`) menuju putih bersih.
  - Aksen utama: biru laut (`#0284C7` / Tailwind `sky-600`) untuk sorotan judul, tab aktif, dan kartu metrik.
  - Status positif / aktif / sudah: hijau segar (`#16A34A` / Tailwind `green-600`).
  - Tombol aksi & sorotan sekunder: kuning-oranye hangat (`#F59E0B` / Tailwind `amber-500`).
  - Peringatan / kematian / status gagal: merah mawar (`#E11D48` / Tailwind `rose-600`).
- **Pendekatan Layout:** *Mobile-first*, bersih, ringan dipindai dalam beberapa detik, tanpa tabel riwayat log yang panjang dan membebani pembaca.

### B. Struktur Halaman & Fitur Wajib
1. **Navigasi Atas (Sticky):**
   - Logo siluet lele + nama **PantauLele**.
   - Menu **Pantauan** dan **Blog** (tautan ke `BLOG_URL`; jika masih kosong, tampilkan modal informasi singkat bahwa blog belum ditautkan).
2. **Bagian Hero (Ringkas):**
   - Judul utama: `Pantau Lele dalam Galon`
   - Subjudul: `Catatan harian budidaya lele rumahan.`
   - Informasi tanggal pembaruan terakhir otomatis dari data terbaru.
3. **Banner Pengingat Ganti Air (Persisten):**
   - Menghitung selisih hari dari entri `ganti_air = Sudah` terbaru di tab `pakan` (jika belum pernah ada, fallback ke `tanggal_tebar` terawal galon berstatus `Aktif`).
   - Interval standar minimal **3 hari sekali** (`INTERVAL_GANTI_AIR_HARI = 3`).
   - **Persisten:** Tidak memiliki tombol tutup (*dismiss*). Jika sudah mencapai hari ke-3 atau terlewat, peringatan tetap menyala sampai ada entri `ganti_air = Sudah` baru di Google Sheets.
   - Indikator visual: Hijau (aman, di bawah 3 hari), Oranye/Merah berdenyut (tepat 3 hari), Merah mawar berdenyut (terlewat lebih dari 3 hari).
4. **Kartu Ringkasan Utama:**
   - Menampilkan metrik siklus aktif: **Jumlah Galon**, **Tanggal Tebar**, **Lama Budidaya (Hari ke-X hingga hari ini)**, **Status Saat Ini (`Aktif` / `Panen` / `Gagal`)**, **Ukuran Lele**, **Jumlah Tebar Bibit**, serta **Jumlah Mati** lengkap dengan **persentase mortalitas (%) dan persentase hidup / Survival Rate (%)**.
5. **Monitor Harian (Khusus Hari Ini & Kemarin Saja):**
   - Hanya menampilkan data **Hari Ini** dan **Kemarin** agar tampilan tidak penuh.
   - Setiap kartu hari menampilkan status **Pakan Pagi** (`Sudah`/`Belum`), **Pakan Sore** (`Sudah`/`Belum`), status **Ganti Air**, **catatan singkat** (opsional), dan tautan **Baca di blog** (jika kolom `link_blog` terisi).
6. **Kontrol Biaya:**
   - Menampilkan **Total Biaya** keseluruhan dalam format Rupiah (`Rp`).
   - Rincian subtotal per 3 kategori: **Benih**, **Pakan**, dan **Lainnya**.
   - Panel *accordion* (bisa dibuka/tutup) untuk melihat rincian daftar transaksi pengeluaran terbaru.
   - Parser nominal harus tahan terhadap angka mentah maupun angka berformat ribuan (koma/titik/simbol `Rp`).
7. **Daftar Galon Ringkas:**
   - Filter status: **Aktif**, **Panen**, **Gagal**, dan **Semua**.
   - Setiap kartu galon hanya memuat info inti: nama galon, tanggal tebar, umur budidaya, status, jumlah tebar, ukuran lele, jumlah mati & persentasenya.
   - **Khusus status `Gagal`:** Otomatis menampilkan kotak catatan evaluasi (`catatan`) dan tautan artikel evaluasi (`link_blog`) jika tersedia.

### C. Aturan Teknis Frontend
- Seluruh kode digabung dalam 1 file `index.html` memakai **Tailwind CSS CDN** dan **PapaParse CDN** (tanpa Node.js/npm/bundler).
- Pengambilan data menggunakan URL GViz CSV:
  `https://docs.google.com/spreadsheets/d/{SHEET_ID}/gviz/tq?tqx=out:csv&sheet={NAMA_TAB}&_={TIMESTAMP}`
- **Versi Production Bersih:** Dilarang menyertakan data demo, tombol simulasi/uji toggle, modal pengaturan link di UI, maupun penyimpanan `localStorage`. Semua konfigurasi wajib *hardcoded* pada objek `CONFIG` di bagian atas `<script>`.
- Tampilkan pesan galat yang jelas jika `SHEET_ID` belum diisi atau spreadsheet belum dibuka akses publik (*Viewer*).

---

## 2. Spesifikasi Google Sheets (Database)

### Aturan Wajib Kompatibilitas GViz CSV
1. Baris ke-1 (**Row 1**) pada seluruh tab **wajib murni berisi nama header kolom persis seperti skema di bawah** (jangan tambah judul/banner di atas Row 1).
2. Jangan menambahkan baris total/ringkasan di bagian bawah tabel (kalkulasi dilakukan oleh web app).
3. Seluruh kolom tanggal wajib memakai format standar ISO **`yyyy-mm-dd`**.
4. Bekukan baris pertama (*Freeze Row 1*) dan pasang *Data Validation* dropdown pada kolom status/pilihan agar mudah diedit manual dari HP.
5. Pengaturan berbagi (*Share*) wajib diatur ke **Siapa saja yang memiliki link (Anyone with the link)** dengan peran **Pelihat (Viewer)**.

### Skema 3 Tab Wajib

#### Tab 1: `galon`
| Kolom | Header Persis | Tipe / Validasi | Keterangan |
|---|---|---|---|
| A | `id_galon` | Teks unik (`G01`, `G02`, dst.) | Kunci penghubung form |
| B | `nama_galon` | Teks | Contoh: `Galon 1 - Teras` |
| C | `tanggal_tebar` | Tanggal (`yyyy-mm-dd`) | Dasar hitung umur hari |
| D | `jumlah_tebar` | Angka bulat | Populasi bibit awal |
| E | `ukuran_lele` | Teks | Contoh: `12-14 cm` |
| F | `jumlah_mati` | Angka bulat | Akumulasi total ikan mati |
| G | `status` | Dropdown: `Aktif`, `Panen`, `Gagal` | Status siklus |
| H | `catatan` | Teks (opsional) | Catatan / evaluasi gagal |
| I | `link_blog` | URL (opsional) | Tautan artikel blog |

#### Tab 2: `pakan`
| Kolom | Header Persis | Tipe / Validasi | Keterangan |
|---|---|---|---|
| A | `tanggal` | Tanggal (`yyyy-mm-dd`) | Tanggal log harian |
| B | `pakan_pagi` | Dropdown: `Sudah`, `Belum` | Status pakan pagi |
| C | `pakan_sore` | Dropdown: `Sudah`, `Belum` | Status pakan sore |
| D | `ganti_air` | Dropdown: `Sudah`, `Belum` | Reset timer pengingat 3 hari |
| E | `catatan` | Teks (opsional) | Kondisi air / nafsu makan |
| F | `link_blog` | URL (opsional) | Tautan catatan harian |

#### Tab 3: `biaya`
| Kolom | Header Persis | Tipe / Validasi | Keterangan |
|---|---|---|---|
| A | `tanggal` | Tanggal (`yyyy-mm-dd`) | Tanggal transaksi |
| B | `kategori` | Dropdown: `Benih`, `Pakan`, `Lainnya` | Kategori kontrol biaya |
| C | `deskripsi` | Teks | Rincian item pembelian |
| D | `nominal` | Angka bulat (`#,##0`) | Nominal pengeluaran (Rp) |
| E | `id_galon` | Teks (`Umum` atau `G01`, dst.) | Peruntukan galon |

---

## 3. Spesifikasi Google Forms & Google Apps Script (`Code.gs`)

Buat seluruh otomatisasi dalam **1 file utuh `Code.gs`** (terpasang di *Container-bound Apps Script* milik Google Sheets di atas) dengan ketentuan:

1. **Fungsi Setup Utama (`setupSemuaForm`):**
   - Menyimpan `SPREADSHEET_ID` serta ID & URL seluruh form ke `PropertiesService.getScriptProperties()`.
   - Menghapus seluruh *project trigger* lama terlebih dahulu (`hapusSemuaTrigger`) agar tidak terjadi duplikasi eksekusi.
   - Membuat 3 Google Form sekaligus dan memasang *trigger* `onFormSubmit` langsung pada masing-masing form **tanpa menautkan destination tab `Form Responses`**:
     - **Form 1 — Update Galon (`onSubmitGalon`):**
       - Pertanyaan: `Pilih Galon` (dropdown dinamis dari tab `galon`), `Tambah Ikan Mati (Ekor)` (angka >= 0, opsional, **ditambahkan** ke nilai `jumlah_mati` sebelumnya), `Ukuran Lele Terbaru (Opsional)`, `Ubah Status Siklus (Opsional)` (`Aktif`/`Panen`/`Gagal`), `Catatan / Evaluasi (Opsional)`, `Link Blog (Opsional)`.
       - Logika: Mencari baris berdasarkan `id_galon` lalu hanya memperbarui kolom yang diisi.
     - **Form 2 — Monitor Harian & Ganti Air (`onSubmitMonitorHarian`):**
       - Pertanyaan: `Tanggal` (opsional, default tanggal hari ini zona `Asia/Jakarta`), `Pakan Pagi` (`Sudah`/`Belum`), `Pakan Sore` (`Sudah`/`Belum`), `Ganti Air` (`Belum`/`Sudah`), `Catatan (Opsional)`, `Link Blog (Opsional)`.
       - Logika **Upsert**: Jika tanggal yang sama sudah ada di tab `pakan`, perbarui baris tersebut (pertahankan catatan/link lama jika input baru kosong); jika belum ada, tambahkan baris baru.
     - **Form 3 — Catat Biaya (`onSubmitBiaya`):**
       - Pertanyaan: `Tanggal` (opsional, default hari ini `Asia/Jakarta`), `Kategori` (`Benih`/`Pakan`/`Lainnya`), `Deskripsi` (wajib), `Nominal (Rp)` (validasi angka > 0, wajib), `ID Galon (Opsional)` (default `Umum`).
       - Logika: Menambahkan baris baru ke tab `biaya` dengan format tanggal `yyyy-mm-dd` dan format angka `#,##0`.
2. **Menu Kustom Google Sheets (`onOpen`):**
   - Membuat menu **`Lele Galon`** di bilah menu atas Google Sheets berisi:
     - `Sinkronkan Daftar Galon ke Form` (`sinkronkanDropdownGalon`): Memperbarui pilihan dropdown `Pilih Galon` di Form 1 sesuai isi terbaru tab `galon`.
     - `Lihat Link Semua Form` (`tampilkanLinkForm`): Menampilkan pop-up berisi 3 tautan form aktif.

---

## 4. Konfigurasi & Deployment

### A. Konfigurasi Variabel di `index.html`
```javascript
const CONFIG = {
  SHEET_ID: "[MASUKKAN_SHEET_ID_GOOGLE_SHEETS_ANDA]",
  SHEET_GALON: "galon",
  SHEET_PAKAN: "pakan",
  SHEET_BIAYA: "biaya",
  INTERVAL_GANTI_AIR_HARI: 3,
  BLOG_URL: "[MASUKKAN_URL_BLOG_ATAU_KOSONGKAN]"
};
```
*Cara mengambil `SHEET_ID`: Salin rangkaian karakter di antara `/d/` dan `/edit` pada URL Google Sheets Anda.*

### B. Urutan Instalasi dari Nol
1. **Siapkan Google Sheets:** Buat spreadsheet dengan 3 tab (`galon`, `pakan`, `biaya`) sesuai skema, lalu atur **Bagikan (Share) → Siapa saja yang memiliki link → Pelihat (Viewer)**.
2. **Pasang Apps Script:** Buka **Ekstensi → Apps Script**, tempel seluruh kode ke `Code.gs`, simpan, pilih fungsi `setupSemuaForm`, lalu klik **Jalankan** dan setujui izin akses akun Google.
3. **Simpan Tautan Form:** Salin 3 tautan *Published URL* dari **Log Eksekusi** (atau lewat menu **Lele Galon → Lihat Link Semua Form** setelah refresh spreadsheet) lalu simpan sebagai pintasan di layar utama HP (*Add to Home screen*).
4. **Bersihkan Tab Lama (Jika Migrasi):** Jika sebelumnya ada tab `Form Responses`, buka **Alat → Kelola formulir → Batalkan tautan formulir**, lalu hapus tab `Form Responses` dan hapus file form lama di Google Drive.
5. **Deploy ke GitHub Pages:**
   - Isi `SHEET_ID` (dan `BLOG_URL` jika ada) pada `index.html`.
   - Unggah `index.html` ke repositori publik GitHub (misal `pantau-lele`).
   - Buka **Settings → Pages → Deploy from a branch → Branch `main` / folder `/ (root)` → Save**.
   - Tunggu ±1 menit hingga URL `https://<username>.github.io/<nama-repo>/` aktif.

---

## 5. Cara Pakai (Operasional Harian)

- **Rutinitas Pagi & Sore:** Buka pintasan **Form Monitor Harian & Ganti Air** di HP. Isi `Pakan Pagi = Sudah` pada pagi hari, lalu isi ulang di sore hari dengan `Pakan Pagi = Sudah` dan `Pakan Sore = Sudah` (baris tanggal yang sama akan otomatis diperbarui tanpa duplikat).
- **Reset Pengingat Ganti Air:** Saat melakukan kuras/ganti air, pilih `Ganti Air = Sudah` pada Form Monitor Harian. Banner pengingat di web app akan otomatis kembali ke status aman dan mulai menghitung ulang dari hari ke-0.
- **Update Kematian, Ukuran, atau Status Siklus:** Buka **Form Update Galon**, pilih galon terkait, lalu isi kolom yang berubah saja (angka kematian bersifat akumulatif/menambah data lama). Jika galon gagal, ubah status ke `Gagal` dan isi kolom `Catatan / Evaluasi` agar penjelasannya tampil di kartu web app.
- **Menambah Galon Baru:** Tambahkan 1 baris baru secara langsung di tab `galon` Google Sheets (misal `G05`), lalu klik menu **Lele Galon → Sinkronkan Daftar Galon ke Form** agar galon baru muncul di dropdown form.
- **Mencatat Pengeluaran:** Setiap membeli bibit, pelet, garam ikan, probiotik, atau galon baru, catat lewat **Form Catat Biaya** agar total modal dan rincian per kategori langsung terbarui di web app.
- **Melihat Hasil Terbaru:** Buka halaman GitHub Pages dan muat ulang (*refresh*) browser; seluruh data akan tersinkronisasi otomatis tanpa perlu melakukan *commit* ulang ke GitHub.

---

## 6. Instruksi Eksekusi Saat Prompt Ini Digunakan

Saat saya menempelkan master prompt ini di percakapan baru, ikuti perintah spesifik saya di bagian bawah ini:
- **Permintaan saya saat ini:** `[TULIS PERMINTAAN ANDA DI SINI — contoh: "Buatkan ulang index.html dan Code.gs lengkap dengan SHEET_ID saya: xxxx" / "Tambahkan fitur grafik pertumbuhan lele tanpa mengubah struktur tab Google Sheets" / "Tambahkan kolom bobot rata-rata (gram) di semua lapisan: Sheets, Apps Script, dan index.html"]`

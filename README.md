# Ivan You See Legacy - Web App

Aplikasi web sederhana untuk mengelola data grade dan berat. Dibuat dengan Flask (Python) untuk backend dan HTML/CSS/JavaScript untuk frontend.

## Fitur

- ✅ Input grade (teks) dan berat (angka dalam kg)
- ✅ Daftar semua data yang telah diinput dengan fitur edit dan hapus
- ✅ Laporan real-time: jumlah data dan total berat
- ✅ Laporan per grade dengan statistik
- ✅ Simpan laporan ke database
- ✅ Export ke Excel (.xlsx)
- ✅ Export ke PDF
- ✅ History laporan yang tersimpan
- ✅ Backup dan restore data

## Instalasi

### 1. Install Python

Pastikan Python 3.8 atau lebih baru sudah terinstall di sistem Anda.

**Cek apakah Python sudah terinstall:**
```bash
python --version
```

**Jika Python belum terinstall:**
1. Download dari: https://www.python.org/downloads/
2. Pilih versi terbaru (3.8+)
3. **PENTING:** Centang checkbox **"Add Python to PATH"** saat install
4. Setelah install, restart terminal/command prompt
5. Verifikasi dengan: `python --version`

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

Atau install manual:
```bash
pip install Flask openpyxl reportlab
```

## Menjalankan Aplikasi

### Windows:
```bash
python app.py
```

### Linux/Mac:
```bash
python3 app.py
```

Aplikasi akan berjalan di: **http://localhost:5000**

Buka browser dan akses URL tersebut untuk menggunakan aplikasi.

## Penggunaan

1. **Input Data:**
   - Masukkan grade di field "Grade"
   - Masukkan berat (dalam kg) di field "Berat"
   - Klik tombol "➕ Tambah Data" atau tekan Enter
   - Data akan muncul di daftar dan laporan akan terupdate otomatis

2. **Edit Data:**
   - Klik tombol "Edit" pada data yang ingin diubah
   - Ubah nilai di form input
   - Klik "✏️ Update Data"

3. **Hapus Data:**
   - Klik tombol "Hapus" pada data yang ingin dihapus
   - Konfirmasi penghapusan

4. **Simpan Laporan:**
   - Klik tombol "💾 Simpan" untuk menyimpan laporan ke database
   - Data akan dikosongkan setelah disimpan
   - Laporan tersimpan dapat dilihat di "📋 Lihat History"

5. **Export Data:**
   - **Export Excel:** Klik "📊 Export Excel" untuk download file .xlsx
   - **Export PDF:** Klik "📄 Export PDF" untuk download file .pdf

6. **History:**
   - Klik "📋 Lihat History" untuk melihat semua laporan yang tersimpan
   - Klik "Load" untuk memuat kembali laporan ke form
   - Klik "Delete" untuk menghapus laporan

## Struktur File

- `app.py` - File utama aplikasi Flask (backend)
- `templates/index.html` - File HTML frontend
- `requirements.txt` - Daftar dependensi Python
- `grade_database.db` - Database SQLite (dibuat otomatis)
- `data_grade.json` - File backup data (opsional)

## Teknologi yang Digunakan

- **Backend:** Flask (Python)
- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Database:** SQLite
- **Export:** openpyxl (Excel), reportlab (PDF)

## Catatan

- Aplikasi menggunakan SQLite database yang dibuat otomatis saat pertama kali dijalankan
- Data tersimpan secara otomatis ke database
- Laporan yang disimpan dapat di-load kembali untuk editing
- Aplikasi responsive dan dapat digunakan di desktop maupun mobile

## 🌐 Deploy ke Hosting Gratis

Aplikasi ini dapat di-deploy ke hosting gratis untuk diakses online!

### Quick Start:
1. **Upload ke GitHub**: Lihat **`GITHUB_UPLOAD.md`** (panduan lengkap upload ke GitHub)
2. **Deploy**: Lihat **`QUICK_DEPLOY.md`** untuk panduan cepat (5 menit)
3. **Detail Lengkap**: Lihat **`DEPLOY.md`** untuk panduan lengkap berbagai platform

### Platform yang Didukung:
- ✅ **Render.com** (Disarankan - Paling mudah)
- ✅ **Railway.app** (Gratis $5/bulan)
- ✅ **PythonAnywhere** (Gratis untuk beginner)
- ✅ **Fly.io** (Gratis tier)

### Domain Gratis:
- Subdomain gratis dari hosting provider
- Atau gunakan domain gratis dari Freenom, No-IP, DuckDNS

**Lihat `DEPLOY.md` untuk detail lengkap!**

## Lisensi

Aplikasi ini dibuat untuk keperluan pembelajaran dan dapat digunakan secara bebas.

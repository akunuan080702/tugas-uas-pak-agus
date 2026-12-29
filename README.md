# Dashboard Monitoring Kinerja & Spasial — Bidang INFRASWIL BAPPERIDA Kab. Jombang

Aplikasi Portal Monitoring Kinerja (SMART, IKPA, Pagu & Penyerapan), Peta GIS 21 Kecamatan Kabupaten Jombang, Bank Sampah Internal Kantor, dan Kelola Data / Import Excel berbasis **Laravel 12** + **Bootstrap 5** + **ApexCharts** + **Leaflet**.

## Struktur Direktori

- `dashboard-kinerja/` — DocumentRoot web publik (`index.php`, `.htaccess`, aset CSS/JS/gambar/vendor offline).
- `dashboard-kinerja-laravel/` — Kode inti Laravel (`app/`, `resources/views/`, `routes/`, `database/`).
- `.github/workflows/deploy-infinityfree.yml` — Workflow otomatis **GitHub Actions → InfinityFree FTP**.

---

## Panduan Deploy Otomatis ke InfinityFree (GitHub Actions)

1. **Atur Versi PHP di InfinityFree**
   - Masuk ke **Control Panel (VistaPanel)** InfinityFree → **Select PHP Version** → pilih **PHP 8.2** atau **8.3** (wajib sesuai `composer.json`).
2. **Buat & Import Database MySQL**
   - Buka menu **MySQL Databases** di InfinityFree, buat database baru, lalu catat **MySQL Hostname**, **Database Name**, **Username**, dan **Password**.
   - Export database lokal `dashboard_kinerja` dari phpMyAdmin XAMPP (`Export → Go`), lalu **Import** ke phpMyAdmin InfinityFree.
3. **Isi GitHub Secrets**
   - Buka repo GitHub → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**, tambahkan:
     - `FTP_SERVER` = `ftpupload.net` *(atau hostname FTP dari panel InfinityFree)*
     - `FTP_USERNAME` = username FTP InfinityFree (`if0_xxxxxxxx`)
     - `FTP_PASSWORD` = password FTP InfinityFree
     - `APP_URL` = URL web Anda (mis. `https://namaweb.infinityfreeapp.com`)
     - `APP_KEY` = key Laravel (format `base64:...`, bisa diambil dari `.env` lokal)
     - `DB_HOST` = MySQL Hostname InfinityFree (`sqlXXX.infinityfree.com`)
     - `DB_DATABASE` = nama database lengkap InfinityFree (`if0_xxxxxxxx_...`)
     - `DB_USERNAME` = username MySQL InfinityFree (`if0_xxxxxxxx`)
     - `DB_PASSWORD` = password MySQL InfinityFree
4. **Jalankan Deploy**
   - Buka tab **Actions** → **Deploy ke InfinityFree (FTP)** → klik **Run workflow** (atau setiap kali Anda `git push` ke branch `main`).
   - GitHub Actions otomatis meng-install `vendor/`, menata struktur `/htdocs/` + `/htdocs/laravel-core/`, menulis `.env` produksi, lalu meng-upload ke InfinityFree.

---

## Panduan Menjalankan Secara Lokal (XAMPP)

1. Salin `dashboard-kinerja` dan `dashboard-kinerja-laravel` secara berdampingan di `htdocs/` (`c:\xampp\htdocs\`).
2. Masuk ke `dashboard-kinerja-laravel`, jalankan:
   ```bash
   composer install
   copy .env.example .env
   php artisan key:generate
   ```
3. Sesuaikan koneksi database MySQL (`DB_DATABASE=dashboard_kinerja`) pada `.env`, lalu impor skema/seed awal dari `dashboard-kinerja/database/schema_and_seed.sql` (atau dump database lengkap).

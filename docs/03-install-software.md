[← Kembali ke README](../README.md) · [← Bagian 2](02-setup-os.md)

# Bagian 3 — Install Software Pendukung

Mulai dari sini, **semua command dijalankan dari terminal** (baik langsung
di VM atau via SSH — sama saja).

### Langkah 12 — Tambahkan user `deploy` ke grup `www-data`

Ini supaya user `deploy` (yang dipakai buat clone/deploy kode) bisa
baca-tulis file yang juga diakses web server (`www-data`).

```bash
sudo usermod -aG www-data deploy
sudo reboot
```

Login lagi setelah restart, baru lanjut.

✅ **Cek:**
```bash
groups deploy
```
Harus muncul **`sudo`** dan **`www-data`** di daftar grup.

### Langkah 13 — Install PHP 8.3 + Composer

```bash
sudo apt install -y php8.3 php8.3-fpm php8.3-cli \
  php8.3-pgsql php8.3-mbstring php8.3-xml php8.3-bcmath \
  php8.3-curl php8.3-zip php8.3-gd php8.3-intl php8.3-common \
  unzip git

php -v
```

✅ **Cek:** output `php -v` menunjukkan `PHP 8.3.x`.

Install Composer (package manager PHP, buat install library Laravel):
```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
composer --version
```

✅ **Cek:** `composer --version` menampilkan versi tanpa error.

### Langkah 14 — Install & Konfigurasi PostgreSQL 16

```bash
sudo apt install -y postgresql postgresql-contrib
sudo systemctl status postgresql
```

✅ **Cek:** status `active (running)`. Tekan `q` buat keluar.

Buat database dan user khusus aplikasi — jalankan **satu-satu**, ganti
`GANTI_DENGAN_PASSWORD_KUAT` dengan password DB yang sudah kamu siapkan,
dan `cytaka` dengan nama database/aplikasi kamu:

```bash
sudo -u postgres psql -c "CREATE DATABASE cytaka;"
sudo -u postgres psql -c "CREATE ROLE cytaka WITH LOGIN PASSWORD 'GANTI_DENGAN_PASSWORD_KUAT';"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE cytaka TO cytaka;"
sudo -u postgres psql -d cytaka -c "GRANT ALL ON SCHEMA public TO cytaka;"
```

⚠️ Baris terakhir **wajib** pakai flag `-d cytaka` (bukan dijalankan lewat
`\c cytaka` di sesi interaktif) — ini mastiin grant-nya nempel ke database
`cytaka` yang benar. PostgreSQL 15 ke atas nggak lagi otomatis kasih
privilege `CREATE` di schema `public`, jadi kalau baris ini kelewat/salah
target database, nanti `php artisan migrate` bakal gagal dengan error
`SQLSTATE[42501]: permission denied for schema public`.

⚠️ **Simpan password ini baik-baik** — dipakai lagi di [Langkah 18](04-deploy-aplikasi.md#langkah-18--konfigurasi-env-produksi).

✅ **Cek** `pg_dump` ada (dipakai fitur backup otomatis nanti):
```bash
which pg_dump
```

### Langkah 15 — Install Node.js 20 LTS

`apt` bawaan Ubuntu cuma punya Node 18, aplikasi Laravel modern (Vite)
biasanya butuh Node ≥20:

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
node -v
```

✅ **Cek:** output `v20.x.x`.

### Langkah 16 — Install Nginx

```bash
sudo apt install -y nginx
```

(Konfigurasinya nanti di [Langkah 22](05-konfigurasi-server.md#langkah-22--konfigurasi-nginx), setelah kode aplikasi ada.)

---

**Selanjutnya:** [Bagian 4 — Deploy Aplikasi →](04-deploy-aplikasi.md)

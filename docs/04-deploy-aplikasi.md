[← Kembali ke README](../README.md) · [← Bagian 3](03-install-software.md)

# Bagian 4 — Deploy Aplikasi

### Langkah 17 — Setup SSH Deploy Key & Clone Repo

Generate SSH key khusus buat akses GitHub (sebagai user `deploy`, pastikan kamu login sebagai `deploy`):

```bash
ssh-keygen -t ed25519 -C "deploy@app-server" -f ~/.ssh/id_ed25519 -N ""
cat ~/.ssh/id_ed25519.pub
```

Command kedua nampilin teks panjang mulai dari `ssh-ed25519 AAAA...`. **Copy
seluruh baris itu.**

Buka browser → GitHub → repo aplikasi kamu → **Settings** → **Deploy keys** →
**Add deploy key** → paste key tadi → **centang "Allow read access"** saja
(tidak perlu write) → **Add key**.

Balik ke terminal:
```bash
sudo mkdir -p /var/www/cytaka
sudo chown deploy:www-data /var/www/cytaka
git clone git@github.com:<org>/<repo-aplikasi>.git /var/www/cytaka
cd /var/www/cytaka
```

Ganti `<org>/<repo-aplikasi>` dengan path repo GitHub aplikasi kamu yang
sebenarnya, dan `cytaka` (nama folder) sesuai nama aplikasi kamu.

⚠️ **Kalau muncul "Are you sure you want to continue connecting (yes/no)?"**
ketik `yes` lalu Enter — itu normal, pertama kali connect ke GitHub.

✅ **Cek:**
```bash
ls
```
Harus muncul file-file project Laravel (`app`, `composer.json`, `artisan`, dst).

### Langkah 18 — Konfigurasi `.env` produksi

```bash
cp .env.example .env
composer install --no-dev --optimize-autoloader
php artisan key:generate
```

⚠️ **`composer install` wajib dijalankan sebelum `php artisan key:generate`**
— `key:generate` butuh file `vendor/autoload.php` yang baru dibuat oleh
`composer install`. Kalau kebalik urutannya bakal muncul error `Failed to
open stream: No such file or directory ... vendor/autoload.php`. Kalau kamu
kena error itu, tinggal jalanin `composer install --no-dev
--optimize-autoloader` lalu ulangi `php artisan key:generate`.

📌 **Mode Testing Lokal (dulu) vs Mode Produksi (domain, nanti)** — kalau
kamu belum mau pakai domain/Cloudflare Tunnel dulu, isi `.env` di bawah
pakai versi **lokal** (IP VM), bukan domain. Nanti pas siap go-live pakai
domain, balik lagi ke langkah ini dan ganti 2 baris yang ditandai ⚠️
di bawah.

Cari tahu dulu IP VM kamu (yang di-set di [Langkah 9](02-setup-os.md#langkah-9--set-ip-static)):
```bash
hostname -I
```

Edit file `.env` pakai text editor terminal (`nano`):
```bash
nano .env
```

Cari baris-baris berikut (pakai panah bawah buat scroll), ubah nilainya
jadi persis seperti ini (nilai lain biarkan default):

```env
APP_NAME=Cytaka
APP_ENV=production
APP_DEBUG=false
APP_URL=http://192.168.10.50:8009

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=cytaka
DB_USERNAME=cytaka
DB_PASSWORD=GANTI_DENGAN_PASSWORD_KUAT

SESSION_DRIVER=database
SESSION_SECURE_COOKIE=false

QUEUE_CONNECTION=database
CACHE_STORE=database

MAIL_MAILER=log
```

Ganti `192.168.10.50` dengan IP VM kamu yang sebenarnya. Port kustom
(`:8009` di contoh ini) berguna kalau di VM/jaringan kamu ada beberapa
service lain yang sudah pakai port umum (mis. `8006` Proxmox) — sesuaikan
dengan port bebas yang kamu pilih (Nginx-nya nanti di-set dengar di port
ini juga, lihat [Langkah 22](05-konfigurasi-server.md#langkah-22--konfigurasi-nginx)).
`DB_PASSWORD` diisi password yang sama dengan [Langkah 14](03-install-software.md#langkah-14--install--konfigurasi-postgresql-16).

⚠️ **2 baris yang perlu diperhatikan, dan kenapa:**
- `APP_URL=http://192.168.10.50:8009` (bukan `https://cytaka.contohsekolah.sch.id`)
  — supaya link-link di aplikasi (asset, redirect, dst) nunjuk ke alamat +
  port yang bener buat mode lokal.
- `SESSION_SECURE_COOKIE=false` (bukan `true`) — kalau ini dibiarkan `true`
  padahal aksesnya masih `http://` biasa (belum ada HTTPS dari Cloudflare
  Tunnel), browser bakal nolak simpan cookie session, akibatnya **login
  gagal terus / balik ke halaman login mulu**.

> **Nanti kalau udah siap pasang domain** (lihat [Langkah 25](05-konfigurasi-server.md#langkah-25--cloudflare-tunnel)):
> balik ke sini, ganti `APP_URL=https://cytaka.contohsekolah.sch.id` dan
> `SESSION_SECURE_COOKIE=true`, lalu jalankan ulang `php artisan
> config:cache`.

Cara save & keluar dari `nano`: tekan `Ctrl+O` (save) → Enter (konfirmasi
nama file) → `Ctrl+X` (keluar).

### Langkah 19 — Build asset frontend

`composer install` udah dijalanin di Langkah 18, jadi di sini tinggal
install dependency Node & build asset (Vite):

```bash
npm ci
npm run build
```

⚠️ Proses `npm run build` bisa makan 1-3 menit dan lumayan berat di RAM.
Kalau macet/gagal dengan pesan terkait memory, ini tandanya VM kekurangan
RAM (balik cek [Langkah 3](01-buat-vm-proxmox.md#langkah-3--create-vm) tab Memory, minimal 4 GB).

✅ **Cek:** tidak ada baris merah bertuliskan `error` di akhir masing-masing command.

### Langkah 20 — Migrate, seed, dan ganti password default

```bash
php artisan migrate --force
php artisan db:seed --force
```

Kalau seeder aplikasi kamu bikin akun default (misal admin/petugas dengan
password bawaan seperti `password`), **WAJIB sebelum lanjut** — ganti
password akun-akun itu. Jalankan server sementara buat verifikasi:

```bash
php artisan serve --host=127.0.0.1 --port=8000
```

Buka browser **di dalam VM** (atau bikin SSH tunnel dari komputer lain kalau
mau akses dari luar VM), buka `http://127.0.0.1:8000`, login pakai akun
default, **ganti passwordnya lewat halaman Profil**.

Setelah selesai ganti password, kembali ke terminal, tekan `Ctrl+C` buat
matikan `artisan serve` (ini cuma buat verifikasi, produksi nanti dilayani
Nginx, bukan `artisan serve`).

### Langkah 21 — Set permission & optimasi

```bash
sudo chown -R deploy:www-data /var/www/cytaka
sudo find /var/www/cytaka/storage -type d -exec chmod 775 {} \;
sudo find /var/www/cytaka/bootstrap/cache -type d -exec chmod 775 {} \;

php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan event:cache
```

---

**Selanjutnya:** [Bagian 5 — Konfigurasi Server →](05-konfigurasi-server.md)

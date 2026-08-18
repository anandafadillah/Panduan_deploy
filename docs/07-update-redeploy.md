[← Kembali ke README](../README.md) · [← Bagian 6](06-verifikasi-akhir.md)

# Bagian 7 — Update / Redeploy di Kemudian Hari

Kalau nanti ada perubahan kode yang perlu di-deploy ulang, siapkan script ini
sekali saja (nggak perlu diulang tiap deploy):

```bash
nano /var/www/cytaka/deploy.sh
```

Isi:
```bash
#!/usr/bin/env bash
set -euo pipefail
cd /var/www/cytaka

git pull origin main
composer install --no-dev --optimize-autoloader
npm ci
npm run build

php artisan migrate --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan event:cache

sudo systemctl restart cytaka-queue
sudo systemctl reload php8.3-fpm
```

```bash
chmod +x /var/www/cytaka/deploy.sh
```

Supaya `sudo systemctl restart/reload` di script nggak minta password tiap
kali, beri izin sudo khusus buat 2 perintah itu saja:
```bash
sudo visudo -f /etc/sudoers.d/cytaka-deploy
```
Isi file itu dengan **persis** satu baris ini:
```
deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart cytaka-queue, /usr/bin/systemctl reload php8.3-fpm
```
Save & keluar (`Ctrl+O`, Enter, `Ctrl+X`).

Setelah ini, tiap ada update kode, tinggal jalankan:
```bash
cd /var/www/cytaka && ./deploy.sh
```

---

**Selanjutnya:** [Bagian 8 — Troubleshooting Umum →](08-troubleshooting.md)

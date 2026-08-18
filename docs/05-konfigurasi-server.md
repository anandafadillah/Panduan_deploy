[← Kembali ke README](../README.md) · [← Bagian 4](04-deploy-aplikasi.md)

# Bagian 5 — Konfigurasi Server

### Langkah 22 — Konfigurasi Nginx

Cek PHP-FPM sudah jalan:
```bash
sudo systemctl status php8.3-fpm
```

Buat file konfigurasi Nginx:
```bash
sudo nano /etc/nginx/sites-available/cytaka
```

📌 **Mode Testing Lokal, port kustom:** karena belum pakai Cloudflare
Tunnel, Nginx harus dengar di semua interface, bukan cuma loopback — supaya
bisa diakses dari komputer lain di LAN pakai IP VM. Panduan ini pakai port
**8009** sebagai contoh (sesuaikan dengan port bebas di lingkungan kamu).
*(Kalau nanti udah pasang domain di Langkah 25, baris `listen` ini perlu
diubah lagi jadi `listen 127.0.0.1:8009;` dan ingress Cloudflare-nya nunjuk
ke `http://127.0.0.1:8009` — sudah diingetin di Langkah 25.)*

Paste isi ini persis (`Ctrl+Shift+V` buat paste di terminal):

```nginx
server {
    listen 8009;
    server_name _;
    root /var/www/cytaka/public;

    index index.php;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }

    client_max_body_size 20M;
}
```

Save (`Ctrl+O`, Enter, `Ctrl+X`).

Aktifkan config:
```bash
sudo ln -s /etc/nginx/sites-available/cytaka /etc/nginx/sites-enabled/cytaka
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

✅ **Cek:** `sudo nginx -t` harus keluar `syntax is ok` dan `test is successful`.
Kalau error di sini, **jangan lanjut**, cek [Bagian 8 — Troubleshooting](08-troubleshooting.md).

Verifikasi:
```bash
curl -I http://127.0.0.1:8009/up
```
✅ **Cek:** harus muncul `HTTP/1.1 200 OK`.

Coba juga akses dari browser komputer lain di LAN, buka
`http://192.168.10.50:8009` (ganti dengan IP VM kamu) — kalau halaman login
aplikasi muncul, mode lokal udah berhasil.

### Langkah 23 — Queue worker sebagai systemd service

```bash
sudo nano /etc/systemd/system/cytaka-queue.service
```

Paste:
```ini
[Unit]
Description=Cytaka queue worker
After=network.target postgresql.service

[Service]
User=www-data
Group=www-data
Restart=always
RestartSec=3
WorkingDirectory=/var/www/cytaka
ExecStart=/usr/bin/php /var/www/cytaka/artisan queue:work --sleep=3 --tries=3 --max-time=3600

[Install]
WantedBy=multi-user.target
```

Save & keluar, lalu:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cytaka-queue
sudo systemctl status cytaka-queue
```

✅ **Cek:** status `active (running)`.

### Langkah 24 — Cron scheduler (backup harian)

```bash
sudo crontab -u www-data -e
```

Kalau ditanya pilih editor, pilih `nano` (biasanya opsi `1`). Tambahkan
baris ini di paling bawah file:

```
* * * * * cd /var/www/cytaka && php artisan schedule:run >> /dev/null 2>&1
```

Save & keluar. Baris ini mengaktifkan Laravel Scheduler — jadwal spesifik
(misal backup database tiap hari jam 01:00, retensi 7 backup terakhir)
diatur di kode aplikasi kamu sendiri (`routes/console.php` atau
`app/Console/Kernel.php`), bukan di cron ini.

### Langkah 25 — Cloudflare Tunnel

Ada 2 opsi. **Opsi A** cocok buat testing cepat tanpa setup domain dulu,
**Opsi B** buat pemakaian tetap jangka panjang dengan domain sendiri.

#### Opsi A — Quick Tunnel (testing cepat, tanpa domain/akun)

**25a.1 Install `cloudflared`** (kalau belum):
```bash
curl -L https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt update
sudo apt install -y cloudflared
```

**25a.2 Jalankan tunnel di background** (biar tetep jalan meski kamu tutup
terminal/logout SSH):
```bash
nohup cloudflared tunnel --url http://localhost:8009 > ~/cloudflared-quick.log 2>&1 &
```

Tunggu ±10 detik, lalu ambil URL publiknya:
```bash
sleep 10 && grep -o 'https://[a-zA-Z0-9.-]*trycloudflare\.com' ~/cloudflared-quick.log
```
✅ **Cek:** keluar 1 baris URL kayak `https://kata-acak-random.trycloudflare.com`.
**Catat URL ini.**

**25a.3 Update `.env` supaya cocok dengan URL HTTPS ini:**
```bash
nano /var/www/cytaka/.env
```
Ubah 2 baris (ganti dengan URL asli dari langkah sebelumnya):
```env
APP_URL=https://kata-acak-random.trycloudflare.com
SESSION_SECURE_COOKIE=true
```
Save, lalu:
```bash
cd /var/www/cytaka
php artisan config:cache
```

✅ **Cek:** buka URL `trycloudflare.com` itu dari HP pakai data seluler
(bukan WiFi kantor/sekolah) — halaman login aplikasi harus muncul.

⚠️ **Ingat:** URL ini berubah tiap proses `cloudflared` di-restart (VM
reboot, proses ke-kill, dst). Kalau itu terjadi, ulangi 25a.2-25a.3 buat
dapetin URL baru + update `.env` lagi. Ini alasan kenapa Opsi B (di bawah)
lebih baik buat pemakaian jangka panjang.

<details>
<summary>Kalau nanti VM reboot dan tunnel-nya mati, cara nyalain lagi</summary>

```bash
nohup cloudflared tunnel --url http://localhost:8009 > ~/cloudflared-quick.log 2>&1 &
sleep 10 && grep -o 'https://[a-zA-Z0-9.-]*trycloudflare\.com' ~/cloudflared-quick.log
```
Lalu update `.env` dan `php artisan config:cache` lagi seperti 25a.3.

</details>

#### Opsi B — Named Tunnel + domain (pemakaian tetap)

Kerjain ini kalau udah siap dipakai rutin, supaya URL-nya stabil
(`https://cytaka.contohsekolah.sch.id`, gak berubah-ubah).

**25b.1 Login & buat tunnel:**
```bash
cloudflared tunnel login
```
Ini nampilin URL — buka di browser (boleh di komputer lain, tinggal
copy-paste URL-nya), login ke akun Cloudflare, pilih domain kamu
(`contohsekolah.sch.id`). Balik ke terminal, harusnya muncul pesan sukses.

```bash
cloudflared tunnel create cytaka
```
✅ **Cek:** catat **Tunnel ID** yang muncul di output (bentuknya UUID panjang).

**25b.2 Konfigurasi ingress:**
```bash
nano ~/.cloudflared/config.yml
```
Isi (ganti `<TUNNEL_ID>` dengan ID dari langkah sebelumnya, dan domain
dengan domain kamu sendiri):
```yaml
tunnel: cytaka
credentials-file: /root/.cloudflared/<TUNNEL_ID>.json

ingress:
  - hostname: cytaka.contohsekolah.sch.id
    service: http://127.0.0.1:8009
  - service: http_status:404
```

**25b.3 Route DNS:**
```bash
cloudflared tunnel route dns cytaka cytaka.contohsekolah.sch.id
```
Ini otomatis bikin CNAME record di Cloudflare, nggak perlu edit DNS manual.

**25b.4 Matikan Quick Tunnel dari Opsi A dulu** (kalau masih jalan), biar
gak dobel proses:
```bash
pkill -f "cloudflared tunnel --url"
```

**25b.5 Jadikan Named Tunnel sebagai service permanen:**

⚠️ **Sebelum install service** — `cloudflared tunnel login`/`create` di
25b.1 tadi jalan sebagai user `deploy`, jadi file config & credential-nya
kesimpen di `/home/deploy/.cloudflared/`. Tapi `sudo cloudflared service
install` jalan sebagai **root**, yang nyarinya di `/root/.cloudflared/` —
beda folder. Copy dulu supaya ketemu (`credentials-file` di `config.yml`
Langkah 25b.2 emang udah sengaja nunjuk ke path ini):

```bash
sudo mkdir -p /root/.cloudflared
sudo cp ~/.cloudflared/*.json /root/.cloudflared/
sudo cp ~/.cloudflared/config.yml /root/.cloudflared/
sudo cp ~/.cloudflared/cert.pem /root/.cloudflared/
```

(`cert.pem` sering kelewat — kalau nanti service-nya gagal start dengan error
`Cannot determine default origin certificate path`, itu tandanya file ini
belum ke-copy.)

Baru jalankan:
```bash
sudo cloudflared service install
sudo systemctl enable --now cloudflared
sudo systemctl status cloudflared
```

⚠️ **Kalau masih gagal dengan error `Tunnel credentials file
'/root/.cloudflared/<TUNNEL_ID>.json' doesn't exist`** — ini karena
`cloudflared service install` diam-diam **nyalin ulang** `config.yml` ke
`/etc/cloudflared/config.yml` (lokasi baru, terpisah dari yang kita siapin
di `/root/.cloudflared/`), dan salinan itu kadang masih bawa placeholder
`<TUNNEL_ID>` yang belum keganti. Cek & edit **file yang beneran dipakai
service** (`/etc/cloudflared/config.yml`, bukan yang di `/root/.cloudflared/`):
```bash
sudo nano /etc/cloudflared/config.yml
```
Pastikan baris `credentials-file` udah pakai UUID asli (cek nama file di
`sudo ls /root/.cloudflared/*.json`), bukan tulisan `<TUNNEL_ID>` mentah.
Save, lalu:
```bash
sudo systemctl restart cloudflared
sudo systemctl status cloudflared
```

✅ **Cek:** status `active (running)`.

**25b.6 Jangan lupa balikin ke mode domain di tempat lain:**
1. [Langkah 18](04-deploy-aplikasi.md#langkah-18--konfigurasi-env-produksi) — `.env`: `APP_URL=https://cytaka.contohsekolah.sch.id`, `SESSION_SECURE_COOKIE=true`, lalu `php artisan config:cache`.
2. Langkah 22 (di atas) — Nginx: ganti `listen 8009;` → `listen 127.0.0.1:8009;` dan `server_name _;` → `server_name cytaka.contohsekolah.sch.id;`, lalu `sudo nginx -t && sudo systemctl reload nginx`.
3. Langkah 26 (di bawah) — UFW: cabut rule port 8009 yang ke `Anywhere` (`sudo ufw delete allow 8009/tcp`), gak perlu lagi karena akses publik lewat tunnel.
4. **[Bagian 9 — MikroTik](09-port-forwarding-mikrotik.md)** — matikan/hapus rule NAT `dst-nat` port 8009 di Winbox (**IP → Firewall → NAT**, klik rule-nya, klik tombol merah **Disable** atau **Remove**). Jangan biarin 2 jalur publik nyala bareng (port forward + tunnel) — selain gak perlu, itu nambah celah keamanan tanpa manfaat tambahan.

### Langkah 26 — Firewall (UFW)

📌 **Mode Testing Lokal (LAN aja):** karena belum ada Cloudflare Tunnel yang
jadi "pintu masuk", port 8009 perlu dibuka juga (tapi cuma dari LAN kamu,
tetap nggak ke publik) supaya komputer lain di LAN bisa akses aplikasinya:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from <SUBNET_LAN> to any port 22 proto tcp
sudo ufw allow from <SUBNET_LAN> to any port 8009 proto tcp
sudo ufw enable
sudo ufw status verbose
```

Ganti `<SUBNET_LAN>` dengan subnet LAN kamu (misal `192.168.10.0/24`). Saat
`ufw enable`, akan ada peringatan bisa memutus koneksi SSH yang aktif —
ketik `y` lalu Enter (aman selama kamu sudah allow port 22 dari subnet
kamu di baris sebelumnya).

✅ **Cek:** `sudo ufw status` nampilin port 22 dan 8009 keduanya `ALLOW`
tapi cuma dari subnet LAN kamu — **bukan** dari `Anywhere`.

⚠️ **Kalau kamu lanjut pakai Port Forwarding MikroTik ([Bagian 9](09-port-forwarding-mikrotik.md))**
supaya bisa diakses dari luar jaringan: rule di atas **wajib ditambah** satu
lagi yang allow port 8009 dari `Anywhere` — soalnya traffic yang masuk dari
internet (setelah di-forward router) datang dengan IP asli si pengakses,
**bukan** IP di subnet LAN kamu, jadi kalau cuma allow dari
`<SUBNET_LAN>`, traffic dari luar tetap keblokir UFW meski udah
di-forward router-nya. Tambahan rule-nya:
```bash
sudo ufw allow 8009/tcp
```
(Port 22/SSH **tetap jangan** dibuka ke `Anywhere` — biarkan cuma dari LAN.)

> **Nanti kalau udah pindah ke mode domain (Opsi B di atas):** hapus rule
> port 8009 yang ke `Anywhere` ini (`sudo ufw delete allow 8009/tcp`) —
> akses publik cukup lewat Cloudflare Tunnel, VM nggak perlu lagi buka port
> web ke siapapun langsung.

---

**Selanjutnya:** [Bagian 6 — Verifikasi Akhir →](06-verifikasi-akhir.md)

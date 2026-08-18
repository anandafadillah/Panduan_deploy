[← Kembali ke README](../README.md) · [← Bagian 9](09-port-forwarding-mikrotik.md)

# Bagian 10 — Deploy Moodle (Debian) ke Subdomain via Cloudflare Tunnel

Server terpisah, VM Debian, Moodle udah jalan lokal di `192.168.10.60:8007`,
mau diakses lewat `https://exam.contohsekolah.sch.id`. Konsepnya sama
persis dengan aplikasi utama di Bagian 1-5, cuma beda server/port/nama
tunnel.

📌 **Catatan Debian vs Ubuntu:** Debian **nggak otomatis** kasih akses `sudo`
ke user biasa, dan versi minimal kadang nggak install `sudo` sama sekali.
Cek dulu dengan `sudo whoami`:
- Keluar `root` → semua command di bawah bisa dipakai apa adanya.
- Error `command not found` / `not in the sudoers file` → login sebagai root
  dulu (`su -`), lalu jalankan semua command **tanpa** `sudo` di depannya.

Langkah di bawah ditulis dalam versi **sebagai root** (tanpa `sudo`).

### Langkah 32 — Install `cloudflared` di Debian

```bash
apt update
curl -L https://pkg.cloudflare.com/cloudflare-main.gpg | tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared $(lsb_release -cs) main" | \
  tee /etc/apt/sources.list.d/cloudflared.list
apt update
apt install -y cloudflared
```

### Langkah 33 — Login & buat tunnel

```bash
cloudflared tunnel login
```
Buka URL yang muncul di browser, login akun Cloudflare yang sama, pilih
domain kamu (`contohsekolah.sch.id`).

```bash
cloudflared tunnel create moodle-exam
```
✅ **Cek:** catat **Tunnel ID** (UUID) yang muncul.

📌 Karena login sebagai root, `~/.cloudflared/` itu **sudah** sama dengan
`/root/.cloudflared/` — jadi **tidak perlu** langkah copy-copy file seperti
di aplikasi utama ([Langkah 25b.5](05-konfigurasi-server.md#25b5-jadikan-named-tunnel-sebagai-service-permanen)).

### Langkah 34 — Tulis config

Pakai `cat` (bukan `nano`) biar pasti gak ada typo — ganti `<UUID>` dengan
Tunnel ID dari langkah sebelumnya:

```bash
cat > /root/.cloudflared/config.yml <<'EOF'
tunnel: moodle-exam
credentials-file: /root/.cloudflared/<UUID>.json
protocol: http2

ingress:
  - hostname: exam.contohsekolah.sch.id
    service: http://127.0.0.1:8007
  - service: http_status:404
EOF
```

`protocol: http2` dipasang dari awal buat jaga-jaga kalau jaringan kamu
bermasalah dengan QUIC/UDP (gejalanya: `control stream encountered a
failure`, lihat [Bagian 8](08-troubleshooting.md#troubleshooting-cloudflare-tunnel)).

### Langkah 35 — Route DNS

```bash
cloudflared tunnel route dns moodle-exam exam.contohsekolah.sch.id
```

⚠️ Kalau muncul error `An A, AAAA, or CNAME record with this host already
exists` (sisa dari percobaan sebelumnya), pakai flag force:
```bash
cloudflared tunnel route dns -f moodle-exam exam.contohsekolah.sch.id
```

### Langkah 36 — Install service & verifikasi unit file

```bash
cloudflared service install
systemctl daemon-reload
systemctl restart cloudflared
sleep 10
systemctl status cloudflared
```

⚠️ **Kalau gagal dengan `Failed to read token file`** — service ke-install
dalam mode token, padahal setup kita config-based. Cek & betulkan:
```bash
cat /etc/systemd/system/cloudflared.service
```
Baris `ExecStart` harus persis:
```
ExecStart=/usr/bin/cloudflared --no-autoupdate --config /etc/cloudflared/config.yml tunnel run
```
Kalau beda, edit manual (`nano /etc/systemd/system/cloudflared.service`),
lalu `systemctl daemon-reload && systemctl restart cloudflared`.

⚠️ **Ingat:** `service install` nyalin config ke `/etc/cloudflared/config.yml`.
Kalau nanti ubah `/root/.cloudflared/config.yml`, **wajib** copy manual:
```bash
cp /root/.cloudflared/config.yml /etc/cloudflared/config.yml
systemctl restart cloudflared
```

✅ **Cek:** status `active (running)` tanpa error `Unauthorized` di
`journalctl -xeu cloudflared.service`.

### Langkah 37 — Betulkan `wwwroot` Moodle (WAJIB)

Tanpa langkah ini, Moodle bakal **redirect paksa** ke alamat IP lokal lama
meski diakses lewat domain.

Cari lokasi `config.php`:
```bash
find / -name "config.php" -path "*moodle*" 2>/dev/null
```

Edit (sesuaikan path hasil `find`):
```bash
nano /var/www/html/moodle/config.php
```

Ubah/tambahkan 2 baris ini, **sebelum** baris
`require_once(__DIR__ . '/lib/setup.php');`:
```php
$CFG->wwwroot = 'https://exam.contohsekolah.sch.id';
$CFG->sslproxy = true;
```

`$CFG->sslproxy` wajib karena Cloudflare Tunnel yang megang HTTPS, sementara
Moodle di server terima request sebagai HTTP biasa dari `cloudflared`. Tanpa
ini, bisa kejadian **infinite redirect loop**.

Bersihkan cache:
```bash
php /var/www/html/moodle/admin/cli/purge_caches.php
```

### Langkah 38 — Verifikasi akhir Moodle

- [ ] `curl -I http://127.0.0.1:8007` di server Debian → respons OK
- [ ] `systemctl status cloudflared` → `active (running)`
- [ ] Buka `https://exam.contohsekolah.sch.id` dari HP pakai **data seluler** → halaman Moodle muncul, **URL tetap di domain** (gak redirect ke IP)
- [ ] Login Moodle berfungsi normal, gak ada redirect loop
- [ ] Kalau sebelumnya ada port forward MikroTik buat port 8007 → matikan rule NAT-nya (jangan 2 jalur publik nyala bareng)

---

[← Kembali ke README](../README.md)

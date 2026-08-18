[← Kembali ke README](../README.md) · [← Bagian 7](07-update-redeploy.md)

# Bagian 8 — Troubleshooting Umum

| Gejala | Kemungkinan Penyebab | Yang Perlu Dicek |
|---|---|---|
| `Permission denied (publickey)` saat `git clone` | Deploy key belum ditambahkan/salah paste di GitHub | Ulangi [Langkah 17](04-deploy-aplikasi.md#langkah-17--setup-ssh-deploy-key--clone-repo), pastikan seluruh baris `ssh-ed25519 AAAA...` ke-copy |
| `nginx -t` gagal | Ada typo di config Nginx | Copy-paste ulang config [Langkah 22](05-konfigurasi-server.md#langkah-22--konfigurasi-nginx), jangan diketik manual |
| Halaman `502 Bad Gateway` | PHP-FPM mati/socket salah | `sudo systemctl status php8.3-fpm`, cek path socket di config Nginx cocok dengan versi PHP |
| `SQLSTATE[08006]` atau koneksi DB gagal | Password/nama DB di `.env` nggak cocok dengan yang dibuat di Langkah 14 | Cek ulang `DB_PASSWORD` dan `DB_DATABASE` di `.env` |
| `SQLSTATE[42501]: permission denied for schema public` saat `migrate` | PostgreSQL 15+ nggak otomatis kasih privilege `CREATE` di schema `public`, atau grant di Langkah 14 kejalanin di database yang salah | `sudo -u postgres psql -d cytaka -c "GRANT ALL ON SCHEMA public TO cytaka;"` lalu ulangi `php artisan migrate --force` |
| `Failed to open stream ... vendor/autoload.php` saat `key:generate` | `composer install` belum dijalankan sebelum `key:generate` | `composer install --no-dev --optimize-autoloader` dulu, baru ulangi `php artisan key:generate` |
| `npm run build` gagal/hang | RAM VM kurang | Matikan VM di Proxmox, naikkan Memory ke minimal 4096 MB, nyalakan lagi |
| SSH dari komputer lain `Connection refused` | UFW belum allow port 22, atau SSH server belum aktif | `sudo systemctl status ssh`, cek `sudo ufw status` |
| `cloudflared tunnel login` browser nggak kebuka otomatis di VM | Wajar di VM tanpa browser default aktif | Copy URL dari terminal, buka manual di browser komputer lain |
| Situs bisa diakses dari LAN tapi nggak dari luar | DNS/tunnel belum jalan | `sudo systemctl status cloudflared`, cek ulang Langkah 25b.3-25b.4 |
| `Cannot determine default configuration path` saat `cloudflared service install` | Config/credential dibikin sebagai user `deploy` (`~/.cloudflared`), tapi service install jalan sebagai root yang nyari di `/root/.cloudflared` | `sudo mkdir -p /root/.cloudflared && sudo cp ~/.cloudflared/*.json ~/.cloudflared/config.yml /root/.cloudflared/`, baru ulangi `sudo cloudflared service install` |
| `Cannot determine default origin certificate path. No file cert.pem` di `journalctl -xeu cloudflared` | File `cert.pem` (dari `cloudflared tunnel login`) ketinggalan, gak ikut ke-copy ke `/root/.cloudflared/` | `sudo cp ~/.cloudflared/cert.pem /root/.cloudflared/` lalu `sudo systemctl restart cloudflared` |
| `qemu-guest-agent`: warning "The unit files have no installation config" | **Bukan error**, normal — service ini aktif lewat udev, bukan `multi-user.target` | Abaikan warning-nya, cek `sudo systemctl status qemu-guest-agent` → harus `active (running)` |
| `qemu-guest-agent`: `Dependency failed` / `inactive (dead)` | Opsi QEMU Guest Agent di Proxmox belum Enabled, atau VM belum di-restart **penuh** dari Proxmox | Proxmox → VM → **Options** → QEMU Guest Agent = Enabled → **Shutdown** VM (bukan Reboot dari dalam OS) → **Start** lagi |
| `deploy is not in the sudoers file` | User `deploy` dibuat manual pakai `adduser`, gak otomatis dapat akses sudo | Login sebagai user admin pertama, jalankan `sudo usermod -aG sudo deploy`, lalu reboot |

### Troubleshooting Jaringan & Akses

| Gejala | Kemungkinan Penyebab | Yang Perlu Dicek |
|---|---|---|
| SSH `Connection timed out` (bukan `refused`) | Paket gak nyampe ke VM sama sekali — biasanya IP kamu ada di subnet yang **belum** di-allow UFW | Cek log block: `sudo tail -30 /var/log/ufw.log` → cari baris `[UFW BLOCK] SRC=<ip-kamu> ... DPT=22`, lalu `sudo ufw allow from <ip-atau-subnet> to any port 22 proto tcp` |
| SSH tadinya bisa, tiba-tiba timeout | Pindah WiFi/VLAN, atau VPN nyala → source IP berubah ke subnet lain | Cek IP PC: `ipconfig` (Windows) — cari adapter yang **Default Gateway**-nya keisi (abaikan adapter WSL/vEthernet). Kalau VPN aktif, source IP-nya IP VPN, bukan IP LAN |
| `ping` ke VM berhasil tapi SSH tetap timeout | Rute jaringan oke, tapi port 22 keblokir UFW dari IP tersebut | Sama seperti di atas — cek `/var/log/ufw.log` buat lihat SRC yang di-block |
| IP `10.x.x.x` / `192.168.x.x` gak bisa diakses dari luar jaringan | **Normal** — itu IP private, secara desain gak bisa dijangkau dari internet | Pakai Cloudflare Tunnel ([Langkah 25](05-konfigurasi-server.md#langkah-25--cloudflare-tunnel)) atau Port Forwarding MikroTik ([Bagian 9](09-port-forwarding-mikrotik.md)). IP private **tidak bisa** "dijadikan publik" |
| Port forwarding MikroTik udah dipasang tapi tetap gak bisa diakses dari luar | UFW di VM masih block traffic dari internet (source IP-nya bukan subnet LAN) | `sudo ufw allow 8009/tcp` (buka ke `Anywhere`, khusus port aplikasi — port 22 **jangan**) |

### Troubleshooting Cloudflare Tunnel

| Gejala | Kemungkinan Penyebab | Yang Perlu Dicek |
|---|---|---|
| `Unauthorized: Tunnel not found` (berulang terus) | UUID di `credentials-file` gak cocok dengan tunnel yang valid, **atau** unit systemd-nya jalan pakai mode token (bukan config) | 1) `cloudflared tunnel list` → cocokkan UUID dengan isi `/etc/cloudflared/config.yml`. 2) `cat /etc/systemd/system/cloudflared.service` → cek `ExecStart` |
| `Failed to read token file: open /etc/cloudflared/token` | Service ke-install dalam mode *token-based*, padahal setup kita *config-based* | `cloudflared service uninstall && cloudflared service install && systemctl daemon-reload && systemctl restart cloudflared`. Kalau masih, edit manual `ExecStart` jadi: `/usr/bin/cloudflared --no-autoupdate --config /etc/cloudflared/config.yml tunnel run` |
| `Tunnel credentials file '/root/.cloudflared/<TUNNEL_ID>.json' doesn't exist` | `service install` nyalin ulang config ke `/etc/cloudflared/config.yml`, dan salinan itu masih bawa placeholder `<TUNNEL_ID>` | Edit **file yang beneran dipakai service**: `sudo nano /etc/cloudflared/config.yml`, ganti ke UUID asli (cek `sudo ls /root/.cloudflared/*.json`) |
| `route dns` gagal: `An A, AAAA, or CNAME record with this host already exists` | DNS record lama nyangkut dari tunnel sebelumnya yang udah dihapus | Pakai flag force: `cloudflared tunnel route dns -f <nama-tunnel> <subdomain>`. Atau hapus manual di Cloudflare Dashboard → DNS → Records |
| `control stream encountered a failure` / retry terus-terusan | Jaringan lokal blokir/batasi QUIC (UDP) | Tambahkan `protocol: http2` di `config.yml`, lalu restart service |
| Browser: **Error 1033 Cloudflare Tunnel error** | DNS udah nunjuk ke tunnel, tapi `cloudflared`-nya lagi gak konek | `systemctl status cloudflared` → kalau `active (running)`, tunggu 15-30 detik buat propagasi. Kalau `failed`, cek `journalctl -xeu cloudflared.service` |
| Ada **2+ file `.json`** di `/root/.cloudflared/` | Sisa dari tunnel lama yang udah dihapus, bikin ambigu | Hapus yang gak dipakai: `rm /root/.cloudflared/<UUID_LAMA>.json`, pastikan `config.yml` nunjuk ke UUID yang aktif |
| Status nyangkut di `activating (auto-restart)` (Result: timeout) | Proses gagal konek berulang, systemd retry terus | Cek log detail: `journalctl -xeu cloudflared.service --no-pager \| tail -40` — cari baris `ERR` yang sebenarnya |

### Troubleshooting Aplikasi (Laravel & Moodle)

| Gejala | Kemungkinan Penyebab | Yang Perlu Dicek |
|---|---|---|
| Login gagal terus / balik ke halaman login mulu | `SESSION_SECURE_COOKIE=true` padahal akses masih `http://` (belum HTTPS) | Set `SESSION_SECURE_COOKIE=false` di `.env` selama mode lokal/HTTP, lalu `php artisan config:cache` |
| Domain diakses tapi malah redirect ke IP lokal (Moodle) | `$CFG->wwwroot` di `config.php` Moodle masih alamat lama | Edit `config.php`: `$CFG->wwwroot = 'https://exam.contohsekolah.sch.id';` + tambah `$CFG->sslproxy = true;` lalu `php admin/cli/purge_caches.php` |
| Moodle: infinite redirect loop lewat tunnel | `$CFG->sslproxy` belum di-set — Moodle terima HTTP dari `cloudflared` tapi publiknya HTTPS | Tambahkan `$CFG->sslproxy = true;` di `config.php` sebelum baris `require_once(__DIR__ . '/lib/setup.php');` |
| Link/asset nunjuk ke alamat yang salah (Laravel) | `APP_URL` di `.env` gak cocok sama alamat yang beneran dipakai user | Sesuaikan `APP_URL`, lalu **wajib** `php artisan config:cache` |

### ⚠️ Kesalahan yang sering kejadian (biar gak keulang)

- **Typo domain** — cek nama domain **persis huruf per huruf** langsung di Cloudflare Dashboard sebelum dipakai di config manapun, jangan andalkan catatan/hasil ketik ulang. Ekstensi domain sekolah Indonesia yang benar itu `.sch.id`, gampang ketuker jadi ejaan lain kalau diketik buru-buru.
- **`composer install` harus sebelum `php artisan key:generate`** — bukan sesudahnya.
- **Grant PostgreSQL harus pakai `-d cytaka`** — jangan andalkan `\c` di sesi interaktif, rawan kelewat.
- **`cloudflared service install` nyalin config ke `/etc/cloudflared/`** — jadi kalau ubah `~/.cloudflared/config.yml` setelah service ke-install, **wajib** copy manual: `cp ~/.cloudflared/config.yml /etc/cloudflared/config.yml`.
- **Restart penuh VM dari Proxmox** (Shutdown → Start) beda dari `reboot` dari dalam OS — beberapa perubahan hardware/agent cuma kepakai lewat restart penuh.

**Kalau nemu error yang nggak ada di tabel ini** — catat pesan error
lengkapnya (bukan screenshot terpotong) dan langkah berapa yang lagi kamu
kerjakan, lalu cari solusinya berdasarkan pesan error tersebut atau
tanyakan ke komunitas/rekan tim kamu.

---

**Selanjutnya:** [Bagian 9 — Port Forwarding MikroTik →](09-port-forwarding-mikrotik.md)

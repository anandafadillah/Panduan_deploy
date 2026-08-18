[← Kembali ke README](../README.md) · [← Bagian 8](08-troubleshooting.md)

# Bagian 9 — Port Forwarding via MikroTik (Opsional, akses dari luar jaringan)

Ini buat bikin `http://<IP_PUBLIK>:8009` bisa diakses dari device manapun
di luar jaringan lokal (HP pakai data seluler, komputer di rumah, dst),
lewat router MikroTik — **tanpa** Cloudflare Tunnel/domain. Sesuaikan port
`8009` dengan port yang kamu pilih di [Langkah 22](05-konfigurasi-server.md#langkah-22--konfigurasi-nginx).
Semua langkah ini dikerjain di **Winbox** (bukan di VM Ubuntu).

⚠️ **Bedanya dari Cloudflare Tunnel:** cara ini expose Nginx kamu langsung
ke internet — nggak ada proteksi DDoS/WAF otomatis kayak Cloudflare. Aman
dipakai asal port 22 (SSH) tetap **tidak** ikut di-forward (sudah diarahkan
di panduan ini dari awal), dan `APP_DEBUG=false` di `.env` tetap terjaga
(sudah di-set dari [Langkah 18](04-deploy-aplikasi.md#langkah-18--konfigurasi-env-produksi)).

### Langkah 27 — Cek Public IP vs CGNAT

1. Buka **Winbox**, connect ke MikroTik.
2. Sidebar kiri → **IP → Cloud** → catat **Public Address**.
3. Sidebar kiri → **IP → Addresses** → cari baris interface WAN (misal
   `ether1`) → catat IP di kolom **Address** (sebelum tanda `/`).

✅ **Cek:** kedua IP itu harus **sama persis**. Kalau beda, itu tanda
CGNAT — port forwarding nggak akan bisa diakses dari luar, dan Bagian 9 ini
gak bisa dilanjut (opsi yang tersisa: minta ISP paket static public IP,
atau balik pakai Cloudflare Tunnel di [Langkah 25](05-konfigurasi-server.md#langkah-25--cloudflare-tunnel)).

### Langkah 28 — Buat rule NAT (dst-nat)

1. Sidebar kiri → **IP → Firewall** → tab **NAT**.
2. Klik **`+`** (Add New).
3. Tab **General**:
   - **Chain**: `dstnat`
   - **Protocol**: `tcp`
   - **Dst. Port**: `8009`
   - **In. Interface**: pilih interface WAN kamu
4. Tab **Action**:
   - **Action**: `dst-nat`
   - **To Addresses**: `192.168.10.50` (IP VM aplikasi kamu)
   - **To Ports**: `8009`
5. Klik **OK**.

### Langkah 29 — Buat rule Filter (accept)

1. Masih di **IP → Firewall**, tab **Filter Rules**.
2. Lihat dulu daftar rule yang udah ada (buat nentuin posisi rule baru).
3. Klik **`+`** (Add New).
4. Tab **General**:
   - **Chain**: `forward`
   - **Protocol**: `tcp`
   - **Dst. Address**: `192.168.10.50`
   - **Dst. Port**: `8009`
5. Tab **Action**: **Action**: `accept`
6. Klik **OK**.
7. **Penting:** drag rule baru ini (atau klik kanan → **Move Up**) sampai
   posisinya **di atas** rule "drop" umum manapun di list — kalau nggak,
   traffic-nya tetap kena drop duluan sebelum sampai ke rule accept ini.

### Langkah 30 — Buka port 8009 di UFW VM buat publik

Balik ke terminal VM (bisa lewat SSH dari LAN atau console Proxmox):

```bash
sudo ufw allow 8009/tcp
sudo ufw status
```

✅ **Cek:** `sudo ufw status` nampilin `8009/tcp ALLOW Anywhere` (bukan cuma
dari subnet LAN). Port 22 tetap harus **cuma** dari subnet LAN, jangan ikut
dibuka ke `Anywhere`.

### Langkah 31 — Test akses dari luar

Dari HP, **matikan WiFi** (pakai data seluler), buka browser:
```
http://<IP_PUBLIK>:8009
```
(IP publik dari Langkah 27, bukan IP LAN VM).

✅ **Cek:** halaman login aplikasi muncul. Kalau gagal, cek urutan ini:
1. `sudo ufw status` di VM — port 8009 harus `ALLOW Anywhere`.
2. Rule Filter MikroTik — posisinya harus di atas rule drop.
3. Rule NAT MikroTik — `In. Interface` harus persis nama interface WAN yang bener.
4. Ulangi cek Langkah 27 — pastikan bukan CGNAT.

---

**Selanjutnya:** [Bagian 10 — Deploy Moodle →](10-deploy-moodle.md)

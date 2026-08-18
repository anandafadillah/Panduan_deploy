[← Kembali ke README](../README.md) · [← Bagian 5](05-konfigurasi-server.md)

# Bagian 6 — Verifikasi Akhir

**Versi Mode Testing Lokal (LAN, sebelum port forwarding)** — cek satu-satu:

- [ ] `curl -I http://127.0.0.1:8009/up` di VM → `200 OK`
- [ ] Buka `http://192.168.10.50:8009` dari browser komputer **lain** di LAN → halaman login aplikasi muncul
- [ ] Login berhasil, **password akun default sudah diganti**
- [ ] `sudo systemctl status cytaka-queue` → `active (running)`
- [ ] Coba fitur yang pakai queue (mis. import Excel) → cek job diproses: `journalctl -u cytaka-queue -f`
- [ ] Jalankan manual sekali command backup aplikasi kamu (mis. `php artisan backup:database`) → file backup muncul di lokasi yang sesuai
- [ ] `sudo ufw status` → cuma port 22 dan 8009 dari LAN yang `ALLOW`, tidak ada `Anywhere`

**Versi Mode Port Forwarding MikroTik ([Bagian 9](09-port-forwarding-mikrotik.md))** — kerjain setelah setup router:

- [ ] `sudo ufw status` → ada tambahan rule `8009/tcp ALLOW Anywhere`
- [ ] Buka `http://<IP_PUBLIK>:8009` dari HP pakai **data seluler** (WiFi dimatikan) → halaman login aplikasi muncul
- [ ] Rule NAT & Filter di MikroTik aktif dan di posisi yang benar (Filter accept di atas rule drop manapun)

**Versi Mode Domain (Cloudflare Tunnel, Opsi B)** — kerjain kalau udah siap go-live pakai domain tetap:

- [ ] Buka `https://cytaka.contohsekolah.sch.id/up` dari browser **luar** LAN (misal dari HP pakai data seluler) → `200 OK`
- [ ] `sudo systemctl status cloudflared` → `active (running)`
- [ ] `sudo ufw status` → rule port 8009 ke `Anywhere` sudah dicabut, cuma port 22 dari LAN yang `ALLOW`

---

**Selanjutnya:** [Bagian 7 — Update / Redeploy →](07-update-redeploy.md)

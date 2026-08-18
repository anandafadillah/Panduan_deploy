[← Kembali ke README](../README.md) · [← Bagian 1](01-buat-vm-proxmox.md)

# Bagian 2 — Setup Awal Sistem Operasi

Buka **Terminal** (`Ctrl+Alt+T` atau cari lewat Activities). Semua langkah
di bagian ini dikerjakan di dalam terminal ini.

### Langkah 6 — Update sistem

```bash
sudo apt update && sudo apt upgrade -y
```

Ini mengecek dan install update keamanan/paket terbaru. Bisa makan waktu
beberapa menit tergantung berapa banyak update yang tertunda. Kalau muncul
dialog biru (konfigurasi service, misal `grub` atau `needrestart`), pilih
opsi default (biasanya `<Ok>` atau `keep the local version currently
installed`) lalu Enter.

✅ **Cek:** command selesai tanpa pesan `E: Unable to...` atau error merah.

### Langkah 7 — Install & aktifkan SSH server

Ubuntu Desktop **tidak** otomatis ada SSH server (beda dari Ubuntu Server).
Ini kita install supaya nanti bisa remote dari komputer lain tanpa harus
duduk di depan VM terus.

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

✅ **Cek:** output `systemctl status` menunjukkan tulisan hijau **`active (running)`**.
Tekan `q` buat keluar dari tampilan status.

### Langkah 8 — Install QEMU Guest Agent

Ini membuat Proxmox bisa "ngobrol" dengan VM (lihat IP, shutdown bersih, dll).

```bash
sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
```

⚠️ **Kalau muncul warning "The unit files have no installation config..."** —
itu **normal, bukan error**, boleh diabaikan. `qemu-guest-agent` memang gak
punya section `[Install]` karena dia aktif otomatis lewat udev (begitu
virtio-serial device kedetect), bukan lewat `multi-user.target` biasa.
Service-nya tetap jalan meski ada warning itu. Pastikan dengan:
```bash
sudo systemctl status qemu-guest-agent
```
Harus `active (running)`.

Balik ke Proxmox web UI → VM `app-server` → **Options** → pastikan baris
**QEMU Guest Agent** statusnya `Enabled` (harusnya sudah dari Langkah 3).
Kalau belum, edit jadi Enabled, lalu di Proxmox klik **Shutdown** VM, tunggu
mati, lalu **Start** lagi sekali (restart penuh, bukan reboot dari dalam OS).

### Langkah 9 — Set IP Static

Server butuh IP yang nggak berubah-ubah supaya Nginx/DNS/firewall konsisten.

1. Klik ikon jaringan di pojok kanan atas GNOME → **Wired Connected** → **Wired Settings**.
2. Klik ikon gerigi ⚙️ di sebelah nama koneksi.
3. Tab **IPv4** → ubah **IPv4 Method** dari `Automatic (DHCP)` ke **Manual**.
4. Isi (contoh nilai, sesuaikan dengan subnet LAN kamu):
   - Address: `192.168.10.50`
   - Netmask: `255.255.255.0` (kalau subnet-nya `/24`)
   - Gateway: IP router kamu (misal `192.168.10.1`)
   - DNS: `192.168.10.1, 8.8.8.8`
5. Klik **Apply**, lalu di panel Wired, matikan-nyalakan toggle koneksinya sekali biar setting kepakai.

✅ **Cek** di terminal:
```bash
ip a
```
Cari baris `inet 192.168.10.50` (sesuai yang kamu isi) di interface `enp...` atau `ens...`.

### Langkah 10 — Coba akses dari komputer lain via SSH (disarankan)

Dari komputer lain di LAN yang sama, buka terminal/PowerShell/PuTTY, coba:

```bash
ssh deploy@192.168.10.50
```

(ganti IP sesuai yang kamu set). Kalau berhasil login, **mulai sekarang kamu
bisa kerjain sisa panduan ini dari SSH**, nggak perlu buka console Proxmox
terus — lebih nyaman karena bisa copy-paste command dengan mudah.

### Langkah 11 — Matikan Suspend/Sleep

Karena ini server yang harus nyala 24/7, matikan fitur auto-suspend Desktop:

1. **Settings** (dari Activities, atau klik menu kanan atas) → **Power**.
2. **Screen Blank**: ubah ke `Never`.
3. **Automatic Suspend**: matikan toggle-nya (baik "On Battery Power" maupun "Plugged In" kalau ada).

Atau lewat terminal (lebih cepat):
```bash
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'
gsettings set org.gnome.desktop.session idle-delay 0
```

---

**Selanjutnya:** [Bagian 3 — Install Software Pendukung →](03-install-software.md)

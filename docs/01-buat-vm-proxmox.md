[← Kembali ke README](../README.md) · [← Bagian 0](00-checklist.md)

# Bagian 1 — Bikin VM di Proxmox

### Langkah 1 — Download ISO Ubuntu Desktop 24.04 LTS

Dari komputer manapun yang ada internet, download ISO resmi dari
`https://ubuntu.com/download/desktop` (pilih versi **24.04 LTS**). File-nya
sekitar 5-6 GB, siapin waktu buat download.

### Langkah 2 — Upload ISO ke Proxmox

1. Buka Proxmox web UI.
2. Di sidebar kiri, klik node server kamu → **local (storage)** → tab **ISO Images**.
3. Klik **Upload**, pilih file ISO Ubuntu tadi, tunggu sampai selesai (bisa lama tergantung koneksi).

✅ **Cek:** file ISO muncul di daftar ISO Images.

### Langkah 3 — Create VM

Klik **Create VM** di pojok kanan atas Proxmox. Isi tiap tab persis begini:

**Tab General**
- VM ID: biarkan default
- Name: `app-server` (bebas, sesuaikan nama aplikasi kamu)

**Tab OS**
- ISO image: pilih ISO Ubuntu yang tadi diupload
- Guest OS Type: `Linux`
- Version: `6.x - 2.6 Kernel`

**Tab System**
- Biarkan default (Machine: `q35`, BIOS: `Default (SeaBIOS)`)
- **Centang "Qemu Agent"** — ini penting, jangan sampai kelewat

**Tab Disks**
- Bus/Device: **VirtIO SCSI**
- Storage: pilih storage yang tersedia
- Disk size: minimal **32 GB**
- Kalau storage-nya SSD, centang **Discard**

**Tab CPU**
- Cores: **2** (minimal, 4 lebih baik kalau resource server cukup)
- Type: ubah dari `x86-64-v2-AES`/default ke **`host`**

**Tab Memory**
- Memory: minimal **4096 MB** (4 GB). Jangan kurang dari ini — nanti proses
  build aplikasi (`npm run build`) bisa gagal/lemot kalau RAM kekecilan.

**Tab Network**
- Bridge: **vmbr0**
- Model: **VirtIO (paravirtualized)**

Klik **Next** sampai tab **Confirm**, lalu klik **Finish**. **Jangan start VM dulu.**

✅ **Cek:** VM `app-server` muncul di sidebar kiri Proxmox, status Stopped.

### Langkah 4 — Install Ubuntu Desktop

1. Klik VM `app-server` di sidebar → klik **Start** (pojok kanan atas) → klik **Console**.
2. Ikuti installer Ubuntu:
   - Pilih bahasa (English biar gampang cari solusi error di internet nanti) → **Continue**
   - Keyboard layout: default (English US) → **Continue**
   - Wi-Fi: skip, karena kita pakai kabel/bridge, klik **Continue** tanpa pilih Wi-Fi
   - Jenis instalasi: pilih **Interactive installation** (bukan minimal server-only)
   - Apps: pilih **Default selection**
   - Updates & other software: centang **Install third-party software** boleh dicentang → **Continue**
   - Installation type: pilih **Erase disk and install Ubuntu** (aman karena ini disk virtual baru, kosong) → **Install Now** → **Continue** di dialog konfirmasi
   - Where are you: pilih kota/zona waktu kamu
   - **Buat akun user** — ini penting, isi persis:
     - Your name: bebas
     - Your computer's name: `app-server`
     - **Pick a username: `deploy`** ← direkomendasikan pakai persis ini, dipakai di semua langkah berikutnya
     - Password: password kuat yang sudah kamu siapkan di [Bagian 0](00-checklist.md)
     - Pilih **Require my password to log in**
3. Tunggu proses instalasi selesai (~10-20 menit). Saat diminta **Restart Now**, klik itu.
4. Saat muncul tulisan "Please remove the installation medium", di Proxmox: klik VM → **Hardware** → klik CD/DVD Drive → **Edit** → pilih **Do not use any media** → OK. Lalu tekan Enter di console buat lanjut boot.

✅ **Cek:** VM boot masuk ke halaman login Ubuntu Desktop (GNOME), bisa login pakai user `deploy`.

### Langkah 5 — Login pertama kali

Login dengan user yang kamu buat dan password yang kamu buat. Kalau muncul
popup "Software Updater" atau semacamnya, boleh diabaikan/tutup dulu.

---

### ⚠️ Kalau akun pertama kamu bukan `deploy`

Kadang di lapangan, akun pertama yang dibikin lewat installer bukan
`deploy` (misal pakai nama kamu sendiri), lalu `deploy` dibikin belakangan
sebagai user terpisah pakai `adduser`. **Nggak masalah, nggak perlu install
ulang** — tapi ada 1 langkah tambahan supaya sisa panduan ini (yang ditulis
dengan asumsi kerja sebagai user `deploy`) tetap jalan mulus.

**Kenapa perlu langkah tambahan:** semua command `sudo` dari Bagian 2 dan
seterusnya diasumsikan dijalankan sambil login sebagai `deploy`. User yang
dibuat manual pakai `adduser` (bukan lewat installer) **tidak otomatis
dapat akses sudo** — beda dengan akun pertama yang dibuat installer, yang
otomatis jadi admin. Kalau ini nggak dibenerin dulu, nanti pas Langkah 6
(`sudo apt update`) bakal muncul error `deploy is not in the sudoers file`.

**5a — Kasih akses sudo ke user `deploy`**

Login sebagai akun pertama (yang otomatis admin), buka Terminal:

```bash
sudo usermod -aG sudo deploy
```

✅ **Cek:**
```bash
groups deploy
```
Harus muncul **`sudo`** di antara daftar grup. Kalau nanti aplikasi kamu
juga butuh grup `www-data` (dijelaskan di [Langkah 12](03-install-software.md#langkah-12--tambahkan-user-deploy-ke-grup-www-data)),
tambahkan sekalian:
```bash
sudo usermod -aG www-data deploy
```

**5b — Pindah kerja ke user `deploy`**

```bash
sudo reboot
```

Setelah VM nyala lagi, di halaman login pilih user **`deploy`**, login
pakai passwordnya. **Mulai dari sini sampai akhir panduan, selalu kerja
login sebagai `deploy`** — supaya kepemilikan file, SSH key, dan config
semuanya konsisten sesuai yang ditulis di tiap langkah.

> Akun pertama tadi tetap ada dan tetap punya akses sudo — boleh dipakai
> sesekali buat keperluan GUI lain, tapi untuk **proses deploy aplikasi,
> selalu pakai `deploy`**.

---

**Selanjutnya:** [Bagian 2 — Setup Awal Sistem Operasi →](02-setup-os.md)

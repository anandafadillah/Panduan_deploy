# Panduan Deploy Aplikasi Laravel di Proxmox

Panduan lengkap, langkah-demi-langkah, untuk deploy aplikasi Laravel (contoh
kasus di sini: **Cytaka**, aplikasi manajemen perpustakaan/inventaris) di
atas VM Proxmox berbasis **Ubuntu Desktop 24.04**, sampai bisa diakses lewat
domain publik pakai **Cloudflare Tunnel** — plus bonus panduan deploy
**Moodle** ke subdomain terpisah dan akses via **port forwarding MikroTik**.

Ditulis dari nol, bukan cuma daftar command. Tiap langkah punya penjelasan
singkat "ini buat apa" dan tanda ✅ yang harus kamu cek supaya yakin langkah
itu berhasil sebelum lanjut ke langkah berikutnya.

> **Cara pakai panduan ini:** jalankan dari atas ke bawah, jangan diloncat.
> Kalau nemu error di tengah jalan, **stop**, copy pesan error lengkapnya
> (jangan screenshot terpotong), baru cari solusinya di
> [Bagian 8 — Troubleshooting](docs/08-troubleshooting.md). Jangan lanjut ke
> langkah berikutnya kalau langkah sekarang belum sukses.

---

## Daftar Isi

| # | Bagian | Isi Singkat |
|---|---|---|
| 0 | [Checklist Sebelum Mulai](docs/00-checklist.md) | Yang wajib disiapkan sebelum mulai |
| 1 | [Bikin VM di Proxmox](docs/01-buat-vm-proxmox.md) | Download ISO, create VM, install Ubuntu Desktop |
| 2 | [Setup Awal Sistem Operasi](docs/02-setup-os.md) | Update sistem, SSH, QEMU Agent, IP static, matikan sleep |
| 3 | [Install Software Pendukung](docs/03-install-software.md) | PHP 8.3, Composer, PostgreSQL 16, Node.js 20, Nginx |
| 4 | [Deploy Aplikasi](docs/04-deploy-aplikasi.md) | Clone repo, `.env`, build asset, migrate, permission |
| 5 | [Konfigurasi Server](docs/05-konfigurasi-server.md) | Nginx, queue worker, cron, Cloudflare Tunnel, UFW |
| 6 | [Verifikasi Akhir](docs/06-verifikasi-akhir.md) | Checklist tes lokal, port forwarding, dan mode domain |
| 7 | [Update / Redeploy](docs/07-update-redeploy.md) | Script `deploy.sh` buat update kode di kemudian hari |
| 8 | [Troubleshooting Umum](docs/08-troubleshooting.md) | Tabel gejala → penyebab → solusi (semua kategori) |
| 9 | [Port Forwarding MikroTik](docs/09-port-forwarding-mikrotik.md) | Opsional: akses dari luar tanpa Cloudflare |
| 10 | [Deploy Moodle](docs/10-deploy-moodle.md) | Server terpisah, subdomain lewat Cloudflare Tunnel |

---

## Arsitektur Akhir

```mermaid
flowchart LR
    subgraph internet["Internet"]
        HP["📱 Pengguna\n(luar jaringan sekolah)"]
    end

    subgraph cf["Cloudflare"]
        Tunnel["Cloudflare Tunnel"]
    end

    subgraph proxmox["Proxmox Host"]
        subgraph vmApp["VM Aplikasi (Ubuntu 24.04)"]
            Nginx["Nginx :8009"]
            PHPFPM["PHP-FPM 8.3"]
            PG["PostgreSQL 16"]
            Queue["systemd: queue worker"]
            Nginx --> PHPFPM --> PG
        end
        subgraph vmMoodle["VM Moodle (Debian)"]
            NginxM["Web server :8007"]
        end
    end

    LAN["💻 Perangkat di LAN sekolah"]

    HP -->|HTTPS| Tunnel -->|cloudflared| Nginx
    Tunnel -->|cloudflared| NginxM
    LAN -->|HTTP langsung ke IP:port| Nginx
    LAN --> NginxM
```

- **Mode Lokal (LAN)** — aplikasi diakses langsung lewat `http://<IP_VM>:8009` dari perangkat di jaringan sekolah. Tidak butuh domain/Cloudflare.
- **Mode Domain (Cloudflare Tunnel)** — aplikasi diakses publik lewat `https://<subdomain>.<domain>`, tanpa perlu buka port ke internet sama sekali. **Direkomendasikan** untuk pemakaian jangka panjang.
- **Mode Port Forwarding (MikroTik)** — opsional, expose langsung port VM ke internet lewat router. Lebih berisiko (tanpa proteksi WAF/DDoS Cloudflare), dijelaskan di [Bagian 9](docs/09-port-forwarding-mikrotik.md).

---

## Variabel yang Dipakai di Panduan Ini

Panduan ini pakai **nilai contoh** supaya konsisten dan gampang diikuti.
Ganti semua nilai contoh di bawah dengan nilai asli lingkungan kamu sendiri
di setiap command yang kamu jalankan.

| Variabel | Nilai contoh di panduan | Keterangan |
|---|---|---|
| Domain sekolah | `contohsekolah.sch.id` | Domain yang sudah **Active** di Cloudflare |
| Subdomain aplikasi utama | `cytaka.contohsekolah.sch.id` | Untuk aplikasi Laravel (contoh: Cytaka) |
| Subdomain Moodle | `exam.contohsekolah.sch.id` | Untuk Moodle ([Bagian 10](docs/10-deploy-moodle.md)) |
| IP static VM aplikasi | `192.168.10.50` | Di-set di [Langkah 9](docs/02-setup-os.md#langkah-9--set-ip-static) |
| IP static VM Moodle | `192.168.10.60` | Server terpisah, lihat [Bagian 10](docs/10-deploy-moodle.md) |
| Subnet LAN sekolah | `192.168.10.0/24` | Dipakai buat aturan firewall UFW |
| IP publik sekolah | `<IP_PUBLIK_SEKOLAH>` | Cek di MikroTik → **IP → Cloud**, lihat [Bagian 9](docs/09-port-forwarding-mikrotik.md) |
| Port aplikasi custom | `8009` | Bebas asal belum kepakai service lain di VM/jaringan kamu |
| Repo GitHub aplikasi | `<org>/<repo-aplikasi>` | Ganti dengan path repo asli |
| User Linux untuk deploy | `deploy` | Direkomendasikan, bisa disesuaikan |
| Nama database/role PostgreSQL | `cytaka` | Sesuaikan dengan nama aplikasi kamu |

> 💡 Kalau kamu deploy lebih dari satu aplikasi di jaringan yang sama
> (seperti contoh di sini: Cytaka + Moodle), pastikan tiap aplikasi pakai
> **port custom yang berbeda** biar nggak bentrok — panduan ini pakai
> `8009` untuk Cytaka dan `8007` untuk Moodle sebagai contoh.

---

## Prasyarat Singkat

- [ ] Proxmox sudah jalan, ada akses ke web UI-nya.
- [ ] Tahu subnet LAN sekolah/kantor kamu.
- [ ] Domain **Active** di dashboard Cloudflare (kalau mau pakai mode domain).
- [ ] Akses admin ke repo GitHub aplikasi (buat nambahin Deploy Key).
- [ ] Password kuat untuk akun Linux `deploy` dan database PostgreSQL (beda password).

Detail lengkap ada di [Bagian 0 — Checklist](docs/00-checklist.md).

---

## Istilah Dasar

| Istilah | Artinya |
|---|---|
| **Terminal** | Aplikasi buat ngetik perintah teks. Buka lewat `Activities` → ketik `Terminal` → Enter, atau `Ctrl+Alt+T`. |
| **`sudo`** | "Jalankan sebagai admin/root". Password nggak muncul di layar pas diketik — itu normal. |
| **`apt`** | Package manager Ubuntu/Debian, mirip Play Store tapi via terminal. |
| **`systemctl`** | Perintah buat start/stop/cek status *service* (program yang jalan di background). |
| **root** | User dengan akses penuh ke sistem. Sebisa mungkin pakai `sudo` dari user biasa, jangan login sebagai root langsung. |
| **Prompt `$`** | Tanda terminal siap nerima perintah, misal `deploy@app-server:~$`. |

Setiap blok command di panduan ini tinggal di-**copy semua isinya**, paste
ke terminal (klik kanan → Paste, atau `Ctrl+Shift+V`), lalu Enter.

---

## Lisensi

Panduan ini bebas dipakai, dimodifikasi, dan dibagikan ulang untuk keperluan
apa pun — internal sekolah, organisasi, atau pribadi.

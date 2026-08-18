[← Kembali ke README](../README.md)

# Bagian 0 — Checklist Sebelum Mulai

Centang semua ini dulu sebelum mulai Bagian 1. Kalau ada yang belum siap,
beresin dulu — beberapa langkah nanti bakal nyangkut kalau ini kelewat.

- [ ] Proxmox sudah jalan, kamu punya akses ke web UI-nya (`https://<ip-proxmox>:8006`).
- [ ] Tahu subnet LAN sekolah/kantor kamu (misal `192.168.10.0/24`) — tanya admin jaringan kalau belum tahu.
- [ ] Domain kamu **Active** di dashboard Cloudflare, dan kamu punya login ke akun Cloudflare-nya (kalau nanti mau pakai mode domain, [Bagian 5](05-konfigurasi-server.md)).
- [ ] Repo aplikasi ada di GitHub, kamu punya akses admin (buat nambahin Deploy Key).
- [ ] Sudah siapin 2 password kuat di kepala/catatan aman: satu buat akun Ubuntu `deploy`, satu buat database PostgreSQL. **Jangan pakai password yang sama.**

---

**Selanjutnya:** [Bagian 1 — Bikin VM di Proxmox →](01-buat-vm-proxmox.md)

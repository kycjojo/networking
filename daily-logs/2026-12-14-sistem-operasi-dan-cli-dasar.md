# Catatan Harian: Sistem Operasi & CLI Dasar untuk Jaringan

- **Tanggal:** 2026-12-14
- **Fase:** Fase 0 - Fondasi IT & Dasar Komputer
- **Referensi Silabus:** `0.2 Sistem Operasi & CLI Dasar` di [SILABUS-MASTER.md](../SILABUS-MASTER.md)
- **File Materi:** [02-sistem-operasi-dan-cli-dasar.md](../00-fondasi-it/02-sistem-operasi-dan-cli-dasar.md)

---

## 1. Inti Materi
- Mempelajari perintah dasar diagnostik jaringan di Windows (`ipconfig`, `ping`, `tracert`, `nslookup`, `arp -a`, `netstat`, `route print`).
- Mempelajari perintah dasar Linux CLI (`pwd`, `ls`, `cd`, `cat`, `grep`, `nano`, `sudo`, `chmod`) dan perintah jaringan modern di Linux (`ip a`, `ip route`, `ip neigh`, `ss`, `ping`, `traceroute`, `dig`, `curl`).
- Memahami perbedaan **Telnet** (TCP 23, plaintext, tidak aman) vs **SSH** (TCP 22, terenkripsi, standar produksi).

## 2. Hasil Praktik / Eksperimen Mandiri
*(Isi hasil praktik dari latihan di PC-mu di sini)*
- **IPv4 Address PC:** ...
- **Subnet Mask:** ...
- **Default Gateway:** ...
- **DNS Server:** ...
- **MAC Address:** ...
- **Ping ke Gateway (ms & TTL):** ...
- **Ping ke 8.8.8.8 (ms & TTL):** ...
- **Jumlah Hop `tracert -d 8.8.8.8`:** ...

## 3. Catatan / Kendala & Pertanyaan
- [x] Memahami fungsi `ss -tulpn` dan penggunaannya saat troubleshooting (`Connection Refused`, salah bind `127.0.0.1` vs `0.0.0.0`, port conflict `Address already in use`, verifikasi port custom, dan membedakan masalah service vs firewall/routing).
- **Status:** Selesai (`0.2 Sistem Operasi & CLI Dasar` dicentang di `SILABUS-MASTER.md`).

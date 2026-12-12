# Dokumentasi Belajar Cisco Networking (0 → Expert)

Workspace ini adalah pusat dokumentasi pribadi untuk belajar **Cisco Networking** mulai dari nol hingga level **Expert (CCIE / CCDE)**. Tidak ada jadwal kaku — fokus pada pemahaman tuntas setiap topik dan dokumentasi yang rapi.

---

## Struktur Folder

| Folder / File | Fungsi |
| :--- | :--- |
| [SILABUS-MASTER.md](./SILABUS-MASTER.md) | Daftar lengkap semua topik dari 0 sampai Expert dengan checklist progres (`[ ]` → `[x]`) |
| `daily-logs/` | Catatan harian setiap kali selesai belajar (format: `YYYY-MM-DD-nama-topik.md`) |
| `templates/` | Template siap pakai untuk catatan harian dan laporan lab |
| `cheatsheets/` | Rangkuman cepat buatan sendiri (subnetting, perintah CLI, OSPF LSA, BGP attributes, dll) |
| `00-fondasi-it/` | Materi & catatan Fase 0 (Bilangan biner/hex, OS, CLI dasar, virtualisasi) |
| `01-dasar-networking/` | Materi & catatan Fase 1 (OSI/TCP-IP, Ethernet, IPv4/IPv6, Subnetting, TCP/UDP) |
| `02-ccna-associate/` | Materi, lab Packet Tracer (`.pkt`), & catatan Fase 2 (CCNA 200-301) |
| `03-lab-engineering-linux/` | Setup EVE-NG/CML/GNS3, Linux Networking, Wireshark (`.pcap`), NetBox, Git |
| `04-ccnp-enterprise-core/` | Materi & lab Fase 4 (CCNP ENCOR: Architecture, Virtualization, OSPF, EIGRP, BGP, Multicast, QoS, SD-Access, SD-WAN) |
| `05-ccnp-advanced-routing-enarsi/` | Materi & lab Fase 5 (CCNP ENARSI: Advanced Routing, Redistribution, BGP Lanjutan, DMVPN, MPLS L3VPN, Troubleshooting) |
| `06-network-automation-cloud/` | Script Python, Ansible Playbook, API (NETCONF/RESTCONF/gNMI), Terraform, Cloud Networking |
| `07-ccie-expert/` | Deep dive RFC, Lab 8 jam, SD-WAN/SD-Access lanjutan, optimasi & troubleshooting ekstrem |
| `08-ccde-architect-multivendor/` | Desain arsitektur jaringan (HLD/LLD), CCDE case studies, perbandingan multi-vendor |

---

## Cara Menggunakan Workspace Ini Setiap Hari

1. **Pilih topik** dari [SILABUS-MASTER.md](./SILABUS-MASTER.md) secara berurutan.
2. **Buat catatan** di folder fase yang sesuai (misal `00-fondasi-it/01-sistem-bilangan.md`) atau catat log harian di `daily-logs/YYYY-MM-DD-topik.md` dengan menyalin template dari `templates/catatan-harian.md`.
3. **Simpan file praktik** (file `.pkt` Packet Tracer, `.pcap` Wireshark, config `.txt`, script `.py`, screenshot topologi) di folder fase yang sama atau subfolder `labs/` di dalamnya.
4. **Centang checklist** di [SILABUS-MASTER.md](./SILABUS-MASTER.md) (`- [x]`) hanya jika kamu sudah benar-benar paham teori **dan** bisa mempraktikkannya tanpa menyontek.
5. **Ringkas ke `cheatsheets/`** untuk materi yang sering dipakai ulang (misal tabel subnetting, port numbers, perintah `show` penting).

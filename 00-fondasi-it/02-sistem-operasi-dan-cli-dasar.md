# 0.2 Sistem Operasi & CLI Dasar untuk Network Engineer

> **Tujuan:** Menguasai perintah baris (*Command Line Interface / CLI*) di Windows dan Linux yang dipakai sehari-hari oleh Network Engineer untuk cek konfigurasi, mengetes konektivitas, menganalisis masalah jaringan, serta melakukan *remote access* ke perangkat jaringan (Cisco Router/Switch & Server).

---

## 1. Perintah Jaringan Dasar di Windows (CMD / PowerShell)

Sebagai pemula di Windows, buka **Windows Terminal** (PowerShell atau Command Prompt). Berikut 7 perintah wajib dan cara membacanya:

### a. `ipconfig` dan `ipconfig /all`
Melihat konfigurasi IP pada komputer.
- `ipconfig` → ringkas (IPv4, Subnet Mask, Default Gateway).
- `ipconfig /all` → lengkap (termasuk **Physical Address / MAC Address**, **DHCP Enabled**, **DNS Servers**, dan waktu *lease* DHCP).
- Perintah tambahan berguna:
  - `ipconfig /release` → melepas IP dari DHCP server.
  - `ipconfig /renew` → meminta IP baru dari DHCP server.
  - `ipconfig /flushdns` → menghapus cache DNS lokal (sering dipakai saat domain tidak bisa diakses padahal internet jalan).

### b. `ping`
Menguji apakah perangkat tujuan dapat dijangkau (menggunakan protokol **ICMP**).
```powershell
ping 8.8.8.8
ping google.com
ping -t 8.8.8.8      # Ping terus-menerus (tekan Ctrl+C untuk berhenti)
ping -n 10 8.8.8.8   # Kirim 10 paket ping
```
**Yang perlu diperhatikan di output `ping`:**
- `time=...ms` → **Latency** (semakin kecil semakin cepat).
- `TTL=...` → **Time To Live** (batas hop router; bisa juga memberi petunjuk OS tujuan: biasanya Windows mulai dari 128, Linux dari 64, Cisco IOS dari 255).
- `Request timed out` → tidak ada balasan (bisa karena firewall memblokir ICMP, tujuan mati, atau rute terputus).
- `Destination host unreachable` → tidak ada rute ke tujuan atau perangkat di LAN tidak merespons ARP.

### c. `tracert` (Trace Route)
Melacak jalur (*hop* demi *hop* router) yang dilewati paket dari komputermu sampai ke tujuan.
```powershell
tracert 8.8.8.8
tracert -d 8.8.8.8   # Lebih cepat karena tidak melakukan DNS reverse lookup
```
Sangat berguna untuk mencari **di titik router mana** koneksi mulai putus atau melambat.

### d. `nslookup`
Mengecek resolusi **DNS** (menerjemahkan nama domain menjadi IP address, atau sebaliknya).
```powershell
nslookup google.com
nslookup google.com 1.1.1.1   # Cek menggunakan DNS server tertentu (Cloudflare)
```
Jika `ping 8.8.8.8` berhasil tetapi `ping google.com` gagal, hampir pasti masalahnya ada di **DNS** — gunakan `nslookup` untuk memastikannya.

### e. `arp -a`
Menampilkan **ARP Table** (daftar pemetaan **IP Address → MAC Address** perangkat lain yang berada satu jaringan lokal / LAN dengan komputermu).
```powershell
arp -a
```
- `dynamic` → dipelajari otomatis lewat ARP.
- `static` → dimasukkan manual atau alamat multicast/broadcast.

### f. `netstat`
Melihat koneksi jaringan yang sedang aktif dan port apa saja yang terbuka (*listening*) di komputer.
```powershell
netstat -ano
```
- `-a` → tampilkan semua koneksi dan port yang *listening*.
- `-n` → tampilkan IP & port dalam bentuk angka (tidak diubah jadi nama host/service).
- `-o` → tampilkan **PID** (Process ID) aplikasi yang memakai port tersebut.

### g. `route print`
Menampilkan **Routing Table** lokal di Windows — aturan ke mana komputer mengirim paket (termasuk *Default Route* `0.0.0.0` yang mengarah ke *Default Gateway* / router).

---

## 2. Dasar Linux CLI (Wajib untuk Network Engineer)

Di dunia kerja, hampir semua server lab (EVE-NG, GNS3, NetBox, Zabbix, Ansible) berjalan di **Linux**.

### Navigasi & Manajemen File
| Perintah | Fungsi | Contoh |
| :--- | :--- | :--- |
| `pwd` | Menampilkan direktori aktif (*Print Working Directory*) | `pwd` |
| `ls` | Menampilkan isi folder (`-l` detail, `-a` termasuk file tersembunyi) | `ls -la` |
| `cd` | Pindah direktori (`cd ..` naik 1 tingkat, `cd ~` ke home) | `cd /etc/network` |
| `cat` | Menampilkan seluruh isi file teks | `cat /etc/hosts` |
| `grep` | Mencari teks/pola tertentu dalam file atau output | `ip a \| grep inet` |
| `nano` / `vim` | Editor teks di terminal (`nano` paling mudah untuk pemula) | `nano config.txt` |
| `sudo` | Menjalankan perintah dengan hak akses administrator (`root`) | `sudo apt update` |

### File Permissions di Linux (Ringkas)
Saat menjalankan `ls -l`, kamu akan melihat kode seperti `-rwxr-xr--`:
- Karakter 1: `-` (file) atau `d` (directory).
- 3 kelompok berikutnya: **User (Owner)** | **Group** | **Others**.
- `r` = Read (4), `w` = Write (2), `x` = Execute (1).
- Contoh mengubah izin file script agar bisa dijalankan:
  ```bash
  chmod +x script.sh
  chmod 755 script.sh   # Owner: rwx (7), Group: r-x (5), Others: r-x (5)
  ```

---

## 3. Perintah Jaringan Dasar di Linux (vs Windows)

| Fungsi | Windows | Linux (Modern) | Keterangan |
| :--- | :--- | :--- | :--- |
| Cek IP & MAC Address | `ipconfig /all` | `ip a` (atau `ip addr`) | Menggantikan `ifconfig` lama |
| Cek Routing Table | `route print` | `ip route` (atau `ip r`) | Melihat gateway & rute |
| Cek ARP Table | `arp -a` | `ip neigh` | Melihat tetangga Layer 2 |
| Cek Port & Koneksi Aktif | `netstat -ano` | `ss -tulnp` | Menggantikan `netstat` lama |
| Tes Koneksi (ICMP) | `ping 8.8.8.8` | `ping -c 4 8.8.8.8` | Di Linux ping jalan terus jika tanpa `-c` |
| Lacak Rute Paket | `tracert 8.8.8.8` | `traceroute 8.8.8.8` | Melacak hop router |
| Cek DNS | `nslookup google.com` | `dig google.com` | Output lebih detail dari `nslookup` |
| Tes HTTP/API | `Invoke-WebRequest` / `curl.exe` | `curl -I https://google.com` | Penting untuk cek web & REST API |

> **Catatan `ss -tulnp`:** `-t` (TCP), `-u` (UDP), `-l` (Listening), `-n` (Numeric), `-p` (Process).

---

## 4. Pengenalan Remote Access: Telnet vs SSH

Perangkat jaringan Cisco (Router/Switch) biasanya ada di ruang server atau di gedung lain, sehingga dikelola dari jarak jauh (*remote access*).

| Aspek | Telnet | SSH (Secure Shell) |
| :--- | :--- | :--- |
| **Port Default** | TCP **23** | TCP **22** |
| **Keamanan Data** | **Plaintext** (tidak terenkripsi — password bisa disadap dengan Wireshark!) | **Terenkripsi** (aman dari penyadapan) |
| **Penggunaan Saat Ini** | **Dilarang di produksi** (hanya untuk tes port / lab lama) | **Standar wajib** untuk semua perangkat Cisco & Linux |

### Cara Menggunakan SSH dari Windows Terminal / Linux
```bash
ssh username@192.168.1.1
ssh -p 2222 admin@10.0.0.1   # Jika SSH menggunakan port custom
```
Selain terminal bawaan (OpenSSH), Network Engineer juga sering memakai aplikasi client seperti **PuTTY**, **MobaXterm**, atau **SecureCRT** (terutama karena mendukung koneksi kabel **Console / Serial COM** ke perangkat Cisco fisik).

---

## 5. Latihan Praktik Mandiri (Kerjakan di PC-mu Sekarang)

Buka **PowerShell / Command Prompt** di Windows, lalu jalankan perintah berikut satu per satu dan catat temuannya di `daily-logs/`:

1. Jalankan `ipconfig /all`:
   - Berapa **IPv4 Address**, **Subnet Mask**, **Default Gateway**, **DNS Server**, dan **MAC Address** PC-mu?
2. Jalankan `ping` ke **Default Gateway** milikmu, lalu `ping 8.8.8.8`, lalu `ping google.com`:
   - Bandingkan nilai `time (ms)` dan `TTL` dari ketiganya!
3. Jalankan `tracert -d 8.8.8.8`:
   - Berapa jumlah hop sampai ke `8.8.8.8`? Hop nomor 1 pasti adalah IP Default Gateway-mu — cek apakah cocok!
4. Jalankan `arp -a`:
   - Temukan MAC Address milik Default Gateway-mu di tabel ARP.
5. Jalankan `nslookup github.com` dan `route print` (lihat bagian `IPv4 Route Table` baris `0.0.0.0`).
6. *(Opsional jika punya WSL/Linux VM)* Coba jalankan `ip a`, `ip route`, `ss -tulnp`, dan `curl -I https://github.com`.

## Decision Log Minggu 4

**Permasalahan / Kebutuhan Konfigurasi:**
Minggu ini saya mengonfigurasi jaringan Linux dan firewall dasar pada VM `sysadmin-lab` dengan dua adaptor jaringan (NAT `enp0s3` dan Host-only `enp0s8`). Permasalahan yang diselesaikan adalah kebutuhan alamat IP statis yang permanen pada antarmuka kedua (`192.168.56.10/24`) agar host dapat mengakses VM secara langsung tanpa port forwarding, serta kebutuhan membatasi akses ke layanan uji (port `8080` dan ICMP) menggunakan firewall `nftables`.

**Keputusan Teknis yang Diambil:**
- **Memakai Netplan, bukan `ip addr add`, untuk IP permanen:** Perintah `ip addr add` bersifat imperatif dan hanya tersimpan di memori kernel, sehingga konfigurasi (`192.168.56.20/24`) langsung hilang saat VM di-reboot. Netplan bersifat deklaratif (disimpan di `/etc/netplan/60-hostonly.yaml` dengan izin `600`) sehingga konfigurasi IP `192.168.56.10/24` tetap persisten setelah reboot.
- **Tidak menambah *default route* di antarmuka Host-only (`enp0s8`):** Jaringan Host-only hanya berfungsi sebagai jalur privat antara laptop host dan VM tanpa akses keluar ke internet. Menambahkan *default route* di `enp0s8` akan bentrok dengan rute default asli yang sudah berjalan lewat adaptor NAT (`10.0.2.2` pada `enp0s3`) dan dapat memutus koneksi internet VM.
- **Menggunakan `sudo netplan try` sebelum menerapkannya permanen:** Perintah `netplan try` menerapkan konfigurasi sementara selama 120 detik dan menunggu konfirmasi `Enter`. Jika konfigurasi salah dan memutus koneksi SSH, Netplan akan otomatis mengembalikan (*rollback*) ke pengaturan sebelumnya, sehingga mencegah risiko terkunci dari server remote.
- **Keputusan `drop` vs `reject`:** Pada pengujian pemblokiran port `8080` dan ICMP, saya menggunakan aksi `drop` agar paket dibuang secara diam-diam tanpa mengirim balasan error ke pengirim. Dalam skenario publik, `drop` lebih aman terhadap pemindaian port (*port scanning*) karena tidak memberi informasi bahwa host aktif, meskipun untuk jaringan internal `reject` lebih cepat memberi umpan balik saat *troubleshooting*.

**Analisis Dual-Layer ("Hole Mismatch"):**
Pada Langkah 4.6, meskipun aturan pemblokiran port `8080` di `nftables` (Layer 2) sudah dicabut dan server Python masih berjalan, halaman `http://127.0.0.1:8080` tetap gagal diakses setelah aturan Port Forwarding `web` di VirtualBox (Layer 1) dihapus. Kondisi ini disebut *hole mismatch* karena satu lapis terbuka tetapi lapis lainnya tertutup. Urutan diagnosis sistematis untuk masalah seperti ini adalah:
1. Cek apakah layanan hidup dan *listening* di dalam VM (`sudo ss -tulpn`).
2. Cek aturan firewall di dalam VM (`sudo nft list ruleset`).
3. Cek aturan jaringan luar / Port Forwarding di VirtualBox (Layer 1).

**Evaluasi Kritis Generative AI:**
*Prompt yang digunakan:* "Buatkan aturan firewall nftables di Ubuntu Server untuk membatasi akses SSH (port 22) hanya dari satu IP tertentu."
*Hasil evaluasi:* Perlu kewaspadaan tinggi karena berisiko membuat admin terkunci (*lockout*). Pada saran standar AI, aturan sering kali langsung menetapkan *default policy* `drop` pada chain `input` dan hanya mengizinkan satu IP sumber (misalnya IP host Host-only `192.168.56.1`). Ada dua risiko krusial jika langsung diterapkan pada lingkungan lab ini:
1. Jika aturan `ct state established,related accept` lupa ditambahkan sebelum mengubah policy ke `drop`, sesi SSH yang sedang aktif bisa langsung terputus.
2. Jika saya sedang terhubung via jalur NAT Port Forwarding (`127.0.0.1:2222`), alamat sumber yang terlihat oleh VM adalah gateway NAT (`10.0.2.2`), bukan IP Host-only. Membatasi SSH hanya dari satu IP tanpa memasukkan `10.0.2.2` akan langsung memblokir akses SSH jalur NAT.

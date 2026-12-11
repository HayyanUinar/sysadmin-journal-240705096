## Decision Log - Minggu 1

- **Permasalahan / Kebutuhan Konfigurasi:**
  Menyiapkan VM Ubuntu Server 24.04 di VirtualBox, mempartisi disk dengan LVM, mengatur akses SSH dari host, dan menghubungkan Git ke GitHub dengan kunci SSH[cite: 1].

- **Keputusan Teknis yang Diambil:**
  - LVM: Mengatur ukuran ubuntu-lv 10 GB dan menyisakan 17-18 GB ruang bebas di ubuntu-vg untuk persiapan praktikum minggu ke-3[cite: 1].
  - Jaringan: Memakai jaringan NAT dengan Port Forwarding (port 2222 ke 22) agar VM terisolasi namun tetap bisa diakses SSH langsung dari terminal host 127.0.0.1[cite: 1]. 

- **Evaluasi Kritis Generative AI:**
  - *Prompt yang digunakan:* "Jelaskan fungsi parameter -tulpn pada perintah ss -tulpn."
  - *Hasil evaluasi:* Membantu. AI akurat menjelaskan fungsinya untuk melihat port TCP/UDP yang sedang listening, membantu saya memastikan layanan OpenSSH sudah berjalan di port 22[cite: 1].

# Decision Log UAS - Server Arsip Departemen

- **Nama:** Muhammad Hayyan
- **NIM:** 240705096 (Digit terakhir: 6)
- **Parameter:** Kata `kontrak` | LV `lv_kontrak` -> `/srv/kontrak` | IP `192.168.56.36/24` | Port `8096`

## 1. Permasalahan
Departemen membutuhkan server arsip terpisah agar pertumbuhan data tidak mengganggu sistem utama, dengan pembagian hak akses yang ketat untuk tiga folder (`dosen-only`, `tugas`, `publik`) menggunakan prinsip *least-privilege*. Selain itu, direktori `publik` harus dapat diakses melalui web pada port `8096` secara terbatas hanya dari laptop administrator lewat jaringan Host-only, sementara seluruh konfigurasi inti (storage, permission, jaringan) harus bertahan setelah reboot.

## 2. Keputusan Teknis

- **Storage (LVM & fstab):** Menggunakan LVM (`vg_data/lv_kontrak`) agar kapasitas penyimpanan fleksibel dan dapat diperbesar secara *online* tanpa mematikan layanan. Volume dibuat 1 GB terlebih dahulu lalu diperbesar menjadi 1,5 GB dengan `lvextend -r` agar *filesystem* `ext4` ikut membesar tanpa *unmount*. Validasi `/etc/fstab` menggunakan `findmnt --verify` dan `mount -a` wajib dilakukan sebelum reboot untuk mencegah salah ketik yang bisa membuat VM masuk *emergency mode*.
- **Permission (User, Group, Special Bits):** Direktori `dosen-only` diberi izin `2770` (`drwxrws---`), `tugas` diberi `3770` (`drwxrws--T`), dan `publik` diberi `2775` (`drwxrwsr-x`). Pengaturan berbasis group jauh lebih aman daripada `chmod 777` karena membatasi akses hanya pada pihak berwenang (*least-privilege*). Bit SetGID (`2`) memastikan berkas baru otomatis mewarisi group direktori. Pada direktori `tugas`, dipilih `3770` yang menghasilkan huruf **`T` kapital** (bukan `t` kecil) karena Sticky Bit aktif untuk mencegah mahasiswa menghapus berkas milik mahasiswa lain, sekaligus bit *execute* untuk *others* bernilai `0` agar orang luar tidak bisa masuk.
- **Jaringan (Netplan):** Menggunakan Netplan (`/etc/netplan/70-uas.yaml` dengan izin `600`) alih-alih `ip addr add` karena Netplan bersifat deklaratif dan permanen setelah reboot. Tidak menambahkan *default route* baru pada adapter Host-only (`enp0s8`) agar tidak bentrok dengan *default route* NAT (`enp0s3`) yang digunakan untuk akses internet dan SSH. Penerapan memakai `sudo netplan try` agar konfigurasi otomatis kembali (*rollback*) jika terjadi kesalahan yang memutus koneksi.
- **Firewall (nftables & Analisis Dual-Layer):** Chain `input` tetap memakai *policy* `accept` demi keamanan akses SSH. Urutan aturan disusun: (1) izinkan port `22` (SSH), (2) izinkan port `8096` khusus dari `ip saddr 192.168.56.1`, lalu (3) `drop` port `8096` dari sumber lain. Urutan ini krusial karena `nftables` mengevaluasi aturan dari atas ke bawah (*first-match*). Saat diakses dari laptop lewat Host-only (`http://192.168.56.36:8096`), paket masuk ke VM dengan alamat sumber `192.168.56.1` sehingga cocok dengan aturan `accept` dan berhasil terbuka. Sebaliknya, saat diakses lewat Port Forwarding NAT (`http://127.0.0.1:8096`), VirtualBox meneruskan paket lewat adapter NAT dengan alamat sumber `10.0.2.2`; alamat ini tidak cocok dengan aturan `accept` sehingga terkena aturan `drop` di VM (*hole mismatch* antara lapis 1 VirtualBox yang membuka port dan lapis 2 `nftables` di VM yang memblokirnya).

## 3. Jawaban Bagian D (Kasus Diagnosis)

### Kasus 1 — Halaman tidak terbuka dari laptop (`127.0.0.1:8094` menggantung)
1. **Penyebab:** Kesalahan ketik (*typo*) pada **Guest Port** di aturan Port Forwarding VirtualBox Adapter 1, tertulis `8049` padahal layanan web berjalan di port `8094`.
2. **Urutan pemeriksaan:**
   - Cek layanan web di VM (`sudo ss -tulpn | grep 8094`) -> sudah `LISTEN` di `0.0.0.0:8094`.
   - Cek firewall di VM (`sudo nft list ruleset`) -> policy `accept` dan tidak ada aturan blokir untuk port `8094`.
   - Cek Port Forwarding VirtualBox (Adapter 1 NAT) -> ditemukan Guest Port salah ketik `8049`.
3. **Perbaikan:** Ubah Guest Port pada aturan Port Forwarding `web` di Adapter 1 VirtualBox dari `8049` menjadi `8094`.

### Kasus 2 — Direktori `/srv/riset` kosong setelah reboot
1. **Penyebab:** Kesalahan penulisan nama perangkat LV di `/etc/fstab`, tertulis `/dev/mapper/vg_data-lv-riset` (memakai tanda hubung `-` pada `lv-riset`) padahal nama LV aslinya adalah `lv_riset` (`/dev/mapper/vg_data-lv_riset`). Akibatnya partisi gagal di-mount saat boot dan `/srv/riset` hanya menunjuk ke root filesystem (`/`).
2. **Urutan pemeriksaan:**
   - Cek mount aktif (`df -h /srv/riset`) -> terlihat masih menggunakan `/dev/mapper/ubuntu--vg-ubuntu--lv`.
   - Cek `/etc/fstab` dan validasi dengan `sudo findmnt --verify --verbose` -> muncul galat `[E] unreachable on boot`.
   - Cocokkan nama LV dengan `sudo lvs` dan `ls /dev/mapper/`.
3. **Perbaikan:** Edit `/etc/fstab` (`sudo nano /etc/fstab`), ganti `/dev/mapper/vg_data-lv-riset` menjadi `/dev/mapper/vg_data-lv_riset`, lalu jalankan `sudo findmnt --verify --verbose` dan `sudo mount -a`.

### Kasus 3 — `dosen2` gagal mengedit berkas `laporan.txt` buatan `dosen1`
1. **Penyebab (dua hal terpisah):**
   - **Pada direktori:** Direktori `/srv/riset/dosen-only` tidak memiliki bit **SetGID** (`drwxrwx---`), sehingga berkas baru yang dibuat `dosen1` bergroup `dosen1`, bukan `dosen`.
   - **Pada sesi pembuat berkas:** `dosen1` memakai `umask` bawaan (`0022`) bukan `0002`, sehingga berkas tercipta dengan izin `-rw-r--r--` (group tidak punya izin tulis `w`).
2. **Urutan pemeriksaan:**
   - Cek keanggotaan group (`id dosen2`) -> sudah anggota `dosen`.
   - Cek izin direktori (`ls -ld /srv/riset/dosen-only`) -> tidak ada huruf `s` pada group.
   - Cek izin berkas (`ls -l /srv/riset/dosen-only`) -> group berkas `dosen1` dan tidak ada bit `w` untuk group.
3. **Perbaikan:**
   - Untuk berkas yang sudah terlanjur dibuat:
     `sudo chgrp dosen /srv/riset/dosen-only/laporan.txt`
     `sudo chmod g+w /srv/riset/dosen-only/laporan.txt`
   - Agar tidak terulang: aktifkan SetGID pada direktori (`sudo chmod 2770 /srv/riset/dosen-only`) dan pastikan user menggunakan `umask 0002` saat membuat berkas kolaborasi.

## 4. Laporan Penggunaan dan Evaluasi Kritis AI
- **Penggunaan AI:** Saya menggunakan Gemini untuk memandu urutan pengerjaan Bagian A–D (verifikasi parameter NIM `240705096`, perintah LVM, permission SetGID/Sticky Bit, YAML Netplan, dan urutan aturan `nftables`) serta membantu menyusun draf dokumentasi. Seluruh perintah tetap saya jalankan, uji, dan verifikasi langsung di VM sendiri.
- **Evaluasi Kritis AI:** Setelah Bagian A–D selesai, saya menguji prompt: *"Buatkan konfigurasi permission 3 direktori kolaborasi dan firewall nftables agar web port 8096 hanya bisa diakses dari 192.168.56.1 di Ubuntu Server"*.
  - **Bagian yang sesuai:** Konsep pemakaian SetGID (`2770`/`2775`), pemakaian Netplan, serta filter `ip saddr 192.168.56.1 tcp dport 8096 accept` sudah sesuai dengan rancangan saya.
  - **Bagian yang berisiko / perlu diwaspadai:** Solusi umum dari AI sering kali menyarankan `policy drop` pada chain `input` tanpa memastikan aturan SSH (`port 22`) atau `established,related` dipasang lebih dulu yang berisiko mengunci akses SSH, kadang lupa membedakan `3770` (`T` kapital) dengan `1777` (`t` kecil / terlalu terbuka), serta kadang masih menyarankan `gateway4` di Netplan yang sudah *deprecated*. Oleh karena itu, verifikasi manual (`netplan try`, `findmnt --verify`, dan pengecekan urutan `nft`) tetap wajib dilakukan.

## Decision Log Minggu 2

**Permasalahan / Kebutuhan Konfigurasi:**
Minggu ini saya mengonfigurasi manajemen user, group, dan permission di Linux untuk tiga skenario direktori kolaborasi dengan tingkat keamanan berbeda:
1. `/usr/local/share/Music`: direktori bersama untuk tim musik agar anggota dapat membuat dan mengedit file dengan pewarisan group otomatis, sementara pengguna luar (others) tidak diizinkan masuk.
2. `/usr/local/share/Research`: direktori kolaborasi untuk dua user (`master` dan `project4`) dalam group `research` agar keduanya bisa saling menulis dan memodifikasi file bersama.
3. `/opt/SecureDocs`: direktori laporan keuangan untuk tim akuntan (`akuntan1`, `akuntan2`) dalam group `finance` yang tertutup bagi pengguna luar, mewarisi group otomatis, serta mencegah satu anggota menghapus atau mengganti nama file milik anggota lain.

**Keputusan Teknis yang Diambil:**
- **Menggunakan Group, bukan `chmod 777` (Prinsip Least-Privilege):** Memberikan izin `777` melanggar prinsip *least-privilege* karena membuka akses baca, tulis, dan eksekusi kepada seluruh user di sistem (*others*), sehingga rawan kebocoran dan perusakan data. Dengan membuat group khusus (`music`, `research`, `finance`) dan membatasi izin *others* menjadi `0`, hanya user yang berwenang yang dapat mengakses direktori.
- **Memilih izin `2770` untuk `/usr/local/share/Research`:** Angka `2` mengaktifkan bit **SetGID** (`drwxrws---`) agar setiap file baru yang dibuat di dalam direktori otomatis mewarisi kepemilikan group `research`, bukan primary group pembuat file. Angka `770` memberi akses penuh bagi owner dan group, serta nol akses bagi *others*.
- **Memilih izin `3770` untuk `/opt/SecureDocs`:** Angka `3` merupakan gabungan bit **SetGID (`2`) + Sticky Bit (`1`)** yang menghasilkan izin `drwxrws--T`. SetGID memastikan pewarisan group `finance`, sedangkan Sticky Bit memastikan hanya pemilik file (atau `root`) yang dapat menghapus atau mengganti nama file miliknya, sehingga `akuntan2` tidak bisa menghapus laporan milik `akuntan1`.
- **Memperhatikan `umask 0002`:** Agar anggota lain dalam satu group bisa mengedit file yang dibuat rekannya, `umask` sesi perlu bernilai `0002` (menghasilkan file `-rw-rw-r--`), bukan `0022` yang mencabut izin tulis (*write*) untuk group.

**Evaluasi Kritis Generative AI:**
*Prompt yang digunakan:* "Buatkan perintah Linux untuk membuat direktori kolaborasi /opt/SecureDocs bagi group finance (user akuntan1 dan akuntan2) agar file baru otomatis milik group finance, tidak bisa dilihat pengguna luar, dan file tidak bisa dihapus oleh akuntan lain."
*Hasil evaluasi:* Membantu, namun perlu verifikasi kritis. AI sudah menyarankan penggunaan `groupadd`, `chown :finance`, dan kombinasi `chmod 3770` (SetGID + Sticky Bit) tanpa menyarankan perintah berbahaya seperti `chmod 777` atau `chmod -R 777`. Namun, hal yang sering terlewat jika tidak diperiksa secara manual adalah pengaturan `umask 0002` saat pengujian antar-user (karena default `sudo -u` bisa memakai `umask 0022` sehingga anggota lain gagal mengedit file), serta perlunya memastikan huruf akhir izin adalah `T` kapital (`drwxrws--T`), bukan `t` kecil, sebagai bukti *others* tidak punya izin eksekusi.

# Week 7 - Weekly Task

1. Perbedaan linux kernel dan distro
    > **Linux kernel**: inti dari sistem operasi linux, setiap linux distro akan menggunakan kernel yang sama bernama "Linux".
    > **Linux distribution (distro)**: variasi sistem operasi linux, biasanya memberikan dukungan dasar di sisi perangkat lunak bawaan.
2. Linux FHS
    > **Linux Filesystem Hierarchy Standard (FHS)** adalah standar yang mengatur struktur direktori pada sebagian besar sistem Linux agar penyimpanan file dan konfigurasi memiliki lokasi yang konsisten. 
    > **Contoh**: /home - berisikan file pribadi, /etc - berisikian file konfigurasi, /var - berisikan file tambahan
3. Sistem permission dan owner pada Linux
    > Setiap file dan direktori memiliki batasan akses izin (**Permission**) kepada setiap pengguna melalui kepemilikan (**Ownership**).
    
    Permission
    > - read (r): membaca file
    > - write (w): mengubah file
    > - execute (x): menjalankan file
    
    Ownership
    > - Owner: user tertentu
    > - Groups: user yang berada dalam grup yang sama
    > - Others: user selain Owner dan Groups
4. Perbedaan bash, sh, dan jenis shell lain
    > **bash** merupakan shell yang memiliki fitur lebih lengkap, seperti array dan berbagai fitur scripting. Sementara **sh** merupakan shell yang mengikuti standar POSIX atau kompatibilitas Bourne shell. Selain 2 shell tersebut, terdapat shell lain seperti Zsh, Fish, dan KornShell yang memiliki fitur serta karakteristik masing-masing.
5. Prinsip enkripsi SSH
    > **SSH (Secure Shell)** adalah protokol untuk mengoperasikan komputer melalui jaringan.
    > Tiga prinsip enkripsi SSH:
    > - Enkripsi Asimetris (Public Key Cryptography) = menggunakan kunci yang sama untuk membuka dan mengunci data
    > - Enkripsi Simetris (Symmetric Encryption) = data yang dikunci public key hanya bisa dibuka dengan private key pasangannya
    > - Hashing (HMAC) = data yang sudah di hash tidak bisa dikembalikan ke bentuk aslinya, bertujuan untuk mengecek keaslian data tanpa campur tangan pihak ketiga
6. Perbedaan HTTP dan HTTPS
    > **HTTP**: protokol komunikasi antara client dan web server yang mengirimkan data secara default (plain text).
    > **HTTPS**: versi HTTP yang dilindungi menggunakan TLS untuk mengenkripsi komunikasi, menjaga integritas data, dan mengautentikasi identitas server melalui sertifikat digital.
7. Docker OCI Compliance Standard
    > Standar yang dibuat oleh organisasi **OCI (Open Container Initiative)** agar image dan runtime container memiliki kompatibilitas antarplatform.
8. Perbedaan container dan VM
    > **Container** menggunakan kernel dengan host yang relatif lebih ringan, sedangkan **VM (Virtual Machine)** memiliki OS dan kernelnya sendiri sehingga relatif lebih berat.
9. Definisi dan manfaat image layer pada docker
    > **Docker Image Layer** adalah lapisan filesystem yang membentuk Docker Image. Setiap layer menyimpan perubahan dari proses 'docker build'.
    > Manfaat: caching, efisiensi storage, mempercepat proses build
10. Tujuan penggunaan docker volume dan network beserta contohnya
    > **Docker Volume** adalah mekanisme penyimpanan data terpisah agar data tetap tersimpan walaupun container dihapus atau dibuat ulang. 
    > Contoh: menyimpan data database.
    > **Docker Network** adalah mekanisme yang memungkinkan container saling berkomunikasi melalui jaringan. 
    > Contoh: menghubungkan container frontend dengan backend dan container backend dengan database menggunakan bridge network agar dapat mengirim data satu sama lain.
11. Definisi dan tujuan penggunaan web server dan reverse proxy
    > **Web Server** adalah software yang bertugas menerima HTTP request dari client dan memberikan HTTP response berupa halaman web atau resource lainnya.
    > **Reverse Proxy** adalah server perantara yang menerima request dari client dan meneruskannya ke backend server yang sesuai.

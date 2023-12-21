# **_Welcome to the FINAL PROJECT WEB DAN SISTEM PERTAHANAN JARINGAN SERVER KULIAH_**

# **_Layanan yang disediakan_**

* IP: 192.168.56.112
* URL : web.bayernmunichfanclub.site
* Terinstal Web Server (CMS WordPress).
* Layanan dilindungi oleh UFW dan WAF untuk meningkatkan keamanan.
* Monitoring Web Traffic menggunakan Cloudflare .
* Penggunaan SSL Certificate pada layanan HTTP/Apache2 untuk mengamankan setiap halaman web. 
* Penggunaan Domain pada layanan web untuk memastikan bahwa tidak ada dua situs web yang memiliki alamat domain yang sama.
* Melakukan pengecekan saat mengakses web.
* Mengubah Port SSH default.
* Menambah antisipasi serangan DDOS.
* Menginstall Nmap untuk pemindaian perangkat, IP Address, dan Port.
* Menginstall Htop untuk memantau sumber daya yang ada di sistem.


## Install PHP dan Apache

````
sudo apt update
sudo apt install apache2 \
                 ghostscript \
                 libapache2-mod-php \
                 mysql-server \
                 php \
                 php-bcmath \
                 php-curl \
                 php-imagick \
                 php-intl \
                 php-json \
                 php-mbstring \
                 php-mysql \
                 php-xml \
                 php-zip
````

## Install Wordpress

````
sudo mkdir -p /srv/www
sudo chown www-data: /srv/www
curl https://wordpress.org/latest.tar.gz | sudo -u www-data tar zx -C /srv/www
````
## Konfigurasi Apache untuk Wordpress

Untuk membuat situs Apache untuk WordPress. 

Buat /etc/apache2/sites-available/wordpress.confdengan baris berikut:

````
<VirtualHost *:80>
    DocumentRoot /srv/www/wordpress
    <Directory /srv/www/wordpress>
        Options FollowSymLinks
        AllowOverride Limit Options FileInfo
        DirectoryIndex index.php
        Require all granted
    </Directory>
    <Directory /srv/www/wordpress/wp-content>
        Options FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>
````

Aktifkan situs dengan

````
sudo a2ensite wordpress
````

Aktifkan penulisan ulang URL dengan:

````
sudo a2enmod rewrite
````

Nonaktifkan situs default “Berhasil” dengan:

````
sudo a2dissite 000-default
````

Terakhir, muat ulang Apache2 untuk menerapkan semua perubahan ini:

````
sudo service apache2 reload
````

## Konfigurasi basis data

Untuk mengkonfigurasi WordPress, kita perlu membuat database MySQL.

````
$ sudo mysql -u root
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 7
Server version: 5.7.20-0ubuntu0.16.04.1 (Ubuntu)

Copyright (c) 2000, 2017, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> CREATE DATABASE wordpress;
Query OK, 1 row affected (0,00 sec)

mysql> CREATE USER wordpress@localhost IDENTIFIED BY '<your-password>';
Query OK, 1 row affected (0,00 sec)

mysql> GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,ALTER
    -> ON wordpress.*
    -> TO wordpress@localhost;
Query OK, 1 row affected (0,00 sec)

mysql> FLUSH PRIVILEGES;
Query OK, 1 row affected (0,00 sec)

mysql> quit
Bye
````

Aktifkan MySQL dengan:

````
sudo service mysql start
````

## Konfigurasikan Wordpress untuk terhubung ke Database

Konfigurasi database salin contoh file konfigurasi ke wp-config.php:

````
sudo -u www-data cp /srv/www/wordpress/wp-config-sample.php /srv/www/wordpress/wp-config.php
````

Atur database di file konfigurasi(jangan ganti database_name_here atau username_here) pada perintah dibawah ini. Ganti (<your-password> dengan kata sandi database anda):

````
sudo -u www-data sed -i 's/database_name_here/wordpress/' /srv/www/wordpress/wp-config.php
sudo -u www-data sed -i 's/username_here/wordpress/' /srv/www/wordpress/wp-config.php
sudo -u www-data sed -i 's/password_here/<your-password>/' /srv/www/wordpress/wp-config.php
````

Terakhir di terminal, buka file konfigurasi di nano atau text editor lainnya:

````
sudo -u www-data nano /srv/www/wordpress/wp-config.php
````

Temukan berikut ini 

````
define( 'AUTH_KEY',         'put your unique phrase here' );
define( 'SECURE_AUTH_KEY',  'put your unique phrase here' );
define( 'LOGGED_IN_KEY',    'put your unique phrase here' );
define( 'NONCE_KEY',        'put your unique phrase here' );
define( 'AUTH_SALT',        'put your unique phrase here' );
define( 'SECURE_AUTH_SALT', 'put your unique phrase here' );
define( 'LOGGED_IN_SALT',   'put your unique phrase here' );
define( 'NONCE_SALT',       'put your unique phrase here' );
````
Hapus baris tersebut (ctrl+k akan menghapus satu baris setiap kali anda menekan sesuai urutannya) 

Kemudian simpan 

## Konfigurasi Wordpress

Buka http://localhost/ di browser anda. Anda akan dimintai judul situs baru Anda, nama pengguna, kata sandi, dan alamat email. Perhatikan bahwa nama pengguna dan kata sandi yang Anda pilih di sini adalah untuk WordPress, dan tidak memberikan akses ke bagian lain mana pun dari server Anda - pilih nama pengguna dan kata sandi yang berbeda dengan kredensial MySQL (database) Anda, yang kami konfigurasikan untuk penggunaan WordPress, dan berbeda dengan kredensial Anda untuk masuk ke desktop atau shell komputer atau server Anda. Anda dapat memilih apakah Anda ingin situs Anda terindeks oleh mesin pencari.


![image](https://github.com/Xzhacts-Crew/yteamgank/assets/145346772/745523a5-55ce-4606-a711-7851bc9feb78)


Anda sekarang dapat masuk di bawah http://localhost/wp-login.php. Di Dashboard WordPress, Anda akan melihat banyak ikon dan opsi.

![image](https://github.com/Xzhacts-Crew/yteamgank/assets/145346772/6af8f1a8-b7c0-4a2e-a03f-6f212011574a)

## Menambah di config.php file jika asset tidak terupload secara sempurna
````
define ('WP_HOME','domainmu.com')
define ('WP_SITEURL','domainmu.com')
````

## Memungkinkan untuk SSH di Ubuntu
Buka terminal dan Install openssh-server package:
````
sudo apt update
sudo apt install openssh-server
````

Setelah instalasi selesai, layanan SSH akan mulai secara otomatis. Anda dapat memverifikasi bahwa SSH berjalan dengan mengetik:
````
sudo systemctl status ssh
````

Ubuntu dikirimkan dengan alat konfigurasi firewall yang disebut UFW. Jika firewall diaktifkan pada sistem Anda, pastikan untuk membuka port SSH:

````
sudo ufw allow ssh
````

## Untuk berlangganan Domain:

Untuk domain bisa didapatkan di link:

https://hpanel.hostinger.com/

## Konfigurasi Tunnel di Cloudflare

Buatlah tunnel di Cloudflare lalu untuk menghubungkan tunnel Anda ke Cloudflare, copy-paste salah satu perintah berikut ke jendela terminal.
````
curl -L --output cloudflared.deb https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb && 

sudo dpkg -i cloudflared.deb && 

sudo cloudflared service install eyJhIjoiZmU5YmZhODZhMGU0NjBlY2FmMmE2NmRkZTdkMzM5MTciLCJ0IjoiZWU4ZGRmODUtNDNhMC00Y2EyLThlYzAtZTc5MjVjMDE3MmY4IiwicyI6Ik1UZzRNMll6TURRdE5USXdaUzAwTlRkbUxUbGtPRGt0TmprMFpERTFNVE5sTmpJNCJ9
````
## Secure Apache dengan Let's Encrypt
Kita menggunakan Certbot untuk mengotomatisasi pemasangan, pembaruan, dan manajemen sertifikat SSL/TLS dari Let's Encrypt.

Step 1 Install Certbot

````
sudo apt install certbot python3-certbot-apache
````

Step 2 Check Konfigurasi Apache Virtual Host

````
sudo nano /etc/apache2/sites-available/your_domain.conf

sudo apache2ctl configtest

sudo systemctl reload apache2

````

Step 3 Memperbolehkan HTTPS melalui Firewall

````
sudo ufw status

sudo ufw allow 'Apache Full'

sudo ufw delete allow 'Apache'

sudo ufw status
````

Step 4 Mendapatkan SSL Sertifikat

````
sudo certbot --apache
````

Step 5 Verifikasi Certbot untuk perpanjangan otomatis

````
sudo systemctl status certbot.timer

````

## SSL Server Test
Tes ini memberikan informasi terperinci tentang konfigurasi keamanan server dan sertifikat SSL/TLS yang digunakan oleh server.

https://www.ssllabs.com/ssltest/

![image](https://github.com/nomercyplease/FINAL_PROJECT__WEB_SERVER_KULIAH/assets/145346772/330b5742-0db2-4372-adb0-c9baf9dc2e35)

## Menambah antisipasi serangan DDoS 

Fitur "Under Attack Mode" bekerja dengan cara memeriksa setiap permintaan yang datang ke situs web dan menyaringnya untuk memastikan bahwa itu bukan bagian dari serangan. Jika ada indikasi serangan, misalnya, jika terjadi lonjakan lalu lintas yang tidak wajar, Cloudflare akan menempatkan situs web dalam mode pertahanan dan memicu mekanisme keamanan tambahan.

![image](https://github.com/nomercyplease/FINAL_PROJECT__WEB_SERVER_KULIAH/assets/145346772/125c9627-36b4-4fc1-9efd-6f66b1db8715)

## Memberikan WAF Rule di Cloudflare

Untuk meningkatkan keamanan aplikasi web mereka dan melindungi dari berbagai jenis serangan, termasuk serangan SQL injection, cross-site scripting (XSS), akses ke halam WP-login.php atau WP-admin dan sebagainya.

![image](https://github.com/Xzhacts-Crew/yteamgank/assets/145346772/a6ecf6b4-d570-4292-9c1d-b50d09fe74ee)


![image](https://github.com/Xzhacts-Crew/yteamgank/assets/145346772/dde09935-59bc-4a16-8326-9c12ecb7f8f6)

Web akan ter blocking jika di akses

![image](https://github.com/nomercyplease/FINAL_PROJECT__WEB_SERVER_KULIAH/assets/145346772/e77c32ec-b61f-4b7b-b4a8-aee2f3d6ee4e)

## Install Nmap

Nmap merupakan kependekan dari "Network Mapper" yang berbasis open souce yang digunakan untuk melakukan pemindaian mencakup identifikasi perangkat, alamat IP, dan port yang terbuka.

Step 1 Install Nmap

````
sudo apt-get install nmap
````

Step 2 Verifikasi Nmap yang ter install

````
nmap --version
````

## Install Htop dengan APT

Htop dapat membantu dalam memantau penggunaan CPU, memori, dan sumber daya lainnya oleh proses pada sistem. Dengan memahami penggunaan sumber daya, administrator dapat mendeteksi perilaku yang tidak biasa atau aktivitas yang mencurigakan.

Step 1 tambahkan Htop PPA ke system:

````
sudo add-apt-repository ppa:gaod/htop -y
````

Step 2 update system package list:

````
sudo apt update
````

Step 3 Install Htop 

````
sudo apt install htop
````
Monitoring penggunaan CPU, Memori, dan dll untuk penggunaan mirip dengan Task Manager

![image](https://github.com/Xzhacts-Crew/yteamgank/assets/145346772/98909ab4-350b-4c3b-806a-6506aee182f7)

## Ubah SSH Port

Mengubah port default SSH (Secure Shell) dari 22 ke port lain adalah salah satu langkah umum yang diambil untuk meningkatkan keamanan server.

Ubah yang ada di /etc/ssh/sshd_config, lalu ubah seperti dibawah sesuaikan port yang ingin anda gunakan:

````
Port ( Ubah lah port yang tidak digunakan, bisa cek di link: https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers )
#AddressFamily any
#ListenAddress 0.0.0.0
#ListenAddress ::
````

## Tampilan Web 

Untuk tampilan home berisi berita - berita ter update

![image](https://github.com/nomercyplease/FINAL_PROJECT__WEB_SERVER_KULIAH/assets/145346772/75fa1219-2fb2-49ce-bcda-6309a5c29d25)

Untuk tampilan List Players berisi pemain - pemain yang ada di klub

![image](https://github.com/nomercyplease/FINAL_PROJECT__WEB_SERVER_KULIAH/assets/145346772/42809307-750b-49a8-bab1-9e306245fd4c)

Untuk tampilan fixture berisi match yang pernah atau akan ada

![image](https://github.com/nomercyplease/FINAL_PROJECT__WEB_SERVER_KULIAH/assets/145346772/70bccfb2-98e4-4be3-b56d-bfea0a36051c)







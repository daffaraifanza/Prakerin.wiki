DHCP/dynamic host configuration prtocol adalah protocol untuk memudahkan penyebaran alamat ip secara otomatis ke perangkat lainnya.Konfgurasi harus dilakukan secara manual pada setiap komputer supaya mendapatkan alamat ip yang berbeda.

Dalam sebuah jaingan komputer,terdapat istilah server dan client.DHCP server adalah sebuah perangkat yang bertugas untuk mengatur alamat ip dan memberikan alamat ip secara otomatis kepada client,sementara perangkat lain yang menerima ip DHCP server disebut DHCP client

mungkin itu saja yang bisa diberikan sedikit ilmu tentang DHCP server

Langkah-Langkah konfigurasi:

1.Pertama tama persiapkan terlebih dahulu repository kalian dengan mengetik nano /etc/apt/source.list lalu jika suda kalian mengetik ctrl+x lalu kalian pilih y lalu kalian enter untuk menyimpanya.

![](https://github.com/daffaraifanza/Prakerin/blob/main/11.png)

2.Kemudian kalian bisa update repository dengan perintah apt-get update

![](https://github.com/daffaraifanza/Prakerin/blob/main/apt-get%20update.png)

3.install paket untuk DHCP server dengan perintah apt-get install isc-dhcp-server

![](https://github.com/daffaraifanza/Prakerin/blob/main/1.png)

4.Selanjutnya jika sudah kalian bisa membuka file dhcpd.conf dengan perintah nano /etc/dhcp/dhcpd.conf

![](https://github.com/daffaraifanza/Prakerin/blob/main/2.png)

5.Lalu kalian edit bagian slighty.Hilangkan bagian tanda # dari subnet hingga tanda } dan edit konfigurasi ip dan domain untuk DHCP server yang sesuai

![](https://github.com/daffaraifanza/Prakerin/blob/main/ini%20bener.png)

6.kemudian kalian ketik perintah nano /etc/default/isc-dhcp-server


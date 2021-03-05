DHCP/dynamic host configuration prtocol adalah protocol untuk memudahkan penyebaran alamat ip secara otomatis ke perangkat lainnya.Konfgurasi harus dilakukan secara manual pada setiap komputer supaya mendapatkan alamat ip yang berbeda.

Dalam sebuah jaingan komputer,terdapat istilah server dan client.DHCP server adalah sebuah perangkat yang bertugas untuk mengatur alamat ip dan memberikan alamat ip secara otomatis kepada client,sementara perangkat lain yang menerima ip DHCP server disebut DHCP client

mungkin itu saja yang bisa diberikan sedikit ilmu tentang DHCP server

Langkah-Langkah konfigurasi:

1.Pertama tama persiapkan terlebih dahulu repository kalian dengan mengetik nano /etc/apt/source.list lalu jika suda kalian mengetik ctrl+x lalu kalian pilih y lalu kalian enter untuk menyimpanya


2.Kemudian kalian bisa update repository dengan perintah apt-get update


3.install paket untuk DHCP server dengan perintah apt-get install isc-dhcp-server


4.Selanjutnya jika sudah kalian bisa membuka file dhcpd.conf dengan perintah nano /etc/dhcp/dhcpd.conf

5.Lalu kalian edit bagian slighty.Hilangkan bagian tanda # dari subnet hingga tanda } dan edit konfigurasi ip dan domain untuk DHCP server yang sesuai


6.kemudian kalian ketik perintah nano /etc/default/isc-dhcp-server



7.edit bagian interfaceipv4 dengan mengisi interfacenya yaitu enp0s8


8.Selanjutnya ketik nano /etc/network/interfaces

9.Tambahkan interface enp0s8 kalian dengan cara mengisikan ip address,gateaway untuk DHCP server yang sesuai



10.Lalu kalian ketik perintah nano /etc/resolv.conf


11.Lalu edit nameserver kalian sesuai ip address dhcp dan searchnya dengan hostname


12.Jika sudah kalian bisa menulis perintah /etc/init.d/networking restart untuk meresrtart network hingga statusnya ok

13.Lalu kalian reboot sistem dengan perintah systemctl reboot

14.Selanjutnya restart dhcp servernya dengan perintah systemctl restart isc-dhcp-server

15.Lalu kalian bisa cek status dhcp server apakah sudah aktif atau belum dengan perintah systemctl status isc-dhcp-server





PENGUJIAN

16.untuk pengujian saya menggunakan debian 9.7 dengan tampilan gui.buka komputer client kemudian lihat detail network di setting


17.Bisa kita lihat bahwa client telah mendapatkan ip address dari dhcp server yang telah dibuat




DHCP/dynamic host configuration prtocol adalah protocol untuk memudahkan penyebaran alamat ip secara otomatis ke perangkat lainnya.Konfgurasi harus dilakukan secara manual pada setiap komputer supaya mendapatkan alamat ip yang berbeda.

Dalam sebuah jaingan komputer,terdapat istilah server dan client.DHCP server adalah sebuah perangkat yang bertugas untuk mengatur alamat ip dan memberikan alamat ip secara otomatis kepada client,sementara perangkat lain yang menerima ip DHCP server disebut DHCP client

mungkin itu saja yang bisa diberikan sedikit ilmu tentang DHCP server

Langkah-Langkah konfigurasi:

1.Pertama tama persiapkan terlebih dahulu repository kalian dengan mengetik nano /etc/apt/source.list lalu jika suda kalian mengetik ctrl+x lalu kalian pilih y lalu kalian enter untuk menyimpanya


2.Kemudian kalian bisa update repository dengan perintah apt-get update


3.install paket untuk DHCP server dengan perintah apt-get install isc-dhcp-server

![1](https://user-images.githubusercontent.com/78832451/110092609-58b52900-7dcc-11eb-9739-44b83c5c9a43.png)

4.Selanjutnya jika sudah kalian bisa membuka file dhcpd.conf dengan perintah nano /etc/dhcp/dhcpd.conf

![2](https://user-images.githubusercontent.com/78832451/110092615-5a7eec80-7dcc-11eb-9a39-72923bfebceb.png)

5.Lalu kalian edit bagian slighty.Hilangkan bagian tanda # dari subnet hingga tanda } dan edit konfigurasi ip dan domain untuk DHCP server yang sesuai

![3](https://user-images.githubusercontent.com/78832451/110092617-5b178300-7dcc-11eb-8fb4-ae2d2dbbf6c4.png)

6.kemudian kalian ketik perintah nano /etc/default/isc-dhcp-server

![4](https://user-images.githubusercontent.com/78832451/110092619-5bb01980-7dcc-11eb-94bc-20ffe2752900.png)

7.edit bagian interfaceipv4 dengan mengisi interfacenya yaitu enp0s8

![5](https://user-images.githubusercontent.com/78832451/110092621-5c48b000-7dcc-11eb-84fa-2b69e58430e0.png)

8.Selanjutnya ketik nano /etc/network/interfaces

![6](https://user-images.githubusercontent.com/78832451/110092625-5d79dd00-7dcc-11eb-9bc7-60b30a330990.png)

9.Tambahkan interface enp0s8 kalian dengan cara mengisikan ip address,gateaway untuk DHCP server yang sesuai

![7](https://user-images.githubusercontent.com/78832451/110092626-5e127380-7dcc-11eb-8511-1d5b3405e8b6.png)

10.Lalu kalian ketik perintah nano /etc/resolv.conf

![8](https://user-images.githubusercontent.com/78832451/110092629-5eab0a00-7dcc-11eb-8579-fa7e5b4b646b.png)

11.Lalu edit nameserver kalian sesuai ip address dhcp dan searchnya dengan hostname

![9](https://user-images.githubusercontent.com/78832451/110092632-5f43a080-7dcc-11eb-86d1-1a8bc2135cd6.png)

12.Jika sudah kalian bisa menulis perintah /etc/init.d/networking restart untuk meresrtart network hingga statusnya ok

![10](https://user-images.githubusercontent.com/78832451/110092635-5fdc3700-7dcc-11eb-9d5f-6ca15982358a.png)

13.Lalu kalian reboot sistem dengan perintah systemctl reboot

![11](https://user-images.githubusercontent.com/78832451/110092638-5fdc3700-7dcc-11eb-9025-b7d26a7ef849.png)

14.Selanjutnya restart dhcp servernya dengan perintah systemctl restart isc-dhcp-server

![12](https://user-images.githubusercontent.com/78832451/110092639-6074cd80-7dcc-11eb-891f-c13036f66e9a.png)

15.Lalu kalian bisa cek status dhcp server apakah sudah aktif atau belum dengan perintah systemctl status isc-dhcp-server

![13](https://user-images.githubusercontent.com/78832451/110092641-610d6400-7dcc-11eb-8e60-52eed9d967ab.png)

PENGUJIAN

16.untuk pengujian saya menggunakan debian 9.7 dengan tampilan gui.buka komputer client kemudian lihat detail network di setting

17.Bisa kita lihat bahwa client telah mendapatkan ip address dari dhcp server yang telah dibuat

![14](https://user-images.githubusercontent.com/78832451/110092643-61a5fa80-7dcc-11eb-8274-d0218c06cd2a.png)


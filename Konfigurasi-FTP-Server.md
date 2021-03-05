FTP/file tranfers protocol adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer.Sehingga user dapat mengirimkan file ke komputer atau mengirim file ke server  

1.login lah ke debian kalian

2.lalu kalian siapkan repository kalian agar bisa diupdate jika sudah kalain update dengan perintah apt-get update

3.Install paket proftp dengan perintah apt-get isntall proftpd

![1](https://user-images.githubusercontent.com/78832451/110086387-e68d1600-7dc4-11eb-8226-addb8904295c.png)

4.buatlah user baru dengan perintah adduser dan kalian buat password sesuai dengan keinginan kalian

![2](https://user-images.githubusercontent.com/78832451/110086396-e7be4300-7dc4-11eb-8c4a-5e225daae8a5.png)

5.pindah ke direktori proftpd dengan perintah cd /etc/proftpd

![3](https://user-images.githubusercontent.com/78832451/110086397-e856d980-7dc4-11eb-8cc3-8bf603400458.png)

6.buat direktori baru dengan perintah mkdir(namafolder)

![4](https://user-images.githubusercontent.com/78832451/110086400-e8ef7000-7dc4-11eb-8c37-2e04190f57f4.png)

7.ubah permissionnya dengan perintah chmod 655(namafolder)

![5](https://user-images.githubusercontent.com/78832451/110086401-e8ef7000-7dc4-11eb-892c-cc6eb852c2b9.png)

8.buat group baru dengan perintah addgroup(namafolder kalian 

![6](https://user-images.githubusercontent.com/78832451/110086405-e9880680-7dc4-11eb-8de2-ccb26c7c9ff4.png)

9.lalu jika sudah kalian bisa merestart FTP kalian dengan perintah systemctl restart proftpd

![7](https://user-images.githubusercontent.com/78832451/110086408-ea209d00-7dc4-11eb-9cbc-97b4da2974c1.png)

10.lalu jika sudah kalain bisa mengetes apakah ftp kalian sudah running apa belum dengan perintah systemctl status proftpd

![8](https://user-images.githubusercontent.com/78832451/110086410-ea209d00-7dc4-11eb-8722-98718d9e8c8e.png)

PENGUJIAN

1.Pertama kalian bisa buka winscp yang sudah kalian installlogin dengan memasukkan ip address lalu jangan lupa untuk menaruh username dan password yang sudah kalain buat tadi

![9](https://user-images.githubusercontent.com/78832451/110086412-eab93380-7dc4-11eb-88fc-fbe261e7fa88.png)

2.jika sudah kalian bissa mentransfers file dari file manager kalian ke ftp server dengan cara mendrag nya atau menyeret ke dalam server ftp tersebut

![10](https://user-images.githubusercontent.com/78832451/110086416-eb51ca00-7dc4-11eb-8a36-f2121a753705.png)

3.jika sudah kalian bisa mengklik ok untuk melanjutkan hasil transferanya

![11](https://user-images.githubusercontent.com/78832451/110086419-ed1b8d80-7dc4-11eb-86dc-7a71a550c60d.png)

4.lalu jika sudah kalian akses ftp server pada browser dengan cara menulis ftp://ipaddress lalu kalian login dan masukkan username dan juga passsword

![12](https://user-images.githubusercontent.com/78832451/110086420-edb42400-7dc4-11eb-8a02-a8d66e554948.png)

5.lalu jika sudah kalian jika ingin meneruskan mendownload kalian,tinggal memencet file kalian lalu akan terotomatis ter download

![13](https://user-images.githubusercontent.com/78832451/110086423-eee55100-7dc4-11eb-9c42-ef0267944dc8.png)

6.selamat file kalian sudah terdownload lalu kalian tinggal menekan opening dengan memakai aplikasi yang kalaian mau

![14](https://user-images.githubusercontent.com/78832451/110086426-ef7de780-7dc4-11eb-885a-875013c3608b.png)

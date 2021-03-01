Disini kita akan bahas tentang akses pada suatu file atau folder dengan perintah chmod dan memberikan akses kepemilikan yaitu chwon

Chmod digunakan untuk mengubah modeatau fitur pada file atau folder ada pula 3 hak akses yang digunakan seperti:
1.r=read
2.w=write
3.x=excecute

Chown digunakan jika mengubah pemilik group pada suatu file atau folder 
contoh menggunakan Chmod dan juga Chown serta
-Chmod g+w filename
1.pertama kita buat terlebih dahulu folder baru dan juga group baru dengan perintah mkdir dan groupadd

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%201.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%202.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%203.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%204.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%205.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%206.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%207.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%208.png)

2.Jika sudah kalian bisa menambahkan user sesuai keinginan kalian dengan perintah adduser

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%209.png)

3.Setelah sudah maka kita bisa menyaring user ke grup sesuai keinginan kita

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2010.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2011.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2012.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2013.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2014.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2015.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2016.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2017.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2018.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2019.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2020.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2021.png)

4.Jika sudah maka kalian bisa memasukkan perintah seperti ini dengan perintah cd/etc/group

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2023%20bener.png)

5.Jika sudah kita bisa memasukkan ke dalam salah satu folder dengan perintah cd dan buatlah file ke dalam folder tersebut

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2024.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2025.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2026.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2027.png)

6.Kemudian kita mencoba perintah chmod pada laporan fauzan.txt

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2029.png)

7.Jika sudah kita akan memberikan akses write pada group yang sama dengan perintah g+w

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2029%20bener%20bgt.png)

8.Jika berhasil maka akan terlihat pada gambar dibawah,dimana tertulis r-- menjadi rw- pada bagian tengah

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2030.png)

9.Setelah itu kalian bisa memberi akses kepemilikan terlebih dahulu pada file yang kita berikan chmod tadi dengan perintah chwon

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2031.png)

10.nah jika sudah maka dalam user yang berada didalam group yang sama sudah bisa mengakses write

-chmod g-wx filename

1.Pertama tama kita masuk terlebih dahulu ke folder yang filenya ingin kita berikan permission

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2032.png)

2.Lalu kita berikan terlebih dahulu akses kepemilikan pada file yang ingin kita berikan

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2033.png)

3.Disini kita akan dahlu memberi chmod g+wx yang berarti memberikan akses write dan execute pada group supaya nanti bisa tahu perbedaan antara g+wx dan g-wx

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2034.png)

4.Lalu disini baru kita gunakan perintah chmod g-wx,yang berarti adalah mengurangi hak akses write dan execute dan kita lihat bahwa tulisan wx nya terhapus

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2035.png)

5.Setelah itu kita coba lakukan ujicoba apakah user dalam satu group masih bisa mengakses

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2036.png)

bisa dilihat bahwa user rizqy tidak dapat menulis karena permissionya yang diberikan kepada user satu group hanya memiliki akses read

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2037.png)

6.Sedangkan user naufal masih bisa mengakses karena dialah yang membuat file tersebut dan bisa menulis dalam file tesebut

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2038.png)

dan akan seperti ini hasilnya

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2039.png)

-chmod o+w filename

1.Pertama kita masuk terlebih dahulu ke folder file yang ingin kita berikan chmod

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2040.png)

2.Jika sudah masuk kedalam folder tersebut maka langkah yang ke 2 kita akan memeberikan akses chwon terlebih dahulu

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2040.png)

3.Jika sudah maka kita beri perintah chmod o+w yang berarti kita akan beri akses write pada other atau orang lain yang berbeda dalam group dan user yang juga bukan didalam group

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2041.png)

4.setelah itu maka kita coba user dari group yang berbeda untuk mengakses file yang telah kita berikan chmod apakah user tersebut bisa mengakses write

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2042.png)

jika kita mendapatkan tulisan seperti ini maka user tersebut diberikan akses write

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2043.png) 

5.Sekarang jika kita coba apakah user didalam satu group yang sama dapat mengakses juga atau tidak

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2044.png)

jika sudah maka kita lihat bahwa tidak bisa mengakses sama sekali karena kita tidak dapat permission dari user 

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2045.png)

-chmod o-rwx foldername

1.Pertama kita ketik perintah ls-lah untuk melihat isi folder dan kita akan memilih folder dan kita akan memilih TKJ_4 untuk diberikan chmod

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2046.png)

2.Disini kita akan melihat menggunakan chmod o-rwx pada folder TKJ_4 dan kita melihat bahwa bagian other akses read,write dan execute telah terhapus

![](https://github.com/daffaraifanza/Prakerin/blob/main/ss%2047.png)

kesimpulan:
-setiap file memiliki akses permissionya masing masing yang dibagi 3 yaitu:user,group,other
-tanda + itu memilik arti membuat atau menambahkan akses
-tanda - memiliki arti mengurangi akses
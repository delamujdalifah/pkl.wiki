Assalamualaikum warahmatullahi wabarakatuh 
kembali lagi dengan saya Dela Mujdalifah, hari ini saya akan memberikan penjelasan tentang langkah-langkah konfigurasi permission pada debian. sebelum itu saya akan memberikan kegunaan dari permission.

nah, apa guna nya permission itu? permission disini akan mengatur setiap folder dan file yang ada untuk menjaga file tersebut dan hanya boleh diakses oleh user yang bersangkutan atau user yang diizinkan.

jadi didalam Linux kita aka menemukan 3 jenis atau kelas yang berbeda yaitu: 
> Owner: user yang membuat atau memiliki file/direktori tersebut.
> Group Owner: semua user yang masuk dalam grup sama dengan owner 
> Others: semua user selain owner dan grup owner setiap file dan folder diberikan permission yang berbeda terhadap ketiga kelas diatas 

perintah atau permission yang diberikan linux terhadap user meliputi: 
> R/Read: kemampuan agar user bisa melihat isi dari file tersebut 
> W/Writer: kemampuan agar user bisa menulis dan mengubah file tersebut
> X/Execute: Kemampuan agar user bisa menjalankan file tersebut Misalnya untuk Owner mendapat akses “R,W,X”, sedangkan untuk Group mendapat akses “R,X”, dan terakhir untuk Others hanya mendapat akses “R”. Artinya Owner bisa melihat file, mengubah file, dan menjalankan file tersebut. Lain halnya dengan Group yang hanya bisa Melihat dan Menjalankan File tersebut. Atau Other yang hanya bisa melihat saja tanpa bisa melakukan apapun

CHMOD Chmod adalah perintah yang digunakan untuk merubah hak akses atau permission dari suatu file atau folder.

langkah-langkah:

1. pertama kalian buat sebuah directory dengan perintah mkdir(namafile) lalu kalian lihat didaftar direktorinya dengan **perintah ls -lah**

![](https://1.bp.blogspot.com/-CJQaQpVN2CE/YDTwe7WxkBI/AAAAAAAABMY/3dSV5r5H_5IEJwH4_TRZ_lh1xYgGoSYtQCLcBGAsYHQ/s743/Screenshot_1.png)

2. lalu masuk ke directori yang sudah kalian buat dengan **perintah cd (namafile)** dan buat file baru dengan **perintah touch (namafile).txt**

![](https://1.bp.blogspot.com/-Mz7lS4BJPOA/YDTwjQ1uSlI/AAAAAAAABM8/2JSt91PWdCcj4SGkmpxD0d3YOkgfY1W2QCLcBGAsYHQ/s465/Screenshot_2.png)

3. setelah itu gunakan user yang kedua menggunakan **perintah su (user)** lalu masuk ke directory yang sudah di buat

![](https://1.bp.blogspot.com/-HsZwjNve9_8/YDTwpkiygpI/AAAAAAAABNo/Ab1dhggUrnIxNKaQCpRXbYjKUWzIpXM0wCLcBGAsYHQ/s324/Screenshot_3.png)

4. kemudian kalian buat sebuah file baru dengan **perintah touch (namafile).txt**
bisa dilihat permission denied karena permission untuk other hanya read dan excute.

![](https://1.bp.blogspot.com/-63i6yzvpNCE/YDTwvyJoYTI/AAAAAAAABOU/WYkj1GOrLhwBu6Cn1xEbv1Eu6GpuU4YWwCLcBGAsYHQ/s606/Screenshot_4.png)

5. dan gunakan lagi user yang pertama menggunakan **perintah su (user) dan cd.. ** untuk keluar directory

![](https://1.bp.blogspot.com/-EB0T-PEgryY/YDTwxB76DSI/AAAAAAAABOg/B708D904TCIb-qu4uBEKHTWWmJfGfV8hgCLcBGAsYHQ/s453/Screenshot_5.png)

lalu kalian masuk **perintah ls -lah** untuk melihat daftar direktori

![](https://1.bp.blogspot.com/-uRET4Lo2dzE/YDTwxt7Yt1I/AAAAAAAABOk/MRn4eMYtPgMYXvRWoNrzG_8yG6MIokWpQCLcBGAsYHQ/s761/Screenshot_6.png)

kemudian kalian coba lah berikan permission menggunakan metode numbering

METODE NUMBERING

Untuk Owner : r w - (read & write)
Untuk Group : r - - (read)
Untuk Others : r - -(read) Permission dalam linux bisa digambarkan notasi abjad R,W,X dan bisa digambarkan juga dengan Angka : 0 = no permission 1 = — x = execute 2 = -w- = write 3 = -wx = write & execute 4 = r — = read 5 = r-x = read & execute 6 = rw- = read & write 7 = rwx = read, write & execute Dasar dari Notasi angka diatas adalah berikut agar lebih mudah dihafal : r (read) — 4 w (write) — 2 x (execute) — 1 artinya semisal anda ingin menggunakan hak akses r,w,x maka tinggal tambahkan saja 4+2+1 = 7 sedangkan misalnya anda ingin akses r,w maka tinggal tambahkan juga 4+2 = 6 Setelah mengetahui dasar diatas, mari kita coba mengubah file tadi untuk merubah permission write untuk other
di gambar diatas bisa kalian lihat, sebelum di ubah file tersebut memiliki permission drwxr-xr-x lalu akan diubah menjadi drwxr-xrwx Penjelasanya adalah sebagai berikut, 757 merupakan pecahan dari : 1+2+4=7 jika diterjemahkan rwx untuk Owner 1+0+4=5 jika diterjemahkan r-x untuk Group 1+2+4=7 jika diterjemahkan rwx untuk Others Oleh karena itu kita tulis chmod 757

masukkan **perintah chmod -R 757 (namafile)** untuk merubah permission write untuk other nya lalu kalian masukkan **perintah ls -lah** untuk melihat daftar direktori, maka akan berubah menjadi **drwxr-xrwx**

![](https://1.bp.blogspot.com/-E_gyfFam1OI/YDTwyBVp-GI/AAAAAAAABOo/Fs_c9Rv-TwAgWSQ5jFPe5NNaWmQGG0z1QCLcBGAsYHQ/s747/Screenshot_7.png)

6. lalu gunakan user yang kedua dengan **perintah su (namafile)** lalu masukkan **perintah cd (namafile)** 

![](https://1.bp.blogspot.com/-d_l_ewO7lss/YDTwyMTdj4I/AAAAAAAABOs/c0IWg6TiqBQu7KLXmr6bg2exVHPQ4T7ywCLcBGAsYHQ/s442/Screenshot_8.png)

lalu masukkan **perintah touch (namafile).txt** untuk membuat filenya lalu kalian masukkan ** perintah ls -lah** untuk melihat daftar direktori

![](https://1.bp.blogspot.com/-Njt_ZhmY5Og/YDTwzXRCyGI/AAAAAAAABO0/_fpBc5SE83U1NuZOGuwkavoWW7-yOj_EQCLcBGAsYHQ/s663/Screenshot_9.png)

7. setelah itu kalian ubah file yang di buat oleh user pertama dan kita masukkan **perintah ls -lah** untuk melihat daftar direktorinya

![](https://1.bp.blogspot.com/-DvudiezmRME/YDTwetMKqvI/AAAAAAAABMU/pxkaAmzOuds7HshYS6HceW-VNPlQw81HQCLcBGAsYHQ/s666/Screenshot_10.png)

lalu kalian masukkan **perintah nano (namafile).txt** untuk mengedit teksnya, dan bisa dilihat bahwa filenya unwritable 
kalian coba masukkan teksnya

![](https://1.bp.blogspot.com/-TSqGSfmgNhA/YDTweW1TplI/AAAAAAAABMQ/3nW5BlgBeA0g9JeLFCB0LbKh3DmLxPwBACLcBGAsYHQ/s828/Screenshot_11.png)

habis itu kalian save dengan cara ctrl+x lalu pilih y dan enter

![](https://1.bp.blogspot.com/-ZZC4Jc9oNVI/YDTwfxaQDaI/AAAAAAAABMc/pOTv1ysoURIpLREZ_NX6ZTJDM-3t1FT-QCLcBGAsYHQ/s780/Screenshot_12.png)

8. kemudian kalian masukkan user pertama dengan **perintah su (user)**

![](https://1.bp.blogspot.com/-I2H_aEdT0QA/YDTwhMa9MbI/AAAAAAAABMk/ap39CDmQRJQOLSXIMBlo1qCgnbtlzCXzACLcBGAsYHQ/s521/Screenshot_13.png)

kalian masukkan **perintah ls -lah** untuk melihat daftar direktorinya

![](https://1.bp.blogspot.com/-_2fJlI8H5gc/YDTwgAajftI/AAAAAAAABMg/SVtZ6pazAYEktLVMvZu_p1cSj_Lc8enZgCLcBGAsYHQ/s745/Screenshot_14.png)

setelah itu kalian coba berikan permission menggunakan metode symbol

METODE SYMBOL

Symbol untuk operation (+) : Untuk menambahkan permission (-) : Untuk mengurangi permission (=) : Untuk menambah permission dan menimpa permission yang sebelumnya

Symbol untuk tingkatan (u) : Owner dari file (g) : Users yang merupakan anggota grup (o) : Semua pengguna lain (a) : Semua user, (owner,grup dan other)

Contoh:

chmod g+w filename untuk menambah permission write pada grup
chmod g-wx filename untuk mengurangi permission write pada grup dan hapus izin eksekusi
chmod o+w filename untuk menambah permission write pada semua pengguna lain
chmod o-rwx foldername untuk mengurangi permission read, write, dan execute pada semua pengguna lain

Lalu kita masukkan perintah chmod o+w (namafile).txt untuk menambah permission write pada semua pengguna lain (other) dan masukkan perintah ls -lah untuk melihat daftar direktorinya

![](https://1.bp.blogspot.com/-2e9P87_Ro0Q/YDTwhIX5-aI/AAAAAAAABMo/-MkyoqmJTrcFXnWUi2ysGfSL--5USqG3ACLcBGAsYHQ/s743/Screenshot_15.png)

9. lalu kalian masuk ke user kedua dengan **perintah su (user)
**
kalian masukkan **perintah nano (namafile).txt**


kalian coba ubah file nya dengan memasukkan teks

![](https://1.bp.blogspot.com/-dfjL1kashWM/YDTwh6bc47I/AAAAAAAABMs/xqp1C8OCxI4N9SSiEVT2gAhebxWPPd3RACLcBGAsYHQ/s819/Screenshot_16.png)

lalu kalian save dengan cara ctrl+x pilih y lalu enter.

![](https://1.bp.blogspot.com/-yIv26ewAVjw/YDTwijCQesI/AAAAAAAABM0/J12pzKIvISs_WDmF86D9Y5byHpkd-NfGwCLcBGAsYHQ/s789/Screenshot_17.png)

setelah itu lakukan pengecekan menggunakan **perintah cat (namafile).txt** maka teks nya nanti akan berubah.

![](https://1.bp.blogspot.com/-D8zq2KKdv_g/YDTwit8BHnI/AAAAAAAABMw/JmrJfqEhKkwZWEwJGds7-NTyIDGsNUFKwCLcBGAsYHQ/s469/Screenshot_18.png)


**CHGRP**

**CHGRP** merupakan perintah untuk mengubah kepemilikan grup file

1. yang pertama kalian buatlah suatu directory menggunakan **perintah mkdir(namafile)** lalu lihat lah daftar direktorinya dengan **perintah ls -lah**

![](https://1.bp.blogspot.com/-k4UuLzdU32o/YDTwjEFDnmI/AAAAAAAABM4/MnmvXWkI5X8cbFCldGHIRpQcVewkR99OACLcBGAsYHQ/s757/Screenshot_19.png)

2. setelah itu kalian buatlah sebuah grup dengan **perintah addgroup (namafile)
**

![](https://1.bp.blogspot.com/-fs7eR-a8mYc/YDTwj7xwUzI/AAAAAAAABNA/2CAqa2Jl2tUyfb3kwrzPZJPjj0kbzTQPQCLcBGAsYHQ/s510/Screenshot_20.png)

3. kalian buat sebuah user untuk di masukan kedalam group menggunakan **perintah adduser (user)** lalu masukkan password lalu enter dan pilih y serta cek lah apakah ada user tersebut di dalam grup

![](https://1.bp.blogspot.com/-pVz3U7jNBRc/YDTwktr5ZTI/AAAAAAAABNE/qKG4oGyH-TwdjDgzclsk7_xJuGhwNzgMwCLcBGAsYHQ/s651/Screenshot_21.png)

![](https://1.bp.blogspot.com/-GNTFVqP5Iwk/YDTwk-il8cI/AAAAAAAABNI/2TvUM5962gobas_RnSfvetioZsd4Ey4qwCLcBGAsYHQ/s622/Screenshot_22.png)

lalu kalian masukkan user ke grup menggunakan **perintah usermod -a -G (namafile) (user)
**

![](https://1.bp.blogspot.com/--RwxvQLHXIg/YDTwk7AYX6I/AAAAAAAABNM/CylbNeS3MT0XoP6EknPjGt34j0wSvId6gCLcBGAsYHQ/s655/Screenshot_23.png)

lalu kalian cek apakah ada user tersebut di dalam grup dengan **perintah cat /etc/group**

![](https://1.bp.blogspot.com/-jXk6Bh2qFUM/YDTwl0o3c2I/AAAAAAAABNQ/F_nIFXVLF-kbLPLJVDksze6ztRDQwo2BwCLcBGAsYHQ/s707/Screenshot_24.png)

4. setelah itu kalian masukkan **perintah ls -lah** untuk melihat daftar direktori

![](https://1.bp.blogspot.com/-O1UzW7g_zL4/YDTwmgg_1mI/AAAAAAAABNU/O708qSGLWm4kVkPRwbTL2tc9HwSwhp7ZwCLcBGAsYHQ/s757/Screenshot_25.png)

lalu kita ubah kepemilikan grup directori dengan **perintah chgrp (namafile) (namafile)** dan masukkan **perintah ls -lah** untuk melihat daftar direktori

![](https://1.bp.blogspot.com/-Rfreu-Avs7k/YDTwmqRQVTI/AAAAAAAABNY/0x_tgEGczkAL2Qv06cYw9Owkr-cQg_mVwCLcBGAsYHQ/s770/Screenshot_26.png)

5. lalu kalian pindah ke user yang sudah di buat menggunakan **perintah su (user)** setelah itu masuk ke directory yang sudah di buat menggunakan **perintah cd (namafile)**

![](https://1.bp.blogspot.com/-AveU2hMv2Hw/YDTwn7o3e1I/AAAAAAAABNc/JGskbGk6wXozMSD_qaGfBzQyFvK5q1aBwCLcBGAsYHQ/s473/Screenshot_27.png)

kalian buatlah sebuah file baru menggunakan **perintah touch (namafile).txt** bisa dilihat permission denied ini dikarenakan kita belum memberikan permission untuk grup

![](https://1.bp.blogspot.com/-ZtrJqdg7dTI/YDTwnyYw5cI/AAAAAAAABNg/0DDmObb3MdcsaSAPoLbSVOglXnEB1lJowCLcBGAsYHQ/s623/Screenshot_28.png)

6. lalu kalian ganti lagi usernya menjadi user pemilik directory dengan **perintah su**

![](https://1.bp.blogspot.com/-_NpXPYaz_4Q/YDTwobIHeDI/AAAAAAAABNk/oCI70237M30khyQqRnEkFxAkd4PF89MzwCLcBGAsYHQ/s472/Screenshot_29.png)

lalu kalian masukkan **perintah ls -lah** untuk melihat daftar direktori

![](https://1.bp.blogspot.com/-tpbWEKpk9do/YDTwptt4ZRI/AAAAAAAABNs/EGIju3aMOyAFrdtiVX-VhtoL8vBzoj1twCLcBGAsYHQ/s775/Screenshot_30.png)

setelah itu kalian masukkan **perintah chmod g+w (namafile)** untuk menambah permission write pada grup dan masukkan **perintah ls -lah** untuk melihat daftar direktori

![](https://1.bp.blogspot.com/-UcqM98EVJy8/YDTwpyXqLPI/AAAAAAAABNw/5IZUCIIYrFcDUIYGq1utMlFsbzG6WAVzACLcBGAsYHQ/s759/Screenshot_31.png)

7. lalu kalian masukkan lagi user yang ada digrup dengan **perintah su (user)** lalu masuk ke directori yang sudah dibuat dengan **perintah cd (namafile)**

![](https://1.bp.blogspot.com/-H6JPOROFWAE/YDTwq5tJ11I/AAAAAAAABN0/cRPLfKZYLFALOfxnASfDyLynlJ4ImysCQCLcBGAsYHQ/s462/Screenshot_32.png)

cobalah untuk membuat file menggunakan **perintah touch (namafile).txt** lalu kalian masukkan **perintah ls -lah** untuk melihat daftar direktori

![](https://1.bp.blogspot.com/-aVfzHmRNESo/YDTwrnZSweI/AAAAAAAABN4/zqP8BYYosEsJ1VrG6kgXbOD-qbKEF_n6wCLcBGAsYHQ/s690/Screenshot_33.png)

lalu kalian masukkan ** perintah su (user)** untuk masuk ke user yang kedua lalu buat file dengan **perintah touch (namafile).txt** lalu masukkan **perintah ls -lah** untuk melihat daftar direktori

![](https://1.bp.blogspot.com/-Z89jskVM8Z0/YDTwrrdD0uI/AAAAAAAABN8/DPb1MGjIQ3UCMH9vccz4xUVo8ZoFAeWMACLcBGAsYHQ/s690/Screenshot_34.png)

8. setelah itu kalian coba buat file dengan user lain yang tidak termasuk ke dalam grup menggunakan **perintah su (userlain)** lalu buat filenya dengan **perintah touch (namafile).txt**
bisa dilihat permission denied itu di karena kan permission tidak diizinkan

![](https://1.bp.blogspot.com/-sPsHOefNjAE/YDTwsFE7RnI/AAAAAAAABOA/75c3vnSwpqcql5WKSRbNiAJl85rryYC0wCLcBGAsYHQ/s598/Screenshot_35.png)

**CHOWN**

Chown: merupakan perintah untuk mengubah kepemilikan dari directory

1. pertama kalian gunakan user yang bukan pemilik dari suatu folder menggunakan **perintah su (user)** dan masukkan **perintah cd ..** untuk keluar directory

![](https://1.bp.blogspot.com/-O8BoYCYq2rk/YDTwtMN4TcI/AAAAAAAABOE/XQU_kpQiC0Ad7Z06rux1nY6Ri0j4eXA5gCLcBGAsYHQ/s518/Screenshot_36.png)

lalu kita masukkan **perintah ls -lah** untuk melihat daftar direktori, dan bisa dilihat kepemilikannya root

![](https://1.bp.blogspot.com/-4GDSp9NJQDk/YDTwtojGpoI/AAAAAAAABOM/GZtShgZhas4q1_bwZOAS9Z_IrpuDV6nqgCLcBGAsYHQ/s774/Screenshot_37.png)

2. setelah itu kalian ubah lah kepemilikannya menjadi chown menggunakan **perintah chmod 755 (namafile)**
bisa dilihat permission chown tidak bisa dilakukan itu dikarena kan user yang saya gunakan bukan user pemilik dari directory tersebut

![](https://1.bp.blogspot.com/-XMketknlzBU/YDTwttUdZrI/AAAAAAAABOI/0VJACZAtTAo2IzieiUdzbof6pky0aj_MwCLcBGAsYHQ/s800/Screenshot_38.png)

3. gunakan lah user yang memiliki kepemilikan directory menggunakan **perintah su** lalu kalian ubah kepemilikannya menjadi user yang diinginkan dengan **perintah chown (user) (namafile)** dan masukkan **perintah ls -lah** untuk melihat daftar direktori
bisa dilihat kepemilikan nya sudah di ubah

![](https://1.bp.blogspot.com/-UWqNM7oT_nA/YDTwuXLX8BI/AAAAAAAABOQ/pUzULXTvLqAScWkBn2uWnWXv0howNkIPQCLcBGAsYHQ/s763/Screenshot_39.png)

4. lalu kalian tes menggunakan user yang tadi kepimilikan nya di ubah dengan **perintah su (user)** dan masukkan **perintah ls -lah** untuk melihat daftar direktori

![](https://1.bp.blogspot.com/-Q-1mJmSRpS0/YDUkBKTtcJI/AAAAAAAABPQ/MdDRfb-rldcRktMYwcKFoyZ771CNyvg8gCLcBGAsYHQ/s766/Screenshot_40.png)

kemudian kalian lakukan **perintah chmod 755 (namafile)** dan masukkan **perintah ls -lah** untuk melihat daftar direktori

bisa kalian lihat kepemilikannya sudah berubah dan sudah bisa melakukan chmod terhadap directory.

![](https://1.bp.blogspot.com/-gHusm3nb5v0/YDUkqz9OTcI/AAAAAAAABPY/qE-cpSk4_RkvQhXZbi5hl0nY0KJU4gENACLcBGAsYHQ/s766/Screenshot_41.png)
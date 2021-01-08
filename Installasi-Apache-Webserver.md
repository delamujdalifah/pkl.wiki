1. Pertama kalian login terlebih dahulu ke debian kalian

![](https://1.bp.blogspot.com/-UPvW8diOwqg/X_g-EeFf-KI/AAAAAAAAA0k/-WSp030i0J8117fyL4nSFbH7UXge2j8QgCLcBGAsYHQ/s591/68747470733a2f2f312e62702e626c6f6773706f742e636f6d2f2d4e367377304c743459684d2f585f525267536c38694a492f41414141414141414259412f7672637a545a75674c4d556c56496f71772d414a34744b6b5570513441626c6f51434c63424741735948512f733539312f53.png)

Dan cek ip menggunakan perintah **ip a**

![](https://1.bp.blogspot.com/-ZpEnZ3bVZKU/X_g6NZqTrwI/AAAAAAAAAzc/Xz6FmqRWT4woIK0UPBfhfSsKMk0_vsmTwCLcBGAsYHQ/s802/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.42%2B%25281%2529.jpeg)

2. Pastikan terlebih dahulu apakah jaringan nya sudah tersambung atau belum, menggunakan perintah ping google.com

![](https://1.bp.blogspot.com/-zedIZVmUYe8/X_g6MeQq8eI/AAAAAAAAAzM/irnUQpVcnzowICRNv2Qq7nd3aWyyvYVNACLcBGAsYHQ/s524/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.40%2B%25281%2529.jpeg)

3. Lalu kalian install packet apache web server menggunakan perintah apt install apache2 -y

![](https://1.bp.blogspot.com/-fIC3tCJbvi4/X_g48bp-CII/AAAAAAAAAy0/glpeox6NyI4onz9ONHOV5G2PFVYrCTmFgCLcBGAsYHQ/s769/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.38.jpeg)

Dan kalian tunggu sampai installasi nya selesai.

4. Jika installasi sudah selesai, kalian masukkan perintah systemctl status apache2 

![](https://1.bp.blogspot.com/-VC8VJ3j4eYU/X_g6NrrpA0I/AAAAAAAAAzk/vH8T1Z8NHlYDkQpKC4ll6kLHR1RtP4dpwCLcBGAsYHQ/s801/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.42.jpeg)

5. Kemudian kalian buka browser lalu ketik alamat IP Server kalian, untuk memverifikasi bahwa semuanya berfungsi dengan benar. Dan lihat hasilnya jika seperti pada gambar dibawah maka kita akan dibawa ke halaman awal default apache.

![](https://1.bp.blogspot.com/-1jCIfuAjy1A/X_g48fak9NI/AAAAAAAAAy8/DyUqrY4WfZA2C5yM2alXJEo-9dSgiz1cACLcBGAsYHQ/s1280/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.38%2B%25281%2529.jpeg)

6. Lalu kalian masuk kedalam folder apache degan perintah cd /etc/apache2, kemudian kalian masukkan perintah ls -lah

![](https://1.bp.blogspot.com/-oYcR1NP6m-Y/X_hEdq0i1JI/AAAAAAAAA0w/jmp74_kzznwXTruRvTLBRELTQhxYSvshQCLcBGAsYHQ/s466/68747470733a2f2f312e62702e626c6f6773706f742e636f6d2f2d5032485156676c514367412f585f5252696b37683553492f41414141414141414259732f3144735f43434b544f6749456a39647a4b71766f5f497a2d745a75366c325f4267434c63424741735948512f733436362f53.png)

7. Setelah itu, kalian jangan lupa untuk masuk juga kedalam folder yang lainnya dengan perintah cd sites-available dan gunakan perintah ls -lah

![](https://1.bp.blogspot.com/-7t3L4hQ9a7o/X_g72PbwGlI/AAAAAAAAA0Q/EsXoOYJbmfclvHkh5BBeN9FtfYU8-4cuQCLcBGAsYHQ/s479/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.44.jpeg)

8. Masukkan perintah less 000-default.conf untuk menampilkan konten file atau output dari suatu perintah dalam halaman 000-default.conf

![](https://1.bp.blogspot.com/-W5l3ki9B5Ow/X_g6NFbXpMI/AAAAAAAAAzY/0uy5SLPZ_GM1iGyatQ3ohAFdjw_lmSewgCLcBGAsYHQ/s660/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.41.jpeg)

9. Masukkan juga perintah less default-ssl.conf untuk menampilkan konten file atau output dari suatu perintah dalam halaman default-ssl.conf

![](https://1.bp.blogspot.com/-EGsX7zdA1iI/X_g6Nvdos-I/AAAAAAAAAzg/IuNSSAYhSto6HsTHqB7tMB3MyEhywzO7wCLcBGAsYHQ/s525/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.42%2B%25282%2529.jpeg)

Inilah tampilannya :

![](https://1.bp.blogspot.com/-VLzfyTft45o/X_g71F-m3XI/AAAAAAAAA0M/cW4M-6VLP4IOZL1ecYmbSjYRBYK56MJ8ACLcBGAsYHQ/s698/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.43.jpeg)

10. Setelah itu kita keluar dari folder sites-available dengan perintah cd .. lalu masukkan perintah ls -lah untuk menampilkan seluruh file nya.
 
![](https://1.bp.blogspot.com/-iW6vjrdfrys/X_g71EkReNI/AAAAAAAAA0I/r6FaIKukwU8euUud5Px6Fi8Nx3Tcs2xjgCLcBGAsYHQ/s466/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.43%2B%25281%2529.jpeg)

11. Selanjutnya kalian masukkan kedalam folder sites-enbaled dengan menggunakan perintah cd sites-enabled dan gunakan perintah ls -lah.

![](https://1.bp.blogspot.com/-a-05gMYptsI/X_g70wzYaxI/AAAAAAAAA0E/jmID_gaau2kMJ6vUby9T4EXFyJSEForGQCLcBGAsYHQ/s784/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.44%2B%25281%2529.jpeg)

12. Terakhir lihat lah isi file 000-default.conf menggunakan perintah cat 000-default.conf

![](https://1.bp.blogspot.com/-9kCVQhoP5SY/X_g6MVYuIsI/AAAAAAAAAzQ/Ik9KF3OoLzAXJ7Uy4kzxB0sMbiqXrGmZQCLcBGAsYHQ/s671/WhatsApp%2BImage%2B2021-01-08%2Bat%2B17.24.40.jpeg)
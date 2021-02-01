Assalamualaikum warhmatullahi wabarakatuh, kembali lagi dengan saya Dela Mujdalifah. kali ini saya akan menjelaskan langkah-langkah konfigurasi FTP server. mari kita simak penjelasan dibawah ini :  

FTP server, FTP adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user akan dapat mengirimkan file komputer atau mengirim file ke server.
setelah itu kita lanjut ke langkah-langkah nya

langkah-langkah : 
1. yang pertama kita setting dulu network nya pada adapter 1 dan 2 dengan Bridged Adapter 

![](https://1.bp.blogspot.com/-RjxUG6ar_wM/YBdwwQuSixI/AAAAAAAAA6w/9ze517XS4Bo3ECJxiyoCizmYHb-4GB38wCLcBGAsYHQ/s923/Screenshot_1.png)

2. lalu login ke debian 

![](https://1.bp.blogspot.com/-s3M20ooU3JM/YBdwy554FFI/AAAAAAAAA7U/hhOiIuPsPzMrTIF3FbjTQEphG8lILYYYwCLcBGAsYHQ/s669/Screenshot_2.png)

3. lalu masuk perintah **ip a** untuk melihat settingan ip address pada server 

![](https://1.bp.blogspot.com/-BlweCylnjsM/YBdwzIg1O8I/AAAAAAAAA7Y/WNN9LSlGKKoht4isfAdHRJJLHRFQKjBGACLcBGAsYHQ/s948/Screenshot_3.png)

4. setelah itu masukkan perintah: **apt-get update** 
untuk mengunduh paket dari repository nya

![](https://1.bp.blogspot.com/-rnvnT8Ni4oU/YBdwzZc6aQI/AAAAAAAAA7c/LQ0xknkKVVAWNDfrt_d0S-ZSoxlxGGsCgCLcBGAsYHQ/s1150/Screenshot_4.png)

5.lalu masukkan perintah: **apt-get install proftpd** 
untuk menginstall proftpd nya.

![](https://1.bp.blogspot.com/-RCmZ5mH6CSQ/YBdwzVzdiPI/AAAAAAAAA7g/0aayWAYo2g8LO8Dtg-Am0DKevS_cCSKdwCLcBGAsYHQ/s1239/Screenshot_5.png)

6. masukkan perintah: **proftpd -v**

![](https://1.bp.blogspot.com/-3OW77E-JEkI/YBdwzi7sfuI/AAAAAAAAA7k/NpDL0M2mpgI2a5jdoSWKKmsH2AP7zT7xACLcBGAsYHQ/s333/Screenshot_6.png)

7. kemudian masukkan perintah: **cd /etc/proftpd** 

![](https://1.bp.blogspot.com/-4tbjt07wiow/YBdwz2XhRoI/AAAAAAAAA7o/GmkHjXxOo9AOsGBVmCn7RvY1J_WmE9wIACLcBGAsYHQ/s368/Screenshot_7.png)

8. setelah itu tambahkan user dengan perintah: **adduser (nama user)** lalu masukkan password dan enter lalu pilih y

![](https://1.bp.blogspot.com/-Mh_vReCOfyU/YBdw0Pv6GiI/AAAAAAAAA7s/mDaARVx4ycIFNM7uOcq0ZYjj9-biBP0AwCLcBGAsYHQ/s475/Screenshot_8.png)

9. masukkan perintah: **mkdir ftpserver(nama user)** 
untuk membuat file pada direktori

![](https://1.bp.blogspot.com/-sO-BExb5RN0/YBdw0AxX0XI/AAAAAAAAA7w/uxWqUFkdI642sQLBRyRn5ZaLNazjCoAiwCLcBGAsYHQ/s435/Screenshot_9.png)

10. masukkan perintah: **chmod 655 ftpserver(nama user)**

![](https://1.bp.blogspot.com/-vsqVz9H34wY/YBdwwfz44HI/AAAAAAAAA6o/6zLhHTFhG2sjQSxd_ZQ89tQLpOUIwG9fwCLcBGAsYHQ/s449/Screenshot_10.png)

11. masukkan perintah: **addgroup (nama grup)**

![](https://1.bp.blogspot.com/-iXvKY1pulNs/YBdwwbLJwRI/AAAAAAAAA6s/6-JzrhtaZEIWiAJvdilsNFBEXLiLr7OqACLcBGAsYHQ/s388/Screenshot_11.png)

12. lalu kalian restart dengan menggunakan perintah **systemctl restart proftpd** 

![](https://1.bp.blogspot.com/-Jk8pZXUvNCU/YBdww7NhztI/AAAAAAAAA60/ajkyqvi8RJUe4M75GnUOsSWJyItqQ90cACLcBGAsYHQ/s481/Screenshot_12.png)

13. masukkan perintah: **systemctl status proftpd** 

![](https://1.bp.blogspot.com/-LcAt-d1ie-I/YBdwxMts78I/AAAAAAAAA64/HyJUPXV21XwXwyTfGMfH0xvXxqsU7h8tgCLcBGAsYHQ/s757/Screenshot_13.png)

PENGUJIAN : 

14. pertama kalian buka terlebih dahulu WinSCP ang sudah kalian install untuk melakukan pengujian, lalu login dengan memasukkan ip, username dan password, jangan lupa kalian ubah port menjadi 21.

![](https://1.bp.blogspot.com/-n_VPSrcjN8I/YBdwxe-lZXI/AAAAAAAAA68/OFHrI15bDBY0onYTq4sc7pj4INd7pxduwCLcBGAsYHQ/s628/Screenshot_14.png)

15. lalu coba transfer file nya.

![](https://1.bp.blogspot.com/-LBV7R4Ehywc/YBdwxqPVstI/AAAAAAAAA7A/tFkmF7gD-9wNlMs8AWcAxcSsQvvsXWJmACLcBGAsYHQ/s1076/Screenshot_15.png)

16. setelah itu masuk ke browser untuk mendownload file nya, kita masukkan alamat ip: // alamat ip lalu kita akan diminta untuk login dengan memasukkan username dan password

![](https://1.bp.blogspot.com/-mfnvtJ0bxQo/YBdwx34omAI/AAAAAAAAA7E/qMe9ZY1_7G87JHipqtsegCAvR2VQeWohwCLcBGAsYHQ/s1074/Screenshot_16.png)

17. dan kita coba klik file nya maka otomatis ke download.

![](https://1.bp.blogspot.com/-8bpHqDUIE0c/YBdwx4KOUwI/AAAAAAAAA7I/dwkvLbR8pM4F4zfPVodqOSmcyP2QyyvsQCLcBGAsYHQ/s894/Screenshot_17.png)

![](https://1.bp.blogspot.com/-hslHnFKESaI/YBdwyVXPJLI/AAAAAAAAA7M/1pYqifR79GU69I1vfnlmwgZERVJsPqXtwCLcBGAsYHQ/s428/Screenshot_18.png)

![](https://1.bp.blogspot.com/-fYcN8_pxqNI/YBdwy7LNeuI/AAAAAAAAA7Q/4YmmDjbQEi8sRfXo1ORia5B8KxT33-wewCLcBGAsYHQ/s1322/Screenshot_19.png)
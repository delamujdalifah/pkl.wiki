assalamualaikum warahmatullahi wabarakatuh, dengan saya Dela Mujdalifah. kali ini saya ingin menjelaskan tentang subnetting. mari kita simak penjelasan dari saya dibawah ini.

IP Address merupakan singkatan dari Internet Protokol (Protokol Internet), sedangkan address adalah alamat. Jika digabungkan kita akan mendapatkan alamat Protokol Internet.

IP Address berfungsi sebagai alamat dari alat dijaringan tersebut, jika kalian membuat suatu jaringan yang terhubuang antara banyak alat. Setiap alat tersebut harus memiliki alamat yang dituju sehingga alat-alat tersebut terhubung dengan internet. Jika tanpa IP Address jaringan tersebut tidak akan bisa mengindentifikasi alat kalian dan alat tersebut akan dianggap mati oleh jaringan.

Subnet Mask, sebenarnya IP Address dan Subnet Mask memiliki peran yang tidak jauh berbeda. keduannya berperan untuk membantu komputer dikenal oleh jaringan. Yang membuat keduanya berbeda adalah presedi-nya, IP Address dapat menunjukkan dengan persis alamat komputer sedangkan Subnet Mask menunjukkan lokasi umum dimana IP Address 

soal
a) 192.168.3.5/25
b) 192.168.5.2/26
c) 192.168.50.2/27
d) 192.168.4.1/25
e) 192.168.6.2/30
f) 192.168.10.1/26
g) 192.168.20.1/28
h) 192.168.10.1/29
i) 192.168.4.1/25
j) 192.168.15.1/29

Ditanya 
Host total, Network, Broadcast, Host Min, Host Max, Host Terpakai, Subnet Mask

1) 192.168.3.5/25
Host seluruhnya adalah 2^(32-25)=2^7=128
Network = 192.168.3.0
Broadcast = 192.168.3.127
host minimal = 192.168.3.1
Host maximal = 192.168.3.126
Host aktifnya adalah 128-2=126
Subnetmask = 255.255.255.128

2) 192.168.5.2/26
Host seluruhnya adalah 2^(32-26)=2^6=64
Network = 192.168.5.0
Broadcast = 192.168.5.63
Host minimal = 192.168.5.1
Host maximal = 192.168.5.62
Host aktifnya adalah 64-2=62
Subnetmasknya 128+64=192, jadi = 255.255.255.192

3) 192.168.50.2/27
Host seluruhnya adalah 2^(32-27)=2^5=32
Network = 192.168.50.0
Broadcast = 192.168.50.31
Host Minimal = 192.168.50.1
Host maximal = 192.168.50.30
Host aktifnya adalah 32-2=30
Subnetmasknya adalah 128+64+32=224, jadi = 255.255.255.224

4) 192.168.4.1/25
Host seluruhnya adalah 2^(32-25)=2^7=128
Network = 192.168.4.0
Broadcast = 192.168.50.127
Host minimal = 192.168.50.1
Host maximal = 192.168.50.126
Host aktifnya adalah 128-2=126
Subnetmask = 255.255.255.128

5) 192.168.6.2/30
Host seluruhnya adalah 2^(32-30)=2^2=4
Network = 192.168.6.0
Broadcast = 192.168.6.3
Host minimal = 192.168.6.1
Host maximal = 192.168.6.2
Host aktifnya adalah 4-2=2
Subnetmask adalah 128+64+32+16+8+4=252, jadi = 255.255.255.252

6) 192.168.10.1/26
Host seluruhnya adalah 2^(32-26)=2^6=64
Network = 192.168.10.0
Broadcast = 192.168.10.63
Host minimal = 192.168.10.1
Host maximal = 192.168.10.62
Host aktifnya adalah 64-2=62
Subnetmask adalah 128+64=192, jadi = 255.255.255.192

7) 192.168.20.1/28
Host seluruhnya adalah 2^(32-28)=2^4=16
Network = 192.168.20.0
Broadcast = 192.168.20.15
Host minimal = 192.168.20.1
Host maximal = 192.168.20.14
Host aktifnya adalah 16-2=14
Subnetmask adalah 128+64+32+16=240, jadi = 255.255.255.240

8) 192.168.10.1/29
Host seluruhnya adalah 2^(32-29)=2^3=8
Network = 192.168.10.0
Broadcast = 192.168.10.7
Host minimal = 192.168.10.1
Host maximal = 192.168.10.6
Host aktifnya adalah 8-2=6
Subnetmask adalah 128+64+32+16+8=248, jadi = 255.255.255.248

9) 192.168.4.1/25
Host seluruhnya adalah 2^(32-25)=2^7=128
Network = 192.168.4.0
Broadcast = 192.168.50.127
Host minimal = 192.168.50.1
Host maximal = 192.168.50.126
Host aktifnya adalah 128-2=126
Subnetmask = 255.255.255.128

10. 192.168.15.1/29
Host seluruhnya adalah 2^(32-29)=2^3=8
Network = 192.168.15.0
Broadcast = 192.168.15.7
Host minimal = 192.168.15.1
Host maximal = 192.168.15.6
Host aktifnya adalah 8-2=6
Subnetmask adalah 128+64+32+16+8=248, jadi = 255.255.255.248
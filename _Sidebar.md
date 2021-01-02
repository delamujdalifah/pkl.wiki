Pertama, setting terlerbih dahulu networknya menjadi "Bridged dan internal"
![](https://1.bp.blogspot.com/-cm18gAyOJBc/X-_xf7X7zZI/AAAAAAAAAwo/hz1SxqK1nYs_FInYyIY61bZ35ehqf9exwCLcBGAsYHQ/s707/Screenshot_1.png)

Perintah : nano /etc/apt/sources.list untuk memasukkan repository dan tambahkan tanda "#" yang sudah digaris merahi seperti gambar dibawah ini :
![](https://1.bp.blogspot.com/-Fo58PeehYsE/X-_7XcRrYJI/AAAAAAAAAyI/lCv_ZXcY31E9Co-2qTeqLgmWq-FeF5n6QCLcBGAsYHQ/s805/Screenshot_13.png)

Perintah : apt-get update untuk mengunduh paket dari repositorynya
![](https://1.bp.blogspot.com/-XRB9NNZulR0/X-_7Xg7HHUI/AAAAAAAAAyM/7YGeKPLwuPcRxtO27pPcj18oCNPSL7AOwCLcBGAsYHQ/s806/Screenshot_14.png)

Perintah : apt install isc-dhcp-server untuk menginstall DHCP server
![](https://1.bp.blogspot.com/-MegrcS32I9U/X-_7Xl0kkoI/AAAAAAAAAyQ/QAzb1UnGeSE9plvYY5NFCmfIV6lOfePowCLcBGAsYHQ/s516/Screenshot_15.png)

Lalu disable kan bridge adapternya, sehingga yang digunakan hanya "Internal network" saja
![](https://1.bp.blogspot.com/-hKhIuiJauVA/X-_x9sNh6QI/AAAAAAAAAxA/uuJL-X7Q-isDgm0YwPVsSD1qAQ8qzXieQCLcBGAsYHQ/s603/Screenshot_5.png)

Perintah : nano /etc/hosts untuk menggantikan hostname lama dengan hostname yang baru.
Disini kita ganti hostnamenya dan ganti IP Address yang sesuai pada PC/Laptop kalian
![](https://1.bp.blogspot.com/-kXiKDNiTFO0/X-_7YYyRPII/AAAAAAAAAyU/7vQiOILl5KErID43XmxAlLjMDXnaUiIQgCLcBGAsYHQ/s516/Screenshot_16.png)

Perintah : nano /etc/resolv.conf untuk membuat dns server
Lalu, kita sesuaikan lagi IP Addressnya
![](https://1.bp.blogspot.com/-aQR8OOqCL58/X-_7Y8rB_qI/AAAAAAAAAyY/6LqQzN_Hm6kDMlwT-kLTBTfjJcioXcY-wCLcBGAsYHQ/s361/Screenshot_17.png)

Perintah : nano /etc/dhcp/dhcpd.conf untuk pemberian alamat IP Address yang akan dibagikan kepada client
Cari > "A slightly different configuration for an internal subnet" pada dhcpd.conf lalu ubah subnet, range, option domain-name-server, option routers dan option broadcast-address Hilangkan tanda “#” pada awal baris dari mulai subnet sampai tutup kurung
![](https://1.bp.blogspot.com/-9euEm97eIL4/X-_yGmrul5I/AAAAAAAAAxg/UJmfdG7HIWAVrGSygtG3AewmW1DLzdJwwCLcBGAsYHQ/s717/Screenshot_8.png)

Disini saya menggunakan IP class c dengan prefix /24, berikut contohnya seperti gambar dibawah ini :
![](https://1.bp.blogspot.com/-0Bhze6ljcrU/X-_yG9tBTII/AAAAAAAAAxk/wIsNMDWyXOQtSfR0cPHINVZvRIubjA62gCLcBGAsYHQ/s647/Screenshot_9.png)

Perintah : nano /etc/default/isc-dhcp-server untuk memasukkan nama interface yang dijadikan sebagai dhcp server
Cari > "interfacesv4" ubah menjadi "enp0s3" Hilangkan tanda “#” pada awal baris tersebut . Dan tambahkan tanda "#" pada "interfacesv6"
![](https://1.bp.blogspot.com/-BtihPeGXOMg/X-_yFYTq8AI/AAAAAAAAAxU/FSnbQsWP2ts-g92st8J2WfEDchuyITFOACLcBGAsYHQ/s663/Screenshot_10.png)

Perintah : nano /etc/network/interfaces
Kita ubah IP Address, gateway dan dns-name servers sesuai PC/Laptop kalian
![](https://1.bp.blogspot.com/-kUQHhIyO3-A/X-_7Y_IRnUI/AAAAAAAAAyc/nFH-7B0e-J4hWUjwmvzb7eswIajS2Gv7gCLcBGAsYHQ/s566/Screenshot_18.png)

Perintah : /etc/init.d/networking restart untuk merestart konfigurasi dhcp server
![](https://1.bp.blogspot.com/-FAOILsInNzs/X-_yFaOkWoI/AAAAAAAAAxM/PZXr4WRSGHwfkHbGa2QMVV93Ng5IkiXewCLcBGAsYHQ/s566/Screenshot_11.png)

Untuk Pengujian Network yang digunakan yaitu "Internal Network", lalu cek pengujian dengan cara, pergi ke setting network dan bisa dilihat hasilnya IP DHCP telah diterima client
![](ttps://1.bp.blogspot.com/-YPohLFUTYLA/X-_zrzYQdoI/AAAAAAAAAx8/BBi9Gp7fWu0dvnmMt00HZWsx0MbVX1SNwCLcBGAsYHQ/s456/WhatsApp%2BImage%2B2021-01-02%2Bat%2B11.11.37%2B%25281%2529.jpeg)
Sekian materi yang saya sampaikan
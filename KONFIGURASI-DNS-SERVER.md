Assalamualaikum warahmatullahi wabarakatuh, kembali dengan saya Dela Mujdalifah. kali ini saya akan menjelaskan tentang langkah-langkah konfigurasi DNS server. sebelumnya saya akan menjelaskan terlebih dahulu mengenai DNS.

DNS, adalah sebuah system yang berfungsi menerjemahkan alamay ip ke nama domain atau sebaliknya. DNS server bertujuan agat alamat ip mudah diingat dengan ama saja ketimbang no ip yang oleh para pengguna internet.
dan ini langkah-langkahnya.

langkah-langkah:
1. yang pertam kalian setting telebih dahulu network pada adapter 1 dan 2, dengan Bridged Adapter dan internal netwrok

![](https://1.bp.blogspot.com/-p01nRT4kABs/YBeLMkElDlI/AAAAAAAAA-I/5M9ihoNatEAPXk5F8Hh6lPmg397SJg_RQCLcBGAsYHQ/s1365/Screenshot_4.png)

2. lalu login ke debian

![](https://1.bp.blogspot.com/-8bGa2ZBm3dQ/YBeLMaYUU4I/AAAAAAAAA-E/fFhg30A86qsDUgtFCYIvlFRoRo2bnPV4ACLcBGAsYHQ/s595/Screenshot_5.png)

3. lalu masukkan perintah: **apt-get update** untuk mengunduh paket dari repository nya.

![](https://1.bp.blogspot.com/-NpSxcrU3hHQ/YBeLMp3ON3I/AAAAAAAAA-M/DHRLXYghW-0jQ_OlmFYkGaMkdIL_IilAgCLcBGAsYHQ/s913/Screenshot_6.png)

4. masukkan perintah: **apt-get install bind9** untuk mengintsall DNS nya.

![](https://1.bp.blogspot.com/-5nVHpsPiIY0/YBeLNPtCRyI/AAAAAAAAA-Q/kSM4L6fGaPwR4aD9oZ-iH45YD5tibMYNACLcBGAsYHQ/s587/Screenshot_7.png)

5. masukkan perintah: **ifconfig** untuk melihat settingan IP address pada server.

![](https://1.bp.blogspot.com/-rgLXPexfC8U/YBeTY_GpYmI/AAAAAAAAA_s/TCtaHDDnwAQCB0mJrPe4Oy7euvZvNzIzwCLcBGAsYHQ/s569/Screenshot_5.png)

6. masukkan **enp0s8** dengan perintah: **ifconfig enp0s8 (masukkan ip nya)/24** dan masukkan perintah **ifconfig-a** dan nant akan muncul ip nya di enp0s8.

![](https://1.bp.blogspot.com/-jomWE0sSvGw/YBeLcTN6u9I/AAAAAAAAA_I/k8awr9vozmIvSOTOpVp6v8dlNSqUvxmGwCLcBGAsYHQ/s648/Screenshot_9.png)

7. setelah itu masukkan perintah: **cd /etc/bind** dan **ls** untuk masuk ke directory **/etc/bind**

![](https://1.bp.blogspot.com/-A7fB8TkXzyU/YBeLZA9FbTI/AAAAAAAAA-c/RjHGnUAwgHc_g1H_fxZc3PXuMg3kK257wCLcBGAsYHQ/s1150/Screenshot_10.png)

8. masukkan perintah: **nano /etc/hostname** untuk membuat host.

![](https://1.bp.blogspot.com/-ugrlx0InXsI/YBeLY0qnGKI/AAAAAAAAA-Y/PehkPDFiYIYe4AAjjYnG3Or-UxDu1TFagCLcBGAsYHQ/s808/Screenshot_11.png)

9. masukkan perintah: **nano /etc/hots** untuk menambahkan ip dan hots nya.

![](https://1.bp.blogspot.com/-yrmjCN0u-cU/YBeLYxbptmI/AAAAAAAAA-U/HKWCJ1SVTEoRP41HsBNmAmehwjwzS1ZoQCLcBGAsYHQ/s823/Screenshot_12.png)

10. masukkan perintah: **nano /etc/network/interfaces** untuk menambahkan ip pada enp0s8.

![](https://1.bp.blogspot.com/-rNO_ZWsINw0/YBeLZqI5ngI/AAAAAAAAA-g/N94Zk1v6JcAcpLzaf4UgZt8S1ioWmi3mACLcBGAsYHQ/s859/Screenshot_13.png)

11. masukkan perintah: **nano /etc/named.cof.default-zones** untuk menambahkan domain name dan ip nya.

![](https://1.bp.blogspot.com/-NvdiU_aalX0/YBeLZ3_4K-I/AAAAAAAAA-k/9plpMeHKqKE3tYLWnTgz8CFo7zQCWQ2RgCLcBGAsYHQ/s915/Screenshot_14.png)

12. masukkan perintah: **cp db.127.db.192** dan **cp db.local.db.(domain name)** 

![](https://1.bp.blogspot.com/-RcXDVjssKcc/YBeLZ8aUGNI/AAAAAAAAA-o/IOcOzsPxY_YzCdjnwyMCTD9Jw4T9CU4hgCLcBGAsYHQ/s370/Screenshot_15.png)

13. masukkan perintah: **nano db.192**

![](https://1.bp.blogspot.com/-65rROA-piig/YBeLabo4sGI/AAAAAAAAA-s/SEqmJb7s3dQ644vWwwDbjYOZnIVFAfFGACLcBGAsYHQ/s787/Screenshot_16.png)

14. masukkan perintah: **nano db.(domain name)**

![](https://1.bp.blogspot.com/-77RFtebOEY4/YBeLaipvseI/AAAAAAAAA-0/3ylQ4f8498YOUC912HPI0qQjZl3-jcFdQCLcBGAsYHQ/s815/Screenshot_17.png)

15. masukkan perintah: **nano /etc/resolv.conf** untuk mengubah IP

![](https://1.bp.blogspot.com/-tRc_gyjrnsw/YBeLahbjyiI/AAAAAAAAA-w/2fXiQgR9TWwVcRWl5Zp-SHkAA9Zq5tqSwCLcBGAsYHQ/s806/Screenshot_18.png)

16. lalu restart dengan masukkan perintah: **/etc/init.d/networking restart**

![](https://1.bp.blogspot.com/-fuzsclIHdcE/YBeLa6l_BJI/AAAAAAAAA-4/qLnPCwp0nqUalkSSUNySDuPG8FhfoMT0wCLcBGAsYHQ/s488/Screenshot_19.png)

17. setelah itu kalian tes apakah sudah LISTEN atau belum, dengan perintah: **netstat -tulpen**

![](https://1.bp.blogspot.com/-nG6BN5cXR3o/YBeLblyvg9I/AAAAAAAAA-8/GTTtkHjDVZ8WknAMl2QMmTw1-gLRsaEzgCLcBGAsYHQ/s800/Screenshot_20.png)

PENGUJIAN : 

18. masukkan perintah: **nslookup (domain name)** jika sudah muncul name, server, dan addressnya berarti pengujian sudah berhasil.

![](https://1.bp.blogspot.com/-Yt7n9zSU8H0/YBeLbtMMzFI/AAAAAAAAA_A/0ftQF-g5LEoSH1EYKSrJtB_-HNFnYRlZACLcBGAsYHQ/s323/Screenshot_21.png)

19. masukkan perintah: **nslookup (ip)** jika sudah muncul name, server, dan addressnya berarti pengujian telah berhasil.

![](https://1.bp.blogspot.com/-iaF_vWXdnmI/YBeLbiWvUjI/AAAAAAAAA_E/hETKdSFNtHgDks-6kooJrLpp03yjX7gFQCLcBGAsYHQ/s366/Screenshot_22.png)


sekian dari saya moho maaf jika ada salah kata, wassalamualaikum wr.wb
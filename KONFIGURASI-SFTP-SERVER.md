Assalamualaikum warahmatullahi wabarakatuh, kembali dengan saya Dela Mujdalifah. yang kali ini saya akan menjelaskan tentang Konfigurasi SFTP pada Debian 9.5 sebelumnya saya akan menjelaskan lebih dulu tentang SFTP.

SFTP (Secure File Transfer Protocol) adalah metode yang digunakan untuk mentransfer file atau berbagai data melalui sebuah jaringan. SFTP dirancang untuk melakukan manajemen file, transfer file, dan fungsi akses lain yang lebih aman dari protocol sebelumnya yaitu FTP. jadi, SFTP adalah kombinasi dari FTP dan SCP sehingga terdapat kombinasi fleksibilitas FTP dan keamanan SCP.

Langkah-langkah :
1. yang pertama kalian login terlebih dahulu pada debian, perintah : **su**

![](https://1.bp.blogspot.com/-_Nqlhs5H7Q8/YB0SC2JCe0I/AAAAAAAABDo/lQBmb69ZtcMRiTAdDnsaDBlaAw8v0Gn8gCLcBGAsYHQ/s592/Screenshot_1.png)

2. lalu masukkan perintah : **groupadd (namagroup)** untuk grup sftp

![](https://1.bp.blogspot.com/-NN1XjNzN_tQ/YB0SHsNVkOI/AAAAAAAABEY/I15BbSD12TQQxbk5LNpW5c4JBztCnN_AwCLcBGAsYHQ/s391/Screenshot_3.png)

3. kemudian buat dua user baru dengan perintah : **adduser (namauser)** untuk di masukkan kedalam group yang telah kalian buat.

![](https://1.bp.blogspot.com/-L7FKWtjxE3M/YB0SH1XDLII/AAAAAAAABEc/xxsOcO4TXSU8rMIUNKSfdjLC7qXAOToJgCLcBGAsYHQ/s473/Screenshot_4.png)

![](https://1.bp.blogspot.com/-hdwGqXIDMz4/YB0SICZ_JMI/AAAAAAAABEg/uXOAX6yJDJoIjRmnCn1J4ODLS6SsRvGCwCLcBGAsYHQ/s478/Screenshot_5.png)

4. masukkan user nya kedalam grup yang sudah kalian buat tadi dengan perintah : **usermod -a -G (namagrup) (namauser)**

![](https://1.bp.blogspot.com/--juMJM0ok-I/YB0SIFAShoI/AAAAAAAABEk/_D4fCy1TpwgAI0ItS44sSKG_nrspeYqRACLcBGAsYHQ/s459/Screenshot_6.png)

![](https://1.bp.blogspot.com/-ks_HcN1PBCI/YB0SIkCtwwI/AAAAAAAABEw/3r6RUi8yFbgvqEVb-4YzgShZimwJ93SzACLcBGAsYHQ/s457/Screenshot_7.png)

5. cek apakah sudah masuk kedalam grup atau belum, dengan perintah **cat /etc/group**

![](https://1.bp.blogspot.com/-PtFDIttz_Ec/YB0SI7SldJI/AAAAAAAABEo/Kf_8Nz0dpPET-YsTb_uYl9qGd_ftSdPigCLcBGAsYHQ/s311/Screenshot_8.png)

6. buat file directory  untuk root file grup sftp, lalu kalian buat directory yang kalian buat tadi dengan perintah : **mkdir -p /home/alifah/upload**

![](https://1.bp.blogspot.com/-leRr72wgZjE/YB0SI-QV2rI/AAAAAAAABEs/wuJIYAOaOs0Rm1GC1O03HiAJFmcZgGUOwCLcBGAsYHQ/s440/Screenshot_9.png)

7. kemudian masuk ke directory yang sebelumnya telah kalian buat file dengan peritah : **cd /home/(namauser)** dan setelah itu masukkan perintah : **ls -lah** untuk melihat apakah file berhasil dibuat atau tidak.

![](https://1.bp.blogspot.com/-zyAzlMCdNss/YB0SC3Ob6BI/AAAAAAAABDk/Ps-7VVKz0TMMa7RE-T41CWXMDNQYKDQTwCLcBGAsYHQ/s498/Screenshot_10.png)

8. lalu ubah kepemilikan dari directory yang tadi dibuat dengan perintah : **chown (namauser).(namagrup) (namafile)**

![](https://1.bp.blogspot.com/-imhRXg2g1oE/YB0SC2-1uvI/AAAAAAAABDg/vZl1eStkRxswkG_PVKNd0UjT86gh3-zfgCLcBGAsYHQ/s541/Screenshot_11.png)

9. kemudian kalian berikan permission pada directory tersebut agar hanya anggota dari grup itu saja yang dapat merubah dan mengoperasikan directory tersebut, lalu berikan permission dengan perintah : **chmod 755 (namafile)** dan masukan peirintah **ls -lah** untuk melihat daftar direktori nya.

![](https://1.bp.blogspot.com/-WhDXbAPe254/YB0SDkD6XqI/AAAAAAAABDs/zl8ImlQAQxUHr7JifT90yN-x4tmZQZUSACLcBGAsYHQ/s567/Screenshot_12.png)

10. setelah itu kalian copy file ssshd_config.backup dengan peirntah : **cp /etc/ssh/sshd_config /etc/ssh/shhd_config.backup**

![](https://1.bp.blogspot.com/-l-C_ky_m_jc/YB0SEK_um0I/AAAAAAAABDw/MuBARzqdHuY_jP0_ub0KFyp3AXEZveFAACLcBGAsYHQ/s624/Screenshot_13.png)

11. masukkan perintah : **nano /etc/ssh/sshd_config** setelah itu kalian tambahkan konfigurasi seperti yang dibawah ini : 

Match Group namagrup X11Forwarding no Allowforwarding no ChrootDirectory  /home ForceCommand internal-sftp

![](https://1.bp.blogspot.com/-6FQtXtYL6OA/YB0SFQfJMTI/AAAAAAAABEA/IN9N7oqs-NIkEmKXtJJtdBg6af7FurvlACLcBGAsYHQ/s796/Screenshot_17.png)

12. lalu kalian Restart sshd dengan perintah : **systemcl restart sshd**

![](https://1.bp.blogspot.com/-nhcChssNuaM/YB0SEbjn_wI/AAAAAAAABD4/xwHVhwngO88h-5acNA0J0XRRYuzHbMWZQCLcBGAsYHQ/s409/Screenshot_15.png)

**PENGUJIAN MENGGUNAKAN WINSCP : **

1. pertama pilih file protocol SFTP lalu masukkan ip server kalian lalu login menggunakan user yang telah dibuat tadi 

![](https://1.bp.blogspot.com/-iSPxV0AVWKc/YB0SFPXGC0I/AAAAAAAABD8/D28bL2-7T88CIMoAuK_FiqUfZ_tuLRzpACLcBGAsYHQ/s627/Screenshot_16.png)

2. lalu masuk ke directory yang telah dibuat dan coba upload file disana.

![](https://1.bp.blogspot.com/-s_GnqC1gO4k/YB0SFeh-O8I/AAAAAAAABEE/x-F5gXLCMwgHpBcMttD0VWm9Ud_8eukKACLcBGAsYHQ/s1063/Screenshot_18.png)

kalian bisa dilihat gambar dibawah file yang berhasil di transfer : 

![](https://1.bp.blogspot.com/-zJ_JDCUpkd8/YB0SF0Rw4ZI/AAAAAAAABEI/A9JccBFUy3wgj3oSreTe8BzAZ3pAJplJQCLcBGAsYHQ/s1073/Screenshot_19.png)

3. dan sekarang kalian uji coba menggunakan user yang tidak tergabung dalam grup untuk melakukan transfer file.

![](https://1.bp.blogspot.com/-Zl4Yt2beimQ/YB0SHHYlijI/AAAAAAAABEM/sLTSRR7gQQAOXuzCV7xKRHr8nPf07EkNgCLcBGAsYHQ/s1077/Screenshot_20.png)

kalian lihat gambar dibawah permission denaid itu artinya user yang bukan terdaftar dalam grup tersebut tidak dapat mentransfer file.

![](https://1.bp.blogspot.com/-6h2q4hr4AyE/YB0SHCSntMI/AAAAAAAABEQ/DVt-1d1akfgAoRKnxtOfzKEocwMymb9IwCLcBGAsYHQ/s461/Screenshot_21.png)

jadi, buat user yang tidak tergantung dalam grup tidak dapat mentransfer file ke dalam directory. 
sekian penjelasan saya hari ini, mohon maaf jika ada salah kata atau sebagainya,
wassalamualaikum wr.wb
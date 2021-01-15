Assalamualaikum kembali lagi dengan saya Dela Mujdalifah, kali ini saya akan melanjutkan installasi apache yang sebelumnya saya dokumentasi kan. Tanpa berlama lagi mari kita simak penjelasan saya di bawah ini :

1. Yang pertama setting network pada adapter 1 dan 2 menjadi Bridged Adapter.

![](https://1.bp.blogspot.com/-c23L9QP1L4o/YAGjJCS4R3I/AAAAAAAAA1A/En5Pjz4ikI8-6Ndew1WbFL7Y_tX1Pc6dwCLcBGAsYHQ/s945/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.55.jpeg)

 login debian terlebih dahulu : 

![](https://1.bp.blogspot.com/-oNBRzjq79BQ/YAGjJKT2a2I/AAAAAAAAA1I/tf-yOnDMFYwIAipNxNP89Eqs-5kegwq7QCLcBGAsYHQ/s592/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.55%2B%25281%2529.jpeg)

2. Lalu masukkan perintah : "ip a" 
untuk melihat settingan IP Address pada server

![](https://1.bp.blogspot.com/-30fhq3W_Qhg/YAGjJMGFdcI/AAAAAAAAA1E/zHhlmuw76icghmtzvTTinMP28tqcx3-nACLcBGAsYHQ/s803/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.55%2B%25282%2529.jpeg)

3. Setelah itu masukkan perintah : "cd /var/www"
 untuk masuk ke direktori /var/www dan
 perintah : "ls -lah" 
 untuk melihat file pada direktori

![](https://1.bp.blogspot.com/-yi2vB6XhhhM/YAGjJwZTThI/AAAAAAAAA1Q/3L8VUilM7jIILg5hSMIqfR9OIxbKlpyTgCLcBGAsYHQ/s386/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.56.jpeg)

4. Kemudian masukkan perintah : "mkdir -p (nama file)" 
untuk membuat file pada direktori

![](https://1.bp.blogspot.com/-Z4qTDFXHG6k/YAGjJtg4vNI/AAAAAAAAA1M/bbreGQjtakI5V4naY4QYLhh9uNvZPzc4wCLcBGAsYHQ/s328/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.56%2B%25281%2529.jpeg)

5. Masukkan perintah : "cd /etc/apache2"
untuk masuk ke direktori /etc/apache2

![](https://1.bp.blogspot.com/-eEYsuZeymMk/YAGjKI-Tz-I/AAAAAAAAA1c/mKsD0ZUZXAsIK-egRrnRO0kwXS7o975BgCLcBGAsYHQ/s316/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.57.jpeg)

6. Masukan perintah : "cd sites-available"
 untuk masuk ke direktori sites-available dan
 perintah : "ls -lah" 
 untuk melihat file yang ada pada direktori

![](https://1.bp.blogspot.com/-yK8iCquB2fc/YAGjJ0pxC-I/AAAAAAAAA1U/nbhn0Mr5aT4OflxTSg-oL7TpLUkK5q1EACLcBGAsYHQ/s474/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.57%2B%25281%2529.jpeg)

7. Masukkan perintah : "cp 000-default.conf (namafile).conf" 
seperti contoh dibawah ini :

![](https://1.bp.blogspot.com/-2JY_80xpFnA/YAGjJ81mMGI/AAAAAAAAA1Y/TKLZjca7Hp8G6T-SJGpX0xuEgWA2RxA5QCLcBGAsYHQ/s605/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.57%2B%25282%2529.jpeg)

8. Masukkan perintah : "nano (nama file).conf" 
untuk mengedit file yang ada pada direktori

![](https://1.bp.blogspot.com/-NjGOeU-9Ns4/YAGjKr-BSQI/AAAAAAAAA1o/6VmpxftZhLwcQApwgUkU_hBSF0v7obLbACLcBGAsYHQ/s803/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.58.jpeg)

9. Masukkan perintah : "cd /var/www" 
untuk masuk ke direktori /var/www

![](https://1.bp.blogspot.com/-zLOyYtBR_aY/YAGjKWS1aBI/AAAAAAAAA1g/k-I8dMLwf24MXffyhQZgl1DUIK95vEBRwCLcBGAsYHQ/s438/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.58%2B%25281%2529.jpeg)

10. Lalu kita ubah hak akses dari direktori /var/www menjadi 755 menggunakan perintah "chmod -R 755 /var/www"

![](https://1.bp.blogspot.com/-L56kf4Pm_gA/YAGjKuZqCoI/AAAAAAAAA1k/w7JyBKBArro1rq4q9yRuJ-F2zB_faiUzACLcBGAsYHQ/s437/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.58%2B%25282%2529.jpeg)

11.  Kemudian masukkan perintah : "cd (nama file)" 
untuk masuk ke direktori

![](https://1.bp.blogspot.com/-7LyvVKomErc/YAGjLk9CYnI/AAAAAAAAA10/i8y3vt9rMCI2uxjk_SPh0UyID4p44PaLgCLcBGAsYHQ/s280/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.59.jpeg)

12. Masukkan perintah : "touch (nama file).txt"
untuk membuat file kosong

![](https://1.bp.blogspot.com/-5AKpmdhoKF4/YAGjK800rcI/AAAAAAAAA1s/Qzq6xgCtV38v99zamqwBJjnIktCz9RrTQCLcBGAsYHQ/s401/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.59%2B%25281%2529.jpeg)

13. Masukkan perintah : "nano (namafile).txt"
untuk mengedit teks

![](https://1.bp.blogspot.com/-BetAdvM6HZU/YAGjLc2ospI/AAAAAAAAA1w/9SQt8ov55kwQyqvQbDTlW-isX3FWDKaKgCLcBGAsYHQ/s552/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.47.59%2B%25282%2529.jpeg)

14. Masukkan perintah : "cd .. "
untuk keluar dari file

![](https://1.bp.blogspot.com/-hbJnAfgPr7I/YAGjL8WriOI/AAAAAAAAA2A/mTcSQYEWmpk95OElEZG5O_GebqXE3QyjACLcBGAsYHQ/s314/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.00.jpeg)

15. Masukkan perintah : "cd download" 
untuk masuk ke direktori

![](https://1.bp.blogspot.com/-4RQ5i1tZ7ws/YAGjLkHsXmI/AAAAAAAAA14/xBySEzUlKwU9YhpmSATvU0VM0apzTe8sACLcBGAsYHQ/s286/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.00%2B%25281%2529.jpeg)

16. Masukkan perintah : "touch (nama file).txt" 
untuk membuat file kosong

![](https://1.bp.blogspot.com/-YtJo3VJzgh4/YAGjLmPcPII/AAAAAAAAA18/jqkFsrMJCf09dJQxzO8TN2iRjCBdsOMGACLcBGAsYHQ/s416/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.00%2B%25282%2529.jpeg)

17. Masukkan perintah : "nano (nama file).txt" 
untuk mengedit teks

![](https://1.bp.blogspot.com/-KbIHaQvcvdE/YAGjMTe907I/AAAAAAAAA2M/f6Y8b57S_iAW9C3RlQLBdkgJc2dPC75TQCLcBGAsYHQ/s511/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.01.jpeg)

18. Masukkan perintah : "cd /etc/apache2/"
untuk masuk ke direktori /etc/apache2/ dan
perintah : "ls" 
untuk melihat file yang ada pada direktori

![](https://1.bp.blogspot.com/-LuScjLsLyxs/YAGjMNXbprI/AAAAAAAAA2E/rh5C5_DEzw8bplUU2apZ1dAUrszqhuxFwCLcBGAsYHQ/s612/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.01%2B%25281%2529.jpeg)

19. Setelah itu kita masuk ke perintah "nano ports.conf" untuk menambahkan virtual host menjadi Listen 8001. 

![](https://1.bp.blogspot.com/-OPFQ1Wg6b0E/YAGjMKCV2tI/AAAAAAAAA2I/_O3NI5KZq_UEwQg7BBcDif1ZonIQpY1ewCLcBGAsYHQ/s608/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.01%2B%25282%2529.jpeg)

20. Kemudian masuk ke perintah "cd sites-available" untuk masuk ke direktori sites-available dan "ls -lah" untuk melihat file yang ada pada direktori. 

![](https://1.bp.blogspot.com/-Iy7idURPvQk/YAGjNBX2QMI/AAAAAAAAA2Y/IMVafnKD-MAazLoQKoLe_kqolm-ohCarQCLcBGAsYHQ/s471/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.02.jpeg)

21. Masukkan perintah : "nano (nama file).txt"
untuk mengedit teks

![](https://1.bp.blogspot.com/-7ff_OobskFw/YAGjM4DK1cI/AAAAAAAAA2Q/6T_uvXuyvMo2qVe1lUB-5NxdhickEFKOQCLcBGAsYHQ/s495/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.02%2B%25281%2529.jpeg)

22. Masukkan perintah : "a2ensite (nama file).conf" 
untuk mengaktifkan virtual host

![](https://1.bp.blogspot.com/-n1X5SzkVV6Y/YAGjNdPeLJI/AAAAAAAAA2c/D2Kx340DC4076j_O69W2mHQU7KZE6bIQwCLcBGAsYHQ/s516/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.03.jpeg)

![]( https://1.bp.blogspot.com/-qZaay-5AbhQ/YAGjNIoQauI/AAAAAAAAA2U/hc5-6SRP32I4SzJbf6D8dUY0-64H_ex1ACLcBGAsYHQ/s545/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.03%2B%25281%2529.jpeg)

23. Setelah itu kalian buka browser dan masukkan ip nya, lalu masuk ke file yang sudah dibuat.

![](https://1.bp.blogspot.com/-brx8I-zgC7w/YAGjOK61LCI/AAAAAAAAA2o/X7ZqOeks8Vw5Hu0atM0FGkEyzRhpOLloQCLcBGAsYHQ/s461/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.04%2B%25282%2529.jpeg)

Seperti ini tampilan nya :

![](https://1.bp.blogspot.com/-3S2aO4Nqnwo/YAGjNxNrSMI/AAAAAAAAA2g/UuWe2eYY2dwIrME82KO9tvn_ByK33mAfQCLcBGAsYHQ/s461/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.04%2B%25281%2529.jpeg)

24. Kemudian kalian tambahkan tab pada browser dan masukkan kembali ip nya, lalu tambahkan host 8001, dan masuk ke file yang sudah dibuat.

![](https://1.bp.blogspot.com/-Bfyfpz5ngiI/YAGjON9bM9I/AAAAAAAAA2k/4l-EOVv0PK0UEo2-cClqTS1bBXY2zY5pQCLcBGAsYHQ/s599/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.04.jpeg)

Seperti ini tampilan nya :

![](https://1.bp.blogspot.com/-uwT-EnyXMkQ/YAGjOBgeajI/AAAAAAAAA2s/bZ9hUcYxz1cGQI9EN3j4L-bOsQdHrV6FwCLcBGAsYHQ/s456/WhatsApp%2BImage%2B2021-01-15%2Bat%2B11.48.05.jpeg)

Sekian itu saja penjelasan dari saya mohon maaf jika ada salah kata atau ada yang kurang dipahami. Wassalamu'alaikum wr.wb
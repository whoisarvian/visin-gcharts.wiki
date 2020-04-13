**Visualisasi Informasi**

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus.
Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

Kali ini merupakan dokumentasi proses pembuatan aplikasi laporan penjualan dengan tampilan kurang lebih seperti gambar dibawah ini.

![tampilan](https://user-images.githubusercontent.com/55955184/79096479-8003a180-7d87-11ea-84fd-dcbcbcf5a156.PNG)

Untuk Apa Visualisasi Data?
Manfaat dari visualisasi data diantaranya adalah:

Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
Membantu pengguna untuk menentukan keputusan.

Framework yang digunakan pada visualisasi data ini adalah:

* Codeigniter v3.1.11 (PHP Framework)
* Uikit v3.4.0 (UI Framework)
* Google Charts (Visualization Framework)

**Instalasi Codeigniter**

Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Codeigniter dapat diperoleh dengan cara mengunduh di website resminya. Instalasi codeigniter dilakukan dengan cara:

  1. Unduh file master Codeigniter v3.1.11
  2. Extrak file CI dan letakkan folder CI pada folder htdocs Xampp. Nama folder yang kita gunakan adalah visin-gcharts.
  3. Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat localhost/visin-gcharts.

     ![image](https://user-images.githubusercontent.com/55955184/79096895-92caa600-7d88-11ea-92bd-062f7cec0611.png)

**Instalasi Uikit**

Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:

  1. Unduh Uikit dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.
  2. Buat folder pada proyek Codeigniter dengan nama vendor. Simpan folder CSS dan JS dari Uikit kedalam folder vendor/uikit/.
  3. Setelah itu menambah helper url di autoload agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti base_url().

     ![image](https://user-images.githubusercontent.com/55955184/79096872-834b5d00-7d88-11ea-81b0-8c35e259b474.png)

  4. Membuat file views bernama visin.php
     
     ![image](https://user-images.githubusercontent.com/55955184/79096954-bd1c6380-7d88-11ea-803f-a3c7d481ccd0.png)

  5. Setelah itu membuat controller bernama Visin.php (nama controller di codeigniter diawali dengan huruf kapital)

     ![image](https://user-images.githubusercontent.com/55955184/79097113-14bacf00-7d89-11ea-99f2-33800c1e9f12.png)

  6. Update file application/config/routes.php dengan mengganti default_controller menjadi seperti gambar dibawah ini

     ![image](https://user-images.githubusercontent.com/55955184/79097186-49c72180-7d89-11ea-8e47-9066c43b08ba.png)

  7. Kemudian buka _localhost/visin-gcharts_ hasilnya akan seperti dibawah ini

     ![image](https://user-images.githubusercontent.com/55955184/79097262-7aa75680-7d89-11ea-93de-9a3e4c3a2613.png)


**Instalasi Google Charts**

   1. Import librari Javascript google charts pada elemen head di file views visin.php

      ![image](https://user-images.githubusercontent.com/55955184/79097341-bd692e80-7d89-11ea-8cf5-e8cbcfe15a1f.png)

   2. Buat sample grafik berikut ini untuk memeriksa apakah librari sudah berhasil diintegrasikan kedalam Codeigniter.

      ![image](https://user-images.githubusercontent.com/55955184/79097376-d671df80-7d89-11ea-8319-7ef12b23c7fb.png)

   3. Buka _localhost/visin-gcharts_ dan hasilnya akan seperti dibawah ini

      ![image](https://user-images.githubusercontent.com/55955184/79097419-f7d2cb80-7d89-11ea-92d0-255c0c9f948e.png)

**Menyiapkan Data dalam File JSON**

   1. Mengunduh data json dari <a href="https://github.com/faridsurya/dataset">repository github</a>
 
**Membaca File JSON**
   
   1. Update file application/controllers/Visin.php menjadi seperti berikut ini:

      ![image](https://user-images.githubusercontent.com/55955184/79097601-58fa9f00-7d8a-11ea-956e-2d4edb9db1ac.png)

   2. Untuk sementara kode $this->load->view('visin'); dinonaktifkan terlebih dahulu untuk memeriksa apakah file json sudah berhasil dibaca. Pembacaan file json tersebut menggunakan fungsi file_get_contens(). Buka browser utuk memastikan file berhasil terbaca.

      ![image](https://user-images.githubusercontent.com/55955184/79097647-7465aa00-7d8a-11ea-9d81-b8c02c189655.png)


**Menentukan Layout Visualisasi**

   1. Layout visualisasi kita susun berdasarkan problem statemen yang sudah dibuat. Studi kasus ini menggunakan 5 problem statement sehingga akan menghasilkan 5 grafik visualisasi. Kita akan menentukan 5 grafik tersebut dalam layout berikut:

      ![image](https://user-images.githubusercontent.com/55955184/79097703-96f7c300-7d8a-11ea-8619-9210d2a29e3f.png)

   2. Update file visin.php menjadi seperti kode berikut:

      ![image](https://user-images.githubusercontent.com/55955184/79097913-1ab1af80-7d8b-11ea-9f2c-58982d41af71.png)


**Format Tabulasi**

<table>
  <tr>
    <td>Central</td>
    <td>n</td>
  </tr>
  <tr>
    <td>West</td>
    <td>n</td>
  </tr>
  <tr>
    <td>East</td>
    <td>n</td>
  </tr>
</table>


**Algoritma Konversi**

Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti algoritma berikut untuk membuatnya:

   1. Buatlah variabel array C.
   2. Lakukan perulangan untuk setiap data.
   3. Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
   4. Jika terdapat region yang sama dalam C maka jumlahkan unit.

Algoritma diatas dikonversi dalam PHP:

![image](https://user-images.githubusercontent.com/55955184/79098567-7af52100-7d8c-11ea-9535-a73ae5e4a012.png)

Hasilnya akan seperti gambar dibawah ini:

![image](https://user-images.githubusercontent.com/55955184/79098602-8cd6c400-7d8c-11ea-9d7a-dac7eca7f47f.png)

**Visualisasi**

   1. Jika format data sudah sesuai maka selanjutnya adalah memvisualkan data menggunakan Google Charts. Pertama, pastikan kode pada file controllers/Visin.php adalah seperti berikut:

      ![image](https://user-images.githubusercontent.com/55955184/79098403-1639c680-7d8c-11ea-9057-8a666f92b62b.png)

   2. Selanjutnya update kode Javascript yang ada pada file view/visin.php menjadi seperti berikut ini:

      ![image](https://user-images.githubusercontent.com/55955184/79098768-dfb07b80-7d8c-11ea-8912-cca0acea26ca.png)

   3. Jalankan browser maka akan terlihat tampilan seperti berikut:

      ![image](https://user-images.githubusercontent.com/55955184/79098813-f35be200-7d8c-11ea-880d-db24508e5b9b.png)

**Data Penjualan Berdasarkan Sales**

   1. Untuk membuat visualisasi penjualan berdasarkan sales, update file controllers/Visin.php sehigga menjadi seperti berikut:

      ![image](https://user-images.githubusercontent.com/55955184/79099078-8c8af880-7d8d-11ea-8ac4-adf4e6376d3b.png)

      kemudian edit bagian function index

      ![image](https://user-images.githubusercontent.com/55955184/79099127-a6c4d680-7d8d-11ea-9a71-89bfef40d2f2.png)

   2. Update juga file view/visin.php menjadi seperti kode berikut:

      ![image](https://user-images.githubusercontent.com/55955184/79099179-cc51e000-7d8d-11ea-9e3c-fe286ebfd59b.png)

   3. Hasilnya akan seperti dibawah ini

      ![image](https://user-images.githubusercontent.com/55955184/79099206-dd9aec80-7d8d-11ea-8c3c-615fc6f45545.png)


**Data Penjualan Berdasarkan Produk**

   1. Update file controllers/Visin.php

      ![image](https://user-images.githubusercontent.com/55955184/79099414-42eedd80-7d8e-11ea-8728-130e703b27f5.png)

      kemudian edit bagian function index

      ![image](https://user-images.githubusercontent.com/55955184/79099452-5bf78e80-7d8e-11ea-99b1-d3ad1c3115eb.png)

   2. Update file views/visin.php

      ![image](https://user-images.githubusercontent.com/55955184/79099483-6fa2f500-7d8e-11ea-830c-d9ede40c904c.png)

   3. Maka hasilnya akan seperti gambar dibawah ini

      ![image](https://user-images.githubusercontent.com/55955184/79099525-8ba69680-7d8e-11ea-8f52-f064400f2ad0.png)

**Data Penjualan Berdasarkan Bulan di Tahun Tertentu**

   1. Update file controllers/Visin.php:

      ![image](https://user-images.githubusercontent.com/55955184/79099593-b4c72700-7d8e-11ea-8622-5ef8b8258901.png)

      kemudian edit bagian function index

      ![image](https://user-images.githubusercontent.com/55955184/79099670-de804e00-7d8e-11ea-9782-1593669a898e.png)

   2. Selanjutnya, update juga file views/visin.php:

      ![image](https://user-images.githubusercontent.com/55955184/79099719-f952c280-7d8e-11ea-8fb2-8a5efaa2e754.png)

   3. Maka hasilnya akan seperti dibawah ini

      ![image](https://user-images.githubusercontent.com/55955184/79099746-0d96bf80-7d8f-11ea-81ba-f381afd8eae2.png)

**Total Biaya Produk**

    1. Update file controllers/Visin.php:

![image](https://user-images.githubusercontent.com/55955184/79110063-d252bb80-7da3-11ea-8088-2c1f5a3857c4.png)

       kemudian edit bagian function index
   
![image](https://user-images.githubusercontent.com/55955184/79110107-eac2d600-7da3-11ea-9d11-775b65a15359.png)

    2. Selanjutnya, update juga file views/visin.php:

![image](https://user-images.githubusercontent.com/55955184/79110164-03cb8700-7da4-11ea-9d89-be9a6737259f.png)

    3. Maka hasilnya akan seperti dibawah ini

![image](https://user-images.githubusercontent.com/55955184/79110245-370e1600-7da4-11ea-9adb-94c6bcd32d66.png)

**Biaya @Produk Region**

    1. Update file controllers/Visin.php:

![image](https://user-images.githubusercontent.com/55955184/79110314-59079880-7da4-11ea-8729-50a5af4fc89c.png)

       kemudian edit bagian function index

![image](https://user-images.githubusercontent.com/55955184/79110352-6cb2ff00-7da4-11ea-8cf3-693e90f14b2f.png)

    2. Selanjutnya, update juga file views/visin.php:
  
![image](https://user-images.githubusercontent.com/55955184/79110400-85231980-7da4-11ea-9ae1-ce55e0cdc510.png)

    3. Maka hasilnya akan seperti dibawah ini

![image](https://user-images.githubusercontent.com/55955184/79110449-a08e2480-7da4-11ea-8cf6-c0e4292f2341.png)



_Data UnitCost & Total sedikit di edit (menghapus spasi di dalam data)_
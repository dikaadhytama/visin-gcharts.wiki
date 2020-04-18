# Visualisasi Data menggunakan Codeigniter, Uikit, dan Google Charts
## Dika Adhytama Syafriannur
## 1700016016

***

## Setelah menyelesaikan Project saya memperoleh kesimpulan sebagai berikut :

Bagian terpenting dari visualisasi data adalah menentukan problem statement. Problem statement tersebut merupakan panduan bagi kita untuk menentukan variabel yang diolah lebih lanjut. Problem statement juga menentukan algoritma yang kita gunakan untuk menghasilkan struktur data yang tepat.

Dan berikut beberapa visualisasi Informasi yang dapat disajikan.

### 1. Pie Chart
![pieChart](https://user-images.githubusercontent.com/43957406/79635110-8b006c80-81a1-11ea-86ef-b4efa8df34b5.PNG)

Disini algoritma konversi yang terjadi adalah jika terdapat region yang sama dalam _region_ maka jumlah _units_ bertambah.

contoh kasus digambar kita dapat mengetahui jumlah penjualan pada suatu wilayah. Karena data ini menggunakan **Pie chart** maka kita memanggil fungsi **PieChart** yang telah disediakan oleh google chart.


### 2. Bar Chart
![barchart1](https://user-images.githubusercontent.com/43957406/79637092-e4bb6380-81ae-11ea-91f9-5335ec04f35a.PNG)


Disini algoritma konversi yang terjadi adalah jika terdapat sales yang sama dalam _rep_ maka jumlah _units_ bertambah.

contoh kasus digambar kita dapat mengetahui jumlah penjualan sales terbanyak. Karena data ini menggunakan **bar chart** maka kita memanggil fungsi **BarChart** yang telah disediakan oleh google chart.

![barchart2](https://user-images.githubusercontent.com/43957406/79637094-e8e78100-81ae-11ea-887b-6fda60235afc.PNG)

Disini algoritma konversi yang terjadi juga sama jika terdapat produk yang sama dalam _item_ maka jumlah _units_ bertambah.

contoh kasus digambar kita dapat mengetahui jumlah penjualan produk terbanyak.

![barchart3](https://user-images.githubusercontent.com/43957406/79637115-2fd57680-81af-11ea-961e-0060597a20c6.PNG)

Untuk kasus bar chart yang ketiga ini memiliki algoritma fungsi yang sedikit berbeda karena memiliki 2 data yang dibandingkan menjadi 1 variabel. Jadi pada chart ini kita membuat 2 data yang masing-masing dijadikan data tunggal. Lalu kemudian dijadikan array untuk kemudian dibandingkan menjadi data 1 variabel.


contoh kasus diatas adalah perbandingan jumlah penjualan bulanan dalam 2 tahun yang berbeda.


***

_source : [http://labs.ruang-ekspresi.id/materi/codestory-visin-ci-gcharts](http://labs.ruang-ekspresi.id/materi/codestory-visin-ci-gcharts)_

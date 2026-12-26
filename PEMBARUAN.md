# Pembaruan Pelabuhan Teduh

## Versi 10.4, 26 Desember 2026

Versi pertama dengan nama Pelabuhan Teduh. Sebelumnya map ini bernama Teluk Senja. Judul papan peta dan panel peta ikut berganti, dan gelar Bintang Teluk di Kios Souvenir menjadi Bintang Pelabuhan. Selebihnya, versi ini menjawab enam masukan pemain.

![Papan peta di plaza](gambar/18-papan-peta.jpg)

### Layar kabur

Efek kabur di kejauhan mati sejak pemain masuk. Efeknya hanya menyala di Mode Foto, atau kalau pemain menyalakannya di menu Grafis.

### FPS

Map ini punya 1.124 lampu, dan cahaya adalah beban terberatnya. Gaya cahaya diganti dari Realistic ke Soft, lampu yang jauh dimatikan sampai pemain mendekat, dan benda yang membuat bayangan berkurang dari 9.764 menjadi 7.860. Menu Grafis mendapat sakelar Mode ringan. Kalau FPS di bawah 40, Mode ringan menyala sendiri.

FPS malam hari di laptop RTX 2050, dengan setelan 10.3 dan 10.4 dipasang bergantian di map yang sama:

| Kualitas grafis | Setelan 10.3 | Setelan 10.4 |
|---|---|---|
| Tinggi, rata-rata empat tempat | 12,5 FPS | 19,1 FPS |
| Rendah, rata-rata dua tempat | 19,7 FPS | 21,7 FPS |

Kartu grafis laptopnya sedang tertahan di 210 dari 2.100 MHz, jadi angkanya rendah. Yang bisa dibandingkan adalah selisihnya.

### Trampolin di dekat perosotan

Pemain yang turun dari perosotan Taman Bermain dulu langsung terpental. Trampolinnya dipindah, jadi sekarang pemain mendarat di matras.

![Perosotan dan trampolin di Taman Bermain](gambar/17-taman-bermain.jpg)

### Lampu

Lampu Komidi Putar diredupkan dan menyala selang-seling. Ruang Hati mendapat empat lampu hati di setiap ruang, dan Taman Hati mendapat sembilan lampu di sudut yang gelap.

| Komidi Putar | Ruang Hati |
|---|---|
| ![Komidi Putar](gambar/15-komidi-putar.jpg) | ![Ruang Hati](gambar/16-ruang-hati.jpg) |

### Lagu

Lima lagu baru dari APM Music: Fear of Flying, When Love Is Gone, Once Again, You Never Needed Me, dan Consider This. Total sekarang 11 lagu.

### Yang diuji

Diuji di Roblox Studio: 223 skrip lolos kompilasi, Output bersih saat Play, kedua perosotan, sepuluh lagu, papan request, dan Mode Foto. Versi ini belum dicoba di ponsel dengan RAM 3 sampai 4 GB.

## Versi 10.3, 26 Desember 2026

Sehari setelah terbit, pemain mengirim tiga keluhan: map terasa kecil untuk avatar tinggi, terlalu berat di ponsel, dan stannya terlalu rapat. Ketiganya diperbaiki di versi ini.

### Tinggi badan

Avatar Roblox bisa setinggi 6,6 stud, sedangkan atap stan dan pintu dibuat untuk badan sekitar 5 stud. Sekarang badan setiap pemain disesuaikan sekali setelah avatarnya dimuat. Avatar yang sangat kecil dibiarkan seperti aslinya.

![Tinggi asli di kiri, versi 10.3 di kanan](gambar/14-tinggi-badan.jpg)

| Bentuk badan | Tinggi asli | Tinggi di map |
|---|---|---|
| Kecil | 4,67 stud | 4,29 stud |
| Kotak klasik | 5,12 stud | 4,62 stud |
| Tinggi dan ramping | 6,31 stud | 4,78 stud |
| Rthro | 6,57 stud | 4,99 stud |

### Segitiga

Setiap bola di Roblox memakai 432 segitiga, sekecil apa pun ukurannya, dan map ini memakai ribuan bola untuk daun, bunga, balon, dan lampu. Sebanyak 10.809 potongan diganti dengan bentuk berisi 12 sampai 92 segitiga.

| Yang diukur | Versi 10.2 | Versi 10.3 |
|---|---|---|
| Segitiga di seluruh map | sekitar 11,2 juta | 3,89 juta |
| Rata-rata 17 pemandangan, kualitas tertinggi | 3,40 juta | 1,72 juta |
| Pemandangan terberat, Wahana Malam | 5,27 juta | 2,35 juta |

Lebih banyak benda kecil yang tidak membuat bayangan, dan di ponsel benda kecil hilang dari jarak yang lebih dekat. Akibatnya, tepi pohon terlihat sedikit bersudut kalau didekati.

### Jarak

- Pasar Malam: jarak antar stan dari 1,1 menjadi 4,1 stud
- Taman Ria: dua stan yang menempel dipisah, bangkunya dipindah ke sisi seberang
- Angkringan Pantai: dari 2,4 menjadi 5,4 stud
- Stan di pantai, Taman Hati, dan Kebun Lavender digeser menjauh dari jalan
- Halaman Main: lantai piano, papan Susun Bentuk, dan lingkaran bantal direnggangkan

![Pasar Malam di versi 10.3](gambar/10-pasar-malam.jpg)

### Yang diuji

Diuji di Roblox Studio: 1.396 kursi, 160 tombol, 55 tujuan, empat bentuk badan, dan sembilan kendaraan, tanpa error. Versi ini belum dicoba di ponsel dengan RAM 3 sampai 4 GB. Kalau masih berat di ponselmu, tulis tipe ponselnya di [Issues](https://github.com/BagaskaraAP-Dev/Teluk-Senja-Map-Roblox/issues).

## Versi 10.2, 25 Desember 2026

Versi pertama yang terbit di Roblox.

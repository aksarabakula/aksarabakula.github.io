# AKSARA Bakula

> Dokumentasi teknis, struktur repository, petunjuk instalasi, dan konfigurasi API di bawah mengacu pada repository pengumpulan akademik. Repository ini digunakan untuk publikasi website resmi melalui GitHub Pages.

**Analisis Keterjangkauan Spasial dan Radius Akses**  
Kawasan Banjar Bakula, Kalimantan Selatan

> Memetakan akses energi, memahami keterjangkauan.

AKSARA Bakula merupakan WebGIS interaktif untuk memetakan persebaran SPBU dan Pertashop serta menganalisis keterjangkauan spasial fasilitas penyalur BBM. Data spasial diolah menggunakan QGIS dan disajikan melalui peta interaktif 2D dan 3D.

**[Jelajahi WebGIS AKSARA Bakula](https://aksarabakula.github.io/)**

![Halaman utama AKSARA Bakula](assets/readme/landing.png)

## Cakupan proyek

| Fasilitas | SPBU | Pertashop | Kabupaten/kota | Kecamatan | Radius analisis |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 87 | 72 | 15 | 5 | 57 | 3 km |

Wilayah kajian meliputi Kota Banjarmasin, Kota Banjarbaru, Kabupaten Banjar, Kabupaten Barito Kuala, dan Kabupaten Tanah Laut.

## Fitur utama

### Peta interaktif 2D

![Dashboard persebaran fasilitas 2D](assets/readme/peta-2d.png)

- Pencarian fasilitas berdasarkan nama, alamat, kode, atau kecamatan.
- Filter jenis fasilitas, status operasional, dan wilayah.
- GPS, rekomendasi fasilitas terdekat berdasarkan jarak lurus dan filter aktif, serta tautan navigasi Google Maps.
- Informasi fasilitas dan status operasional berdasarkan jadwal WITA.
- Marker clustering, legenda dinamis, informasi peta, kontrol zoom, reset tampilan, serta alat ukur jarak dan luas berbahasa Indonesia.
- Layer pendukung berupa titik fasilitas, batas administrasi, nama wilayah, dan jaringan jalan utama.
- Dashboard analisis interaktif dengan diagram donat, peringkat wilayah, label persentase, dan rincian wilayah.

### Enam mode tampilan peta

| Mode | Fungsi |
| :--- | :--- |
| Persebaran SPBU dan Pertashop | Menampilkan lokasi dan informasi fasilitas. |
| Wilayah Dalam Jangkauan | Memvisualisasikan area dalam radius 3 km. |
| Wilayah Luar Jangkauan | Memvisualisasikan area di luar radius 3 km. |
| Persentase Luar Jangkauan Kabupaten/Kota | Membandingkan persentase luas luar jangkauan antarwilayah. |
| Persentase Luar Jangkauan Kecamatan | Menampilkan rincian persentase pada tingkat kecamatan. |
| Administrasi Kabupaten/Kota | Membedakan lima wilayah dengan warna kategori, bukan persentase. |

![Dashboard persentase luar jangkauan kabupaten dan kota](assets/readme/kabupaten-kota.png)

Pada mode administrasi, batas kecamatan dinonaktifkan secara default dan dapat ditampilkan melalui Layer Pendukung. Pergantian mode mengembalikan tampilan ke cakupan wilayah kajian.

### Citra satelit

![Mode administrasi dengan citra satelit dan layer pendukung aktif](assets/readme/citra-satelit.png)

Peta standar dan citra satelit Esri World Imagery tersedia pada mode persebaran serta administrasi. Warna batas administrasi menyesuaikan peta dasar. Screenshot memperlihatkan batas kecamatan yang diaktifkan melalui Layer Pendukung.

### Visualisasi 3D

![Model ilustratif SPBU dan informasi fasilitas pada peta 3D](assets/readme/peta-3d.png)

Peta 3D mendukung eksplorasi lokasi fasilitas, model ilustratif SPBU dan Pertashop, informasi fasilitas, serta visualisasi bangunan sekitar pada lokasi yang memiliki data pendukung. Pengguna dapat mengatur zoom, rotasi, dan kemiringan serta berpindah antara tampilan 2D dan 3D.

Antarmuka mendukung desktop dan perangkat seluler melalui pendekatan **Map-First**. Buku panduan tersedia melalui menu Panduan pada halaman utama.

## Hasil analisis spasial

| Keterjangkauan | Luas (km²) | Persentase |
| :--- | ---: | ---: |
| Dalam jangkauan | 1.446,56 | 12,85% |
| Luar jangkauan | 9.811,35 | 87,15% |
| Total wilayah kajian | 11.257,90 | 100% |

*Agregasi tingkat kabupaten/kota. Luas dibulatkan secara terpisah hingga dua desimal.*

Kabupaten Tanah Laut memiliki persentase luar jangkauan tertinggi (90,33%), sedangkan Kota Banjarmasin memiliki persentase terendah (3,00%). Sebanyak 11 dari 57 kecamatan memiliki nilai luar jangkauan 100% pada presisi data yang ditampilkan.

## Metodologi pengolahan data

1. Pengumpulan dan persiapan titik fasilitas, atribut, jaringan jalan, serta batas administrasi.
2. Analisis buffer 3.000 meter di QGIS.
3. Dissolve untuk menyatukan buffer yang bertumpang tindih.
4. Clip dan difference terhadap wilayah kajian untuk memperoleh wilayah dalam dan luar jangkauan.
5. Overlay hasil analisis dengan batas kabupaten/kota dan kecamatan.
6. Perhitungan luas dan persentase pada setiap wilayah administrasi.
7. Ekspor data menggunakan qgis2web dan pengembangan WebGIS 2D serta 3D.

Persentase luar jangkauan = (luas luar jangkauan / luas total wilayah) × 100%.

Tahapan utama analisis dilakukan melalui antarmuka QGIS. Dokumentasi ini menjelaskan alur pengolahan yang digunakan, bukan script Python pengolahan otomatis. Script/model reproduksi terpisah belum disertakan.

## Teknologi dan dependensi

| Komponen | Teknologi |
| :--- | :--- |
| Pengolahan spasial | QGIS, QuickOSM, qgis2web |
| Peta 2D | Leaflet |
| Peta 3D | MapLibre GL JS, OpenFreeMap |
| Basemap | OpenStreetMap, CARTO (opsional), Esri World Imagery |
| Pengembangan | HTML, CSS, JavaScript |
| Lokasi dan navigasi | Geolocation API, Google Maps |
| Publikasi | GitHub Pages |

Library yang disertakan di folder `js/` dan `css/` mencakup Leaflet, MarkerCluster, Leaflet Measure, Leaflet Locate, Leaflet Hash, Leaflet Photon, RotatedMarker, Layers Tree, Labelgun, RBush, Autolinker, dan Font Awesome. Versi spesifik mengikuti file library yang digunakan dalam project.

WebGIS bersifat statis dan tidak membutuhkan npm, framework backend, maupun database server. Koneksi internet diperlukan untuk layanan peta dasar dan komponen eksternal. WebGL diperlukan untuk visualisasi 3D.

## Struktur repository

```text
aksara-bakula/
├── README.md
├── assets/readme/
├── leaflet-tilelayer-wmts.js
└── webgis_spbuFixBitte/
    ├── README.md
    ├── .nojekyll
    ├── index.html
    ├── operational-status.js
    ├── assets/readme/
    ├── 3d/
    │   ├── peta3d.html
    │   ├── map3d.js
    │   ├── style.css
    │   └── data/
    ├── panduan/
    │   ├── panduan.html
    │   ├── config.js
    │   └── Buku_Panduan_AKSARA_Bakula.pdf
    └── qgis2web_2026_11_25-05_28_55_194681/
        ├── peta2d.html
        ├── status.js
        ├── webgis_spbu.qgz
        ├── data/
        ├── js/
        ├── css/
        └── legend/
```

## Dataset dan data pendukung

Data 2D tersedia di folder `webgis_spbuFixBitte/qgis2web_2026_11_25-05_28_55_194681/data/`.

| File | Isi |
| :--- | :--- |
| `SPBUdanPertashop_6.js` | Titik fasilitas |
| `Bataswilayah_2.js` | Batas kabupaten/kota |
| `BatasKecamatan_3.js` | Batas kecamatan |
| `Buffer3km_4.js` | Wilayah dalam jangkauan |
| `Luar_Jangkauan_Wilayah_0.js` | Wilayah luar jangkauan |
| `Persenluarjangkauanperkabupatenkota_0.js` | Persentase kabupaten/kota |
| `Persenluarjangkauanperkecamatan_1.js` | Persentase kecamatan |
| `JalanUtama_5.js` | Jaringan jalan utama |

Data spasial disimpan dalam objek GeoJSON yang dibungkus sebagai JavaScript. Data bangunan pendukung visualisasi 3D terdapat di folder `webgis_spbuFixBitte/3d/data/`. Penggunaan data mengikuti ketentuan sumber masing-masing.

Aplikasi menggunakan data statis pada browser, sehingga database/schema tidak diperlukan.

## Cara menjalankan project

### Menggunakan VS Code Live Server

1. Unduh repository melalui **Code → Download ZIP** lalu ekstrak, atau jalankan:

   ```bash
   git clone https://github.com/norkhalisyah162007-crypto/aksara-bakula.git
   cd aksara-bakula
   ```

2. Buka folder `webgis_spbuFixBitte` di Visual Studio Code.
3. Instal ekstensi Live Server apabila belum tersedia.
4. Klik kanan `index.html` dan pilih **Open with Live Server**.
5. Pilih peta 2D, peta 3D, atau panduan pada halaman utama.

### Alternatif menggunakan Python

Dari root repository:

```bash
cd webgis_spbuFixBitte
python -m http.server 8000
```

Buka http://localhost:8000/ melalui browser. Python hanya berfungsi sebagai server lokal opsional.

Gunakan browser modern dengan WebGL untuk peta 3D. Fitur GPS memerlukan izin lokasi dan lingkungan HTTPS atau localhost.

## Konfigurasi API

Konfigurasi basemap 2D terdapat pada file `status.js` dalam folder qgis2web. Repository akademik menggunakan konfigurasi tanpa credential asli.

```javascript
var ESRI_KEY = "MASUKKAN_API_KEY_DISINI";
var CARTO_KEY = "";
```

Peta standar OpenStreetMap dapat digunakan tanpa API key Esri. Citra satelit pada instalasi lokal membutuhkan key yang memiliki izin sesuai layanan. Jangan commit credential asli; gunakan key terbatas untuk aplikasi frontend dan jangan menyimpan credential rahasia di JavaScript publik.

## Project QGIS dan buku panduan

- File project QGIS: `webgis_spbuFixBitte/qgis2web_2026_11_25-05_28_55_194681/webgis_spbu.qgz`. Buka melalui **Project → Open** di QGIS dan periksa sumber layer. Path sumber data mungkin perlu disesuaikan; kelengkapan layer asli belum diverifikasi.
- [Buku Panduan AKSARA Bakula (PDF)](panduan/Buku_Panduan_AKSARA_Bakula.pdf).

## Sumber data

- Ditjen Migas, Kementerian ESDM — data penyalur BBM Semester I 2026.
- Google Maps — informasi lokasi dan jadwal fasilitas.
- [GADM](https://gadm.org/) — batas administrasi.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) — jaringan jalan dan konteks geografis.
- Esri World Imagery — citra satelit.
- [OpenFreeMap](https://openfreemap.org/) — peta dasar 3D.

## Batasan analisis

Radius 3 km merupakan parameter analisis berdasarkan jarak garis lurus, bukan standar resmi pelayanan atau jarak tempuh jalan. Persentase menggambarkan luas wilayah, bukan jumlah penduduk terlayani. Status operasional berdasarkan jadwal, bukan real-time. Model 3D bersifat ilustratif dan citra satelit bukan real-time.

## Tim pengembang

**Nor Khalisyah** · **Putri Deissyta Herliyana**

Mata Kuliah Geoinformatika  
Program Studi Teknologi Informasi, Fakultas Teknik  
Universitas Lambung Mangkurat · 2026

---

AKSARA Bakula — Desember 2026  
Dikembangkan untuk kepentingan akademik, bukan layanan resmi Pertamina.

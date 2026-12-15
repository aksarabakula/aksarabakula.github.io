# SIGAP Bakula

**Sistem Informasi Geografis Akses Penyalur BBM**  
Kawasan Banjar Bakula, Kalimantan Selatan

> Memetakan akses energi, memahami keterjangkauan.

SIGAP Bakula merupakan WebGIS interaktif untuk memetakan persebaran SPBU dan Pertashop serta menganalisis keterjangkauan spasial fasilitas penyalur BBM. Data diolah menggunakan QGIS dan disajikan melalui peta 2D dan 3D.

**[Jelajahi WebGIS](https://sigapbakula.github.io/)**

![Halaman utama SIGAP Bakula](assets/readme/landing.png)

## Cakupan proyek

| Fasilitas | SPBU | Pertashop | Kabupaten/Kota | Kecamatan | Radius analisis |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 87 | 72 | 15 | 5 | 57 | 3 km |

Wilayah kajian mencakup Kota Banjarmasin, Kota Banjarbaru, Kabupaten Banjar, Kabupaten Barito Kuala, dan Kabupaten Tanah Laut.

## Fitur utama

### Peta interaktif 2D

![Peta interaktif 2D SIGAP Bakula](assets/readme/peta-2d.png)

- Pencarian fasilitas dan filter jenis, status operasional, serta wilayah.
- GPS, rekomendasi fasilitas terdekat sesuai filter, dan navigasi Google Maps.
- Informasi fasilitas dan status operasional berdasarkan jadwal WITA.
- Lima mode tampilan peta, dashboard analisis, serta alternatif peta dasar citra satelit.

### Visualisasi 3D

![Visualisasi 3D SIGAP Bakula](assets/readme/peta-3d.png)

Eksplorasi persebaran fasilitas, model ilustratif SPBU dan Pertashop, serta bangunan sekitar melalui kontrol perbesaran, rotasi, dan kemiringan peta. Pilihan fasilitas terintegrasi dengan peta 2D.

Antarmuka mendukung perangkat seluler melalui pendekatan **Map-First**. Buku panduan dapat dibaca atau diunduh melalui menu **Panduan** pada halaman utama.

## Hasil analisis spasial

Analisis buffer 3 km, dissolve, dan overlay digunakan untuk menghitung luas wilayah dalam dan luar jangkauan fasilitas.

| Keterjangkauan | Luas (km²) | Persentase |
| :--- | ---: | ---: |
| Dalam jangkauan | 1.446,56 | 12,85% |
| Luar jangkauan | 9.811,35 | 87,15% |
| Total wilayah kajian | 11.257,90 | 100% |

*Agregasi tingkat kabupaten/kota. Nilai luas dibulatkan secara terpisah hingga dua desimal.*

Kabupaten Tanah Laut memiliki persentase luar jangkauan tertinggi (90,33%), sedangkan Kota Banjarmasin memiliki persentase terendah (3,00%). Sebanyak 11 dari 57 kecamatan memiliki nilai luar jangkauan 100% pada presisi data yang ditampilkan.

## Teknologi

| Komponen | Teknologi |
| :--- | :--- |
| Pengolahan spasial | QGIS, QuickOSM, qgis2web, GeoJSON |
| Pemetaan 2D | Leaflet |
| Pemetaan 3D | MapLibre GL JS, OpenFreeMap |
| Peta dasar | CARTO, OpenStreetMap, Esri World Imagery |
| Pengembangan web | HTML, CSS, JavaScript |
| Lokasi dan navigasi | Geolocation API, Google Maps |
| Publikasi | GitHub Pages |

## Sumber data

- Ditjen Migas, Kementerian ESDM — data penyalur BBM Semester I 2026.
- Google Maps — informasi lokasi dan jadwal fasilitas.
- [GADM](https://gadm.org/) — batas administrasi.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) — jaringan jalan dan konteks geografis.

## Batasan analisis

Radius 3 km merupakan parameter analisis berbasis jarak garis lurus, bukan standar resmi pelayanan atau jarak tempuh jalan. Persentase menunjukkan cakupan luas wilayah, bukan jumlah penduduk terlayani. Status operasional mengacu pada jadwal, bukan pemantauan langsung. Model 3D bersifat ilustratif.

## Tim pengembang

**Nor Khalisyah** · **Putri Deissyta Herliyana**

Mata Kuliah Geoinformatika  
Program Studi Teknologi Informasi, Fakultas Teknik  
Universitas Lambung Mangkurat · 2026

---

SIGAP Bakula — Versi 1.1 · Desember 2026  
Dikembangkan untuk kepentingan akademik, bukan layanan resmi Pertamina.

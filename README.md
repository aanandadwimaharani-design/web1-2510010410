# web1-2510010410
Proyek Praktikum WEB 1 UNISKA - SASIRANGAN

# Sasirangan Banua
Website katalog UMKM fiktif yang menampilkan kain dan busana Sasirangan khas Banjarmasin, Kalimantan Selatan.

## Deskripsi Proyek
Sasirangan Banua merupakan website katalog produk yang dibuat sebagai proyek praktikum mata kuliah Pemrograman Web 1. Website ini memperkenalkan produk Sasirangan sekaligus menyediakan fitur pencarian, filter kategori, dan formulir pemesanan.

## Fitur Website
- Katalog produk kain, pakaian, dan aksesoris Sasirangan.
- Data katalog dimuat dari file `data/katalog.json` menggunakan Fetch API.
- Pencarian produk berdasarkan nama atau informasi produk.
- Filter produk berdasarkan kategori.
- Informasi mengenai Sasirangan Banua.
- Formulir pemesanan dengan validasi JavaScript.
- Ringkasan pesanan yang dapat diteruskan melalui WhatsApp.
- Widget jadwal salat Banjarmasin menggunakan API MyQuran.
- Favicon sebagai identitas website.
- Tampilan responsif untuk perangkat desktop dan mobile.

## Teknologi yang Digunakan

- HTML5
- CSS3
- JavaScript
- Fetch API
- JSON
- Public API MyQuran
- Git dan GitHub

## Struktur Folder
```text
web1-2510010410/
│
├── css/
│   └── style.css
│
├── data/
│   └── katalog.json
│
├── img/
│   ├── bayam-raja.svg
│   ├── favicon.svg
│   ├── gigi-haruan.svg
│   ├── iris-pudak.svg
│   ├── kambang-kacang.svg
│   ├── naga-balimbur.svg
│   └── ombak-sinapur-karang.svg
│
├── js/
│   ├── form.js
│   ├── jadwal-salat.js
│   └── katalog.js
│
├── index.html
├── kontak.html
├── README.md
└── LOG-AI.md
```

## Cara Menjalankan Website
1. Clone atau unduh repositori GitHub.
2. Buka folder proyek menggunakan Visual Studio Code.
3. Jalankan `index.html` menggunakan ekstensi Live Server.
4. Pastikan koneksi internet aktif agar data dari API dapat dimuat.
5. Buka halaman katalog dan halaman pemesanan untuk mencoba fitur website.

## Sumber Data
- Data produk: file lokal `data/katalog.json`.
- Jadwal salat: API MyQuran.
- Motif dan ilustrasi: aset SVG yang tersedia di folder `img`.

## Pengujian Website
Website diuji menggunakan Google Lighthouse pada perangkat mobile dengan empat kategori penilaian:

- Performance
- Accessibility
- Best Practices
- SEO

Hasil pengujian akhir:
- `index.html`: 100 untuk seluruh kategori.
- `kontak.html`: 100 untuk seluruh kategori.

## Identitas Pembuat

**Nama:** ANANDA DWI MAHARANI  
**NIM:** 2510010410  
**Program Studi:** Teknik Informatika  
**Kalas:** 3G Teknik Informatika/Regular Malam BJM
**Universitas:** UNISKA MAB  
**Mata Kuliah:** Praktikum Pemrograman Web 1

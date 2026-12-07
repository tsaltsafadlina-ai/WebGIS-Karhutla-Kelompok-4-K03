# WebGIS ASAL · ASAp Lampung

WebGIS untuk memodelkan sebaran dan dampak asap kebakaran hutan dan lahan (karhutla) di Provinsi Lampung pada 19 kejadian tahun 2023–2026. Nama **ASAL** merupakan singkatan dari **ASA**p **L**ampung, sekaligus mencerminkan tujuan WebGIS ini, yaitu menelusuri asal sebaran asap, dari titik api hingga wilayah yang terpapar.

Dibuat untuk mata kuliah **GD4103 Sistem Informasi Geografis**, Program Studi Teknik Geodesi dan Geomatika, Institut Teknologi Bandung.

## Fitur utama

- **Peta interaktif**: titik api FIRMS, dispersi asap HYSPLIT beserta lintasan maju 24 jam, AOD dan PM2.5 CAMS, arah angin ERA5 (panah dan animasi aliran), penduduk WorldPop, prioritas dampak, serta fasilitas dan infrastruktur.
- **Filter dan animasi waktu**: pemilihan tanggal kejadian, kabupaten/kota, dan animasi antarkejadian.
- **Simulasi skenario**: angin manual, pengali emisi, penambahan sumber api, ambang kelas paparan, dan bobot prioritas AHP.
- **Analisis**: grafik titik api per kejadian, peringkat kabupaten/kota, tutupan lahan, mawar angin, dan sebaran bulanan.
- **Layout peta**: ekspor peta lengkap dengan judul, grid koordinat, arah utara, skala, legenda, peta lokasi, dan sumber data (PNG).
- **Unduh data**: CSV dan GeoJSON sesuai filter yang aktif.
- **Asisten (mode FAQ)**: menjawab pertanyaan seputar data, istilah, dan cara penggunaan, serta dapat mengatur tampilan peta.

## Menjalankan

WebGIS ini berupa satu berkas `index.html`; semua data sudah tertanam di dalamnya.

- **Secara lokal**: buka `index.html` di browser (Chrome, Edge, atau Firefox) dengan koneksi internet aktif.
- **GitHub Pages**:
  1. Unggah `index.html` dan `README.md` ke cabang `main` repositori.
  2. Buka **Settings → Pages**.
  3. Pada **Build and deployment**, pilih **Deploy from a branch**, cabang `main`, folder `/ (root)`, lalu **Save**.
  4. Setelah beberapa menit, WebGIS dapat diakses di `https://<nama-pengguna>.github.io/<nama-repositori>/`.

Koneksi internet diperlukan untuk memuat pustaka Leaflet (cdnjs) dan huruf Poppins (Google Fonts).

## Sumber data

| Data | Sumber |
|---|---|
| Titik api | NASA FIRMS, VIIRS NOAA-20 (375 m) |
| Dispersi asap | NOAA ARL HYSPLIT + GDAS1 |
| AOD dan PM2.5 | ECMWF CAMS |
| Angin | ECMWF ERA5 (10 m, rerata harian) |
| Penduduk | WorldPop 2023–2026 |
| Fasilitas dan jalan | © OpenStreetMap contributors |
| Batas administrasi | BPS / HDX COD-AB |
| Peta dasar | Natural Earth |

## Keterbatasan

- Nilai HYSPLIT adalah faktor dispersi relatif (unit-source), bukan konsentrasi asap dalam µg/m³.
- Skenario angin manual dan sumber api tambahan memakai plume Gaussian sederhana, bukan HYSPLIT ulang.
- PM2.5 dan AOD CAMS merupakan keluaran model global, bukan pengukuran stasiun.
- Data mencakup kejadian terpilih 2023–2026 dan bukan sistem peringatan dini.

## Dosen pengampu

- Ir. Agung Budi Harto, M.Sc., Ph.D.
- Dr. Rio Raharja, S.T., M.T.

## Anggota kelompok

| Nama | NIM |
|---|---|
| Desi Yohana Sijabat | 15123005 |
| Marcellinus Evans Susanto | 15123057 |
| Alif Zaki Ramadhani | 15123066 |
| Ihzra Ghazali | 15123094 |
| Tsaltsa Fadlina | 15123104 |

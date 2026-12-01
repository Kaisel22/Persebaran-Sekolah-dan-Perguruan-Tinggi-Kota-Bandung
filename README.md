# WebGIS Sebaran Sekolah Kota Bandung (prototipe)

Peta interaktif SD/MI, SMP/MTs, SMA/SMK/MA dan perguruan tinggi di 30 kecamatan Kota Bandung.

## Cara membuka
Data dimuat dengan `fetch`, jadi buka lewat server lokal, bukan dobel-klik file:

```
cd webgis-sekolah-bandung
python3 -m http.server 8000
# buka http://localhost:8000
```
Butuh internet untuk Leaflet (cdnjs) dan font. Peta dasar dipilih lewat tombol "Peta dasar" di peta.

## Fitur
- Titik per jenjang (warna seragam), filter jenjang & status, pencarian nama/singkatan.
- Peta kecamatan berwarna (jumlah atau kepadatan), legenda, judul peta, skala, arah utara, sumber.
- Tab **Jenjang**: informasi lengkap per jenjang (SD, SMP, SMA, PT): total, negeri/swasta, bentuk (SD/MI, SMP/MTs, SMA/SMK/MA, Universitas/Institut/Politeknik/Sekolah Tinggi/Akademi), titik per km², jumlah kecamatan terlayani, grafik sebaran 30 kecamatan (negeri vs swasta), dan daftar nama yang bisa disaring.
- Tab **Cerita** (story map): area yang dibahas disorot (luar area diredupkan, batas oranye tebal, nama kecamatan di tengah). 36 langkah yang berjalan otomatis (bisa dijeda, maju/mundur, atau lompat lewat daftar bab): pembuka kota, 4 bab jenjang, tur 30 kecamatan dari barat ke timur, dan penutup. Narasi dihitung otomatis dari data, jadi ikut berubah bila data diperbarui.
- **Ikon per jenjang**: pensil (SD/MI), buku (SMP/MTs), labu kimia (SMA/SMK/MA), gedung berpilar (Perguruan Tinggi, bentuk kotak). Satu ikon per jenjang: berwarna penuh = negeri, putih bergaris = swasta. Nama perguruan tinggi ditulis lengkap tanpa singkatan (diuraikan di `verify.py`); singkatan lama tetap bisa dicari. Ukuran menyesuaikan zoom; di layar sentuh ikon lebih besar.
- Tab **Jarak**: tentukan titik rumah (klik peta, geser pin, atau Lokasi saya), radius 1–5 km dengan jumlah sekolah di dalamnya, 10 titik terdekat, dan **rute ke beberapa tujuan sekaligus** (maks. 9): urutan kunjungan terpendek dihitung otomatis (semua urutan dicoba), jarak per ruas dan total, opsi kembali ke rumah, serta tombol buka rute lengkap di Google Maps. Rute, jarak, dan **waktu tempuh** dihitung langsung di peta oleh layanan OSRM gratis berbasis OSM (routing.openstreetmap.de; mobil/jalan kaki/sepeda, tanpa data macet). Bila layanan tak terjangkau, cadangannya Dijkstra pada jaringan jalan OSM dalam kota, lalu garis lurus. Radius tetap garis lurus.
- **Peta dasar** (tombol di peta): OpenStreetMap (bawaan, transparansi 50%), citra satelit Esri (60%), dan **peta bawaan** dari data OSM yang ikut dimuat (`data/latar_bandung.geojson`: sungai, kolam, taman, lapangan, makam, sawah, area sekolah/kampus; dibuat `scripts/ov_latar.py` lalu `scripts/latar.py`). Bila peta online tidak bisa dimuat (misalnya di tampilan Claude), otomatis pindah ke peta bawaan.
- **Jalan OSM** (`data/jalan_bandung.json`, Overture transportation 2026-11-18 sumber OSM, dibuat `scripts/ov_roads.py` lalu `scripts/roads.py`): dipotong tepat di batas Kota Bandung; jalan utama tampil saat diperkecil, jalan lingkungan dan nama jalan saat diperbesar. Bisa dimatikan lewat centang "Jalan OSM".
- **Simbol batas gaya RBI** (`data/batas_bandung.geojson`, dibuat `scripts/batas.py`): batas kota garis-titik-titik tebal, batas kecamatan garis-titik-titik-titik tipis. Geometri batas tetap dari Overture Divisions (turunan OSM) karena server BIG tidak terjangkau dari lingkungan pembuatan.
- Tab **Kecamatan**: tabel bisa diurutkan per kolom, Unduh CSV, Salin tabel. Rekap statis juga ada di `data/rekap_kecamatan.csv`.
- Tab **Tentang**: sumber data, alur pengolahan, cara membaca.
- Responsif: laptop/desktop (panel samping), tablet, ponsel potret (peta di atas), ponsel lanskap (panel sempit di samping).

## Isi folder
- `index.html` — aplikasi (Leaflet 1.9.4)
- `data/sekolah_bandung.geojson` — 665 titik yang lolos validasi (awal 1.049). Properti: nama, jenjang (SD/SMP/SMA/PT), bentuk (SD/MI/SMP/MTs/SMA/SMK/MA/Universitas/...), status, dasar_status, alamat, kecamatan, sumber, id_sumber
- `data/kecamatan_bandung.geojson` — 30 poligon kecamatan + luas_km2 + jumlah per jenjang
- `data/titik_dihapus.csv` — 384 titik yang dihapus (kolom `tahap`: 2 = duplikat/bukan sekolah, 3 = tidak pasti) beserta alasannya
- `scripts/` — skrip Python: ov_div.py & ov_fetch.py (unduh), process.py (tahap 1: klasifikasi & gabung awal), clean.py (tahap 2: hapus duplikat), verify.py (tahap 3: buang titik tidak pasti). Urutan: process.py → clean.py → verify.py
- `data/rekap_kecamatan.csv` — rekap jumlah per kecamatan

## Sumber data
- OpenStreetMap: poligon sekolah/kampus (landuse & bangunan berkelas school/university/college), diambil lewat tema `base` dan `buildings` Overture Maps rilis 2026-11-18 yang menyimpan ID asli OSM (mis. `w530592293`). Lisensi ODbL.
- Overture Maps Places (rilis 2026-11-18, sumber Meta/Microsoft): titik berkategori sekolah/kampus, confidence ≥ 0,45. Lisensi CDLA-Permissive-2.0.
- Batas kecamatan: Overture Divisions (`localadmin`, turunan OSM), dipilih yang titik tengahnya berada di dalam poligon Kota Bandung.
- Overpass API tidak bisa dipakai dari lingkungan pembuatan (diblokir jaringan), sehingga titik OSM berbentuk *node* belum masuk. Bila Overpass bisa diakses, jalankan ulang dengan query `amenity=school|university|college` di area Kota Bandung untuk melengkapi.

## Cara pengolahan
1. Jenjang ditentukan dari nama (pola SD/SDN/MI, SMP/MTs, SMA/SMK/MA, Universitas/Institut/Politeknik/Sekolah Tinggi/Akademi). TK/PAUD, kursus, unit di dalam kampus (fakultas, prodi, himpunan, gedung) dan nama yang menyebut daerah lain dibuang.
2. Duplikat digabung bila jenjang sama, jarak < 400 m (PT < 900 m), nomor sama, dan nama ternormalisasi sama/mirip. Data OSM diprioritaskan.
3. Status: "Negeri" bila nama memuat Negeri/SDN/SMPN/SMAN/SMKN/MIN/MTsN/MAN, atau PT ada di daftar PTN. Selain itu "Swasta (dugaan)".

## Pembersihan tahap 2 (clean.py)
- Titik yang bukan sekolah dibuang (ruang guru, kantor, PMR, paguyuban/alumni, PPID, nama tahun angkatan, nama hanya "SD").
- Sekolah negeri bernomor (SMPN/SMAN/SMKN/MTsN/MAN) dianggap unik se-kota: titik ganda digabung, titik yang namanya menyebut daerah lain (Ciwidey, Margaasih, dll.) dihapus.
- SD dicocokkan lewat nama + nomor, termasuk penulisan berbeda (SDN 032 Tilil = SD Negeri 32 Tilil) dan nomor lama vs baru bila titiknya berimpit (< 40 m).
- Nama sama persis pada jenjang sama hanya disimpan satu.
- Perguruan tinggi: singkatan dan nama Inggris diseragamkan ke nama baku (ITB = Institut Teknologi Bandung, UNPAR = Parahyangan Catholic University, dst.), lalu satu titik per institusi di kampus utamanya. Nama asli dari sumber disimpan di `nama_sumber`.
- Titik yang dipertahankan: nama institusi murni (untuk PT), lalu sumber OSM, lalu yang punya alamat, lalu confidence tertinggi.

## Validasi tahap 3 (verify.py)
- Titik tanpa alamat, alamat tanpa nama jalan/nomor, alamat yang menyebut daerah lain, atau kode pos di luar Kota Bandung dibuang.
- Perguruan tinggi yang tidak bisa dipastikan dibuang (dicek satu per satu, alasan di CSV): nama lama yang sudah dilebur, kampus di kota lain, lembaga kursus, nama Inggris tanpa padanan resmi.
- Alamat kampus utama yang tertukar di sumber dikoreksi manual (ITB, Unpad, Unpar, Unisba, Widyatama, Polman, Politeknik STTT).
- Status tidak lagi berlabel "dugaan": sekolah negeri selalu memakai kata "Negeri" pada nama resminya; PT negeri dicocokkan ke daftar PTN/PT kedinasan.

## Yang belum ada / perlu diverifikasi
- Jumlah lebih kecil dari data resmi (Dapodik kemungkinan mencatat jauh lebih banyak, terutama SD dan SMP swasta). Cocokkan dengan **Dapodik** (dapo.kemdikbud.go.id) untuk SD–SMA dan **PDDikti** (pddikti.kemdiktisaintek.go.id) untuk PT.
- Karena titik tanpa alamat dibuang, sebagian sekolah yang benar ada (terutama dari OSM) ikut hilang. Semuanya tercatat di titik_dihapus.csv dan bisa dikembalikan setelah alamatnya dilengkapi.
- Tidak ada NPSN, akreditasi, jumlah siswa/guru, kode PT.
- Kampus cabang (mis. UPI Cibiru, UIN Kampus II, Unpas Setiabudi) ikut digabung ke kampus utama; bisa dikembalikan dari titik_dihapus.csv bila diperlukan.
- Telkom University di peta adalah kampus Lembong; kampus utamanya di Bojongsoang (Kab. Bandung, di luar kota).
- Lokasi titik Overture kadang bergeser atau salah kategori; sebagian kecil nama PT masih bisa berupa lembaga non-PT.

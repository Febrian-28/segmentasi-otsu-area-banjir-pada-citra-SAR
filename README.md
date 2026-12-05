# Analisis Pengaruh Mean Filter dan Gaussian Filter terhadap Kualitas Citra dalam Mendukung Segmentasi Area Banjir

## 1. Deskripsi Proyek

Proyek ini berisi implementasi eksperimen pengolahan citra digital untuk mengamati pengaruh **Mean Filter** dan **Gaussian Filter** terhadap kualitas citra serta hasil segmentasi area banjir.

Tahapan utama yang dilakukan adalah membaca pasangan citra banjir dan *ground truth mask*, melakukan prapemrosesan, menambahkan derau speckle terkontrol untuk kebutuhan pengujian, menerapkan beberapa konfigurasi filter, lalu melakukan segmentasi menggunakan metode **Otsu Thresholding**. Hasilnya dievaluasi dari dua sisi, yaitu kualitas citra setelah filtering dan ketepatan segmentasi area banjir.

Eksperimen utama dijalankan melalui notebook:

`Eksperimen_PCD_Mean_Gaussian_Otsu_Otomatis.ipynb`

Notebook disusun mengikuti delapan tahapan penelitian:

1. Pengumpulan citra banjir dan *ground truth mask*.
2. Prapemrosesan dan normalisasi citra.
3. Penapisan derau menggunakan beberapa konfigurasi filter.
4. Evaluasi kualitas citra menggunakan MSE dan PSNR.
5. Pemilihan konfigurasi filter secara otomatis.
6. Segmentasi menggunakan Otsu Thresholding.
7. Evaluasi hasil segmentasi.
8. Visualisasi dan analisis hasil.

## 2. Tujuan

Tujuan eksperimen ini adalah:

- Membandingkan hasil Mean Filter dan Gaussian Filter dalam meredam derau pada citra.
- Mengamati perubahan kualitas citra berdasarkan nilai MSE dan PSNR.
- Mengetahui pengaruh hasil filtering terhadap proses segmentasi area banjir menggunakan Otsu.
- Membandingkan hasil segmentasi berdasarkan OA, F1-Score, IoU, dan Kappa.
- Menguji pemilihan konfigurasi filter secara otomatis berdasarkan nilai MSE terkecil.

## 3. Dataset

### Struktur dan isi dataset

Folder dataset pada proyek ini terdiri atas:

- `Image/` berisi 290 file citra dengan format JPG.
- `Mask/` berisi 290 file mask dengan format PNG.
- `metadata.csv` berisi daftar pasangan nama file citra dan mask.

Setiap citra pada folder `Image/` dipasangkan dengan mask yang memiliki nama dasar file yang sama pada folder `Mask/`. Contohnya:

| Citra | Ground truth mask |
|---|---|
| `0.jpg` | `0.png` |
| `1.jpg` | `1.png` |
| `10.jpg` | `10.png` |

Mask digunakan sebagai acuan atau *ground truth* untuk mengevaluasi hasil segmentasi. Pada proses eksperimen, mask diubah menjadi citra biner dengan ambang 127.

**Catatan sumber dataset:** arsip proyek yang diberikan memuat citra, mask, dan `metadata.csv`, tetapi tidak mencantumkan alamat halaman unduhan atau identitas sumber dataset secara eksplisit. Karena itu, sumber asli dataset perlu ditambahkan berdasarkan halaman tempat dataset tersebut diperoleh. Jangan mencantumkan tautan sumber yang belum diverifikasi.

### Sampel yang digunakan dalam eksperimen

Notebook memilih 30 pasang citra dari pasangan citra dan mask yang tersedia. Pemilihan sampel menggunakan `seed = 42` agar proses pemilihan dapat diulang dengan hasil yang konsisten selama isi dataset dan urutan file tidak berubah.

Tiga kelompok kondisi yang digunakan dalam rancangan eksperimen adalah:

| Kondisi citra | Jumlah sampel |
|---|---:|
| Genangan Luas | 10 |
| Aliran Sempit/Bercabang | 10 |
| Kontras Rendah | 10 |
| **Total** | **30** |

Nama kelompok tersebut merupakan kategori pengujian yang digunakan dalam notebook. Kategori ini tidak berasal dari kolom kelas pada `metadata.csv`.

## 4. Metode dan Alur Pengolahan

### 4.1 Pengumpulan data

Program membaca pasangan citra dan mask dari folder `Image/` dan `Mask/`. Pasangan yang digunakan harus memiliki nama dasar file yang sama.

### 4.2 Prapemrosesan

Citra diseragamkan menjadi ukuran **512 × 512 piksel** dan diubah ke bentuk grayscale. Pada fungsi kalibrasi yang digunakan notebook, nilai citra dikonversi ke skala dB dengan persamaan:

\[
\sigma^0_{dB} = 10\log_{10}(\sigma^0)
\]

Setelah itu, citra dinormalisasi ke rentang intensitas 8-bit, yaitu 0 sampai 255. Mask diubah menjadi biner menggunakan ambang 127.

### 4.3 Penambahan derau

Notebook menambahkan derau speckle terkontrol pada citra untuk membentuk kondisi pengujian. Nilai acak dikendalikan menggunakan seed agar eksperimen dapat direproduksi.

Dengan demikian, hasil pengujian filtering pada notebook merupakan hasil eksperimen terhadap citra yang telah diberi derau secara terkontrol, bukan semata-mata pengukuran kondisi derau alami pada citra sumber.

### 4.4 Konfigurasi filter

Terdapat tujuh konfigurasi filter yang dibandingkan:

| Kode | Jenis filter | Kernel | Sigma |
|---|---|---:|---:|
| M3 | Mean Filter | 3 × 3 | - |
| M5 | Mean Filter | 5 × 5 | - |
| M7 | Mean Filter | 7 × 7 | - |
| G3,1.0 | Gaussian Filter | 3 × 3 | 1.0 |
| G3,1.5 | Gaussian Filter | 3 × 3 | 1.5 |
| G5,1.0 | Gaussian Filter | 5 × 5 | 1.0 |
| G5,1.5 | Gaussian Filter | 5 × 5 | 1.5 |

Mean Filter menghitung rata-rata nilai piksel dalam area kernel. Gaussian Filter menggunakan pembobotan Gaussian sehingga kontribusi piksel di sekitar pusat kernel tidak sama.

### 4.5 Evaluasi kualitas citra

Kualitas citra hasil filter dibandingkan dengan citra acuan menggunakan:

- **MSE (Mean Squared Error):** mengukur rata-rata kuadrat selisih nilai piksel. Nilai yang lebih kecil menunjukkan perbedaan yang lebih kecil terhadap citra acuan.
- **PSNR (Peak Signal-to-Noise Ratio):** mengukur rasio sinyal terhadap derau dalam satuan dB. Nilai yang lebih besar menunjukkan kualitas rekonstruksi yang lebih baik menurut metrik ini.

### 4.6 Pemilihan filter otomatis

Notebook memilih konfigurasi filter berdasarkan nilai MSE terkecil untuk setiap citra. Jika beberapa konfigurasi memiliki selisih MSE kurang dari 0,01 terhadap nilai minimum, konfigurasi dengan ukuran kernel lebih kecil diprioritaskan.

### 4.7 Segmentasi Otsu

Citra hasil filtering diproses menggunakan **Otsu Thresholding**. Metode ini menentukan nilai ambang secara otomatis berdasarkan distribusi intensitas citra.

Dalam implementasi notebook, program membandingkan hasil binerisasi normal dan invers untuk menentukan orientasi hasil yang memiliki irisan piksel air lebih besar terhadap *ground truth mask*. Pada hasil mask, piksel putih (255) merepresentasikan area air dan piksel hitam (0) merepresentasikan area daratan.

### 4.8 Evaluasi segmentasi

Hasil segmentasi dibandingkan dengan *ground truth mask* menggunakan empat metrik:

- **Overall Accuracy (OA):** proporsi seluruh piksel yang diklasifikasikan dengan benar.
- **F1-Score:** ukuran keseimbangan antara *precision* dan *recall*.
- **Intersection over Union (IoU):** perbandingan luas irisan area prediksi dan area acuan terhadap luas gabungannya.
- **Kappa:** ukuran kesepakatan hasil klasifikasi dengan memperhitungkan kesepakatan yang mungkin terjadi secara kebetulan.

## 5. Struktur Folder

Struktur utama arsip proyek:

```text
kode final pcd/
├── Eksperimen_PCD_Mean_Gaussian_Otsu_Otomatis.ipynb
├── metadata.csv
├── Image/
│   ├── 0.jpg
│   ├── 1.jpg
│   └── ...
├── Mask/
│   ├── 0.png
│   ├── 1.png
│   └── ...
└── results/
    ├── 1_audit_dan_split_data.csv
    ├── 1_evaluasi_7_konfigurasi_30_citra.csv
    ├── 2_baseline_metrics.csv
    ├── 2_hasil_pemilihan_filter_otomatis_30_citra.csv
    ├── 3_hasil_eksperimen_filter.csv
    ├── baseline_outputs/
    ├── Tabel_1_Kualitas_Citra_MSE_PSNR.csv
    ├── Tabel_2_Frekuensi_Filter_Otomatis.csv
    ├── Tabel_3_Perbandingan_Akurasi_Segmentasi_Otsu.csv
    ├── Tabel_4_Evaluasi_Akhir_Per_Kondisi.csv
    └── ... (gambar hasil visualisasi)
```

Folder `results/` menyimpan tabel evaluasi, hasil pemilihan filter, keluaran baseline, dan gambar visualisasi. Beberapa berkas hasil sudah tersedia di dalam arsip sebagai keluaran eksperimen sebelumnya. Untuk memperoleh hasil baru dari notebook, jalankan seluruh sel notebook dan periksa kembali berkas yang dihasilkan.

## 6. Perangkat dan Library

Eksperimen menggunakan Python dan beberapa library berikut:

| Library | Kegunaan |
|---|---|
| OpenCV (`cv2`) | Membaca, mengubah ukuran, memfilter, dan melakukan thresholding citra |
| NumPy | Operasi array dan perhitungan numerik |
| Pandas | Mengolah data hasil eksperimen dan menyimpan tabel CSV |
| Matplotlib | Menampilkan serta menyimpan grafik dan visualisasi |
| scikit-learn | Menghitung confusion matrix dan Cohen's Kappa |
| Jupyter Notebook | Menjalankan eksperimen secara bertahap |

## 7. Panduan Menjalankan Program

### Langkah 1 — Siapkan folder proyek

Ekstrak arsip ZIP. Pastikan notebook, folder `Image/`, folder `Mask/`, dan `metadata.csv` berada dalam satu folder utama seperti struktur pada bagian sebelumnya.

Jangan memindahkan notebook keluar dari folder utama karena kode menggunakan alamat folder relatif, yaitu `Image`, `Mask`, dan `results`.

### Langkah 2 — Siapkan Python

Gunakan Python yang sudah terpasang di komputer. Disarankan menggunakan lingkungan virtual agar library proyek tidak bercampur dengan proyek Python lainnya.

Contoh membuat dan mengaktifkan lingkungan virtual:

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux atau macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Langkah 3 — Pasang library

Jalankan perintah berikut pada terminal:

```bash
pip install numpy pandas matplotlib opencv-python scikit-learn jupyter
```

### Langkah 4 — Jalankan Jupyter Notebook

Masuk ke folder proyek melalui terminal, kemudian jalankan:

```bash
jupyter notebook
```

Setelah halaman Jupyter terbuka di browser, pilih file:

`Eksperimen_PCD_Mean_Gaussian_Otsu_Otomatis.ipynb`

Notebook juga dapat dibuka menggunakan Visual Studio Code apabila ekstensi Python dan Jupyter sudah terpasang.

### Langkah 5 — Jalankan eksperimen

Jalankan setiap sel notebook secara berurutan dari bagian paling atas menggunakan menu **Run All** atau tombol **Shift + Enter** untuk menjalankan sel satu per satu.

Pastikan folder `Image/` dan `Mask/` dapat dibaca oleh notebook. Notebook membutuhkan setidaknya 30 pasangan citra dan mask yang sesuai agar menggunakan data lokal. Jika pasangan lokal yang terdeteksi kurang dari 30, kode pada notebook akan beralih ke data simulasi yang dibuat di dalam program.

### Langkah 6 — Periksa hasil

Setelah seluruh sel selesai dijalankan, periksa folder `results/`. Tabel CSV dan gambar hasil visualisasi disimpan di folder tersebut sesuai perintah pada notebook.

## 8. Hasil yang Dihasilkan

Secara umum, proses eksperimen menghasilkan:

1. Tabel evaluasi MSE dan PSNR untuk citra tanpa filter dan tujuh konfigurasi filter.
2. Tabel konfigurasi filter yang terpilih secara otomatis untuk setiap citra.
3. Tabel frekuensi pemilihan konfigurasi filter.
4. Tabel perbandingan hasil segmentasi Otsu berdasarkan OA, F1-Score, IoU, dan Kappa.
5. Ringkasan evaluasi berdasarkan kondisi citra.
6. Grafik perbandingan metrik dan visualisasi citra hasil filtering serta segmentasi.

File CSV dapat dibuka menggunakan Microsoft Excel, LibreOffice Calc, atau aplikasi pengolah data lainnya. Gambar PNG dapat digunakan untuk memeriksa hasil visual secara langsung.

## 9. Catatan Penggunaan dan Batasan

- Pastikan pasangan file citra dan mask benar-benar sesuai sebelum menjalankan eksperimen.
- Pemilihan sampel menggunakan seed tetap, tetapi hasil dapat berubah jika isi atau urutan file dataset berubah.
- Penambahan derau pada notebook dilakukan secara terkontrol untuk kebutuhan eksperimen.
- Nilai MSE dan PSNR mengukur kedekatan hasil filter terhadap citra acuan, sedangkan OA, F1-Score, IoU, dan Kappa mengukur hasil segmentasi terhadap mask acuan. Kedua kelompok metrik tersebut memiliki tujuan evaluasi yang berbeda.
- Hasil eksperimen perlu dianalisis bersama visualisasi, bukan hanya berdasarkan satu nilai metrik.
- Sumber asli dataset belum dicantumkan di dalam arsip yang diperiksa. Tambahkan nama dataset dan tautan sumber resmi setelah memastikan asal data yang digunakan.
- Arsip tidak menyertakan file `requirements.txt`. Perintah instalasi library tersedia pada bagian panduan di atas.

## 10. Penutup

Proyek ini digunakan untuk mempelajari penerapan filtering citra dan segmentasi area banjir melalui perbandingan Mean Filter, Gaussian Filter, dan Otsu Thresholding. Hasil pengujian diharapkan dapat memberikan gambaran mengenai pengaruh konfigurasi filter terhadap kualitas citra serta ketepatan segmentasi berdasarkan *ground truth mask*.

## Ketersediaan Dataset

Dataset yang digunakan dalam penelitian ini terdiri atas 290 citra banjir dan 290 ground truth mask. Dataset tidak disertakan secara langsung dalam repository GitHub karena ukuran dan jumlah file yang cukup besar.

Untuk menjalankan eksperimen menggunakan data asli, pengguna perlu menyediakan dataset secara terpisah dengan struktur folder `Image/` dan `Mask/`. Kedua folder tersebut harus ditempatkan pada direktori yang sama dengan notebook eksperimen.

Setiap citra harus memiliki pasangan ground truth mask yang sesuai agar proses filtering, segmentasi, dan evaluasi dapat berjalan dengan benar.

Repository ini menyediakan kode program, dokumentasi, metadata, serta beberapa hasil eksperimen sebagai bahan pembelajaran dan referensi implementasi penelitian. dapat di dowloand  lewat link ini dulu https://www.kaggle.com/datasets/faizalkarim/flood-area-segmentation 

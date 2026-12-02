# Estimasi Kandungan Kalori Makanan Indonesia dari Protein, Lemak, dan Karbohidrat Menggunakan Regresi Linear dengan Pembanding SVR

## Gambaran Proyek
<<<<<<< HEAD
Proyek ini memperbaiki dan melengkapi repo `uts-data-science-gizi` menjadi proyek akhir Data Science (Progress 1–4) menggunakan alur **CRISP-DM**. Targetnya adalah memprediksi `calories` (**kkal** per 100 gram bahan; tertulis `cal` pada deskripsi Kaggle namun merujuk satuan kkal pada Tabel Komposisi Pangan Indonesia) dari fitur makronutrien `proteins`, `fat`, dan `carbohydrate` pada dataset makanan dan minuman Indonesia `nutrition.csv` (1.346 baris × 7 kolom mentah).
=======
>>>>>>> b68ffb1 (Perbarui dokumentasi README)

Proyek ini merupakan pengembangan lanjutan dari purwarupa tahap UTS menjadi proyek akhir Data Science (Progress 1–4) berbasis kerangka kerja **CRISP-DM**. Tujuan utama proyek adalah memprediksi kandungan energi/`calories` (kkal per 100 g) berdasarkan komposisi makronutrien—`proteins` (g), `fat` (g), dan `carbohydrate` (g)—pada dataset pangan Indonesia `nutrition.csv` (1.346 baris × 7 kolom mentah).

Model utama yang digunakan adalah **Ordinary Least Squares (OLS) Linear Regression** (`sklearn.linear_model.LinearRegression` serta diagnostik inferensi menggunakan `statsmodels.OLS`), dengan **Support Vector Regression (SVR)** (`sklearn.svm.SVR`) sebagai model pembanding non-linear.

> **Disclaimer:** Hasil estimasi model ini ditujukan untuk keperluan akademik dan eksplorasi data, bukan sebagai pengganti pengujian laboratorium gizi resmi, label informasi nilai gizi pangan, maupun saran medis/diet klinis.

<<<<<<< HEAD
## Sumber Data dan Lisensi
- **File:** `data/raw/nutrition.csv` (salinan mentah, tidak diubah; seluruh nilai gizi diukur per 100 gram bahan).
- **Sumber dataset (Kaggle):** [Indonesian Food and Drink Nutrition Dataset](https://www.kaggle.com/datasets/anasfikrihanif/indonesian-food-and-drink-nutrition-dataset) oleh Anas Fikri Hanif.
- **Sumber primer asli:** Tabel Komposisi Pangan Indonesia (TKPI) — Kementerian Kesehatan Republik Indonesia (`www.panganku.org`).
- **Repo awal praktikum:** https://github.com/nicholas151/uts-data-science-gizi
- **Lisensi:** **CC0: Public Domain** (bebas digunakan, dimodifikasi, dan didistribusikan untuk keperluan akademik maupun non-komersial).
- **Kolom `image`:** URL gambar pihak ketiga yang ditambahkan pada dataset Kaggle; tidak dipakai untuk modeling dan tidak diunduh.
- **Catatan audit sumber:** Meskipun pengunggah Kaggle menyatakan dataset telah melalui pembersihan awal, audit kualitas data pada proyek ini tetap menemukan 11 baris anomali fisik (`macro_sum > 100 g`) sehingga pembersihan lanjutan wajib dilakukan.
=======
## Tujuan SMART

Target ditetapkan sebelum evaluasi pada *test set* untuk menjaga objektivitas pengujian:

| Kode | Tujuan | Spesifik | Terukur | Dapat Dicapai | Relevan | Batas Waktu | Status | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **T1** | Akurasi Model Utama | Prediksi kalori makanan Indonesia dengan Linear Regression | $R^2$ test $\ge 0,80$; MAE test $\le 45$ kkal; RMSE test $\le 70$ kkal | 3 fitur makronutrien + *pipeline* terukur | Estimasi kalori cepat berbasis komposisi makro | Progress 4 | ✅ | 
| **T2** | Komparasi Model | Perbandingan performa Linear Regression vs SVR | Evaluasi metrik identik pada *data split* yang sama | SVR dengan *feature scaling* + `GridSearchCV` pada *train set* | Dasar pemilihan model terbaik | Progress 4 | ✅ | 
| **T3** | Interpretabilitas & Audit | Model dapat dijelaskan secara ilmiah | Estimasi koefisien OLS, uji asumsi klasik, dan analisis error $\ge 10$ kasus | `statsmodels` + log audit data | Transparansi keputusan bagi pengguna | Progress 4 | ✅ | 

## Sumber Data dan Ketentuan Penggunaan

* **File dataset:** `data/raw/nutrition.csv` (salinan data mentah yang dipertahankan tanpa modifikasi).

* **Riwayat pengembangan:** Pengembangan lanjutan dari dataset kompilasi tahap UTS pada repositori [`indonesian-food-calorie-prediction`](https://github.com/nicholas151/indonesian-food-calorie-prediction).

* **Keterangan metadata & lisensi:** Dataset merupakan kompilasi data nilai gizi makanan Indonesia (1.346 entri) dengan basis takaran standar 100 g per sajian (mengikuti konvensi kolom `calories`, `proteins`, `fat`, dan `carbohydrate`). Karena file mentah berasal dari kompilasi tugas sebelumnya tanpa metadata lisensi terbuka yang eksplisit, penggunaan data dalam repositori ini dibatasi untuk keperluan pendidikan dan penelitian akademik non-komersial.

* **Kolom `image`:** Berisi tautan URL gambar eksternal; tidak digunakan dalam pemodelan maupun diunduh ke repositori.
>>>>>>> b68ffb1 (Perbarui dokumentasi README)

## Metodologi CRISP-DM

```text
[1. Business Understanding] -> [2. Data Understanding & EDA] -> [3. Audit, Cleaning & Preprocessing]
                                                                               |
[5. Evaluation & Kesimpulan] <- [4. Modeling: Linear Regression vs SVR] <------+
```

| Tahap CRISP-DM | Notebook | Artefak Output Utama | 
| ----- | ----- | ----- | 
| 1\. Business Understanding | `notebooks/01_business_understanding.ipynb` | `outputs/business_understanding_summary.csv` | 
| 2\. Data Understanding & EDA | `notebooks/02_data_understanding_eda.ipynb` | `outputs/audit_kualitas.csv`, `outputs/statistik_deskriptif.csv`, `outputs/korelasi_pearson.csv`, visualisasi EDA | 
| 3\. Audit, Cleaning & Preprocessing | `notebooks/03_audit_cleaning_preprocessing.ipynb` | `data/processed/*`, `outputs/cleaning_log.csv`, `outputs/perbandingan_sebelum_sesudah_cleaning.csv`, `outputs/feature_selection.csv` | 
| 4\. Modeling | `notebooks/04_modeling.ipynb` | `outputs/ablation_linear_regression.csv`, `outputs/svr_gridsearch_results.csv`, `outputs/perbandingan_model_awal.csv`, `outputs/ols_coefficients.csv` | 
| 5\. Evaluation | `notebooks/05_evaluation.ipynb` | `outputs/metrik_akhir_test.csv`, `outputs/train_vs_test.csv`, `outputs/status_target_smart.csv`, `outputs/contoh_error.csv`, visualisasi evaluasi | 

## Hasil Utama

### 1. Perbandingan Performa Model pada Test Set

| Model | $R^2$ | Adjusted $R^2$ | MAE (kkal) | RMSE (kkal) | MAPE Non-Zero (%) | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Linear Regression (OLS)** | **0.9755** | **0.9752** | **11.50** | **24.64** | **15.09** | 
| **SVR (RBF/Tuned)** | **0.9731** | **0.9728** | **10.98** | **25.82** | **13.50** | 

### 2. Diagnosis Generalisasi (Train vs Test)

| Model | $R^2$ Train | $R^2$ Test | RMSE Train (kkal) | RMSE Test (kkal) | $\Delta R^2$ | Rasio RMSE Test/Train | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **Linear Regression** | 0.9461 | 0.9755 | 37.26 | 24.64 | \-0.0294 | 0.6612 | 
| **SVR** | 0.9514 | 0.9731 | 35.38 | 25.82 | \-0.0217 | 0.7296 | 

**Pemilihan Model Terbaik:** **Linear Regression** dipilih sebagai model utama. Pada *test set*, Linear Regression mencatat RMSE lebih rendah (`24,64` kkal vs `25,82` kkal) dan $R^2$ lebih tinggi (`0,9755` vs `0,9731`). Meskipun SVR unggul tipis pada MAE (`10,98` vs `11,50` kkal), Linear Regression menawarkan interpretabilitas langsung karena bobot koefisiennya selaras dengan faktor konversi energi Atwater ($4\text{ kkal/g}$ protein, $9\text{ kkal/g}$ lemak, dan $4\text{ kkal/g}$ karbohidrat) tanpa memerlukan *tuning* hyperparameter kompleks.

### 3. Validasi Stabilitas & Analisis Sensitivitas Data

* **Validasi Silang 5-Fold (`outputs/cv_5fold.csv`):** Pengujian menggunakan `KFold(5, shuffle=True, random_state=42)` pada seluruh data bersih menghasilkan rata-rata metrik Linear Regression $R^2 = 0,9489 \pm 0,0301$ (MAE $12,72 \pm 1,81$ kkal; RMSE $34,27 \pm 8,70$ kkal) dan SVR $R^2 = 0,9485 \pm 0,0296$ (MAE $11,48 \pm 1,85$ kkal; RMSE $34,49 \pm 8,66$ kkal). Nilai rata-rata CV yang berdekatan dengan skor *train* ($0,9461$) mengonfirmasi tidak adanya *overfitting*; skor *test* yang lebih tinggi disebabkan oleh variasi acak pembagian data (distribusi *outlier* IQR kalori lebih banyak berada pada *train set*: 10 kasus vs 2 kasus di *test set*).

* **Sensitivitas Pembersihan Data (`outputs/sensitivity_test_mentah.csv`):** Sebelum pembersihan, baseline Linear Regression pada data mentah hanya mencapai $R^2 = 0,8974$ (MAE $40,03$ kkal; RMSE $52,84$ kkal). Ketika model final diuji kembali pada gabungan *test set* bersih dan 11 baris anomali yang sebelumnya dibuang, performa Linear Regression turun drastis ($R^2 = 0,0414$; RMSE $168,37$ kkal) akibat sensitivitas kuadrat galat terhadap pencilan ekstrem, sedangkan SVR jauh lebih stabil ($R^2 = 0,8984$; RMSE $54,83$ kkal). Hal ini menunjukkan perlunya validasi input makronutrien sebelum inferensi menggunakan Linear Regression di lingkungan produksi.

## Evaluasi Pencapaian Target SMART

Secara domain gizi, kandungan kalori merupakan fungsi mendekati linear dari makronutrien (hukum Atwater $4\text{–}9\text{–}4$), sehingga seluruh target keberhasilan terlampaui dengan selisih yang baik tanpa perubahan ambang batas setelah eksperimen:

| Kriteria Target | Nilai Aktual LR | Nilai Aktual SVR | Status LR | Status SVR | 
| ----- | ----- | ----- | ----- | ----- | 
| $R^2$ test $\ge 0,80$ | 0.9755 | 0.9731 | ✅ Tercapai | ✅ Tercapai | 
| MAE test $\le 45$ kkal | 11.50 | 10.98 | ✅ Tercapai | ✅ Tercapai | 
| RMSE test $\le 70$ kkal | 24.64 | 25.82 | ✅ Tercapai | ✅ Tercapai | 

## Struktur Repositori

```text
indonesian-food-calorie-prediction/
├── README.md
├── requirements.txt
├── LICENSE
├── .gitignore
├── data/
│   ├── raw/nutrition.csv
│   └── processed/
├── notebooks/
│   ├── 01_business_understanding.ipynb
│   ├── 02_data_understanding_eda.ipynb
│   ├── 03_audit_cleaning_preprocessing.ipynb
│   ├── 04_modeling.ipynb
│   ├── 05_evaluation.ipynb
│   └── archive/
├── outputs/
└── reports/figures/
```

## Cara Menjalankan Proyek

Lingkungan pengembangan diuji menggunakan Python 3.14. Pastikan seluruh perintah dijalankan dari **direktori root repositori** karena notebook menggunakan resolusi path relatif `Path.cwd().resolve().parents[0]`.

```bash
# 1. Buat dan aktifkan virtual environment
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

# 2. Instal seluruh dependensi
pip install -r requirements.txt

# 3. Eksekusi seluruh notebook secara berurutan
python -m jupyter nbconvert --to notebook --execute --inplace notebooks/01_business_understanding.ipynb
python -m jupyter nbconvert --to notebook --execute --inplace notebooks/02_data_understanding_eda.ipynb
python -m jupyter nbconvert --to notebook --execute --inplace notebooks/03_audit_cleaning_preprocessing.ipynb
python -m jupyter nbconvert --to notebook --execute --inplace notebooks/04_modeling.ipynb
python -m jupyter nbconvert --to notebook --execute --inplace notebooks/05_evaluation.ipynb
```

## Matriks Pemenuhan Capaian
<<<<<<< HEAD
| Progress | Capaian | Notebook | Bagian | Status |
|---|---|---|---|---|
| 1 | 1. Judul spesifik & ruang lingkup tepat | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 1]` | ✅ |
| 1 | 2. Judul selaras tujuan & metrik | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 2]` | ✅ |
| 1 | 3. Pernyataan masalah & stakeholder | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 3]` | ✅ |
| 1 | 4. Tujuan SMART | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 4]` | ✅ |
| 1 | 5. Metrik keberhasilan | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 5]` | ✅ |
| 1 | 6. Asumsi & batasan | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 6]` | ✅ |
| 1 | 7. Risiko & etika + mitigasi | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 7]` | ✅ |
| 1 | 8. Nilai bisnis/use-case | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 8]` | ✅ |
| 1 | 9. Pemetaan stakeholder–data | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 9]` | ✅ |
| 2 | 1. Sumber data & lisensi/izin | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 1]` | ✅ (Kaggle CC0; TKPI Kemenkes RI) |
| 2 | 2. Data dictionary | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 2]` | ✅ |
| 2 | 3. Kualitas data | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 3]` | ✅ |
| 2 | 4. EDA ber-insight | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 4]` | ✅ |
| 2 | 5. Representativitas & bias sampel | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 5]` | ✅ |
| 2 | 6. Statistik deskriptif | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 6]` | ✅ |
| 2 | 7. Visualisasi fitur & target | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 7]` | ✅ |
| 2 | 8. Korelasi fitur–target | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 8]` | ✅ |
| 2 | 9. Audit kualitas data (asumsi) | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 9]` | ✅ |
| 2 | 10. Data cleaning (asumsi) | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 10]` | ✅ |
| 2 | 11. Perbandingan sebelum/sesudah (asumsi) | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 11]` | ✅ |
| 2 | 12. Preprocessing (asumsi) | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 12]` | ✅ |
| 2 | 13. Split train/test (asumsi) | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 13]` | ✅ |
| 2 | 14. Seleksi fitur (asumsi) | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 14]` | ✅ |
| 3 | 1. Pemilihan model | `04_modeling.ipynb` | `[Progress 3 – Capaian 1]` | ✅ |
| 3 | 2. Alasan tiap model | `04_modeling.ipynb` | `[Progress 3 – Capaian 2]` | ✅ |
| 3 | 3. Proses training | `04_modeling.ipynb` | `[Progress 3 – Capaian 3]` | ✅ |
| 3 | 4. Reproducibility | `04_modeling.ipynb` | `[Progress 3 – Capaian 4]` | ✅ |
| 3 | 5. Pengaturan parameter | `04_modeling.ipynb` | `[Progress 3 – Capaian 5]` | ✅ |
| 3 | 6. Hasil awal model | `04_modeling.ipynb` | `[Progress 3 – Capaian 6]` | ✅ |
| 3 | 7. Tabel perbandingan | `04_modeling.ipynb` | `[Progress 3 – Capaian 7]` | ✅ |
| 3 | 8. Arti hasil awal | `04_modeling.ipynb` | `[Progress 3 – Capaian 8]` | ✅ |
| 4 | 1. Metrik akhir di data test | `05_evaluation.ipynb` | `[Progress 4 – Capaian 1]` | ✅ |
| 4 | 2. Grafik pendukung | `05_evaluation.ipynb` | `[Progress 4 – Capaian 2]` | ✅ |
| 4 | 3. Train vs test (overfitting) | `05_evaluation.ipynb` | `[Progress 4 – Capaian 3]` | ✅ |
| 4 | 3a. Cek 1: 5-fold CV & diagnosis test>train | `05_evaluation.ipynb` | `Cek 1 (Tambahan)` | ✅ |
| 4 | 9a. Cek 2: Sensitivity test mentah | `05_evaluation.ipynb` | `Cek 2 (Tambahan)` | ✅ |
| 4 | 4. Model terbaik | `05_evaluation.ipynb` | `[Progress 4 – Capaian 4]` | ✅ |
| 4 | 5. Analisis kesalahan | `05_evaluation.ipynb` | `[Progress 4 – Capaian 5]` | ✅ |
| 4 | 6. Jawaban pertanyaan BU | `05_evaluation.ipynb` | `[Progress 4 – Capaian 6]` | ✅ |
| 4 | 7. Metrik bahasa sehari-hari | `05_evaluation.ipynb` | `[Progress 4 – Capaian 7]` | ✅ |
| 4 | 8. Target tercapai/tidak | `05_evaluation.ipynb` | `[Progress 4 – Capaian 8]` | ✅ |
| 4 | 9. Keterbatasan | `05_evaluation.ipynb` | `[Progress 4 – Capaian 9]` | ✅ |

## Catatan Keputusan
1. **Capaian Progress 2 nomor 9–14 diasumsikan** karena daftar pengguna terpotong pada "Audit...". Saya mengikuti alur audit, cleaning, perbandingan sebelum/sesudah, preprocessing, split, seleksi fitur (pola notebook lama) dan menyesuaikannya ke regresi.
2. **`kategori_kalori` tidak dipakai** karena proyek diubah dari klasifikasi ke regresi; kolom ini turunan target.
3. **`energi_atwater` tidak jadi fitur model utama** karena hampir deterministik terhadap kalori; dipakai untuk audit, baseline pembanding, dan analisis error.
4. **Split acak stratified 80/20, `random_state=42`** dipakai karena data cross-sectional (bukan time series).
5. **11 baris `macro_sum > 100 g` dihapus** karena tidak fisik untuk komposisi per 100 g yang dikonfirmasi dari metadata sumber dataset; tercatat di `outputs/cleaning_log.csv`.
6. **`Agar-agar` (`calories==0`) dipertahankan** sebagai kasus valid langka; MAPE tidak dijadikan metrik utama.
7. **Nama duplikat ternormalisasi dipertahankan** (ditandai) karena dataset merupakan turunan yang telah dimodifikasi, sehingga tanpa verifikasi baris demi baris ke tabel TKPI asli tidak bisa dipastikan baris mana yang paling akurat.
8. **Sumber dan lisensi dataset telah diverifikasi** berasal dari dataset Kaggle Anas Fikri Hanif (`CC0: Public Domain`) yang bersumber dari TKPI Kemenkes RI (`www.panganku.org`), sementara lisensi kode repo mengikuti berkas `LICENSE`.
9. **Modul/minggu praktikum asal model** belum dikonfirmasi pengguna; ditulis sebagai placeholder di notebook 04.
10. **Tanggal tenggat Progress 4** belum dikonfirmasi; target waktu ditulis "sesuai jadwal Progress 4 mata kuliah".
11. **Cek 1:** CV 5-fold seluruh data bersih memberi LR R² 0,9489±0,0301, MAE 12,72±1,81, RMSE 34,27±8,70; SVR R² 0,9485±0,0296, MAE 11,48±1,85, RMSE 34,49±8,66. R² test > train dijelaskan oleh variasi split/outlier train.
12. **Cek 2:** 11 baris dibuang saat cleaning (`macro_sum>100g`) tidak masuk test bersih; sensitivity (test bersih+baris dibuang) membuat LR turun drastis (R² 0,0414, RMSE 168,37) dan SVR turun (R² 0,8984, RMSE 54,83), sehingga metrik data bersih lebih optimistis.
13. **Cek 3:** Target SMART lolos margin besar karena hubungan Atwater hampir linear; target tidak diubah.
=======

| Progress | Capaian | Notebook | Bagian | Status | 
| ----- | ----- | ----- | ----- | ----- | 
| 1 | 1\. Judul spesifik & ruang lingkup tepat | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 1]` | ✅ | 
| 1 | 2\. Judul selaras tujuan & metrik | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 2]` | ✅ | 
| 1 | 3\. Pernyataan masalah & stakeholder | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 3]` | ✅ | 
| 1 | 4\. Tujuan SMART | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 4]` | ✅ | 
| 1 | 5\. Metrik keberhasilan | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 5]` | ✅ | 
| 1 | 6\. Asumsi & batasan | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 6]` | ✅ | 
| 1 | 7\. Risiko & etika + mitigasi | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 7]` | ✅ | 
| 1 | 8\. Nilai bisnis / *use-case* | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 8]` | ✅ | 
| 1 | 9\. Pemetaan stakeholder–data | `01_business_understanding.ipynb` | `[Progress 1 – Capaian 9]` | ✅ | 
| 2 | 1\. Sumber data & ketentuan penggunaan | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 1]` | ✅ | 
| 2 | 2\. Data dictionary | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 2]` | ✅ | 
| 2 | 3\. Kualitas data | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 3]` | ✅ | 
| 2 | 4\. EDA ber-insight | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 4]` | ✅ | 
| 2 | 5\. Representativitas & bias sampel | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 5]` | ✅ | 
| 2 | 6\. Statistik deskriptif | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 6]` | ✅ | 
| 2 | 7\. Visualisasi fitur & target | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 7]` | ✅ | 
| 2 | 8\. Korelasi fitur–target | `02_data_understanding_eda.ipynb` | `[Progress 2 – Capaian 8]` | ✅ | 
| 2 | 9\. Audit kualitas data | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 9]` | ✅ | 
| 2 | 10\. Data cleaning | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 10]` | ✅ | 
| 2 | 11\. Perbandingan sebelum/sesudah cleaning | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 11]` | ✅ | 
| 2 | 12\. Preprocessing | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 12]` | ✅ | 
| 2 | 13\. Split train/test | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 13]` | ✅ | 
| 2 | 14\. Seleksi fitur | `03_audit_cleaning_preprocessing.ipynb` | `[Progress 2 – Capaian 14]` | ✅ | 
| 3 | 1\. Pemilihan model | `04_modeling.ipynb` | `[Progress 3 – Capaian 1]` | ✅ | 
| 3 | 2\. Alasan pemilihan tiap model | `04_modeling.ipynb` | `[Progress 3 – Capaian 2]` | ✅ | 
| 3 | 3\. Proses training | `04_modeling.ipynb` | `[Progress 3 – Capaian 3]` | ✅ | 
| 3 | 4\. Reproducibility | `04_modeling.ipynb` | `[Progress 3 – Capaian 4]` | ✅ | 
| 3 | 5\. Pengaturan hyperparameter | `04_modeling.ipynb` | `[Progress 3 – Capaian 5]` | ✅ | 
| 3 | 6\. Hasil awal model | `04_modeling.ipynb` | `[Progress 3 – Capaian 6]` | ✅ | 
| 3 | 7\. Tabel perbandingan awal | `04_modeling.ipynb` | `[Progress 3 – Capaian 7]` | ✅ | 
| 3 | 8\. Interpretasi hasil awal | `04_modeling.ipynb` | `[Progress 3 – Capaian 8]` | ✅ | 
| 4 | 1\. Metrik akhir pada data test | `05_evaluation.ipynb` | `[Progress 4 – Capaian 1]` | ✅ | 
| 4 | 2\. Grafik pendukung evaluasi | `05_evaluation.ipynb` | `[Progress 4 – Capaian 2]` | ✅ | 
| 4 | 3\. Analisis overfitting (train vs test) | `05_evaluation.ipynb` | `[Progress 4 – Capaian 3]` | ✅ | 
| 4 | 3a. Validasi silang 5-fold CV | `05_evaluation.ipynb` | `Cek 1 (Tambahan)` | ✅ | 
| 4 | 4\. Pemilihan model terbaik | `05_evaluation.ipynb` | `[Progress 4 – Capaian 4]` | ✅ | 
| 4 | 5\. Analisis kesalahan (error analysis) | `05_evaluation.ipynb` | `[Progress 4 – Capaian 5]` | ✅ | 
| 4 | 6\. Jawaban pertanyaan bisnis | `05_evaluation.ipynb` | `[Progress 4 – Capaian 6]` | ✅ | 
| 4 | 7\. Interpretasi metrik non-teknis | `05_evaluation.ipynb` | `[Progress 4 – Capaian 7]` | ✅ | 
| 4 | 8\. Evaluasi ketercapaian target SMART | `05_evaluation.ipynb` | `[Progress 4 – Capaian 8]` | ✅ | 
| 4 | 9\. Keterbatasan & saran pengembangan | `05_evaluation.ipynb` | `[Progress 4 – Capaian 9]` | ✅ | 
| 4 | 9a. Uji sensitivitas data mentah | `05_evaluation.ipynb` | `Cek 2 (Tambahan)` | ✅ | 

## Catatan Keputusan Metodologis

1. **Penghapusan fitur turunan target (`kategori_kalori`):** Fitur kategori dari repositori UTS tidak digunakan untuk mencegah *target leakage* setelah perumusan masalah diubah dari klasifikasi menjadi regresi.

2. **Pemisahan kalkulasi teoretis (`energi_atwater`):** Nilai kalkulasi Atwater ($4P + 9F + 4C$) tidak dimasukkan sebagai fitur prediktor model utama karena bersifat deterministik terhadap target, melainkan dimanfaatkan sebagai *baseline* pembanding dan acuan audit galat.

3. **Strategi pembagian data:** Menggunakan pembagian 80% *train* dan 20% *test* dengan `random_state=42` untuk menjamin *reproducibility* pada struktur data tabular *cross-sectional*.

4. **Pembersihan anomali fisik (`macro_sum > 100 g`):** Sebanyak 11 baris dengan total massa makronutrien melebihi 100 g per 100 g bahan dihapus karena mustahil secara fisik dan tercatat lengkap di `outputs/cleaning_log.csv`.

5. **Penanganan nilai nol valid (`Agar-agar`):** Entri dengan nilai kalori 0 tetap dipertahankan sebagai variasi pangan alami rendah energi; oleh karena itu, RMSE dan MAE dipilih sebagai metrik utama dibandingkan MAPE.

6. **Penanganan duplikasi nama pangan:** Entri dengan nama ternormalisasi ganda tetap dipertahankan dengan penandaan (*flagging*) karena ketiadaan basis data rujukan eksternal untuk memvalidasi entri tunggal yang paling akurat.
>>>>>>> b68ffb1 (Perbarui dokumentasi README)

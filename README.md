# Tugas Besar Statistika Industri (BBK2GAB3)

**Analisis Seberapa Penting Stres, Durasi Tidur, dan Kecemasan Ujian dalam Mempengaruhi Nilai Akhir Mahasiswa**

- **Kelompok**: Kelompok 5
- **Kelas**: SI-49-02
- **Institusi**: Telkom University

## Isi Repository

| File | Deskripsi |
| --- | --- |
| `Notebook_Tubes_Statistika_Industri_Kelompok5_Clean.ipynb` | Notebook Google Colab lengkap (22/22 sel kode telah dijalankan lengkap dengan tabel output dan grafik) |
| `student_exam_performance_mahasiswa_clean_399.csv` | Dataset bersih hasil *data cleaning* dan *sampling* ($n = 399$ mahasiswa, 49 kolom, 0 *missing values*) |

## Metodologi & Parameter

- **Sumber Data**: *Student Exam Performance & Success Dataset* (Kaggle, $N = 100.000$ responden).
- **Cakupan & Data Cleaning**: Filter khusus mahasiswa (`Undergraduate`, usia ≥ 18 tahun), validasi total jam aktivitas harian ≤ 24 jam, pembersihan *missing values*, dan penghapusan *outlier* menggunakan metode $1{,}5 \times \text{IQR}$ sehingga diperoleh **14.621 mahasiswa bersih**.
- **Sampling**: *Simple random sampling* (`random_state=42`) dengan rumus Slovin ($e = 0{,}05$, $\alpha = 0{,}05$) menghasilkan sampel **$n = 399$ mahasiswa**.
- **Library Python**: `numpy`, `pandas`, `matplotlib`, `seaborn`, dan `scipy.stats` (seluruh perhitungan regresi linear berganda, standardized beta, train/test split, VIF, Durbin-Watson, Breusch-Pagan, dan plot P-P/Q-Q diimplementasikan menggunakan NumPy dan SciPy).

## Ringkasan Temuan Utama ($n = 399$, $\alpha = 0{,}05$)

- **Statistik Deskriptif & Uji Hipotesis**:
  - Rata-rata nilai akhir `63,57` (signifikan > 50, $p < 0{,}0001$).
  - Tingkat kelulusan `80,70%` (`322/399`, signifikan > 75%, $p = 0{,}0085$).
  - Rata-rata durasi tidur `6,98` jam/hari (tidak berbeda signifikan dari 7 jam, $p = 0{,}6995$).
- **Uji Chi-Squared & One-Way ANOVA**:
  - Kategori tingkat stres, durasi tidur, dan kecemasan ujian berhubungan dan berbeda secara signifikan terhadap nilai akhir ($p < 0{,}05$).
  - Jenis sekolah/institusi (`school_type`) tidak menunjukkan perbedaan nilai akhir yang signifikan ($F = 0{,}5636$, $p = 0{,}5696$).
- **Regresi Linear Berganda (Model 2)**:
  - $R^2 = 0{,}4254$, Adjusted $R^2 = 0{,}4181$.
  - Lulus 4 uji asumsi klasik: VIF `1,00–1,94`, Durbin-Watson `2,0420`, Breusch-Pagan $p = 0{,}9592$, dan normalitas residual $p = 0{,}8507$.
  - Prediktor signifikan berurutan berdasarkan $|\beta|$: `previous_exam_score` ($|\beta| = 0{,}4921$), `study_hours_per_day` ($|\beta| = 0{,}3156$), `stress_level` ($|\beta| = 0{,}1559$, $p = 0{,}0036$), dan `sleep_hours` ($|\beta| = 0{,}1396$, $p = 0{,}0004$).

## Catatan Penggunaan

- Dataset mentah Kaggle (`student_exam_performance.csv`) tidak disertakan di repository ini karena berukuran 25,7 MB.
- Jika ingin menjalankan ulang proses *data cleaning* dari awal di Google Colab, unduh dataset mentah tersebut dari Kaggle terlebih dahulu.
- Jika ingin langsung mengeksplorasi atau menganalisis data bersihnya, gunakan file `student_exam_performance_mahasiswa_clean_399.csv`.

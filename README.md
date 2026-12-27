# Tugas Besar Statistika Industri (BBK2GAB3)

**Analisis Seberapa Penting Stres, Durasi Tidur, dan Kecemasan Ujian dalam Mempengaruhi Nilai Akhir Mahasiswa**

- **Kelompok**: Kelompok 5
- **Kelas**: SI-49-02
- **Institusi**: Telkom University
- **Google Colab**: [Notebook_Tubes_Statistika_Industri_Kelompok5_Clean.ipynb](https://colab.research.google.com/drive/15KKjNG_EfpHnCJ83tEAtxoNOtTeIMZOU)

## Isi Repository

| File | Deskripsi |
| --- | --- |
| `Notebook_Tubes_Statistika_Industri_Kelompok5_Clean.ipynb` | Notebook Google Colab lengkap (60 sel, 28/28 sel kode telah dijalankan tanpa error lengkap dengan tabel output, grafik, dan kaidah langkah pengujian sesuai PPT dosen) |
| `student_exam_performance_mahasiswa_clean_399.csv` | Dataset bersih hasil pembersihan data dan penarikan sampel ($n = 399$ mahasiswa, 49 kolom, 0 data kosong) |

## Metodologi & Parameter

- **Sumber Data**: *Student Exam Performance & Success Dataset* (Kaggle, $N = 100.000$ responden).
- **Cakupan serta Pembersihan dan Penyiapan Data**: Saring populasi target khusus mahasiswa (`Undergraduate`, usia $\ge 18$ tahun), validasi total jam aktivitas harian $\le 24$ jam, penanganan data kosong (*missing values*), dan pembersihan data pencilan (*outlier*) menggunakan metode $1{,}5 \times \text{IQR}$ sehingga diperoleh **14.621 data populasi studi mahasiswa bersih**.
- **Penentuan Ukuran Sampel**: *Simple Random Sampling* (`random_state=42`) dengan **Rumus Slovin** (*margin of error* $e = 0{,}05$, taraf nyata / taraf keberartian $\alpha = 0{,}05$, tingkat kepercayaan $95\%$) menghasilkan sampel **$n = 399$ mahasiswa**.
- **Pustaka Python**: `numpy`, `pandas`, `matplotlib`, `seaborn`, dan `scipy.stats` (seluruh perhitungan regresi linier berganda hierarkis, koefisien terstandar $\beta^*$, $\Delta R^2$ unik, galat baku *robust* HC3, evaluasi data latih 80% dan data uji 20%, Welch ANOVA, VIF, Durbin-Watson, Breusch-Pagan, dan plot P-P/Q-Q diimplementasikan menggunakan NumPy dan SciPy).

## Ringkasan Temuan Utama (RM1 sampai RM5, $n = 399$, $\alpha = 0{,}05$)

- **RM1 (Beda Dua Rataan Nilai Akhir: Tidur $< 7$ vs $\ge 7$ Jam)**:
  - Rataan nilai akhir `61,05` vs `66,48` (selisih `-5,42` poin); variansi homogen ($F = 0{,}9764$, $p = 0{,}8640$; Levene $p = 0{,}8595$).
  - Uji-$t'$ Welch $t' = -3{,}4923$ ($p = 0{,}00027$), Uji-$t$ gabungan $t = -3{,}4954$ ($p = 0{,}00026$), Mann-Whitney U $p = 0{,}00015$, Cohen's $d = -0{,}3509$ (**Tolak $H_0$**).
- **RM2 (Selisih Dua Proporsi Nilai $< 60$: Stres $= 10$ vs $< 10$) & Uji Satu Sampel Pendukung**:
  - Proporsi nilai $< 60$ sebesar `45,58%` vs `28,45%` (selisih `+17,13` poin persen), $z = 3{,}1649$ ($p = 0{,}00078$) (**Tolak $H_0$**).
  - Uji satu sampel pendukung: rataan nilai akhir `63,57` (signifikan > 50, $p < 0{,}0001$), proporsi kelulusan `80,70%` (`322/399`, signifikan > 75%, $p = 0{,}0085$), rataan durasi tidur `6,98` jam/hari (tidak berbeda signifikan dari 7 jam, $p = 0{,}6995$).
- **RM3 (*One-Way ANOVA* Nilai Akhir antar `school_type`)**:
  - `Public` `64,03`, `Private` `63,57`, dan `Charter` `61,25`; $F = 0{,}5636 < 3{,}0185$ ($p = 0{,}5696$, $\eta^2 = 0{,}0028$), dikonfirmasi Welch ANOVA ($F = 0{,}4960$, $p = 0{,}6103$) dan Kruskal-Wallis ($p = 0{,}4849$) (**Gagal menolak $H_0$**).
  - Sebagai pembanding, perlakuan kategori durasi tidur ($F = 12{,}06$), tingkat stres ($F = 11{,}23$), dan kecemasan ujian ($F = 8{,}89$) berbeda signifikan ($p < 0{,}001$).
- **RM4 (Uji Kebebasan *Chi-Squared* `sleep_quality` vs Kategori Nilai)**:
  - Batas nilai 60: $\chi^2 = 0{,}0138 < 7{,}8147$ ($p = 0{,}9996$, Cramer's $V = 0{,}0059$); batas kelulusan 50: $\chi^2 = 1{,}1570$ ($p = 0{,}7633$) (**$H_0$ tidak ditolak, saling bebas**).
- **RM5 (Korelasi, Korelasi Parsial, dan Regresi Linier Berganda Hierarkis)**:
  - Korelasi bivariat `sleep_hours` terhadap `exam_score` positif signifikan ($r = +0{,}2221$, kategori *Rendah* menurut pedoman Walpole), dan korelasi parsial `exam_anxiety_level` mengontrol `sleep_hours` negatif signifikan ($r_{XY\cdot Z} = -0{,}1862$, $t = -3{,}7717$, $p = 0{,}00019$).
  - Hierarki model: **Model 0** (3 variabel psikofisiologis, $R^2 = 0{,}0888$), **Model 1** (2 variabel kontrol akademik, $R^2 = 0{,}3465$), **Model 2** (lengkap 5 variabel, $R^2 = 0{,}4254$, Adjusted $R^2 = 0{,}4181$, $F = 58{,}18$, uji $F$-change $\Delta R^2 = +7{,}89$ poin persen dengan $F_{\text{change}} = 17{,}99$, $p < 0{,}0001$).
  - Asumsi regresi terpenuhi: VIF `1,003` hingga `1,941`, Durbin-Watson `2,0420`, Breusch-Pagan $p = 0{,}9592$, Shapiro-Wilk residual $p = 0{,}7551$, D'Agostino-Pearson residual $p = 0{,}8507$, serta konsisten pada galat baku *robust* HC3 maupun populasi bersih penuh ($N = 14.621$, $R^2 = 0{,}3981$).
  - Variabel bebas signifikan berurutan berdasarkan $|\beta^*|$: `previous_exam_score` (`0,4921`), `study_hours_per_day` (`0,3156`), `stress_level` (`0,1559`, $p = 0{,}0036$), dan `sleep_hours` (`0,1396`, $p = 0{,}0004$); `exam_anxiety_level` (`0,0804`, $p = 0{,}1273$) tidak signifikan secara parsial.

## Catatan Penggunaan

- Dataset mentah Kaggle (`student_exam_performance.csv`) dan file laporan/materi (`*.docx`, `*.pdf`) tidak disertakan di repository ini.
- Jika ingin menjalankan ulang proses pembersihan data dari awal di Google Colab, unduh dataset mentah tersebut dari Kaggle terlebih dahulu.
- Jika ingin langsung mengeksplorasi atau menganalisis data bersihnya, gunakan file `student_exam_performance_mahasiswa_clean_399.csv`.

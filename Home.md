# Project PSD
Proyek ini bertujuan untuk mengidentifikasi apakah tingkat kemandirian belajar dan kemampuan pengelolaan waktu siswa memiliki pengaruh terhadap kinerja akademik mereka selama masa mitigasi Covid-19 di Yogyakarta, Indonesia.

## Identifikasi Masalah
Apakah tingkat kemandirian belajar dan kemampuan pengelolaan waktu memiliki pengaruh terhadap kinerja akademik siswa?

## Tujuan Proyek
1. Menganalisis korelasi antara tingkat kemandirian belajar dan kemampuan pengelolaan waktu siswa dengan kinerja akademik.
2. Mengidentifikasi pola atau tren dalam tanggapan siswa terhadap pernyataan survei untuk memahami preferensi dan kecenderungan siswa terkait kemandirian belajar dan pengelolaan waktu.

## Lingkup Proyek
1. Analisis melibatkan dataset Students' Self-Regulated Learning (SRL) Profile yang diukur selama mitigasi Covid-19 di Yogyakarta, Indonesia.
2. Variabel-variabel yang akan dianalisis termasuk tingkat kemandirian belajar, kemampuan pengelolaan waktu, dan kinerja akademik siswa.

## Resources
1. Dataset Students' Self-Regulated Learning (SRL) Profile.
2. Alat Analisis: Python, Pandas, Jupyter Notebook???
3. Teknik Statistik: Two-way ANOVA, MANOVA, Cluster Analysis.

## Pendekatan
Melibatkan pendekatan analitik dengan menggunakan teknik statistik seperti Two-way ANOVA, MANOVA, atau Cluster Analysis untuk mendalami dataset SRL.

## Timeline Proyek
* (25 Oktober 2023) 
Capstone 1 : Memilih dataset bidang edukasi
* (1 November 2023) 
Capstone 2 : Identifikasi Masalah dan  Pendekatan Analitik
* (8 November 2023) 
Capstone 3 : Data Requirement dan Data  Collection
* (15 November 2023)
Capstone 4 : Data Understanding dan Data  Preparation
* (21 November 2023)
Capstone 5 : Modeling & Evaluasi
* (28 November 2023) 
Presentasi Project dan  Infographics
* (5 Desember 2023)
Pengumpulan Laporan Akhir  Project

## Resiko dan Mitigasi
* Resiko
1. Keterbatasan atau kekurangan dalam dataset.
2. Kesulitan dalam interpretasi hasil analisis.

* Mitigasi
1. Penggunaan teknik statistik yang baik untuk memaksimalkan informasi dari data yang tersedia.
2. Kolaborasi dengan dosen pembimbing jika memungkinkan dan sesi diskusi reguler dengan anggota proyek untuk memastikan pemahaman yang akurat.

## Pengukuran Keberhasilan
Keberhasilan akan diukur berdasarkan pemahaman mendalam tentang korelasi antara tingkat kemandirian belajar, kemampuan pengelolaan waktu, dan kinerja akademik siswa.

## Data Requirement
Pada bagian ini jelaskan mengenai fitur-fitur apa saja yang diperlukan untuk  menyelesaikan kasus sains data.
Responden : Responden-responden yang berpartisipasi dalam pengumpulan data.
1. P1 - R5 : Pernyataan yang digunakan untuk dengan jawaban berupa rating scale dari 1-5 untuk mengumpulkan data
2. P : Planning , M : Monitoring, C : Controlling, R : Reflecting 
3. P1 : I plan out projects that I want to complete
4. P2 : If an important test is coming up, I created a study plan.
5. P3 : Before I do something fun, I consider all the things that I need to get done
6. P4 : I can usually estimate how much time my homework will take to complete
7. P5 : I have trouble making plans to help me reach my goals
8. M1 : I keep track of how my projects are going
9. M2 : I know when I’m behind on a project
10. M3 : I track my progress in reaching my goals
11. M4 : I know what my grades are at any given time
12. M5 : Daily, I identify things I need to get done and track what gets done
13. M6 : I have trouble remembering all the things I need to accomplish
14. C1 : I do what it takes to get my homework done on time
15. C2 : I make choices to help me succeed, even when the aren’t the most fun right now
16. C3 : As soon as I see things aren’t going right, I want to do something about it
17. C4 : I keep trying as many different possibilities as necessary to succeed
18. C5 : I have difficulty maintaining my focus projects that take a long time to complete
19. C6 : When I get behind on my work, I often give up
20. R1 : I think about how well I’m doing on my assignments
21. R2 : I feel a sense of accomplishment when I get everything done on time
22. R3 : I think about how well I’ve done in the past when I set new goals
23. R4 : When I fail at something, I try to learn from my mistake
24. R5 : I keep making the same mistake over and over again
25. Keterangan Jawaban : 
- Strongly Disagree (1)
- Disagree (2)
- Neutral (3)
- Agree (4)
- Strongly Agree (5)

## Data Collection
Data didapatkan secara sekunder yang diperoleh dari jurnal berjudul “Student’s Regulated Learning (SRL) Profile Dataset duringCovid-19 in Yogyakarta, Indonesia.”. Data dikumpulkan melalui survei yang diisi oleh siswa sebagai tanggapan terhadap pernyataan survei terkait kemandirian belajar dan pengelolaan waktu mereka selama periode mitigasi Covid-19. Kami mendapatkan data secara sekunder yang mencakup berbagai informasi mengenai Responden berupa nomor urut responden, jawaban setiap pernyataan P1-R5 dalam bentuk angka, jumlah total responden, Raw data, Fit Data, dan Deskripsi data.

## Data Understanding
Berikut adalah deskripsi dari kolom-kolom yang ada dalam dataset : 
1. Responden: Kolom ini berisi nilai numerik (int64) yang mewakili identifikasi unik untuk setiap responden.
2. P1-P5: Kelima kolom ini (P1, P2, P3, P4, P5) berisi nilai numerik (float64) dan mewakili hasil dari pertanyaan atau variabel terkait dengan aspek "P" (Planning). Setiap kolom ini mungkin berkaitan dengan pertanyaan atau variabel yang berbeda.
3. M1-M6: Enam kolom ini (M1, M2, M3, M4, M5, M6) juga berisi nilai numerik (float64) dan mewakili hasil dari pertanyaan atau variabel terkait dengan aspek "M" (Monitoring).
4. C1-C6: Enam kolom ini (C1, C2, C3, C4, C5, C6) berisi nilai numerik (float64) dan mewakili hasil dari pertanyaan atau variabel terkait dengan aspek "C" (Controlling).
5. R1-R5: Lima kolom ini (R1, R2, R3, R4, R5) berisi nilai numerik (float64) dan mewakili hasil dari pertanyaan atau variabel terkait dengan aspek "R" (Reflection).

***

Data Dictionary
1. Responden (Column 0):
- Deskripsi: ID unik untuk setiap responden atau peserta studi.
- Tipe Data: Integer (int64).
2. P1-P5 (Column 1-5):
- Deskripsi: Fitur procrastination yang mengukur sejauh mana seorang responden memiliki kecenderungan untuk menunda-nunda.
- Tipe Data: Float (float64).
3. M1-M6 (Column 6-11):
- Deskripsi: Fitur metakognisi yang mencerminkan kemampuan seorang responden dalam mengatur dan mengawasi proses belajar mereka.
- Tipe Data: Float (float64).
4. C1-C6 (Column 12-17):
- Deskripsi: Fitur keterlibatan kognitif yang mengindikasikan sejauh mana seorang responden terlibat dalam proses kognitif pembelajaran.
- Tipe Data: Float (float64).
5. R1-R5 (Column 18-22):
- Deskripsi: Fitur regulasi yang menunjukkan kemampuan seorang responden dalam mengatur dan mengelola proses belajar mereka.
- Tipe Data: Float (float64).
6. Keterangan Tambahan:
- Tipe Data: Keseluruhan dataset terdiri dari 23 kolom dan 3874 baris.
- Memory Usage: Sekitar 696.2 KB.
- Missing Values: Tidak terdapat nilai null dalam dataset.
7. Data Split (Train dan Test):
- Jumlah Data Train: 3099 sampel.
- Jumlah Data Test: 775 sampel.
- Informasi Train dan Test Labels (y): Merupakan ID responden yang sesuai dengan data fitur (x).

## Informasi Graph dalam Bentuk Paragraf
### 1. Sebaran Data

Grafik menunjukkan sebaran data (P1-R5) melalui batang-batang yang menggambarkan frekuensi atau jumlah data di berbagai rentang nilai. Histogram memberikan gambaran visual tentang distribusi data, membantu mengidentifikasi pola dan ciri-ciri kunci dalam dataset. Sebagai contoh, dengan bins=20, kita dapat melihat sebaran nilai di dalam 20 kelompok atau rentang. Semakin tinggi batang, semakin banyak data yang jatuh dalam rentang tersebut.

### 2. Analisis Statistik Deskriptif

Analisis statistik deskriptif yang digunakan dalam proyek ini meliputi penggunaan statistik deskriptif untuk memberikan informasi mendalam tentang setiap fitur dalam dataset. Rata-rata, standar deviasi, kuartil, nilai maksimum, dan minimum digunakan untuk memahami variasi nilai pada fitur-fitur seperti metakognisi (M1-M6) atau keterlibatan kognitif (C1-C6). Selain itu, distribusi nilai pada setiap fitur dieksplorasi melalui visualisasi histogram untuk memberikan gambaran awal tentang karakteristik responden, seperti tingkat prokrastinasi atau kemampuan metakognitif . Pemeriksaan nilai null dalam dataset juga dilakukan melalui visualisasi untuk memastikan bahwa dataset bersih dari nilai yang hilang.

### 3. Korelasi

Korelasi yang digunakan dalam proyek ini adalah untuk menganalisis hubungan antara semua empat faktor mandiri belajar yaitu Prokrastinasi (Kecenderungan menunda pada siswa),  Metakognisi (Kemampuan siswa mengatur dan mengawasi proses belajar mereka), Kognitif (Intensitas fokus) dan faktor Regulasi (Kemampuan siswa dalam mengatur dan mengelola proses belajar).

### 4. Scatter Plot : Scatter Plot: Data Aktual vs. Data Prediksi R1-R5

Grafik Scatter Plot menampilkan hubungan antara data aktual (R1) dan data prediksi (R1), begitu juga seterusnya hingga R5. Titik-titik tersebar di sekitar garis linear regresi, mencerminkan akurasi model. Garis tersebut menggambarkan korelasi positif antara dua variabel, menunjukkan kecocokan yang baik antara prediksi dan kenyataan. Secara keseluruhan, grafik memberikan gambaran visual yang jelas tentang tepatnya model prediksi

### 5. R-Squared

Nilai R-squared berkisar antara 0 dan 1, di mana nilai 1 menunjukkan bahwa model sepenuhnya menjelaskan variasi dalam data. 
1. Interpretasi Output:
Nilai R-squared yang sama dengan 1.0 pada setiap label (R1 hingga R5) menunjukkan bahwa model regresi yang digunakan memberikan prediksi yang sempurna atau sempurna sesuai dengan data uji.
2. Implikasi:
Hasil yang menunjukkan R-squared sebesar 1.0 pada setiap label dapat menimbulkan pertanyaan tentang keakuratan dan validitas model. Pada kasus-kasus nyata, mendapatkan R-squared sebesar 1.0 pada semua label mungkin menunjukkan adanya overfitting, di mana model terlalu cocok dengan data latih dan tidak dapat melakukan generalisasi dengan baik pada data baru.
3. Perhatian Tambahan:
Melakukan evaluasi model secara menyeluruh, termasuk menggunakan metrik lain dan melakukan validasi silang, untuk memastikan bahwa hasil evaluasi mencerminkan kinerja model dengan baik pada data yang belum pernah dilihat sebelumnya.

## Data Preparation
Beberapa cleaning yang kami lakukan diantaranya
1. Menghapus data duplikat
(Ternyata tidak terdapat data duplikat dalam dataset)
2. Mengatasi missing values (nilai yang hilang)
(Ternyata tidak terdapat missing values dalam dataset)

### Menghapus data duplikat
`dataset.drop_duplicates(inplace=True)`
- Pada kode dataset.drop_duplicates(inplace=True), langkah yang diambil adalah menghapus baris-baris yang identik secara keseluruhan dari dataset. berarti jika ada dua baris atau lebih yang memiliki nilai yang sama persis untuk setiap kolom dalam dataset, hanya satu dari baris-baris tersebut akan tetap ada setelah penggunaan perintah ini. Argumen inplace=True digunakan untuk mengaplikasikan perubahan langsung pada dataset yang ada, tanpa perlu menugaskan dataset yang telah dimodifikasi ke variabel lain.

### Menghilangkan baris yang memiliki nilai kosong
`dataset.dropna(inplace=True)`
- Pada kode dataset.dropna(inplace=True), langkah yang diambil adalah menghapus baris-baris yang mengandung nilai yang kosong (missing values) dari dataset. Argumen inplace=True digunakan untuk mengaplikasikan perubahan langsung pada dataset yang ada, tanpa perlu menugaskan dataset yang telah dimodifikasi ke variabel lain.

## Evaluasi
- Evaluasi model yang digunakan merupakan Mean Squared Error (MSE), Mean Absolute Error (MAE), dan Root Mean Squared Error (RMSE) menggunakan metrik evaluasi dari modul sklearn.metrics. 

- Terjadi Overfitting pada data saat dilakukan regresi linear dikarenakan jumlah data yang terlalu banyak meskipun sudah dikurangi data yang kosong atau sudah menggunakan data bersih, selain itu dataset kurang lengkap karena tidak terdapat variabel dependen berupa nilai atau hasil belajar siswa yang dapat digunakan sebagai acuan perbandingan.


## Link Google Drive
https://drive.google.com/drive/folders/1bDCrQ-aovAa5tbdSZal-4GIaTfzOQHA2?usp=sharing

## Referensi
- Dataset : http://eprints.uad.ac.id/18871/1/Supplementary%20Data.xlsx 
- Data in Brief / Jurnal : https://doi.org/10.1016/j.dib.2020.106422 


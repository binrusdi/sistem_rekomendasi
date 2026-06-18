# Laporan Proyek Machine Learning - Rusdiana

## Project Overview

Sistem rekomendasi telah menjadi bagian penting dalam berbagai platform digital, termasuk e-commerce, media sosial, dan layanan streaming. Sistem ini bertujuan untuk membantu pengguna menemukan item yang relevan dengan preferensi mereka, seperti produk, konten, atau film. Dalam industri hiburan, khususnya film, sistem rekomendasi film berperan penting dalam meningkatkan user engagement dan kepuasan pelanggan. Dengan merekomendasikan film yang sesuai dengan selera pengguna, platform streaming dapat meningkatkan jumlah waktu yang dihabiskan pengguna di platform mereka [[1]](https://www.riejournal.com/article_121501.html), meningkatkan loyalitas pelanggan, dan pada akhirnya meningkatkan pendapatan.

**Pentingnya Proyek**:
Proyek ini penting untuk diselesaikan karena sistem rekomendasi film yang efektif dapat memberikan manfaat yang signifikan bagi pengguna dan penyedia layanan streaming [[2]](https://jiki.jurnal-id.com/index.php/jiki/article/view/104).
- Sistem ini dapat:

  - Membantu pengguna menemukan film yang mereka sukai: 
    - Sistem rekomendasi dapat membantu pengguna menemukan film yang relevan dengan preferensi mereka, sehingga menghemat waktu dan tenaga dalam mencari film yang ingin ditonton.
  - Meningkatkan user engagement dan kepuasan pelanggan:
    - Dengan merekomendasikan film yang menarik, sistem rekomendasi dapat membuat pengguna lebih terlibat dengan platform streaming dan merasa lebih puas dengan layanan yang diberikan.
  - Memberikan insight yang berharga bagi penyedia layanan streaming: 
    - Data yang dikumpulkan dari sistem rekomendasi dapat memberikan insight berharga tentang preferensi pengguna, yang dapat digunakan untuk meningkatkan layanan dan strategi pemasaran. 

## Business Understanding

### Problem Statements
- Pengguna platform streaming film seringkali kesulitan menemukan film yang sesuai dengan preferensi mereka karena banyaknya pilihan film yang tersedia.
- Platform streaming film ingin meningkatkan user engagement dan kepuasan pelanggan dengan menyediakan rekomendasi film yang relevan dan personal.

### Goals

- Membangun sistem rekomendasi film yang dapat memberikan rekomendasi film yang relevan dan personal kepada pengguna berdasarkan preferensi pengguna.
- Meningkatkan user engagement dan kepuasan pelanggan dengan menyediakan rekomendasi film yang menarik dan sesuai dengan selera pengguna.

**Solution Approach**:
Untuk mencapai goals yang telah ditetapkan, dua pendekatan solusi akan diimplementasikan:
 
### Solution statements
1. Content-Based Filtering:

     - Pendekatan ini merekomendasikan film yang mirip dengan film yang pernah ditonton dan disukai oleh pengguna di masa lalu.
     - Cara Kerja:
       - Mengekstrak fitur dari film, seperti genre, dan pengguna.
       - Menghitung kesamaan antara film berdasarkan fitur-fiturnya.
       - Merekomendasikan film dengan kesamaan tertinggi dengan film yang pernah ditonton dan disukai oleh pengguna.
  
     - Kelebihan:
       - Rekomendasi personal dan relevan dengan preferensi pengguna.
       - Dapat merekomendasikan film baru yang belum pernah ditonton oleh pengguna lain (tidak bergantung pada rating pengguna lain).
  
     - Kekurangan:
       - Rentan terhadap filter bubble (hanya merekomendasikan film yang mirip dengan yang sudah ditonton).
       - Sulit untuk merekomendasikan film dari genre yang berbeda.

2. Collaborative Filtering:

     - Pendekatan ini merekomendasikan film berdasarkan preferensi pengguna lain yang memiliki selera serupa.
     - Cara Kerja:
       - Mengumpulkan data rating film dari pengguna.
       - Mengidentifikasi pengguna lain yang memiliki selera serupa.
       - Merekomendasikan film yang disukai oleh pengguna lain tersebut.

     - Kelebihan:
       - Dapat merekomendasikan film dari genre yang berbeda.
       - Tidak rentan terhadap filter bubble.

     - Kekurangan:
       - Membutuhkan data rating yang cukup banyak dari pengguna.
       - Sulit untuk merekomendasikan film baru yang belum pernah ditonton oleh pengguna lain ( cold start problem).

## Data Understanding
Pada proyek sistem rekomendasi ini saya menggunakan dataset dari kaggle dengan judul [Movie Rekomendation](https://archive.ics.uci.edu/ml/datasets/Restaurant+%26+consumer+data) yang dapat di lihat pada link tersebut : [LINK](https://www.kaggle.com/datasets/sayan0211/movie-recomendation-pjct/data).

Pada dataset ini saya menggunakan 2 file, yaitu file rating dan movie yang berformat `.csv`:  

**Deskripsi Variable**

1. movies.csv:

      - movieId: ID unik untuk setiap film (integer).
      - title: Judul film (string).
      - genres: Genre film, dipisahkan oleh tanda '|' (string).
2. ratings.csv:

      - userId: ID unik untuk setiap pengguna (integer).
      - movieId: ID unik untuk setiap film (integer).
      - rating: Rating yang diberikan oleh pengguna untuk film (float, skala 0.5 - 5.0).
      - timestamp: Waktu rating diberikan (integer, Unix timestamp).

**Exploratory Data Analysis dan Visualisasi Data**:

Beberapa teknik visualisasi dan analisis eksplorasi data yang dilakukan pada dataset ini antara lain:

Pada tahap awal saya memvisualisasikan data kedalam dataframe pandas, dengan hasil sebagai berikut:

![dataframe movie]({8399E555-8ACD-4004-9C85-7D72E8B1BEAC}.png)

Pada hasil visualisasi dataframe movie kita bisa lihat terdapat 9742 baris dan 3 kolom, yang mana didalamnya terdapat variable `movieId` dengan tipe data `int`, `title` dengan tipe data `object`, dan `genres` dengan tipe data `object`.

![dataframe ratings]({9516F22E-600B-457D-B216-DA9DE374D3D1}.png)

Pada hasil visualisasi dataframe ratings kita bisa lihat terdapat 100835 baris dan 4 kolom, yang mana didalamnya terdapat variable `userId` dengan tipe data `int`, `movieId` dengan tipe data `int`, `rating` dengan tipe data `float` dan `timestamp` dengan tipe data `int`.

**Deskripsi Statisik Data Rating**:

|  | userId | movieId | rating | timestamp|
|--|--------|---------|--------|----------|
| count | 100836.000000 | 100836.000000 | 100836.000000 | 1.008360e+05 |
| mean | 326.127564 | 19435.295718 | 3.501557 | 1.205946e+09 |
| std | 182.618491 | 35530.987199 | 1.042529 | 2.162610e+08 |
| min | 1.000000 | 1.000000 | 0.500000 | 8.281246e+08 |
| 25% | 177.000000 | 1199.000000 | 3.000000 | 1.019124e+09 |
| 50% | 325.000000 | 2991.000000 | 3.500000 | 1.186087e+09 |
| 75% | 477.000000 | 8122.000000 | 4.000000 | 1.435994e+09 |
| max | 610.000000 | 193609.000000 | 5.000000 | 1.537799e+09 |

Interpretasi dari tabel diatas ialah sebagai berikut:

- Jumlah data: Dataset memiliki 100,836 baris.
- Rata-rata rating: 3.50 (skala 0.5 hingga 5.0).
- Standar deviasi: 1.04 menunjukkan bahwa distribusi rating cukup tersebar.
- Rentang nilai timestamp: Nilai timestamp berkisar dari 828124600 hingga 1.537799e+09 (kemungkinan besar merepresentasikan waktu dalam Unix epoch).


**Cek Missing Value**

Pada tahapan memeriksa missing value pada setiap dataset seperti movie dan rating, saya menggunakan fungsi *isnull()* kemudian ditambahkan dengan fungsi *sum()* untuk menjumlahkan ada berapa missing value pada dataset.
```
Missing values in movies.csv:
movieId    0
title      0
genres     0
dtype: int64

Missing values in ratings.csv:
userId       0
movieId      0
rating       0
timestamp    0
dtype: int64
```

Dapat dilihat pada hasil output pemeriksaan missing value pada setiap dataset, tidak terdapat missing value.
Kenapa kita memerlukan pemeriksaan Missing value?, sebab missing values dan duplicate data dapat mengganggu proses pemodelan dan menghasilkan rekomendasi yang tidak akurat.

**Distribusi Rating**

![distibusi rating](assets/Distribusi_rating.png)

(Gambar Distribusi Rating)

- Distribusi rating menunjukkan bahwa rating 4.0 dan 3.0 adalah yang paling sering diberikan.
- Insight: Sebagian besar pengguna cenderung memberikan rating moderat, dengan rating ekstrem (0.5 atau 5.0) jarang diberikan.

**Rata-rata Rating per Film**

![Rating perFilm](assets/Gambar_1.png)

(Gambar 1)

Interpretasi dari visual tersebut ialah:

- Distribusi Rata-rata Rating:

    - Sebagian besar film memiliki rata-rata rating antara 3 dan 4, yang menunjukkan bahwa banyak pengguna cenderung memberikan rating moderat.
    - Sangat sedikit film yang memiliki rata-rata rating mendekati 1 atau 5, yang menunjukkan bahwa rating ekstrem (sangat rendah atau sangat tinggi) jarang diberikan.

- Puncak Distribusi:

    - Puncak histogram terlihat sekitar rata-rata rating 3.5, yang merupakan nilai rata-rata keseluruhan dari dataset.

- Kualitas Film:

    - Film dengan rating rata-rata tinggi (4–5) cenderung dianggap lebih baik oleh pengguna, tetapi jumlahnya lebih sedikit.
    - Film dengan rating rendah (1–2) cenderung dianggap kurang menarik, tetapi juga jumlahnya sedikit.

- Kesimpulan:
    - Mayoritas film memiliki rata-rata rating yang cukup baik (sekitar 3 hingga 4), menandakan bahwa kebanyakan pengguna memberikan penilaian positif atau netral terhadap film.
    - Distribusi ini bisa membantu menyaring film berkualitas rendah (dengan rata-rata rating sangat rendah) atau mengutamakan film dengan rating tinggi untuk rekomendasi.

**Rata-rata Rating per Pengguna**

![Rating perpengguna](assets/Gambar_2.png)

(Gambar 2)

Keterangan Gambar:
Average Rating Per User (Top 5):
| userId |  |
|--------|--|
| 53 | 5.000000 |
| 251 | 4.869565 |
| 515 | 4.846154 |
| 25 | 4.807692 |
| 30 | 4.735294 |

Number of Ratings Per User (Top 5):
| userId |  |
|--------|--|
| 414 | 2698 |
| 599 | 2478 |
| 474 | 2108 |
| 448 | 1864 |
| 274 | 1346 |

Rata-rata Rating Per User:

- Pengguna dengan ID 53 memberikan rating rata-rata tertinggi, yaitu 5.0 (selalu memberikan rating maksimal).

- Hal ini mungkin menunjukkan bias pengguna tersebut terhadap film yang ditonton.

- Jumlah Rating Per User:

  - Pengguna dengan ID 414 memberikan 2698 rating, menjadikannya pengguna paling aktif.

  - Aktivitas tinggi ini mungkin menarik untuk dianalisis lebih lanjut, misalnya apakah pengguna ini menonton film dari berbagai genre atau cenderung memilih genre tertentu.

**Korelasi Jumlah Rating dan Rata-rata Rating per Film**

![Gambar 3](assets/Gambar_3.png)

(Gambar 3)

Dari hasil visual diatas, kita dapat interpretasikan sebagai berikut:

- Cluster padat di sebelah kiri (jumlah rating rendah):

    - Banyak film memiliki jumlah rating yang rendah, dan rata-rata rating untuk film-film ini tersebar luas di seluruh skala (dari 1 hingga 5). Ini menunjukkan bahwa film dengan jumlah rating yang sedikit memiliki variabilitas yang tinggi dalam rata-rata ratingnya, mungkin karena hanya sedikit pengguna yang menilainya.

- Pola konvergen saat jumlah rating meningkat:

    - Ketika jumlah rating meningkat, rata-rata rating cenderung mendekati nilai di sekitar 3.5 hingga 4.0. Ini menunjukkan bahwa film yang lebih populer (dengan banyak rating) cenderung memiliki nilai rata-rata yang lebih stabil, karena lebih banyak pengguna memberikan pendapat, yang mengurangi ekstremitas rating individu.

- Film dengan jumlah rating tinggi:

    - Film dengan lebih dari 200 rating cenderung memiliki rata-rata rating yang lebih tinggi (di atas 3.5), menunjukkan bahwa film-film populer ini umumnya disukai oleh audiens yang luas.

- Outlier:

    - Beberapa film dengan jumlah rating yang tinggi memiliki rata-rata rating di bawah 3 atau mendekati 5.

**Distribusi Rating berdasarkan Genre**

![Distribusi Rating berdasarkan Genre](assets/Gambar_4.png)

(Gambar 4)

Interpretasi dari hasil visual diatas:
Analisis Distribusi Rating Berdasarkan Genre

- Genre dengan Rata-rata Rating Terendah:

    - Horror memiliki rata-rata rating terendah (3.26), diikuti oleh Comedy (3.38) dan Children (3.41).
    - Hal ini mungkin menunjukkan bahwa film dengan genre ini memiliki polaritas opini yang lebih besar, atau cenderung kurang dihargai oleh banyak pengguna.

- Genre dengan Rata-rata Rating Tertinggi:

    - Film-Noir memiliki rata-rata rating tertinggi (3.92), diikuti oleh War (3.81) dan Documentary (3.80).
    - Ini menunjukkan bahwa film dengan genre ini cenderung diapresiasi lebih baik oleh penonton, mungkin karena filmnya memiliki kualitas cerita atau produksi yang lebih kuat.

- Insight Genre Populer:

    - Genre seperti Drama (3.66) dan Crime (3.66) memiliki rating tinggi, menunjukkan daya tarik luas di kalangan pengguna.
    - Genre IMAX (3.62) juga menunjukkan bahwa pengalaman visual berkualitas tinggi dihargai.

- Kategori "No Genres Listed":

Film tanpa genre terdaftar memiliki rata-rata rating (3.49), yang sedikit di atas rata-rata keseluruhan rating (3.50). Ini bisa menjadi indikasi bahwa sebagian besar film ini tetap menarik meski tanpa informasi genre.


## Data Preparation
Tahapan data preparation bertujuan untuk membersihkan, mentransformasi, dan mempersiapkan data mentah agar siap digunakan dalam pemodelan. Hal ini penting untuk memastikan kualitas data yang baik dan meningkatkan kinerja model rekomendasi.
 
**Teknik dan Proses Data Preparation**:

Berikut adalah teknik-teknik data preparation yang diterapkan pada notebook saya, disertai dengan penjelasan proses dan alasannya:

1. Data Cleaning:

  - Proses:

    - Memeriksa dan menangani missing values: Dilakukan dengan fungsi `isnull().sum()` dan `isna().sum()` untuk memastikan tidak ada nilai yang hilang atau NaN dalam data.
    - Memeriksa dan menangani duplicate data: Dilakukan dengan fungsi `duplicated().sum()` setelah mengkonversi kolom *'genres_split'* menjadi tupel untuk memastikan tidak ada data duplikat.
    - Menghapus film dengan genre *"(no genres listed)"*: Dilakukan dengan memfilter data berdasarkan genre dominan yang tidak sama dengan "(no genres listed)" untuk menghilangkan film tanpa genre yang terdaftar.
  
  - Alasan:

    - Film tanpa genre yang terdaftar tidak memberikan informasi yang cukup untuk content-based filtering.

2. Feature Engineering:

    ![Dominan](assets/Gambar_5.png)

    (Gambar 5)

  - Proses:
    - Membuat kolom genre dominan: Dilakukan dengan mengambil nilai pertama dari tuple genres_split untuk merepresentasikan genre utama film.
    - Mengubah genre dominan menjadi kode numerik: Dilakukan dengan fungsi `astype('category').cat.codes` untuk mengubah genre dominan menjadi representasi numerik yang dapat diproses oleh model.

  - Alasan:
    - Genre dominan digunakan sebagai fitur utama dalam content-based filtering untuk menghitung kesamaan antara film.
    - Model machine learning umumnya bekerja lebih baik dengan data numerik.

3. Data Transformation:

  - Proses:

    - Mengurutkan data berdasarkan movieId: Dilakukan dengan fungsi `sort_values("movieId")` untuk mengurutkan data berdasarkan ID film.
    - Menghapus data duplikat berdasarkan movieId: Dilakukan dengan fungsi `drop_duplicates("movieId")` untuk memastikan setiap film hanya direpresentasikan sekali dalam data.
    - Mengkonversi data series ke dalam list: Dilakukan dengan fungsi `tolist()` pada numpy untuk mengubah data series movieId, title, dan genre menjadi list.
    - Membuat dictionary untuk menentukan key value: Dilakukan dengan membuat DataFrame baru yang berisi id, judul, dan kategori untuk memudahkan akses data.

  - Alasan:

    - Mengurutkan data dan menghapus duplikat memastikan data terorganisir dengan baik dan menghindari kesalahan dalam pemodelan.
    - Mengkonversi data ke dalam format yang sesuai (list dan dictionary) memudahkan proses pemodelan dan manipulasi data.

4. TF-IDF Vectorizer
    - **Algoritma**: TF-IDF (Term Frequency-Inverse Document Frequency) dan Cosine Similarity.
    - Proses:
      - Mengekstrak fitur genre dari data film menggunakan TF-IDF untuk menghitung bobot pentingnya setiap genre dalam setiap film, menggunakan sourcecode seperti dibawah.
        
        ```tfidf_matrix = tf.fit_transform(film['kategori'])```

5. Data Spliting
   
    Data splitting merupakan tahapan penting dalam pengembangan model machine learning, termasuk model rekomendasi. Proses ini membagi dataset menjadi beberapa bagian dengan tujuan:
      - Training Set: Bagian data yang digunakan untuk melatih model. Model akan mempelajari pola dan hubungan antar fitur pada data ini.
       - Testing Set: Bagian data yang digunakan untuk menguji performa model yang telah dilatih. Data ini tidak digunakan selama proses training, sehingga dapat memberikan gambaran seberapa baik model dapat menggeneralisasi pada data baru.

    Sebelum model Collaborative Filtering dilatih, dataset dibagi menjadi dua bagian: training set (80%) dan testing set (20%). Training set digunakan untuk melatih model SVD, sedangkan testing set digunakan untuk mengevaluasi performa model pada data yang belum pernah dilihat sebelumnya. Pembagian data ini penting untuk memastikan bahwa model dapat menggeneralisasi dengan baik dan tidak hanya menghafal pola pada data training. Berikut cupplikan sourcecode nya:

    ```
    trainset, testset = train_test_split(dataset, test_size=0.2)
    ```


## Modeling & Result
Untuk menyelesaikan permasalahan yang telah diidentifikasi, dua sistem rekomendasi diimplementasikan dengan algoritma berbeda.

1. Content-Based Filtering

      - Menghitung kesamaan (Cosine Similarity) antara film berdasarkan vektor fitur yang merepresentasikan genre mereka, yang diperoleh melalui proses TF-IDF. Kemudian, model merekomendasikan film yang memiliki kesamaan tertinggi dengan film yang pernah ditonton dan disukai oleh pengguna, dengan asumsi bahwa pengguna akan menyukai film dengan genre yang mirip. Source code untuk menghitung cosine similarity adalah sebagai berikut.

        ```cosine_sim = cosine_similarity(tfidf_matrix)```
    
    - Top-N Recommendation:
      - Fungsi `recommend_movies()` digunakan untuk menghasilkan top-N rekomendasi film yang mirip dengan film yang dipilih oleh pengguna, berikut cuplikan sourcecode nya.
      
      ```recommendations = recommend_movies(movie_id, cosine_sim_df, film)```

      - Output berupa DataFrame yang berisi id, judul, dan kategori dari film yang direkomendasikan.

        ![Result Recomendations]({47BBDF0A-952D-4DDD-84DB-55BD29D60D10}.png)

    - Kelebihan:
      - Rekomendasi personal dan relevan dengan preferensi pengguna.
      - Dapat merekomendasikan film baru yang belum pernah ditonton oleh pengguna lain.

    - Kekurangan:
      - Rentan terhadap filter bubble.
      - Sulit untuk merekomendasikan film dari genre yang berbeda.


2. Collaborative Filtering:

     - Algoritma: Singular Value Decomposition (SVD).
     - Proses:
       - Menggunakan library surprise untuk membangun model collaborative filtering dengan algoritma SVD.
       - Model dilatih menggunakan data rating film dari pengguna.
       - Model memprediksi rating yang akan diberikan oleh pengguna untuk film yang belum pernah ditonton.
       - Merekomendasikan film dengan prediksi rating tertinggi.

     - Top-N Recommendation:
       - Fungsi `get_top_n()` digunakan untuk menghasilkan top-N rekomendasi film untuk setiap pengguna berdasarkan prediksi rating.
    
          ```
          top_n = get_top_n(predictions, n=5)
          for uid, user_ratings in top_n.items():
              print(f"User {uid} top recommendations:")
              for (iid, est) in user_ratings:
                  print(f"\tMovie ID: {iid}, Predicted Rating: {est:.2f}")
          ```

     - Output berupa list yang berisi ID film dan prediksi rating untuk setiap pengguna.
      
        ![result rekomendations]({4C3101BD-6A4C-4DB3-8752-B95862E4AB52}.png)

     - Kelebihan:
       - Dapat merekomendasikan film dari genre yang berbeda.
       - Tidak rentan terhadap filter bubble.

     - Kekurangan:
       - Membutuhkan data rating yang cukup banyak dari pengguna.
       - Sulit untuk merekomendasikan film baru yang belum pernah ditonton oleh pengguna lain (cold start problem).


## Evaluation

Metrik evaluasi yang digunakan dalam proyek ini dipilih berdasarkan konteks data, problem statement, dan solusi yang diinginkan. Berikut adalah metrik yang digunakan untuk setiap model:

1. Content-Based Filtering:
      - Metrik: Mean Average Precision (MAP)
      - Alasan Pemilihan: MAP cocok untuk mengevaluasi relevansi dari top-N rekomendasi yang dihasilkan oleh content-based filtering. Metrik ini mempertimbangkan urutan item dalam daftar rekomendasi dan memberikan skor yang lebih tinggi jika item yang relevan berada di posisi yang lebih tinggi.
      - Formula:
          
          `MAP = (1/|U|) * Σ (1/min(m,k)) * Σ (P(k) * rel(k))`

        Keterangan:
          - |U| = Jumlah total user.
          - m = Jumlah relevan item untuk user.
          - k Rank pada list recommendation.
          - P(k) precision pada rank k.
          - rel(k) bernilai 1 jika item rank k relevan dan 0 jika sebaliknya.
      - Cara Kerja: MAP menghitung rata-rata precision untuk setiap user, kemudian dirata-ratakan lagi untuk seluruh user. Precision pada rank k dihitung sebagai jumlah item relevan hingga rank k dibagi dengan k.
      
      - Hasil: MAP@5 = 1.0 menunjukkan bahwa model content-based filtering memberikan rekomendasi yang sepenuhnya relevan untuk 5 item pertama yang diuji. Ini berarti setiap rekomendasi pada posisi 1 hingga 5 benar-benar relevan, dan model berhasil memprediksi dengan sempurna pada set data yang diberikan.

2. Collaborative Filtering:
      - Metrik: Root Mean Squared Error (RMSE) dan Mean Absolute Error (MAE)
      - Alasan Pemilihan: RMSE dan MAE cocok untuk mengevaluasi akurasi prediksi rating yang dihasilkan oleh collaborative filtering. RMSE memberikan penalti yang lebih besar untuk kesalahan yang lebih besar, sedangkan MAE memberikan penalti yang sama untuk semua kesalahan.
      - Formula RMSE:
          
          ```RMSE = √(Σ(y_true - y_pred)^2 / n)```

          Keterangan:
          - y_true adalah rating aktual.
          - y_pred adalah rating pradiksi.
          - n adalah jumlah total rating.
      
      - Formula MAE:
          ```MAE = Σ|y_true - y_pred| / n```

      - Cara Kerja: RMSE dan MAE mengukur perbedaan antara rating aktual dan rating prediksi. Semakin kecil nilai RMSE dan MAE, semakin akurat prediksi model.
      - Hasil:
          RMSE = 0.8784
          MAE = 0.6736 Hasil ini menunjukkan bahwa model collaborative filtering memiliki tingkat kesalahan rata-rata kurang dari 1 poin pada skala rating 0.5–5. Model ini cukup baik dalam memprediksi rating film.

**Kesimpulan dari hasil evaluasi yaitu sebagai berikut**:

1. Dampak Model terhadap Business Understanding
    Model rekomendasi film yang dikembangkan memiliki dampak positif terhadap Business Understanding dalam beberapa aspek:
      - Meningkatkan kepuasan pelanggan: Dengan memberikan rekomendasi film yang relevan dengan preferensi pengguna, model ini dapat meningkatkan kepuasan dan pengalaman menonton film bagi pengguna.
      - Meningkatkan engagement pengguna: Rekomendasi yang personal akan mendorong pengguna untuk lebih aktif dalam menjelajahi dan menonton film, sehingga meningkatkan engagement mereka dengan platform.
      - Meningkatkan pendapatan: Rekomendasi film yang tepat dapat meningkatkan jumlah film yang ditonton oleh pengguna, yang pada akhirnya dapat meningkatkan pendapatan bagi penyedia layanan streaming film.
      - Memberikan wawasan tentang preferensi pengguna: Data yang dikumpulkan dan dianalisis oleh model dapat memberikan wawasan yang berharga tentang preferensi pengguna, yang dapat digunakan untuk meningkatkan layanan dan strategi pemasaran.

2. Problem Statement
    Problem statement yang ingin dijawab adalah:
    - Bagaimana cara meningkatkan kepuasan dan engagement pengguna dengan memberikan rekomendasi film yang relevan dengan preferensi mereka?
    - Apakah model sudah menjawab problem statement?
      
      Ya, model yang telah dikembangkan mampu memberikan rekomendasi film yang relevan dengan preferensi pengguna, baik berdasarkan genre yang disukai (Content-Based Filtering) maupun berdasarkan rating pengguna lain yang memiliki preferensi serupa (Collaborative Filtering). Dengan demikian, model ini telah menjawab problem statement yang diajukan.

3. Goals yang diharapkan dari pengembangan model ini adalah:
    - Meningkatkan akurasi rekomendasi film.
    - Meningkatkan kepuasan dan engagement pengguna.
    - Memberikan rekomendasi yang beragam dan personal.

      Apakah model berhasil mencapai goals yang diharapkan? Berdasarkan hasil evaluasi, model telah mencapai goals yang diharapkan:
      - Akurasi: Model Content-Based Filtering mencapai skor MAP@5 1.0, menunjukkan akurasi yang tinggi dalam memberikan rekomendasi relevan. Model Collaborative Filtering memiliki RMSE 0.8784 dan MAE 0.6736, yang menunjukkan tingkat kesalahan yang relatif rendah.
      - Kepuasan dan Engagement: Meskipun belum diukur secara langsung, rekomendasi yang relevan diharapkan dapat meningkatkan kepuasan dan engagement pengguna.
      - Keragaman dan Personalisasi: Model Content-Based Filtering memberikan rekomendasi berdasarkan genre yang disukai, sedangkan model Collaborative Filtering mempertimbangkan preferensi pengguna lain yang serupa. Hal ini memungkinkan rekomendasi yang beragam dan personal untuk setiap pengguna.

4. Solution Statement
    Solution statement yang direncanakan adalah: Mengembangkan model rekomendasi film menggunakan pendekatan Content-Based Filtering dan Collaborative Filtering untuk memberikan rekomendasi yang relevan dengan preferensi pengguna.
    
    Apakah solution statement yang direncanakan berdampak? Ya, solution statement yang direncanakan berdampak positif. Model Content-Based Filtering dan Collaborative Filtering yang dikembangkan mampu memberikan rekomendasi yang relevan dengan preferensi pengguna, sehingga berpotensi meningkatkan kepuasan dan engagement mereka.

## Referensi
[1] Pradeep, N., Rao Mangalore, K. K., Rajpal, B., Prasad, N., & Shastri, R. (2020). Content based
movie recommendation system. International journal of research in industrial engineering, 9(4), 337-348. Tersedia: [International Journal of Research in Industrial Engineering](https://www.riejournal.com/article_121501.html)

[2] Puji Lestari (2024). Sistem Rekomendasi untuk Maksimalisasi Industri Filmdengan Metode Demographic Filtering dan Content Based Filtering. Jurnal Ilmu Komputer dan Informatika (JIKI), Vol. 4, No.1, Juni2024, Hal. 1-10. Tersedia: [Jurnal Ilmu Komputer dan Informatika](https://jiki.jurnal-id.com/index.php/jiki/article/view/104)

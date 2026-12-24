# Machine Learning

## Pengantar Machine Learning

**Machine Learning** merupakan salah satu bidang dalam kecerdasan buatan (*Artificial Intelligence*) yang memungkinkan komputer mempelajari pola dari data dan menghasilkan prediksi atau keputusan tanpa harus diberikan aturan secara eksplisit untuk setiap kondisi.

Dalam pemrograman tradisional, programmer menentukan aturan yang harus diikuti oleh komputer. Sementara itu, pada Machine Learning, programmer menyediakan data dan metode pembelajaran sehingga komputer dapat menemukan pola dari data tersebut.

---

## Mengapa Membutuhkan Machine Learning?

Untuk memahami Machine Learning, kita dapat membandingkannya dengan pendekatan pemrograman tradisional.

### Pemrograman Tradisional

Dalam pemrograman tradisional, programmer menentukan aturan secara eksplisit.

Contohnya:

```mermaid
flowchart TD
    n0["Input"] --> n1["Rules / Aturan"] --> n2["Program"] --> n3["Output"]
```

Programmer menentukan bagaimana program harus merespons setiap kondisi.

Contoh sederhana:

```python
if nilai >= 75:
    status = "Lulus"
else:
    status = "Tidak Lulus"
```

Komputer menjalankan aturan tersebut sesuai dengan instruksi yang telah diberikan.

Pendekatan ini sangat efektif ketika masalah memiliki aturan yang jelas dan terstruktur.

### Keterbatasan Pemrograman Tradisional

Masalah muncul ketika kita berhadapan dengan kondisi dunia nyata yang jauh lebih kompleks.

Misalnya kita ingin membuat program yang dapat mengenali **kucing** dari sebuah gambar.

Secara teori, kita dapat mencoba membuat banyak aturan:

```text
Memiliki bulu?
Memiliki kumis?
Memiliki telinga?
Memiliki mata?
Memiliki bentuk tertentu?
```

Namun, mendefinisikan semua karakteristik tersebut secara eksplisit menjadi sangat sulit.

Masalahnya semakin kompleks karena:

- Bentuk kucing dapat berbeda.
- Warna kucing dapat berbeda.
- Posisi kucing dapat berbeda.
- Kondisi pencahayaan dapat berbeda.
- Gambar dapat memiliki latar belakang yang berbeda.

Akan sangat sulit jika semua kemungkinan tersebut harus ditulis menggunakan aturan `if/else`.

---

## Machine Learning sebagai Pendekatan Berbasis Data

Machine Learning menggunakan pendekatan yang berbeda.

Daripada menuliskan semua aturan secara manual, kita memberikan **data** kepada komputer dan membiarkan algoritma mempelajari pola yang terdapat di dalam data tersebut.

Secara sederhana:

```mermaid
flowchart TD
    n0["Data"] --> n1["Algoritma Machine Learning"] --> n2["Proses Pembelajaran"] --> n3["Model"] --> n4["Prediksi"]
```

Misalnya kita ingin membuat sistem yang mengenali kucing.

Kita dapat memberikan banyak contoh gambar yang telah diberi label:

```text
Gambar → Kucing
Gambar → Kucing
Gambar → Bukan Kucing
Gambar → Kucing
Gambar → Bukan Kucing
```

Model kemudian mempelajari pola dari data tersebut.

Setelah proses pembelajaran, model dapat digunakan untuk memberikan prediksi terhadap data baru.

```mermaid
flowchart TD
    n0["Gambar Baru"] --> n1["Model Machine Learning"] --> n2["Prediksi"] --> n3["Kucing / Bukan Kucing"]
```

Dengan pendekatan ini, programmer tidak perlu menuliskan setiap kemungkinan karakteristik kucing secara manual.

---

## Perbedaan Pemrograman Tradisional dan Machine Learning

Perbedaan sederhananya dapat digambarkan sebagai berikut.

### Pemrograman Tradisional

```mermaid
flowchart TD
    n0["Data + Rules"] --> n1["Program"] --> n2["Output"]
```

Programmer menentukan rules yang digunakan program.

### Machine Learning

```mermaid
flowchart TD
    n0["Data + Jawaban"] --> n1["Algoritma"] --> n2["Model"] --> n3["Prediksi"]
```

Model mempelajari pola dari data yang diberikan.

---

## Machine Learning dalam Kehidupan Sehari-hari

Machine Learning sudah digunakan dalam berbagai aplikasi yang kita gunakan sehari-hari.

Teknologi ini memungkinkan komputer melakukan tugas yang sebelumnya sulit dilakukan menggunakan aturan sederhana.

Beberapa penerapannya antara lain:

### Pengenalan Visual dan Gambar

Machine Learning dapat digunakan untuk:

```text
Image Classification
Object Detection
Face Detection
Vehicle Detection
Computer Vision
```

Teknologi seperti ini juga menjadi salah satu komponen penting dalam pengembangan kendaraan otonom.

### Natural Language Processing

Machine Learning juga digunakan untuk memproses bahasa manusia.

Contohnya:

```text
Penerjemah bahasa
Analisis teks
Pengenalan bahasa
Pemrosesan dokumen
Chatbot
```

Bidang yang berkaitan dengan pemrosesan bahasa manusia dikenal sebagai **Natural Language Processing (NLP)**.

### Sistem Rekomendasi

Machine Learning dapat mempelajari pola perilaku pengguna untuk memberikan rekomendasi.

Contohnya:

```text
Rekomendasi film
Rekomendasi musik
Rekomendasi produk
Rekomendasi konten
```

Platform streaming dan e-commerce merupakan contoh layanan yang dapat memanfaatkan sistem rekomendasi.

### Prediksi dan Analisis Data

Machine Learning juga dapat digunakan untuk melakukan prediksi berdasarkan data historis.

Contohnya:

```text
Prediksi harga
Deteksi fraud
Analisis tren
Prediksi permintaan
```

Tujuan akhirnya adalah menemukan pola yang dapat membantu proses pengambilan keputusan.

---

## Komponen Penting dalam Machine Learning

Ketika mulai mempelajari Machine Learning, kita akan sering bertemu dengan beberapa konsep utama.

Secara umum, prosesnya dapat digambarkan:

```mermaid
flowchart TD
    n0["Data"] --> n1["Data Processing"] --> n2["Training"] --> n3["Model"] --> n4["Prediction"] --> n5["Evaluation"]
```

Setiap tahap memiliki peran yang berbeda dalam membangun sistem Machine Learning.

### Data

Data merupakan bahan utama yang digunakan dalam proses Machine Learning.

Data dapat berupa:

```text
Angka
Teks
Gambar
Audio
Video
Sensor
```

Kualitas data sangat berpengaruh terhadap hasil model.

### Data Processing

Data yang diperoleh biasanya perlu diproses sebelum digunakan.

Proses tersebut dapat meliputi:

```text
Membersihkan data
Mengubah format
Menangani missing value
Memilih fitur
Mempersiapkan dataset
```

### Training

Pada tahap training, algoritma Machine Learning mempelajari pola dari data.

```mermaid
flowchart TD
    n0["Training Data"] --> n1["Algorithm"] --> n2["Learning Process"] --> n3["Model"]
```

### Model

Model merupakan hasil dari proses pembelajaran.

Model dapat digunakan untuk menghasilkan prediksi berdasarkan data baru.

```mermaid
flowchart TD
    n0["Data Baru"] --> n1["Model"] --> n2["Prediction"]
```

### Evaluation

Model perlu dievaluasi untuk mengetahui seberapa baik performanya.

Evaluasi membantu kita memahami apakah model telah menghasilkan prediksi yang sesuai.

---

## Python untuk Machine Learning

Python merupakan salah satu bahasa pemrograman yang banyak digunakan dalam bidang Machine Learning karena memiliki ekosistem library yang luas.

Beberapa library yang akan sering ditemukan dalam pembelajaran Machine Learning menggunakan Python adalah:

```text
NumPy
Pandas
scikit-learn
```

Masing-masing memiliki peran yang berbeda.

### NumPy

**NumPy** banyak digunakan untuk operasi numerik dan manipulasi data berbentuk array.

Contohnya digunakan untuk:

```text
Array
Operasi matematika
Komputasi numerik
Linear algebra
```

### Pandas

**Pandas** banyak digunakan untuk mengolah dan menganalisis data.

Contohnya:

```text
Membaca dataset
Membersihkan data
Filtering data
Transformasi data
Analisis data
```

### scikit-learn

**scikit-learn** menyediakan berbagai algoritma dan tools untuk Machine Learning.

Library ini dapat digunakan untuk berbagai kebutuhan seperti:

```text
Classification
Regression
Clustering
Preprocessing
Model Evaluation
```

---

## Alur Belajar Machine Learning

Pembelajaran Machine Learning sebaiknya dilakukan secara bertahap.

Secara umum:

```mermaid
flowchart TD
    n0["Python"] --> n1["NumPy"] --> n2["Pandas"] --> n3["Data Processing"] --> n4["Data Visualization"] --> n5["Machine Learning"] --> n6["Model Training"] --> n7["Model Evaluation"] --> n8["Project"]
```

Karena kita sudah mempelajari dasar Python, OOP, functional programming, decorator, error handling, generator, module, package, virtual environment, dan beberapa Standard Library, kita sudah memiliki fondasi Python yang cukup untuk mulai masuk ke bidang pengolahan data dan Machine Learning.

---

## Dari Python ke Machine Learning

Python yang telah dipelajari sebelumnya akan menjadi dasar untuk tahap berikutnya.

Contohnya:

```mermaid
flowchart TD
    n0["Python Fundamental"] --> n1["Data Structures"] --> n2["Functions"] --> n3["OOP"] --> n4["Modules & Packages"] --> n5["Virtual Environment"] --> n6["NumPy"] --> n7["Pandas"] --> n8["Data Analysis"] --> n9["Machine Learning"]
```

Dengan demikian, pembelajaran Machine Learning bukan berarti meninggalkan materi Python sebelumnya.

Sebaliknya, konsep Python tersebut akan digunakan untuk membangun program pengolahan data dan model Machine Learning.

---

## Tujuan Pembelajaran

Pada tahap awal Machine Learning, fokus pembelajaran bukan langsung membuat model yang kompleks.

Hal yang lebih penting adalah memahami konsep dasar:

```mermaid
flowchart TD
    n0["Apa itu Machine Learning?"] --> n1["Bagaimana komputer belajar dari data?"] --> n2["Bagaimana data dipersiapkan?"] --> n3["Bagaimana model dilatih?"] --> n4["Bagaimana model menghasilkan prediksi?"] --> n5["Bagaimana performa model dievaluasi?"]
```

Setelah memahami konsep tersebut, kita dapat mulai mempelajari algoritma Machine Learning secara lebih mendalam.

---

## Ringkasan

Machine Learning memungkinkan komputer mempelajari pola dari data tanpa programmer harus menentukan seluruh aturan secara eksplisit.

Perbandingan sederhananya:

```mermaid
flowchart TD
    n0["Pemrograman Tradisional<br/>Rules"] --> n1["Program"] --> n2["Output"]
```

Sedangkan:

```mermaid
flowchart TD
    n0["Machine Learning<br/>Data"] --> n1["Algorithm"] --> n2["Model"] --> n3["Prediction"]
```

Machine Learning dapat diterapkan pada berbagai bidang, seperti:

```text
Computer Vision
NLP
Recommendation System
Prediction
Fraud Detection
Data Analysis
```

Dalam ekosistem Python, beberapa library yang penting untuk mulai dikenal adalah:

```text
NumPy
Pandas
scikit-learn
```

Tahap berikutnya adalah mempelajari bagaimana Python digunakan untuk **mengolah, menganalisis, dan mempersiapkan data** sebelum data tersebut digunakan dalam proses Machine Learning.

## Peta Bab

```mermaid
flowchart LR
    n0["Data"] --> n1["Pembersihan"] --> n2["Pelatihan model"] --> n3["Evaluasi"] --> n4["Prediksi"]
```

## Sub Bab

- [AI, Machine Learning, Deep Learning & Data Science](01-ai-ml-dl-ds.md)
- [Cara Kerja Machine Learning](02-cara-kerja-ml.md)
- [Evolusi Pengelolaan Data](03-data.md)
- [Jenis-jenis Machine Learning](04-kategori-ml.md)
- [Langkah-Langkah Kerja Machine Learning](05-langkah-ml.md)
- [Tools Machine Learning](06-tools-in-ml.md)
- [Eksplor Dataset dengan Pandas](07-pandas.md)
- [Data Cleaning](08-clean-data.md)
- [Data Visualization](09-data-visualization.md)
- [Machine Learning Workflow](10-ml-workflow.md)
- [Model Training, Prediction & Evaluation](11-model-training.md)
- [Model Improvement](12-model-improvement.md)
- [Prediksi Data Baru](13-prediksi-data-baru.md)
- [Model Persistence](14-model-persistence.md)
- [Implementasi dengan ImageAI](15-implementasi-image-ai.md)
- [Penutup Machine Learning](16-penutup.md)
- [Evaluasi Model, Pipeline, dan Regresi](17-evaluasi-model-pipeline-dan-regresi.md)

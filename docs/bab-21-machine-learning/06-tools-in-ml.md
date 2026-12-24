# Tools Machine Learning

Machine Learning tidak hanya membutuhkan algoritma. Dalam praktiknya, seorang praktisi Machine Learning menggunakan berbagai **bahasa pemrograman, library, dan environment** untuk menjalankan proses mulai dari mengolah data hingga membangun model.

Secara sederhana, ekosistemnya dapat digambarkan seperti berikut:

```text
                    Machine Learning
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
     Python            Data Tools         ML Tools
        │                  │                  │
        │          ┌───────┼───────┐          │
        │          │       │       │          │
        │        NumPy   Pandas Matplotlib   scikit-learn
        │
        └─────────────────────────────────────┐
                                              │
                                        Deep Learning
                                              │
                                      ┌───────┴───────┐
                                      │               │
                                  TensorFlow       PyTorch
```

Untuk menjalankan dan bereksperimen dengan kode, praktisi juga dapat menggunakan **Jupyter Notebook** sebagai environment interaktif.

---

## Python

**Python** merupakan salah satu bahasa pemrograman utama yang banyak digunakan dalam Machine Learning dan Data Science.

Beberapa alasan Python banyak digunakan antara lain:

- Sintaks relatif sederhana dan mudah dibaca.
- Memiliki ekosistem library yang sangat luas.
- Mendukung berbagai kebutuhan mulai dari pengolahan data hingga Machine Learning dan Deep Learning.
- Banyak digunakan dalam pembelajaran maupun pengembangan aplikasi Machine Learning.

Python dapat menjadi dasar yang menghubungkan berbagai library dalam ekosistem Machine Learning.

```text
Python
   │
   ├── NumPy
   ├── Pandas
   ├── Matplotlib
   ├── scikit-learn
   ├── TensorFlow
   └── PyTorch
```

---

## NumPy

**NumPy** digunakan untuk melakukan **komputasi numerik** dan bekerja dengan array multidimensi.

NumPy sangat penting dalam ekosistem Python karena menyediakan struktur dan operasi numerik yang efisien.

Contoh penggunaannya dalam Machine Learning antara lain:

```text
Array
Matriks
Operasi Numerik
Perhitungan Matematis
```

Secara sederhana:

```mermaid
flowchart TD
    n0["Data Numerik"] --> n1["NumPy"] --> n2["Operasi / Perhitungan"]
```

NumPy juga menjadi salah satu fondasi bagi berbagai library pengolahan dan analisis data dalam Python.

---

## Pandas

**Pandas** digunakan untuk **memanipulasi dan menganalisis data terstruktur**.

Salah satu struktur data utama yang digunakan Pandas adalah **DataFrame**.

DataFrame dapat dibayangkan seperti tabel:

```text
Name      Age    Salary
-----------------------
Budi       25    5000000
Andi       30    7000000
Siti       27    6000000
```

Pandas sangat berguna dalam tahap persiapan data, terutama untuk:

- Membaca dataset.
- Memeriksa data.
- Membersihkan data.
- Memanipulasi kolom dan baris.
- Menyiapkan data sebelum digunakan untuk Machine Learning.

Alur sederhananya:

```mermaid
flowchart TD
    n0["Dataset"] --> n1["Pandas"] --> n2["Data Cleaning"] --> n3["Data Preparation"] --> n4["Machine Learning"]
```

---

## Matplotlib

**Matplotlib** digunakan untuk membuat **visualisasi data**.

Visualisasi membantu manusia memahami pola atau hubungan yang terdapat di dalam dataset.

Contohnya:

```mermaid
flowchart TD
    n0["Data"] --> n1["Matplotlib"] --> n2["Graph / Chart"] --> n3["Analisis Visual"]
```

Beberapa bentuk visualisasi yang dapat dibuat antara lain:

```text
Line Chart
Bar Chart
Scatter Plot
Histogram
```

Visualisasi sangat berguna sebelum membuat model karena dapat membantu kita memahami karakteristik data.

---

## scikit-learn

**scikit-learn** merupakan salah satu library utama Python untuk Machine Learning.

Library ini menyediakan berbagai algoritma Machine Learning yang siap digunakan.

Beberapa algoritma yang tersedia antara lain:

```text
Decision Tree
Random Forest
K-Nearest Neighbors
Linear Regression
```

Selain menyediakan algoritma, scikit-learn juga menyediakan berbagai tools yang membantu workflow Machine Learning.

Secara sederhana:

```mermaid
flowchart TD
    n0["Dataset"] --> n1["scikit-learn"] --> n2["Train Model"] --> n3["Prediction"] --> n4["Evaluation"]
```

Dengan library seperti scikit-learn, programmer tidak perlu mengimplementasikan seluruh algoritma Machine Learning dari awal.

---

## TensorFlow dan PyTorch

Ketika kebutuhan Machine Learning menjadi lebih kompleks, kita dapat memasuki bidang **Deep Learning**.

Dua library yang banyak digunakan untuk Deep Learning adalah:

```text
TensorFlow
PyTorch
```

Keduanya dapat digunakan untuk membangun dan melatih **Neural Networks**.

Secara sederhana:

```mermaid
flowchart TD
    n0["Machine Learning"] --> n1["Deep Learning"] --> n2["Neural Network"] --> n3["TensorFlow / PyTorch"]
```

Deep Learning banyak digunakan pada berbagai masalah kompleks, seperti:

```text
Image Recognition
Speech / Audio
Natural Language Processing
```

TensorFlow dikembangkan oleh Google, sedangkan PyTorch dikembangkan oleh Meta.

---

## Jupyter Notebook

**Jupyter Notebook** merupakan environment interaktif yang banyak digunakan dalam Data Science dan Machine Learning.

Berbeda dengan menjalankan program Python sebagai satu file secara keseluruhan, Jupyter Notebook memungkinkan kita menjalankan kode dalam beberapa **cell**.

Contohnya:

```mermaid
flowchart TD
    n0["Cell 1"] --> n1["Import Library<br/>Cell 2"] --> n2["Load Dataset<br/>Cell 3"] --> n3["Data Analysis<br/>Cell 4"] --> n4["Visualization<br/>Cell 5"] --> n5["Machine Learning"]
```

Hasil kode dapat ditampilkan langsung di dalam notebook.

Misalnya:

```mermaid
flowchart TD
    n0["Kode Python"] --> n1["Jalankan Cell"] --> n2["Output"] --> n3["Tabel / Grafik"]
```

Hal ini membuat Jupyter Notebook sangat cocok untuk proses eksplorasi data dan eksperimen Machine Learning.

---

## Hubungan Antar Tools

Tools dalam ekosistem Machine Learning biasanya tidak digunakan secara terpisah.

Sebuah workflow sederhana dapat menggunakan beberapa tools sekaligus:

```mermaid
flowchart TD
    n0["Dataset"] --> n1["Pandas"] --> n2["Data Cleaning"] --> n3["NumPy"] --> n4["Numerical Processing"] --> n5["Matplotlib"] --> n6["Data Visualization"] --> n7["scikit-learn"] --> n8["Train Model"] --> n9["Prediction"] --> n10["Evaluation"]
```

Untuk eksperimen, seluruh proses tersebut dapat dilakukan menggunakan Jupyter Notebook.

```text
                 Jupyter Notebook
                        │
        ┌───────────────┼────────────────┐
        ↓               ↓                ↓
      Pandas           NumPy        Matplotlib
        │               │                │
        └───────────────┼────────────────┘
                        ↓
                  scikit-learn
                        ↓
                      Model
```

---

## Kapan Menggunakan Masing-Masing Tools?

| Tool | Fungsi Utama |
| --- | --- |
| **Python** | Bahasa pemrograman utama |
| **NumPy** | Komputasi numerik dan array |
| **Pandas** | Manipulasi dan analisis data |
| **Matplotlib** | Visualisasi data |
| **scikit-learn** | Machine Learning |
| **TensorFlow** | Deep Learning |
| **PyTorch** | Deep Learning |
| **Jupyter Notebook** | Environment interaktif untuk eksperimen |

---

## Workflow Sederhana Machine Learning dengan Python

Bayangkan kita mendapatkan dataset dari sebuah file CSV.

Tahap awal:

```mermaid
flowchart TD
    n0["CSV"] --> n1["Pandas"] --> n2["DataFrame"]
```

Kemudian kita membersihkan dan mempersiapkan data:

```mermaid
flowchart TD
    n0["DataFrame"] --> n1["Data Cleaning"] --> n2["Data Preparation"]
```

Selanjutnya kita dapat menggunakan NumPy untuk kebutuhan komputasi numerik tertentu:

```mermaid
flowchart TD
    n0["Prepared Data"] --> n1["NumPy"] --> n2["Numerical Processing"]
```

Kemudian kita dapat memvisualisasikan data menggunakan Matplotlib:

```mermaid
flowchart TD
    n0["Data"] --> n1["Matplotlib"] --> n2["Visualization"]
```

Setelah data siap, kita dapat menggunakan scikit-learn untuk membuat model:

```mermaid
flowchart TD
    n0["Prepared Data"] --> n1["scikit-learn"] --> n2["Training"] --> n3["Model"] --> n4["Prediction"]
```

Jika masalah yang dihadapi membutuhkan Deep Learning, kita dapat menggunakan framework seperti TensorFlow atau PyTorch.

---

## Machine Learning vs Deep Learning

Penting untuk memahami posisi tools tersebut dalam ekosistem yang lebih luas.

```text
Artificial Intelligence
          │
          └── Machine Learning
                   │
                   └── Deep Learning
```

Tools yang digunakan dapat berbeda tergantung kebutuhan:

```text
Machine Learning
       ↓
scikit-learn
```

Sedangkan untuk Deep Learning:

```text
Deep Learning
       ↓
TensorFlow / PyTorch
```

Sementara library seperti NumPy, Pandas, dan Matplotlib dapat mendukung berbagai tahap pengolahan dan analisis data.

---

## Ekosistem Machine Learning

Secara keseluruhan, ekosistem yang perlu mulai dikenali adalah:

```text
                         Python
                           │
             ┌─────────────┼─────────────┐
             │             │             │
           NumPy         Pandas      Matplotlib
             │             │             │
             └─────────────┼─────────────┘
                           │
                           ↓
                    scikit-learn
                           │
                           ↓
                  Machine Learning
                           │
                           ↓
                    Deep Learning
                      /         \
                     /           \
              TensorFlow       PyTorch
```

Sedangkan Jupyter Notebook dapat digunakan sebagai lingkungan untuk menjalankan dan mendokumentasikan proses tersebut.

---

## Ringkasan

Beberapa tools utama yang perlu dipahami:

### Python

Bahasa pemrograman yang digunakan untuk membangun berbagai solusi Machine Learning dan Data Science.

### NumPy

Digunakan untuk komputasi numerik dan pengolahan array.

### Pandas

Digunakan untuk mengolah, membersihkan, dan menganalisis data terstruktur menggunakan DataFrame.

### Matplotlib

Digunakan untuk membuat visualisasi sehingga pola dalam data lebih mudah dipahami.

### scikit-learn

Digunakan untuk membangun model Machine Learning menggunakan berbagai algoritma yang tersedia.

### TensorFlow dan PyTorch

Digunakan untuk kebutuhan Deep Learning dan pembangunan Neural Network.

### Jupyter Notebook

Digunakan sebagai environment interaktif untuk menjalankan kode, melakukan eksperimen, menganalisis data, dan menampilkan visualisasi.

---

## Kesimpulan

Machine Learning merupakan ekosistem yang terdiri dari berbagai tools yang saling melengkapi.

Kita dapat membayangkan pembagian perannya seperti berikut:

```mermaid
flowchart TD
    n0["Python"] --> n1["Bahasa Pemrograman<br/>NumPy"] --> n2["Komputasi Numerik<br/>Pandas"] --> n3["Pengolahan Data<br/>Matplotlib"] --> n4["Visualisasi<br/>scikit-learn"] --> n5["Machine Learning<br/>TensorFlow / PyTorch"] --> n6["Deep Learning<br/>Jupyter Notebook"] --> n7["Environment Eksperimen"]
```

Memahami fungsi masing-masing tool lebih penting daripada mencoba menghafal seluruh API-nya. Dalam perjalanan belajar Machine Learning, tools tersebut akan digunakan secara bertahap sesuai dengan kebutuhan proyek dan jenis masalah yang sedang diselesaikan.

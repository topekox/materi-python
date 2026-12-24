# Generator Performance

## Performance dan Kekuatan Generator

Pada materi sebelumnya, kita telah mempelajari bahwa generator menghasilkan nilai secara bertahap menggunakan `yield`.

Salah satu alasan utama generator banyak digunakan adalah kemampuannya dalam menangani data berukuran besar tanpa harus membuat seluruh data tersebut tersedia di memory sekaligus.

Konsep ini menjadi semakin penting ketika program harus melakukan pemrosesan terhadap jutaan atau bahkan lebih banyak data.

## Generator vs List

Untuk memahami keuntungan generator, kita dapat membandingkannya dengan pendekatan menggunakan `list`.

### Menggunakan List

Ketika data dibuat menjadi `list`, seluruh elemen akan tersedia sekaligus di memory.

Secara sederhana:

```mermaid
flowchart TD
    n0["Data dalam jumlah besar"] --> n1["Membuat seluruh data"] --> n2["Menyimpan seluruh data di RAM"] --> n3["Memproses data"]
```

Misalnya:

```python
def process_list(num):
    numbers = list(range(num))

    for number in numbers:
        number * 2
```

Pada pendekatan tersebut, `range()` terlebih dahulu dikonversi menjadi `list`.

Akibatnya, seluruh elemen harus disimpan di memory sebelum proses berikutnya dilakukan.

## Menggunakan Generator

Dengan generator, data dapat diproses satu per satu tanpa harus membuat seluruh sequence menjadi `list`.

Contohnya:

```python
def my_generator(num):
    for i in range(num):
        yield i * 5


for item in my_generator(1_000_000):
    pass
```

Nilai dihasilkan secara bertahap:

```mermaid
flowchart TD
    n0["Nilai 1"] --> n1["Diproses"] --> n2["Nilai 2"] --> n3["Diproses"] --> n4["Nilai 3"] --> n5["Diproses"] --> n6["..."]
```

Program tidak perlu membuat list berisi seluruh hasil sebelum proses dimulai.

## Efisiensi Penggunaan Memory

Perbedaan yang paling penting antara list dan generator terdapat pada penggunaan memory.

Dengan list:

```text
1.000.000 data
       ↓
Semua berada di memory
```

Sedangkan dengan generator:

```mermaid
flowchart TD
    n0["Data"] --> n1["Ambil satu nilai"] --> n2["Proses"] --> n3["Ambil nilai berikutnya"] --> n4["Proses"] --> n5["..."]
```

Generator mempertahankan state proses dan menghasilkan nilai berikutnya ketika dibutuhkan.

Pendekatan ini sangat membantu ketika sequence yang diproses berukuran besar.

## Dampak pada Resource

Membuat list dengan jumlah elemen yang sangat besar dapat membutuhkan resource yang besar pula.

Jika jumlah data melebihi kapasitas memory yang tersedia, program dapat mengalami masalah seperti:

```mermaid
flowchart TD
    n0["Memory usage meningkat"] --> n1["Resource tidak mencukupi"] --> n2["Program dapat dihentikan"]
```

Pada kondisi ekstrem, proses dapat mengalami `crash` atau dihentikan oleh sistem.

Generator dapat mengurangi kebutuhan memory karena tidak perlu menyimpan seluruh sequence hasil sekaligus.

## Performance Generator

Selain penggunaan memory, generator juga dapat memberikan keuntungan pada alur pemrosesan.

Dengan generator, program dapat mulai memproses data segera setelah nilai pertama tersedia.

Sedangkan pendekatan yang membuat list terlebih dahulu memiliki tahap tambahan:

```mermaid
flowchart TD
    n0["Buat seluruh list"] --> n1["Selesai membuat list"] --> n2["Mulai memproses data"]
```

Generator:

```mermaid
flowchart TD
    n0["Hasilkan nilai pertama"] --> n1["Langsung proses"] --> n2["Hasilkan nilai berikutnya"] --> n3["Langsung proses"]
```

Dengan demikian, generator cocok untuk proses yang memungkinkan data diproses secara bertahap.

## Perbandingan Konseptual

Perbandingan sederhana antara keduanya:

| Aspek | List | Generator |
| --- | --- | --- |
| Cara menghasilkan data | Seluruh data dibuat | Data dihasilkan bertahap |
| Penggunaan memory | Dapat besar | Lebih efisien untuk sequence besar |
| Pemrosesan | Setelah data tersedia | Dapat dimulai sejak nilai tersedia |
| Cocok untuk | Data kecil atau seluruh data dibutuhkan | Data besar atau pemrosesan bertahap |
| Penyimpanan hasil | Seluruh hasil dapat disimpan | Nilai dihasilkan ketika diperlukan |

## Contoh Generator untuk Data Besar

Generator dapat digunakan untuk menghasilkan data dalam jumlah besar.

```python
def my_generator(num):
    for i in range(num):
        yield i * 5


for item in my_generator(1_000_000):
    # Memproses item satu per satu
    pass
```

Meskipun generator digunakan untuk menghasilkan satu juta nilai, program tidak perlu membuat list yang berisi satu juta hasil tersebut sekaligus.

Nilai diproses secara bertahap selama iterasi.

## Mengapa Generator Penting untuk Big Data?

Ketika jumlah data semakin besar, strategi pengelolaan resource menjadi semakin penting.

Misalnya:

```mermaid
flowchart TD
    n0["Data kecil"] --> n1["List masih praktis<br/>Data besar"] --> n2["Memory menjadi perhatian<br/>Data sangat besar"] --> n3["Pemrosesan bertahap diperlukan"] --> n4["Generator dapat menjadi pilihan"]
```

Karena itu, generator menjadi konsep penting dalam pemrosesan data berskala besar.

Generator memungkinkan program bekerja dengan sequence panjang tanpa harus selalu memuat seluruh data ke memory.

## Penggunaan di Dunia Nyata

Konsep pemrosesan data secara bertahap banyak digunakan dalam aplikasi yang menangani data dalam jumlah besar.

Contohnya:

- Pemrosesan dataset besar.
- Membaca data secara bertahap.
- Pemrosesan file berukuran besar.
- Data processing pipeline.
- Streaming data.
- Pemrosesan sequence yang panjang.

Pada skala industri, efisiensi penggunaan resource menjadi semakin penting karena aplikasi dapat memproses data dalam jumlah yang sangat besar.

## Generator dan Library Python

Konsep generator juga banyak digunakan dalam ekosistem Python.

Berbagai library menggunakan pendekatan iterable, iterator, dan generator untuk menghasilkan atau memproses data secara bertahap.

Hal tersebut memungkinkan programmer bekerja dengan data tanpa selalu harus menyimpan seluruh hasil di memory.

Karena itu, memahami generator tidak hanya berguna ketika membuat generator sendiri, tetapi juga membantu memahami bagaimana berbagai library Python bekerja.

## Pola Dasar Generator

Pola dasar generator dapat diringkas sebagai berikut:

```python
def my_generator(num):
    for i in range(num):
        yield i * 5


for item in my_generator(1_000_000):
    pass
```

Terdapat dua bagian utama:

### Generator Function

```python
def my_generator(num):
    for i in range(num):
        yield i * 5
```

Function tersebut menggunakan `yield` sehingga menghasilkan generator.

### Mengonsumsi Generator

```python
for item in my_generator(1_000_000):
    pass
```

Generator kemudian dikonsumsi menggunakan perulangan.

Nilai dihasilkan satu per satu selama proses iterasi.

## Catatan tentang Performance

Generator tidak selalu berarti **lebih cepat** dalam semua situasi.

Keuntungan utama generator adalah **efisiensi memory dan kemampuan melakukan lazy evaluation**.

Kecepatan eksekusi sangat bergantung pada jenis proses, ukuran data, operasi yang dilakukan, serta bagaimana program membandingkan kedua pendekatan tersebut.

Oleh karena itu, jika ingin mengetahui performa secara pasti, lakukan pengukuran menggunakan benchmark pada kasus nyata.

## Kesimpulan

Generator memiliki kekuatan utama dalam kemampuan menghasilkan data secara bertahap.

Ketika dibandingkan dengan pendekatan menggunakan list:

```mermaid
flowchart TD
    n0["List"] --> n1["Buat semua data"] --> n2["Simpan semua data"] --> n3["Proses<br/>Generator"] --> n4["Hasilkan data"] --> n5["Proses"] --> n6["Hasilkan data berikutnya"] --> n7["Proses kembali"]
```

Pendekatan generator dapat memberikan keuntungan besar ketika bekerja dengan data dalam jumlah besar karena tidak perlu menyimpan seluruh sequence sekaligus.

Konsep penting yang perlu diingat:

- Generator menghasilkan nilai secara bertahap.
- Generator menggunakan lazy evaluation.
- Generator dapat mengurangi penggunaan memory.
- Generator memungkinkan proses dimulai sebelum seluruh data tersedia.
- Generator sangat berguna untuk pemrosesan data berukuran besar.
- Generator tidak selalu lebih cepat; performa perlu diukur berdasarkan kasus penggunaan.

Dengan memahami karakteristik tersebut, generator dapat menjadi salah satu teknik penting untuk membangun program Python yang lebih efisien dalam menangani data berskala besar.

# String Concatenation

**String Concatenation** adalah proses **menggabungkan dua atau lebih string menjadi satu string**.

Concatenation merupakan istilah yang sering digunakan dalam pemrograman untuk menjelaskan proses menyambungkan beberapa teks.

Dalam Python, string dapat digabungkan menggunakan operator `+`.

---

## 1. Penggabungan String Sederhana

Contoh paling sederhana:

```python
greeting = "Hello" + " " + "Ucup"

print(greeting)
```

Hasil:

```text
Hello Ucup
```

Pada contoh tersebut terdapat tiga string:

```text
"Hello"
" "
"Ucup"
```

Ketiganya kemudian digabungkan menjadi:

```text
"Hello Ucup"
```

---

## 2. Operator `+` Tidak Menambahkan Spasi

Ketika menggunakan operator `+`, Python **tidak secara otomatis menambahkan spasi**.

Contohnya:

```python
greeting = "Hello" + "Ucup"

print(greeting)
```

Hasil:

```text
HelloUcup
```

Jika kita ingin memberikan spasi, kita harus menambahkannya secara eksplisit:

```python
greeting = "Hello" + " " + "Ucup"

print(greeting)
```

Hasil:

```text
Hello Ucup
```

Jadi:

```text
"Hello" + "Ucup"
        ↓
"HelloUcup"
```

Sedangkan:

```text
"Hello" + " " + "Ucup"
        ↓
"Hello Ucup"
```

---

## 3. Menggabungkan Variable String

String concatenation juga dapat dilakukan terhadap variable.

Contohnya:

```python
first_name = "Ucup"
last_name = "Sukijan"

full_name = first_name + " " + last_name

print(full_name)
```

Hasil:

```text
Ucup Sukijan
```

Pada contoh tersebut:

```mermaid
flowchart TD
    n0["first_name"] --> n1["#quot;Ucup#quot;<br/>last_name"] --> n2["#quot;Sukijan#quot;"]
```

Kemudian keduanya digabungkan:

```text
"Ucup" + " " + "Sukijan"
             ↓
      "Ucup Sukijan"
```

---

## 4. Menggabungkan Lebih dari Dua String

Kita dapat menggabungkan lebih dari dua string dalam satu expression.

Contohnya:

```python
first_name = "Ucup"
middle_name = "Udin"
last_name = "Sukijan"

full_name = first_name + " " + middle_name + " " + last_name

print(full_name)
```

Hasil:

```text
Ucup Udin Sukijan
```

Jumlah string yang dapat digabungkan tidak terbatas pada dua string.

---

## 5. Concatenation Harus Menggunakan String

Operator `+` untuk string concatenation digunakan untuk menggabungkan nilai yang bertipe `str`.

Contohnya:

```python
first_name = "Ucup"
last_name = "Sukijan"

full_name = first_name + " " + last_name
```

Semua bagian yang digabungkan merupakan string.

---

## 6. Tidak Bisa Langsung Menggabungkan String dan Integer

Perhatikan contoh berikut:

```python
print("Hello " + 5)
```

Kode tersebut akan menghasilkan error:

```text
TypeError
```

Hal ini terjadi karena:

```text
"Hello " → str
5        → int
```

Python tidak dapat secara langsung menggunakan operator `+` untuk menggabungkan `str` dan `int`.

---

## 7. Contoh String dan Integer

Misalnya kita memiliki data:

```python
name = "Ucup"
age = 25
```

Kita tidak dapat langsung menulis:

```python
message = "My age is " + age
```

karena:

```text
str + int
```

merupakan kombinasi tipe data yang tidak sesuai untuk string concatenation menggunakan `+`.

Jika ingin menggabungkannya menggunakan `+`, nilai angka harus terlebih dahulu dikonversi menjadi string.

Contohnya:

```python
message = "My age is " + str(age)

print(message)
```

Hasil:

```text
My age is 25
```

Fungsi `str()` akan dibahas lebih lanjut pada materi **Type Conversion**.

---

## 8. String Concatenation dan Tipe Data

Perhatikan contoh berikut:

```python
name = "Ucup"
age = 25
```

Tipe datanya:

```mermaid
flowchart TD
    n0["name"] --> n1["str<br/>age"] --> n2["int"]
```

Jika ingin menggunakan concatenation dengan `+`, keduanya harus menjadi string:

```python
message = name + " " + str(age)
```

Sekarang:

```text
str + str + str
```

sehingga dapat digabungkan.

---

## 9. Contoh Penggunaan dalam Program

String concatenation dapat digunakan untuk membuat pesan dari beberapa variable.

Contohnya:

```python
first_name = "Ucup"
city = "Palu"

message = "Hello " + first_name + " from " + city

print(message)
```

Hasil:

```text
Hello Ucup from Palu
```

Pada program nyata, teknik seperti ini dapat digunakan untuk membuat:

- Pesan pengguna.
- Informasi produk.
- Alamat.
- Judul.
- Pesan notifikasi.
- Teks hasil pemrosesan data.

---

## 10. Concatenation Bukan Sekadar `+`

Walaupun operator `+` dapat digunakan untuk string concatenation, Python menyediakan berbagai cara lain untuk menggabungkan string.

Misalnya:

- String concatenation menggunakan `+`.
- f-string.
- `str.format()`.
- `join()`.

Untuk tahap awal, kita cukup memahami konsep dasar concatenation menggunakan `+`.

Teknik penggabungan string yang lebih modern dan fleksibel akan dipelajari pada materi berikutnya.

---

## 11. Ringkasan

| Konsep | Contoh | Hasil |
| --- | --- | --- |
| Menggabungkan string | `"Hello" + "Python"` | `"HelloPython"` |
| Menambahkan spasi | `"Hello" + " " + "Python"` | `"Hello Python"` |
| Menggunakan variable | `first + " " + last` | Gabungan kedua string |
| String + Integer | `"Age: " + 25` | `TypeError` |
| Mengubah integer menjadi string | `"Age: " + str(25)` | `"Age: 25"` |

---

## Kesimpulan

**String Concatenation** adalah proses menggabungkan beberapa string menjadi satu string.

Dalam Python, cara sederhana untuk melakukan concatenation adalah menggunakan operator `+`.

Contohnya:

```python
greeting = "Hello" + " " + "Ucup"

print(greeting)
```

Hasil:

```text
Hello Ucup
```

Hal penting yang perlu diingat:

- Operator `+` dapat digunakan untuk menggabungkan string.
- Python tidak menambahkan spasi secara otomatis.
- Spasi harus ditambahkan secara eksplisit jika diperlukan.
- String concatenation menggunakan `+` membutuhkan nilai bertipe `str`.
- Menggabungkan `str` dengan `int` secara langsung akan menghasilkan `TypeError`.
- Nilai dengan tipe data lain perlu dikonversi menjadi string terlebih dahulu jika ingin digabungkan menggunakan `+`.


!!! info

    **String concatenation pada dasarnya adalah proses menempelkan satu string dengan string lainnya untuk membentuk string baru.**

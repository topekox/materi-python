# else pada for dan Pola Perulangan

## `for ... else`

Blok `else` dijalankan jika loop selesai **tanpa** `break`.

```mermaid
flowchart TD
    a{"masih ada item?"} -->|Ya| b{"item dicari?"}
    b -->|Ya| c["break"]
    b -->|Tidak| a
    a -->|Tidak| d["blok else"]
    c --> e["lanjut setelah loop"]
    d --> e
```

```python
def cari(data, target):
    for item in data:
        if item == target:
            print(target, 'ditemukan')
            break
    else:
        print(target, 'tidak ada')

cari([1, 2, 3], 2)
cari([1, 2, 3], 9)
```

Output:

```text
2 ditemukan
9 tidak ada
```

## Mengiterasi Dua List dengan `zip()`

```python
for nama, nilai in zip(['Ani', 'Budi'], [90, 85]):
    print(nama, nilai)
```

Output:

```text
Ani 90
Budi 85
```

## Latihan: FizzBuzz

Cetak angka 1 sampai 15. Ganti kelipatan 3 dengan `Fizz`, kelipatan 5 dengan `Buzz`, dan kelipatan keduanya dengan `FizzBuzz`.

??? example "Contoh solusi"
    ```python
    for n in range(1, 16):
        print('Fizz' * (n % 3 == 0) + 'Buzz' * (n % 5 == 0) or n, end=' ')
    ```

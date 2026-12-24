# Input dan Output

Program menjadi interaktif ketika dapat menerima data dari pengguna dan menampilkan hasilnya.

```mermaid
flowchart LR
    a["Pengguna mengetik"] --> b["input()"] --> c["Proses"] --> d["print()"]
```

## Menerima Input

Fungsi `input()` menghentikan program sampai pengguna menekan Enter. Nilai yang dikembalikan **selalu** bertipe `str`.

```python
nama = input('Siapa nama Anda? ')
umur = int(input('Berapa umur Anda? '))
print(f'Halo {nama}, tahun depan umur Anda {umur + 1}')
```

!!! warning
    `int()` menghasilkan `ValueError` jika teksnya bukan angka. Cara menanganinya dibahas pada bab Error Handling.

## Mengatur Output `print()`

Parameter `sep` mengatur pemisah antar nilai, sedangkan `end` mengatur karakter di akhir baris (bawaannya baris baru).

```python
print('2026', '12', '24', sep='-')
print('Memuat', end='... ')
print('selesai')
```

Output:

```text
2026-12-24
Memuat... selesai
```

## Latihan

Buat program yang meminta panjang dan lebar persegi panjang, lalu menampilkan luasnya. Gunakan `float()` agar angka desimal diterima.

??? example "Contoh solusi"
    ```python
    panjang = float('5.5')  # ganti dengan input('Panjang: ')
    lebar = float('2')      # ganti dengan input('Lebar: ')
    print('Luas:', panjang * lebar)
    ```

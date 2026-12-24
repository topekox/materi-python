# Match Case

Mulai Python 3.10, `match` dapat menggantikan rangkaian `if/elif` yang memeriksa satu nilai.

```mermaid
flowchart TD
    m["match nilai"] --> a{"case 1 cocok?"}
    a -->|Ya| x["jalankan blok 1"]
    a -->|Tidak| b{"case 2 cocok?"}
    b -->|Ya| y["jalankan blok 2"]
    b -->|Tidak| z["case _"]
```

## Mencocokkan Nilai

```python
def keterangan(kode):
    match kode:
        case 200:
            return 'OK'
        case 404:
            return 'Tidak ditemukan'
        case 500 | 502 | 503:
            return 'Kesalahan server'
        case _:
            return 'Tidak dikenal'

print(keterangan(200), '/', keterangan(503), '/', keterangan(1))
```

Output:

```text
OK / Kesalahan server / Tidak dikenal
```

`case _` berlaku sebagai pilihan terakhir.

## Mencocokkan Pola dan Guard

```python
def posisi(titik):
    match titik:
        case (0, 0):
            return 'pusat'
        case (x, 0):
            return f'sumbu x di {x}'
        case (x, y) if x == y:
            return 'diagonal'
        case _:
            return 'lainnya'

for t in [(0, 0), (5, 0), (2, 2), (1, 3)]:
    print(posisi(t))
```

Output:

```text
pusat
sumbu x di 5
diagonal
lainnya
```

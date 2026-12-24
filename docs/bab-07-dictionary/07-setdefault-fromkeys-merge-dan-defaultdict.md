# setdefault, fromkeys, Merge, dan defaultdict

## `setdefault()`

Mengambil value. Jika key belum ada, key tersebut dibuat dengan nilai default.

```python
kelompok = {}
for nama in ['Ani', 'Budi', 'Agus']:
    kelompok.setdefault(nama[0], []).append(nama)
print(kelompok)
```

Output:

```text
{'A': ['Ani', 'Agus'], 'B': ['Budi']}
```

```mermaid
flowchart TD
    a{"key sudah ada?"} -->|Ya| b["kembalikan value"]
    a -->|Tidak| c["simpan default"] --> b
```

## `defaultdict`

```python
from collections import defaultdict

hitung = defaultdict(int)
for huruf in 'banana':
    hitung[huruf] += 1
print(dict(hitung))
```

Output:

```text
{'b': 1, 'a': 3, 'n': 2}
```

## `fromkeys()` dan Menggabungkan Dictionary

```python
print(dict.fromkeys(['a', 'b'], 0))

bawaan = {'tema': 'terang', 'bahasa': 'id'}
pilihan = {'tema': 'gelap'}
print(bawaan | pilihan)  # Python 3.9+
```

Output:

```text
{'a': 0, 'b': 0}
{'tema': 'gelap', 'bahasa': 'id'}
```

Jika ada key yang sama, value dari dictionary sebelah kanan yang dipakai.

# sorted, min, max dengan key

Banyak built-in function menerima function lain sebagai argument. Ini penerapan langsung functional programming.

```python
produk = [
    {'nama': 'Buku', 'harga': 45000},
    {'nama': 'Pena', 'harga': 5000},
    {'nama': 'Tas', 'harga': 150000},
]
print(min(produk, key=lambda p: p['harga'])['nama'])
print(max(produk, key=lambda p: p['harga'])['nama'])
print([p['nama'] for p in sorted(produk, key=lambda p: p['harga'])])
```

Output:

```text
Pena
Tas
['Pena', 'Buku', 'Tas']
```

## `operator.itemgetter`

```python
from operator import itemgetter

print([p['nama'] for p in sorted(produk, key=itemgetter('harga'), reverse=True)])
```

Output:

```text
['Tas', 'Buku', 'Pena']
```

## `functools.partial`

`partial` membuat function baru dengan sebagian argument sudah terisi.

```python
from functools import partial

biner = partial(int, base=2)
print(biner('1010'))
```

Output:

```text
10
```

```mermaid
flowchart LR
    a["int(teks, base)"] -->|"partial base=2"| b["biner(teks)"]
```

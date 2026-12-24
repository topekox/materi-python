# frozenset dan namedtuple

## `frozenset`

`frozenset` adalah set yang tidak dapat diubah, sehingga bisa menjadi key dictionary atau anggota set lain.

```python
akses = frozenset({'baca', 'tulis'})
peran = {akses: 'editor'}
print(peran[frozenset({'tulis', 'baca'})])
print(hasattr(akses, 'add'))
```

Output:

```text
editor
False
```

## `namedtuple`

`namedtuple` membuat tuple yang elemennya dapat diakses dengan nama.

```python
from collections import namedtuple

Titik = namedtuple('Titik', ['x', 'y'])
p = Titik(3, 4)
print(p)
print(p.x, p[1])
```

Output:

```text
Titik(x=3, y=4)
3 4
```

## Memilih Struktur Data

```mermaid
flowchart TD
    a{"Perlu pasangan key-value?"} -->|Ya| d["dict"]
    a -->|Tidak| b{"Harus unik?"}
    b -->|Ya| c{"Perlu diubah?"}
    c -->|Ya| s["set"]
    c -->|Tidak| fs["frozenset"]
    b -->|Tidak| e{"Perlu diubah?"}
    e -->|Ya| l["list"]
    e -->|Tidak| t["tuple"]
```

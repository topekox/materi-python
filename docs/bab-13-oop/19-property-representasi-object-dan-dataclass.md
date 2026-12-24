# Property, Representasi Object, dan Dataclass

## `@property`

`@property` membuat method dapat diakses seperti attribute, sekaligus memberi tempat untuk validasi.

```python
class Rekening:
    def __init__(self, saldo):
        self.saldo = saldo

    @property
    def saldo(self):
        return self._saldo

    @saldo.setter
    def saldo(self, nilai):
        if nilai < 0:
            raise ValueError('Saldo tidak boleh negatif')
        self._saldo = nilai

r = Rekening(100)
print(r.saldo)
try:
    r.saldo = -5
except ValueError as e:
    print(e)
```

Output:

```text
100
Saldo tidak boleh negatif
```

```mermaid
flowchart LR
    a["r.saldo = x"] --> s{"setter: x valid?"}
    s -->|Ya| v["_saldo = x"]
    s -->|Tidak| e["ValueError"]
```

## `__repr__` dan `__eq__`

```python
class Titik:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):
        return f'Titik({self.x}, {self.y})'

    def __eq__(self, lain):
        if not isinstance(lain, Titik):
            return NotImplemented
        return (self.x, self.y) == (lain.x, lain.y)

print(Titik(1, 2))
print(Titik(1, 2) == Titik(1, 2))
```

Output:

```text
Titik(1, 2)
True
```

## `dataclass`

`@dataclass` membuatkan `__init__`, `__repr__`, dan `__eq__` secara otomatis.

```python
from dataclasses import dataclass, field

@dataclass
class Pemain:
    nama: str
    skor: int = 0
    item: list = field(default_factory=list)

print(Pemain('Ani', 10))
```

Output:

```text
Pemain(nama='Ani', skor=10, item=[])
```

Untuk nilai default berupa list atau dict, gunakan `default_factory`.

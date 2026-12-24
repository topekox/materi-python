# Menguji Kode dengan unittest

Pengujian otomatis memastikan function tetap benar setelah kode diubah. Module `unittest` sudah tersedia di Python.

```mermaid
flowchart LR
    a["tulis test"] --> b["jalankan"] --> c{"lulus?"}
    c -->|Tidak| d["perbaiki kode"] --> b
    c -->|Ya| e["lanjutkan"]
```

## Struktur File

```text
proyek/
├── kalkulator.py
└── test_kalkulator.py
```

`kalkulator.py`:

```python
def bagi(a, b):
    if b == 0:
        raise ValueError('Pembagi tidak boleh nol')
    return a / b
```

`test_kalkulator.py`:

```python
import unittest
from kalkulator import bagi

class TestBagi(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(bagi(10, 2), 5)

    def test_nol(self):
        with self.assertRaises(ValueError):
            bagi(1, 0)

if __name__ == '__main__':
    unittest.main()
```

## Menjalankan Test

```bash
python -m unittest -v
```

Nama file test diawali `test_` dan nama method diawali `test` agar ditemukan otomatis.

!!! tip
    `pytest` adalah package pihak ketiga yang populer dengan penulisan test yang lebih ringkas: `pip install pytest`.

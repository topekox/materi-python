# Custom Exception dan Logging

## Membuat Exception Sendiri

Turunkan dari `Exception` agar jenis kesalahan program mudah dikenali.

```mermaid
classDiagram
    Exception <|-- SaldoTidakCukup
    class SaldoTidakCukup {
        +kurang
    }
```

```python
class SaldoTidakCukup(Exception):
    def __init__(self, kurang):
        super().__init__(f'Saldo kurang {kurang}')
        self.kurang = kurang

def tarik(saldo, jumlah):
    if jumlah > saldo:
        raise SaldoTidakCukup(jumlah - saldo)
    return saldo - jumlah

try:
    tarik(100, 150)
except SaldoTidakCukup as e:
    print(e)
```

Output:

```text
Saldo kurang 50
```

## Exception Chaining

`raise ... from ...` menyimpan penyebab asli kesalahan.

```python
try:
    try:
        int('abc')
    except ValueError as e:
        raise RuntimeError('Konfigurasi rusak') from e
except RuntimeError as e:
    print(e, '| penyebab:', type(e.__cause__).__name__)
```

Output:

```text
Konfigurasi rusak | penyebab: ValueError
```

## Logging

Module `logging` lebih baik daripada `print()` untuk catatan program karena memiliki tingkat kepentingan.

```python
import logging, sys

logging.basicConfig(level=logging.INFO, format='%(levelname)s: %(message)s',
                    stream=sys.stdout, force=True)
logging.debug('tidak tampil')
logging.info('program mulai')
logging.error('terjadi kesalahan')
```

Output:

```text
INFO: program mulai
ERROR: terjadi kesalahan
```

Di dalam blok `except`, `logging.exception()` ikut mencatat traceback.

# Ketelitian Float dan Module math

## Mengapa `0.1 + 0.2` Bukan `0.3`?

Komputer menyimpan `float` dalam biner. Sebagian pecahan desimal tidak dapat ditulis tepat dalam biner, sehingga ada selisih yang sangat kecil.

```python
import math

print(0.1 + 0.2)
print(0.1 + 0.2 == 0.3)
print(math.isclose(0.1 + 0.2, 0.3))
```

Output:

```text
0.30000000000000004
False
True
```

Untuk membandingkan `float`, gunakan `math.isclose()`, bukan `==`.

## `Decimal` untuk Nilai Uang

```python
from decimal import Decimal

total = Decimal('0.1') + Decimal('0.2')
print(total)
print(total == Decimal('0.3'))
```

Output:

```text
0.3
True
```

Buat `Decimal` dari string. `Decimal(0.1)` akan ikut membawa selisih milik `float`.

## Fungsi Module `math`

```python
print(math.floor(3.7), math.ceil(3.2), math.trunc(-3.7))
print(math.sqrt(49))
print(math.pi)
```

Output:

```text
3 4 -3
7.0
3.141592653589793
```

```mermaid
flowchart TD
    a{"Butuh pembulatan?"} -->|ke bawah| f["math.floor"]
    a -->|ke atas| c["math.ceil"]
    a -->|buang desimal| t["math.trunc"]
    a -->|terdekat| r["round"]
```

!!! info
    `round()` membulatkan nilai tepat di tengah ke angka genap: `round(2.5)` menghasilkan `2`.

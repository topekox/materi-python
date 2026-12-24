# Rekursi

Rekursi adalah function yang memanggil dirinya sendiri. Setiap rekursi membutuhkan:

1. **Base case**, yaitu kondisi untuk berhenti.
2. **Recursive case**, yaitu pemanggilan diri dengan masalah yang lebih kecil.

```python
def faktorial(n):
    if n <= 1:
        return 1
    return n * faktorial(n - 1)

print(faktorial(5))
```

Output:

```text
120
```

```mermaid
sequenceDiagram
    participant A as faktorial(3)
    participant B as faktorial(2)
    participant C as faktorial(1)
    A->>B: panggil
    B->>C: panggil
    C-->>B: 1
    B-->>A: 2 x 1 = 2
    Note over A: 3 x 2 = 6
```

## Batas Kedalaman

Python membatasi kedalaman rekursi (bawaannya sekitar 1000). Tanpa base case akan muncul `RecursionError`. Untuk perulangan sederhana, `for` biasanya lebih hemat.

## Menelusuri Data Bersarang

```python
def jumlah(data):
    total = 0
    for item in data:
        total += jumlah(item) if isinstance(item, list) else item
    return total

print(jumlah([1, [2, 3], [4, [5]]]))
```

Output:

```text
15
```

# Perbandingan Berantai, any(), dan all()

## Perbandingan Berantai

Python memperbolehkan beberapa perbandingan ditulis berurutan.

```python
nilai = 75
print(0 <= nilai <= 100)
print(nilai >= 0 and nilai <= 100)  # artinya sama
```

Output:

```text
True
True
```

## `any()` dan `all()`

`any()` bernilai `True` jika **minimal satu** elemen truthy. `all()` bernilai `True` jika **semua** elemen truthy.

```python
password = 'rahasia123'
print(any(c.isdigit() for c in password))
print(all(c.isalnum() for c in password))
print(any([]), all([]))
```

Output:

```text
True
True
False True
```

```mermaid
flowchart TD
    a["Periksa elemen satu per satu"] --> b{"any: ada yang truthy?"}
    b -->|Ya| t["True, berhenti"]
    b -->|habis| f["False"]
```

!!! tip
    `all([])` bernilai `True` karena tidak ada elemen yang melanggar syarat.

## Boolean adalah Turunan Integer

```python
jawaban = [True, False, True, True]
print(sum(jawaban), 'jawaban benar')
```

Output:

```text
3 jawaban benar
```

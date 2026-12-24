# Generator Expression dan yield from

## Generator Expression

Bentuknya seperti list comprehension, tetapi memakai tanda kurung dan menghasilkan nilai satu per satu.

```python
kuadrat = (n * n for n in range(4))
print(next(kuadrat))
print(list(kuadrat))
print(list(kuadrat))  # sudah habis
print(sum(n * n for n in range(1_000)))
```

Output:

```text
0
[1, 4, 9]
[]
332833500
```

## `yield from`

`yield from` meneruskan seluruh nilai dari iterable lain.

```python
def ratakan(data):
    for item in data:
        if isinstance(item, list):
            yield from ratakan(item)
        else:
            yield item

print(list(ratakan([1, [2, [3, 4]], 5])))
```

Output:

```text
[1, 2, 3, 4, 5]
```

## Pipeline Generator

```mermaid
flowchart LR
    a["baris"] --> b["buang spasi"] --> c["buang yang kosong"] --> d["hasil"]
```

```python
baris = ['  apel ', '', ' jeruk']
bersih = (b.strip() for b in baris)
isi = (b for b in bersih if b)
print(list(isi))
```

Output:

```text
['apel', 'jeruk']
```

Data baru diproses ketika diminta, sehingga hemat memori.

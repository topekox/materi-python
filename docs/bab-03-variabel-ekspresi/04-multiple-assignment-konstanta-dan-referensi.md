# Multiple Assignment, Konstanta, dan Referensi

## Mengisi Banyak Variable Sekaligus

```python
x, y, z = 1, 2, 3
a = b = 0
x, y = y, x  # menukar nilai tanpa variable bantuan
print(x, y, z, a, b)
```

Output:

```text
2 1 3 0 0
```

## Konstanta

Python tidak memiliki konstanta yang benar-benar terkunci. Sesuai konvensi, nama dengan huruf besar berarti nilainya tidak boleh diubah.

```python
PI = 3.14159
BATAS_MAKSIMUM = 100
```

## Variable adalah Referensi

Variable tidak menyimpan salinan object, melainkan menunjuk ke object tersebut.

```python
angka = [1, 2]
lain = angka
lain.append(3)
print(angka)
print(angka is lain)
```

Output:

```text
[1, 2, 3]
True
```

```mermaid
flowchart LR
    angka(["angka"]) --> obj["[1, 2, 3]"]
    lain(["lain"]) --> obj
```

Cara membuat salinan dibahas pada bab List.

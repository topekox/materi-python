# Closure

Closure adalah function di dalam function yang tetap mengingat variable milik function luarnya, walaupun function luar sudah selesai dijalankan.

```mermaid
flowchart LR
    a["buat_pengali(3)"] -->|mengembalikan| b["function kali"]
    b -->|mengingat| c["faktor = 3"]
```

```python
def buat_pengali(faktor):
    def kali(angka):
        return angka * faktor
    return kali

dua = buat_pengali(2)
tiga = buat_pengali(3)
print(dua(10), tiga(10))
```

Output:

```text
20 30
```

## Menyimpan State

```python
def buat_counter():
    jumlah = 0
    def tambah():
        nonlocal jumlah
        jumlah += 1
        return jumlah
    return tambah

c = buat_counter()
c()
c()
print(c())
```

Output:

```text
3
```

## Jebakan Closure di dalam Loop

Variable dibaca saat function **dipanggil**, bukan saat dibuat.

```python
salah = [lambda: i for i in range(3)]
benar = [lambda i=i: i for i in range(3)]
print([f() for f in salah])
print([f() for f in benar])
```

Output:

```text
[2, 2, 2]
[0, 1, 2]
```

# Menyalin List dan Sorting dengan key

## Shallow Copy dan Deep Copy

`list.copy()` dan slicing `[:]` hanya menyalin lapisan terluar. List di dalamnya tetap dipakai bersama.

```python
import copy

asli = [[1, 2], [3, 4]]
dangkal = asli.copy()
dalam = copy.deepcopy(asli)
asli[0].append(99)
print(dangkal)
print(dalam)
```

Output:

```text
[[1, 2, 99], [3, 4]]
[[1, 2], [3, 4]]
```

```mermaid
flowchart LR
    asli(["asli"]) --> luar1["list luar"] --> isi["list dalam"]
    dangkal(["dangkal"]) --> luar2["list luar baru"] --> isi
    dalam(["dalam"]) --> luar3["list luar baru"] --> isi2["list dalam baru"]
```

## Sorting dengan `key` dan `reverse`

Parameter `key` menentukan dasar pengurutan.

```python
siswa = [('Budi', 80), ('Ani', 95), ('Cici', 70)]
print(sorted(siswa, key=lambda s: s[1], reverse=True))
print(sorted(['pisang', 'Apel', 'jeruk'], key=str.lower))
print(sorted(['aaa', 'b', 'cc'], key=len))
```

Output:

```text
[('Ani', 95), ('Budi', 80), ('Cici', 70)]
['Apel', 'jeruk', 'pisang']
['b', 'cc', 'aaa']
```

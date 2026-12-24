# Quantifier, findall, sub, dan split

## Quantifier

| Simbol | Arti |
| --- | --- |
| `*` | 0 kali atau lebih |
| `+` | 1 kali atau lebih |
| `?` | 0 atau 1 kali |
| `{3}` | tepat 3 kali |
| `{2,4}` | 2 sampai 4 kali |

## `findall`, `sub`, dan `split`

```python
import re

teks = 'Pesanan A12 dan B345, total 2 item'
print(re.findall(r'[A-Z]\d+', teks))
print(re.sub(r'\d', '#', teks))
print(re.split(r'[,;]\s*', 'a, b;c'))
```

Output:

```text
['A12', 'B345']
Pesanan A## dan B###, total # item
['a', 'b', 'c']
```

```mermaid
flowchart TD
    a{"Tujuan?"} -->|ambil semua kecocokan| f["findall"]
    a -->|ganti teks| s["sub"]
    a -->|pecah teks| p["split"]
    a -->|validasi seluruh teks| m["fullmatch"]
```

## Greedy dan Non-greedy

Quantifier bersifat *greedy* (mengambil sebanyak mungkin). Tambahkan `?` agar mengambil sesedikit mungkin.

```python
html = '<b>satu</b><b>dua</b>'
print(re.findall(r'<b>.*</b>', html))
print(re.findall(r'<b>.*?</b>', html))
```

Output:

```text
['<b>satu</b><b>dua</b>']
['<b>satu</b>', '<b>dua</b>']
```

## Named Group

```python
m = re.fullmatch(r'(?P<tahun>\d{4})-(?P<bulan>\d{2})', '2026-12')
print(m.group('tahun'), m.group('bulan'))
```

Output:

```text
2026 12
```

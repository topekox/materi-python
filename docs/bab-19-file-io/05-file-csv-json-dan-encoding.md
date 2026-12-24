# File CSV, JSON, dan Encoding

## Selalu Tentukan Encoding

Tulis `encoding='utf-8'` agar hasilnya sama di semua sistem operasi.

```python
with open('catatan.txt', 'w', encoding='utf-8') as f:
    f.write('Halo, café\n')

with open('catatan.txt', encoding='utf-8') as f:
    print(f.read().strip())
```

Output:

```text
Halo, café
```

## CSV

```python
import csv

with open('nilai.csv', 'w', newline='', encoding='utf-8') as f:
    w = csv.DictWriter(f, fieldnames=['nama', 'nilai'])
    w.writeheader()
    w.writerow({'nama': 'Ani', 'nilai': 90})

with open('nilai.csv', newline='', encoding='utf-8') as f:
    for baris in csv.DictReader(f):
        print(baris)
```

Output:

```text
{'nama': 'Ani', 'nilai': '90'}
```

Semua nilai yang dibaca dari CSV bertipe string.

## JSON

```mermaid
flowchart LR
    p["object Python"] -->|"json.dump"| j["file JSON"]
    j -->|"json.load"| p
```

```python
import json

data = {'nama': 'Ani', 'aktif': True, 'hobi': ['baca']}
with open('data.json', 'w', encoding='utf-8') as f:
    json.dump(data, f, indent=2)

with open('data.json', encoding='utf-8') as f:
    print(json.load(f) == data)

print(json.dumps(data))
```

Output:

```text
True
{"nama": "Ani", "aktif": true, "hobi": ["baca"]}
```

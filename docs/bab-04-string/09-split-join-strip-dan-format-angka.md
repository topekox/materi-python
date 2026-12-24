# Split, Join, Strip, dan Format Angka

## Memecah dan Menggabungkan Teks

```python
kalimat = 'belajar python itu menyenangkan'
kata = kalimat.split()
print(kata)
print('-'.join(kata))
print('a,b,c'.split(','))
```

Output:

```text
['belajar', 'python', 'itu', 'menyenangkan']
belajar-python-itu-menyenangkan
['a', 'b', 'c']
```

```mermaid
flowchart LR
    s["'a,b,c'"] -->|"split(',')"| l["['a', 'b', 'c']"]
    l -->|"','.join()"| s
```

## Membersihkan Spasi

```python
teks = '   halo dunia   '
print(repr(teks.strip()))
print(repr(teks.lstrip()))
print(repr(teks.rstrip()))
```

Output:

```text
'halo dunia'
'halo dunia   '
'   halo dunia'
```

## Format Angka pada f-string

Tulis spesifikasi format setelah tanda `:`.

```python
harga = 1234567.891
print(f'{harga:.2f}')
print(f'{harga:,.0f}')
print(f'{0.256:.1%}')
print(f'{7:03d}')
print(f'[{"kiri":<8}][{"kanan":>8}][{"tengah":^8}]')
```

Output:

```text
1234567.89
1,234,568
25.6%
007
[kiri    ][   kanan][ tengah ]
```

## Latihan

Ubah `'  budi santoso  '` menjadi `'Budi Santoso'`.

??? example "Contoh solusi"
    ```python
    print('  budi santoso  '.strip().title())
    ```

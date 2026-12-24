# functools.wraps dan Decorator Berargumen

## Mempertahankan Identitas Function

Tanpa `@wraps`, function yang didekorasi kehilangan nama dan docstring aslinya.

```python
from functools import wraps

def catat(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print('memanggil', func.__name__)
        return func(*args, **kwargs)
    return wrapper

@catat
def sapa(nama):
    """Menyapa seseorang."""
    return f'Halo {nama}'

print(sapa('Ani'))
print(sapa.__name__, '-', sapa.__doc__)
```

Output:

```text
memanggil sapa
Halo Ani
sapa - Menyapa seseorang.
```

## Decorator yang Menerima Argumen

Diperlukan satu lapisan function tambahan.

```mermaid
flowchart TD
    a["ulangi(3)"] -->|menghasilkan| b["decorator"]
    b -->|membungkus function| c["wrapper"]
    c -->|menjalankan 3 kali| d["function asli"]
```

```python
def ulangi(kali):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(kali):
                hasil = func(*args, **kwargs)
            return hasil
        return wrapper
    return decorator

@ulangi(3)
def halo():
    print('halo')

halo()
```

Output:

```text
halo
halo
halo
```

## Menumpuk Decorator

Decorator yang paling dekat dengan function diterapkan lebih dahulu.

```python
@catat
@ulangi(2)
def hai():
    print('hai')

hai()
```

Output:

```text
memanggil hai
hai
hai
```

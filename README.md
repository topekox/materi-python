# Materi Python

Materi belajar pemrograman Python berbahasa Indonesia, mulai dari dasar sampai pengantar Machine Learning. Situs dibangun dengan [MkDocs](https://www.mkdocs.org/) dan [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

**Baca online:** https://topekox.github.io/materi-python/

## Daftar Materi

| Bab | Kelompok materi |
| --- | --- |
| Python Dasar | Pengenalan, tipe data dan angka, variabel dan ekspresi, string, boolean, list, dictionary, tuple dan set |
| Python Dasar Lanjutan | Logika dan percabangan, perulangan, function, scope |
| Object-Oriented Programming | |
| Functional Programming | |
| Decorators | |
| Error Handling | |
| Generators | |
| Modules dan Package | |
| File I/O | |
| Regular Expressions | |
| Machine Learning | |

Alur dan konsep di dalam materi digambarkan dengan diagram Mermaid.

## Menjalankan Secara Lokal

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
mkdocs serve
```

macOS atau Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Buka alamat yang ditampilkan `mkdocs serve`.

## Menulis Materi

1. Buat file `.md` di folder bab yang sesuai di bawah `docs/`, diawali satu judul `# Judul`.
2. Daftarkan file tersebut pada `nav:` di `mkdocs.yml`.
3. Periksa dengan `mkdocs build --strict`. Perintah ini gagal jika ada tautan yang rusak.

Diagram ditulis dalam blok kode `mermaid`:

````markdown
```mermaid
flowchart LR
    A[Input] --> B[Proses] --> C[Output]
```
````

## Struktur Project

```text
mkdocs.yml          identitas situs, tema, navigasi, ekstensi
requirements.txt    dependency
docs/
  index.md          halaman utama
  python-dasar*/    halaman induk Python Dasar dan Dasar Lanjutan
  bab-*/            materi per bab
  assets/           gambar dan Mermaid
examples/           contoh kode, tidak ikut dipublikasikan
```

## Deploy ke GitHub Pages

```powershell
mkdocs gh-deploy --strict
```

Perintah ini membangun situs dan mengirimnya ke branch `gh-pages`. Di GitHub, pastikan **Settings → Pages** memakai branch `gh-pages` folder `/ (root)`.

## Catatan

- Rumus MathJax dimuat dari `cdn.jsdelivr.net`, sehingga membutuhkan koneksi internet.
- Mermaid disertakan di dalam project.

## Lisensi

[MIT License](LICENSE). Library Mermaid di `docs/assets/vendor/mermaid/` memiliki lisensi MIT tersendiri.

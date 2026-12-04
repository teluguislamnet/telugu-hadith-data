# telugu-hadith-data

Data for the హదీసు గ్రంథాలు app: the hadith books of https://teluguislam.net, one `book.json` per book.

- `books.json` – the list of books (shelf order) with version, size and sha256 of each book
- `<id>/book.json`, `<id>/book-version.json` – a book and its version stamp

Generated from the private source repo (`tools/app/export.py`, `tools/app/catalog.py`); do not edit here.
Format: see FORMAT.md. Served at https://teluguislamnet.github.io/telugu-hadith-data/

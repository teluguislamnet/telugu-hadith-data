# book.json – data format for the హదీసు గ్రంథాలు app (format 1)

One file per book: `app/data/<id>/book.json`, plus `book-version.json` (`id, format, version, generatedAt, size, sha256`), as in the
dua app's data repo. Made by `python3 tools/app/export.py --book <id> --version N` (bump N on every change); checked by
`python3 tools/app/validate.py <id>` (run by the exporter too). Each book has an adapter `tools/app/book_<id>.py` that reuses the
book's own page code or parses its built page markup, so **the app shows exactly the website text**. Text files of the print are
never edited.

| id | book | kind | items |
|---|---|---|---|
| 40h | 40 హదీసుల సమాహారం | hadith | 42 hadith + word analysis, lessons, narrators; intro 5 + closing 1 |
| hs | హదీసు సుగంధాలు | hadith | 0–150 (0 = opening) |
| vp | విశ్వాస పాఠాలు | hadith | 91 (+ ఈ హదీసులో notes, video per hadith) |
| ss | శత సంప్రదాయాలు | hadith | 0–100 sunan (0 = opening hadith) |
| pf | పుణ్య ఫలాలు | hadith | 85 |
| rs | హదీసు కిరణాలు (రియాదుస్ సాలిహీన్) | hadith | 1898 in 372 chapters in 19 sections, with English |
| kh | కలామే హిక్మత్ | lessons | 23 chapters |
| dcp | దిన చర్యల పాఠాలు | lessons | 94 lessons |
| zm | జాదుల్ మఆద్ – 30 అంశాలు | lessons | 21 parts, videos |

## Text
Plain strings. `**…**` = bold, `\n` = line break, `[n]` = footnote marker (the item's footnote n). Honorifics as on the site
(ﷺ, (రదియల్లాహు అన్హు) …). Arabic inside Telugu text is plain text; the app finds the Arabic runs itself.

## Book
| key | |
|---|---|
| `format`, `id`, `version`, `generatedAt` | stamped by the exporter |
| `kind` | absent = hadith book; `lessons` = chapters are texts (`blocks`), `hadith` is empty |
| `title`, `subtitle`, `titleArabic?`, `titleEnglish?` | |
| `credits` | `[{role?, name}]` in the site's order |
| `site`, `pdfUrl?`, `tocPdfUrl?`, `cover?`, `playlist?`, `videos?: [{n, title, url}]`, `videosNote?` | |
| `arabicSource?` | where the book's Arabic comes from (shown once) |
| `hadithLabel?`, `chapterLabel?`, `sectionLabel?` | the words before the numbers (హదీసు, సున్నత్ / అధ్యాయం, పాఠం, భాగం / ప్రకరణం) |
| `languages` | `ar`, `te`, and `en` where the book has an English translation |
| `intro`, `closing` | sections before / after the text: `{id, title?, url, pdfUrl?, blocks}` |
| `sections?` | a level above the chapters (rs: 19 ప్రకరణాలు): `{id, title, volume?, chapters: [id…]}` |
| `opening?` | hadith numbers printed before the first chapter (hs 0, ss 0) |
| `chapters` | `{id, title, titleArabic?, titleEnglish?, url, pdfUrl?, hadith: [n…], blocks?, english?: [para…], footnotes?, links?, audio?, video?}` – `blocks` = text before the hadith (verses, basmala) or, in a lessons book, the whole text. opening + chapters cover every hadith exactly once, in order |
| `hadith` | the list below, numbered without gaps |

## Hadith
`{n, label?, title?, topic?, titleArabic?, url, pdfUrl?, arabic: [para…], arabicSource?, translation: [para…], references: [line…],
footnotes?: [{n, text}], english?: {text: [para…]}, after?: [block…], parts?: [{kind, title?, blocks}], links?: [{title, url}],
video?: {title, url}}`

- `label` = the printed number where it differs from `n` (hs 56 is printed 57). `topic` (pf) = the heading of the item before, for an
  item printed without its own heading.
- `url` is the page address with the item's anchor (deep links, sharing).
- `parts` = the commentary under the hadith: `kind` one of `words` (word analysis), `lessons` (benefits), `narrators`, `notes`.
- A hadith may legitimately have no Arabic or no English (cross-references, gaps in the source): listed per book in validate.py.

## Blocks
| type | fields |
|---|---|
| `p` | `text` |
| `ar` | `text` – a centred Arabic line (verse, quotation) |
| `quote` | `text`, `ref?` |
| `heading` | `text`, `level?` (2 = part heading, 3 = sub-heading) |
| `center`, `right` | `text` – centred / right-aligned line |
| `word` | `arabic`, `reading`, `text: [para…]` – a word of the word analysis |
| `item` | `n`, `blocks` – a numbered item |
| `list` | `items: [text…]`, `ordered?`, `start?` |
| `signature` | `lines: [text…]`, `place?` |
| `image` | `url`, `alt` |
| `english` | `text: [para…]` – English of a verse/hadith quoted in the commentary (rs) |

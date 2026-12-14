# DeweSoft

Skupinski projekt pri predmetu ITK (FERI, Univerza v Mariboru): spletna stran za podjetje Dewesoft.

**Objavljena stran:** https://leonferi.github.io/DeweSoft/

## Vsebina repozitorija

| Datoteka / mapa | Namen |
|---|---|
| `stran/index.html` | začetna stran |
| `stran/izdelki.html` | družine naprav in program DewesoftX |
| `stran/o-podjetju.html` | zgodba podjetja, vrednote, kariera |
| `stran/kontakt.html` | kontaktni podatki, obrazec, pogosta vprašanja |
| `stran/css/style.css` | skupno oblikovanje vseh strani |
| `.github/workflows/pages.yml` | samodejna objava na GitHub Pages ob spremembi HTML na veji `main` |
| `dokumentacija/` | dokumentacija v LaTeXu (`dokumentacija.tex`, `dokumentacija.pdf`, `slike/`) |
| `main.tex`, `main_1.pdf` | pregled obstoječih rešitev |
| `wireframe*.png` | žični modeli |

## Zagon na svojem računalniku

```bash
git clone https://github.com/LeonFeri/DeweSoft.git
cd DeweSoft/stran
```

Odpri `index.html` v brskalniku (dvoklik) ali zaženi lokalni strežnik:

```bash
python3 -m http.server 8000
```

in odpri http://localhost:8000.

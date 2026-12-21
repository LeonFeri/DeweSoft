# DeweSoft

Skupinski projekt pri predmetu ITK (FERI, Univerza v Mariboru): predstavitvena spletna stran za slovensko podjetje **Dewesoft**, ki razvija merilne sisteme za zajem podatkov (DAQ) in programsko opremo DewesoftX. Stran ima štiri podstrani (Domov, Izdelki, O podjetju, Kontakt) s skupnim CSS, samodejno pa se objavlja na GitHub Pages.

> Študijski projekt, ni uradna spletna stran podjetja Dewesoft.

**Objavljena stran:** https://leonferi.github.io/DeweSoft/

## Člani skupine

| Ime in priimek | GitHub | Vloga |
|---|---|---|
| Leon Bedenik | [@LeonFeri](https://github.com/LeonFeri) | **vodja skupine**, lastnik repozitorija |
| Nejc Toplak | [@ntoplak](https://github.com/ntoplak) | član |

## Namestitev in zagon

Potrebuješ samo **Git** in **spletni brskalnik**. Za lokalni strežnik (neobvezno) še **Python 3**. Namestitev knjižnic ali prevajanje ni potrebno.

1. Kloniraj repozitorij in se premakni v mapo s stranjo:

   ```bash
   git clone https://github.com/LeonFeri/DeweSoft.git
   cd DeweSoft/stran
   ```

2. Zaženi stran na enega od dveh načinov:
   - **brez strežnika:** dvoklikni `index.html`, da se odpre v brskalniku, ali
   - **z lokalnim strežnikom** (priporočeno, ker tako deluje tudi na GitHub Pages):

     ```bash
     python3 -m http.server 8000
     ```

     in v brskalniku odpri http://localhost:8000. Strežnik ustaviš s `Ctrl + C`.

3. Če ne želiš ničesar nameščati, lahko vse preizkusiš kar na objavljeni strani: https://leonferi.github.io/DeweSoft/

### Objava

Ob vsakem pushu na vejo `main`, ki spremeni datoteke HTML ali mapo `stran/`, se zažene GitHub Action (`.github/workflows/pages.yml`) in stran objavi na GitHub Pages. Ročni zagon je mogoč v zavihku **Actions → Objava spletne strani na GitHub Pages → Run workflow**.

### Dokumentacija v LaTeXu (neobvezno)

`dokumentacija/dokumentacija.tex` in `main.tex` prevedeš s `pdflatex` (npr. TeX Live, MiKTeX ali Overleaf). Prevedena PDF-ja sta že v repozitoriju.

## Glavne funkcionalnosti

| Stran | Funkcionalnosti |
|---|---|
| **Domov** (`index.html`) | predstavitev podjetja, gumba do izdelkov in povpraševanja, kartice s ponudbo, podjetje v številkah, področja uporabe |
| **Izdelki** (`izdelki.html`) | opis družin naprav SIRIUS, KRYPTON, IOLITE, OBSIDIAN, program DewesoftX, primerjalna tabela »Katera naprava je prava zame?«, gumb *Zahtevaj ponudbo* |
| **O podjetju** (`o-podjetju.html`) | zgodba podjetja, časovnica mejnikov, vrednote, kariera |
| **Kontakt** (`kontakt.html`) | obrazec za povpraševanje s preverjanjem obveznih polj, kontaktni podatki, pogosta vprašanja (razpiralni seznam) |
| vse strani | skupna navigacija z označeno aktivno stranjo, skupna noga, prilagoditev za mobilne zaslone (`stran/css/style.css`) |

## Znane pomanjkljivosti

- **Obrazec na strani Kontakt ne pošlje podatkov.** Stran je statična (brez strežniškega dela), obrazec ima `action="#"`. Preverjanje obveznih polj deluje (HTML5 v brskalniku), po oddaji pa se podatki nikamor ne shranijo in ne pošljejo.
- Opozorila pri obrazcu prikazuje brskalnik, zato so v jeziku brskalnika (lahko v angleščini) in niso oblikovana v slogu strani.
- Obvezna polja v obrazcu niso vidno označena (npr. z `*`), uporabnik to izve šele ob oddaji.
- Na mobilnih zaslonih navigacija nima menija »hamburger«; povezave se prelomijo v več vrstic pod logotipom.
- Primerjalna tabela na strani Izdelki je na dnu strani in nima neposredne povezave z začetne strani.
- Vsebina (številke, opisi naprav) je vnesena ročno in se ne posodablja samodejno, zato lahko sčasoma zastari.
- Na strani ni iskalnika in ni angleške različice.
- Sprememba samo datotek `.md` ali LaTeX ne sproži ponovne objave strani (Action se zažene le ob spremembi HTML ali mape `stran/`).

## Testiranje

- [Testni scenariji](testni-scenariji/) – ročni testni scenariji (en na člana):
  - [TC-01 Kontaktni obrazec – preverjanje obveznega polja](testni-scenariji/scenarij-1-povprasevanje.md) (Nejc Toplak)
  - [TC-02 Izbira naprave in zahteva za ponudbo](testni-scenariji/scenarij-2-izbira-naprave.md) (Leon Bedenik)
- [KLM ocene uporabnosti](klm/) – ocena časa izvedbe posameznega scenarija z metodo KLM:
  - [KLM za TC-01](klm/klm-1-povprasevanje.md) (≈ 28,3 s)
  - [KLM za TC-02](klm/klm-2-izbira-naprave.md) (≈ 12,5 s)

## Vsebina repozitorija

| Datoteka / mapa | Namen |
|---|---|
| `stran/` | spletna stran (`index.html`, `izdelki.html`, `o-podjetju.html`, `kontakt.html`, `css/style.css`) |
| `testni-scenariji/` | testni scenariji v obliki `.md` |
| `klm/` | ocene uporabnosti z metodo KLM |
| `.github/workflows/pages.yml` | samodejna objava na GitHub Pages |
| `.github/CODEOWNERS` | lastnik kode (vodja skupine), čigar odobritev je potrebna za združitev v `main` |
| `dokumentacija/` | dokumentacija spletne strani v LaTeXu (`dokumentacija.tex`, `dokumentacija.pdf`, `slike/`) |
| `main.tex`, `main_1.pdf` | pregled obstoječih rešitev |
| `wireframe*.png` | žični modeli (domov, izdelki, podpora) |

## Prispevanje

Veja `main` je zaščitena: spremembe se vanjo združijo samo prek pull requesta, ki ga odobri vodja skupine (@LeonFeri). Delo poteka na lastnih vejah (npr. `clan-ntoplak`).

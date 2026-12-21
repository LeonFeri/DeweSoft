# Testni scenarij 2: Izbira naprave za meritve na prostem in zahteva za ponudbo

| Polje | Vrednost |
|---|---|
| **ID testa** | TC-02 |
| **Avtor** | Leon Bedenik (@LeonFeri) |
| **Funkcionalnost** | stran *Izdelki* – primerjalna tabela naprav in povezava do ponudbe |
| **Tip testa** | ročni, funkcionalni (navigacija in vsebina) |
| **Datum priprave** | 21. 12. 2026 |

## Namen

Preverimo, da uporabnik z začetne strani pride do strani *Izdelki*, v tabeli **Katera naprava je prava zame?** najde napravo za zahtevne pogoje na prostem (KRYPTON) in z gumbom **Zahtevaj ponudbo** pride na stran *Kontakt*.

## Predpogoji

1. Računalnik z internetno povezavo in sodobnim brskalnikom (Chrome, Edge, Firefox ali Safari, zadnja različica).
2. Stran je dosegljiva na https://leonferi.github.io/DeweSoft/ **ali** zagnana lokalno po navodilih iz `README.md` (http://localhost:8000).
3. V brskalniku je odprta začetna stran **Domov** (naslov zavihka: *Domov | Dewesoft*), stran je pomaknjena čisto na vrh.
4. Testni podatki niso potrebni.

## Koraki

1. Na začetni strani v velikem modrem delu na vrhu kliknite gumb **Oglej si izdelke**.
2. Počakajte, da se naloži stran z naslovom **Merilni sistemi in programska oprema**.
3. Pomaknite se navzdol (kolešček miške ali tipka *Page Down*) do razdelka **Katera naprava je prava zame?**.
4. V tabeli poiščite vrstico, v kateri stolpec **Okolje** vsebuje besedilo `zahtevni pogoji, zunaj`.
5. Preberite vrednost v stolpcu **Družina** v tej vrstici.
6. Pod tabelo kliknite gumb **Zahtevaj ponudbo**.
7. Opazujte naslov odprte strani.

## Pričakovani rezultat

- Po 1. koraku se odpre stran *Izdelki* (naslov zavihka: *Izdelki | Dewesoft*), v navigaciji je poudarjena povezava **Izdelki**.
- Tabela ima 4 vrstice (SIRIUS, KRYPTON, IOLITE, OBSIDIAN) in stolpce *Družina*, *Okolje*, *Tipična uporaba*.
- V vrstici z okoljem `zahtevni pogoji, zunaj` je družina **KRYPTON**, tipična uporaba pa *vozila, gradbeni stroji, meritve v dežju in mrazu*.
- Po kliku **Zahtevaj ponudbo** se odpre stran *Kontakt* (naslov zavihka: *Kontakt | Dewesoft*) z naslovom **Stopite v stik z nami** in obrazcem za povpraševanje.

## Dejanski rezultat

*(izpolni izvajalec testa)*

| Izvajalec | Datum | Brskalnik | Rezultat (uspešno / neuspešno) | Opombe |
|---|---|---|---|---|
| | | | | |

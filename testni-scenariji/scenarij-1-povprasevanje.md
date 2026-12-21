# Testni scenarij 1: Kontaktni obrazec – preverjanje obveznega polja

| Polje | Vrednost |
|---|---|
| **ID testa** | TC-01 |
| **Avtor** | Nejc Toplak (@ntoplak) |
| **Funkcionalnost** | obrazec za povpraševanje na strani *Kontakt* |
| **Tip testa** | ročni, funkcionalni |
| **Datum priprave** | 21. 12. 2026 |

## Namen

Preverimo, da obrazec za povpraševanje ne dovoli oddaje, dokler obvezno polje **E-pošta** ni izpolnjeno, in da pri tem ostanejo že vneseni podatki v obrazcu.

## Predpogoji

1. Računalnik z internetno povezavo in sodobnim brskalnikom (Chrome, Edge, Firefox ali Safari, zadnja različica).
2. Stran je dosegljiva na https://leonferi.github.io/DeweSoft/ **ali** zagnana lokalno po navodilih iz `README.md` (http://localhost:8000).
3. V brskalniku je odprta začetna stran **Domov** (naslov zavihka: *Domov | Dewesoft*).
4. Testni podatki:

| Polje | Vrednost |
|---|---|
| Ime in priimek | `Testni Uporabnik` |
| E-pošta | *(pustimo prazno)* |
| Podjetje | `FERI` |
| Tema | `Tehnična podpora` |
| Sporočilo | `Testno sporočilo` |

## Koraki

1. V zgornji navigacijski vrstici kliknite povezavo **Kontakt**.
2. Počakajte, da se naloži stran z naslovom **Stopite v stik z nami**.
3. Kliknite v polje **Ime in priimek** in vpišite `Testni Uporabnik`.
4. Polje **E-pošta** pustite prazno.
5. Dvakrat pritisnite tipko **Tab**, da pridete v polje **Podjetje**, in vpišite `FERI`.
6. Pritisnite **Tab** (polje **Tema**) in enkrat puščico navzdol, da izberete `Tehnična podpora`.
7. Pritisnite **Tab** in v polje **Sporočilo** vpišite `Testno sporočilo`.
8. Kliknite gumb **Pošlji** pod obrazcem.
9. Opazujte stran in polje **E-pošta**.

## Pričakovani rezultat

- Obrazec se **ne odda**: stran se ne osveži in ostanete na strani *Kontakt*.
- Brskalnik označi polje **E-pošta** in pod njim prikaže opozorilo, da je polje obvezno (npr. *»Izpolnite to polje.«* oziroma *»Please fill in this field.«*, odvisno od jezika brskalnika).
- Kazalec je v polju **E-pošta**.
- Vrednosti v poljih *Ime in priimek*, *Podjetje*, *Tema* in *Sporočilo* so ostale enake, kot ste jih vpisali.

## Dejanski rezultat

*(izpolni izvajalec testa)*

| Izvajalec | Datum | Brskalnik | Rezultat (uspešno / neuspešno) | Opombe |
|---|---|---|---|---|
| | | | | |

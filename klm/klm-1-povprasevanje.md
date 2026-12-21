# KLM ocena: TC-01 Kontaktni obrazec – preverjanje obveznega polja

**Avtor:** Nejc Toplak (@ntoplak)
**Testni scenarij:** [scenarij-1-povprasevanje.md](../testni-scenariji/scenarij-1-povprasevanje.md)

## Predpostavke

- Začetno stanje: odprta stran *Domov*, roka je na miški.
- Uporabnik je izkušen (tipka brez napak, ~40 besed/min → K = 0,28 s).
- Veliko začetnico vpiše s tipko Shift (Shift šteje kot 1 K). Besedo `FERI` vpiše z enim držanjem Shift (1 K + 4 K).
- Med polji obrazca se premika s tipko **Tab** (roka ostane na tipkovnici), spustni seznam *Tema* spremeni s puščico navzdol.
- Klik = B + B = 0,2 s.
- **R (odziv sistema)** je izmerjen 21. 12. 2026 na https://leonferi.github.io/DeweSoft/ z Navigation Timing API v brskalniku (`loadEventEnd`): nalaganje strani *Kontakt* **0,17 s**. Preverjanje obveznega polja izvede brskalnik takoj (R ≈ 0 s).

## Tabela

| # | Korak | Operatorji | Čas [s] |
|---|---|---|---|
| 1 | Klik na **Kontakt** v navigaciji in nalaganje strani | M + P + BB + R(0,17) | 1,35 + 1,10 + 0,20 + 0,17 = **2,82** |
| 2 | Klik v polje **Ime in priimek** | M + P + BB | 1,35 + 1,10 + 0,20 = **2,65** |
| 3 | Premik roke na tipkovnico in vnos `Testni Uporabnik` (16 znakov + 2× Shift) | H + M + 18K | 0,40 + 1,35 + 5,04 = **6,79** |
| 4 | Preskok praznega polja E-pošta (2× Tab) in vnos `FERI` (Shift + 4 znaki) | 2K + M + 5K | 0,56 + 1,35 + 1,40 = **3,31** |
| 5 | Tab na **Tema** in izbira `Tehnična podpora` (puščica dol) | K + M + K | 0,28 + 1,35 + 0,28 = **1,91** |
| 6 | Tab na **Sporočilo** in vnos `Testno sporočilo` (16 znakov + 1× Shift) | K + M + 17K | 0,28 + 1,35 + 4,76 = **6,39** |
| 7 | Premik roke na miško in klik na **Pošlji** | H + M + P + BB + R(0) | 0,40 + 1,35 + 1,10 + 0,20 = **3,05** |
| 8 | Branje opozorila pri polju E-pošta | M | **1,35** |

Število operatorjev: K = 45, P = 3, B = 6, H = 2, M = 8, R = 2 (od tega eden ≈ 0 s).

## Skupni predvideni čas

**≈ 28,3 s**

## Komentar

Največ časa vzame **vnos besedila** (koraka 3 in 6 skupaj 13,2 s, kar je skoraj polovica celotnega časa), sledijo miselne priprave M (8 × 1,35 s = 10,8 s), ker mora uporabnik pred vsakim poljem pogledati, kaj se vpisuje.

**Predlog izboljšave:** poljem dodamo atribute `autocomplete` (`autocomplete="name"`, `"email"`, `"organization"`), da brskalnik ime, e-pošto in podjetje izpolni samodejno. S tem odpade večina operatorjev K v korakih 3 in 4 (prihranek ≈ 6 s). Hkrati obvezna polja v oznakah označimo z zvezdico (`E-pošta *`), da uporabnik že pred klikom na *Pošlji* ve, katera polja mora izpolniti, in mu obrazca ni treba oddajati dvakrat.

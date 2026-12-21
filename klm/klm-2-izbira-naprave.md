# KLM ocena: TC-02 Izbira naprave za meritve na prostem in zahteva za ponudbo

**Avtor:** Leon Bedenik (@LeonFeri)
**Testni scenarij:** [scenarij-2-izbira-naprave.md](../testni-scenariji/scenarij-2-izbira-naprave.md)

## Predpostavke

- Začetno stanje: odprta stran *Domov*, pomaknjena na vrh, roka je na miški.
- Uporabnik je izkušen (K = 0,28 s).
- Do tabele se pomakne s tipkovnico: 2× *Page Down* (tabela se na zaslonu višine 768 px začne približno 1600 px od vrha strani).
- Klik = B + B = 0,2 s.
- **R (odziv sistema)** je izmerjen 21. 12. 2026 na https://leonferi.github.io/DeweSoft/ z Navigation Timing API v brskalniku (`loadEventEnd`): stran *Izdelki* **0,23 s**, stran *Kontakt* **0,17 s**.

## Tabela

| # | Korak | Operatorji | Čas [s] |
|---|---|---|---|
| 1 | Klik na **Oglej si izdelke** in nalaganje strani Izdelki | M + P + BB + R(0,23) | 1,35 + 1,10 + 0,20 + 0,23 = **2,88** |
| 2 | Premik roke na tipkovnico in 2× Page Down do tabele | H + M + 2K | 0,40 + 1,35 + 0,56 = **2,31** |
| 3 | Iskanje vrstice »zahtevni pogoji, zunaj« in branje družine KRYPTON | M + M | 1,35 + 1,35 = **2,70** |
| 4 | Premik roke na miško, klik na **Zahtevaj ponudbo** in nalaganje strani Kontakt | H + M + P + BB + R(0,17) | 0,40 + 1,35 + 1,10 + 0,20 + 0,17 = **3,22** |
| 5 | Preverjanje, da je odprta stran Kontakt | M | **1,35** |

Število operatorjev: K = 2, P = 2, B = 4, H = 2, M = 6, R = 2.

## Skupni predvideni čas

**≈ 12,5 s**

## Komentar

Največ časa vzamejo **miselne priprave M** (6 × 1,35 s = 8,1 s, okoli dve tretjini celotnega časa): uporabnik mora najti gumb, se odločiti za pomikanje navzdol in v tabeli poiskati pravo vrstico. Tabela je na dnu strani, zato mora uporabnik vedeti, da obstaja, in se do nje pomakniti.

**Predlog izboljšave:** razdelku s tabelo dodamo sidro (`id="primerjava"`) in na začetno stran gumb **Primerjaj naprave**, ki vodi neposredno na `izdelki.html#primerjava`. S tem odpade korak 2 in del iskanja (prihranek ≈ 2–3 s). Dodatno bi gumb *Zahtevaj ponudbo* lahko odprl obrazec z že izbrano temo *Ponudba za napravo*.

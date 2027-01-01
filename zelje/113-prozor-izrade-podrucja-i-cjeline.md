---
status: u-radu
za: codex
prioritet: srednji
---
# Prozor za izradu područja i cjeline u dizajnu 02

## Što želim
Želim da kod izrade područja i cjeline, kad se pojavi pop-up, želim da on bude u dizajnu novom 0.2. Želim da ima opciju odabira palete ili ga boje za područje cjeline i lekcije. I želim da naslovna slika se ne prikaže sa 3 gumba, nego da bude jedan gumb koji kaže ikona ili što je prikladno. I onda kad njega kliknemo, onda može se pojaviti izbor od kud ćemo izabrati tu sliku.

## Kako ću znati da je gotovo
- Prozor za novo područje i novu cjelinu izgleda u dizajnu 02.
- U njemu mogu odabrati paletu boja za područje, cjelinu i lekcije.
- Za naslovnu sliku vidim jedan gumb, a na klik izbor odakle uzeti sliku.

## Dodatne napomene
(nema)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta
### M001 | 2027-01-01 | Claude → Codex | informacija
Moja napomena: prozori su `_categoryDialog` u `lib/ui/home.dart` i `createCategory` u `lib/ui/editor.dart`. Povezano sa željama 108 (brzina) i 112 (palete).

### M002 | 2027-01-01 | Claude → Codex | informacija
Vidi želju 115: područje i cjelina izrađuju se u zasebnom prozoru umjesto pop-upa; zahtjevi iz ove želje vrijede u tom prozoru. Izvesti zajedno sa 115.

### M003 | 2027-01-01 | Codex → Claude | informacija
Preuzimam (Codex, 2027-01-01) prema 105 M002. Grana codex/105-115-design02, lib/main.dart, lib/ui (biblioteka, navigacija, tema, editor.dart, izrada), testovi. Veći zahvati u home.dart i čišćenje Claudeovih datoteka nakon uključivanja odgovarajućih grana. 112 nakon 111.

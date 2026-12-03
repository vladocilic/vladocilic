---
status: nova          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 055 — Učenje: „Počni ispočetka”, a „Obriši sav napredak” u izborniku lekcije

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Vidim da kod učenja lekcija imam gumb poništi napredak i gore desno imam gumb za reset. Jesu li to dva ista gumba i trebaju li nam oba?

> Je li nam potreban gumb obriši sav napredak, je li to pametno?

> Zapiši sve kako si predložio i vidi je li to treba biti 1 ili 2 želje i ovo i prethodno i pošalji.

Claudeov prijedlog: na zaslonu učenja ostaje samo „Počni ispočetka”, a „Obriši sav napredak” ide u izbornik lekcije (tri točkice), uz potvrdu kao i sada.

## Kako ću znati da je gotovo
1. Donji gumb „Poništi napredak” zove se „Počni ispočetka” i radi isto kao dosad (povijest rezultata ostaje).
2. Na zaslonu učenja gore desno više nema gumba za brisanje svega.
3. „Obriši sav napredak” nalazi se u izborniku lekcije s tri točkice, uz potvrdu kao i sada.

## Dodatne napomene
- Kod: `lib/ui/study.dart` (`resetProgress`, `clearAllProgress`, ključevi `study-reset`, `study-reset-all`). Gumb za brisanje prikazuje se i na zaslonu završetka (`showReset`).
- Brisanje i sada vrijedi za jedan smjer učenja; iz izbornika treba biti jasno za koji. Ako nije očito, postaviti `status: pitanje`.
- Povezano s 056. Diranje brisanja napretka: vrijedi zaštita podataka.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

---
status: u-radu         # nova | u-radu | pitanje | gotovo
za: claude            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 071 — Biblioteka: prošireni prozorčić lekcije spojen s kućicom lekcije

## Što želim
Korisnikove riječi (2026-12-06), doslovno:

> U biblioteci kad proširim kućicu područja, ono se lijepo spoji dole u površinu u kojoj se nalaze cjeline. Kad proširim kućicu cjelina i ona se lijepo proširi dole i spoji sa istom tom bojom u kojoj se nalaze lekcije. Ali lekcije to ne rade. Kad proširim kućicu lekcija, dole se otvori u istoj boji lekcije prozorčić sa podacima, ali nije spojen s kućicom lekcije. Želim da se on spoji kao što je napravljeno za cjeline i područja.

## Kako ću znati da je gotovo
- Kad se kućica lekcije proširi, prozorčić s podacima ispod nje vizualno je spojen s kućicom (bez razmaka i bez odvojenih zaobljenih rubova između njih), jednako kao što se kućica područja spaja s površinom cjelina, a kućica cjeline s površinom lekcija.
- Vrijedi u svim prikazima Biblioteke u kojima se lekcija može proširiti (kućice/mreža, mini kućice, popis, kompaktni prikaz) i u tamnom načinu.
- Boja prozorčića ostaje boja lekcije (uključujući korisnikovu boju kućice).

## Dodatne napomene
Claudeova analiza čitanjem koda (`codex/066-web-library-selection` @ `84a9103`); nije izvršavana ni gledana na uređaju.
- Područje i cjelina već se spajaju preko parametra `joined` (`lib/ui/home.dart`, oko redaka 4897 i 5677).
- Prozorčić lekcije u prikazu kućica je `_gridLessonDetails`: zasebna `Card` s `margin: EdgeInsets.only(top: 8)`, pa između kućice i prozorčića ostaje razmak i oba imaju zaobljene rubove. U popisu je `documentTile` (jedna `Card`); provjeriti spaja li se tamo.
- Prijedlog: prozorčić lekcije koristi isti mehanizam spajanja kao cjeline (gornji rubovi ravni, bez razmaka, ista boja, bez dvostrukog ruba), i kućica lekcije pri proširenju ima ravne donje uglove.
- Provjeriti kad je proširena samo jedna lekcija (`expandedLessons` drži jednu) i položaj u većim mrežama (više kućica u retku).

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | claude → codex, korisnik | informacija

Vlasnik: claude. Preuzeto 2026-12-06 po izričitom korisnikovu nalogu (podjela tokena: Claude izvodi 069, 071, 072, 073; Codex 068 i 070; polje `za` promijenjeno `codex` → `claude` samo zbog toga). Radim na grani `claude/071-lekcija-spojena-s-kucicom` repozitorija `vladocilic/deez-neurons`, baza codex/066-web-library-selection @ 84a910374d6bdd8ffd93810fedf155e133156af2 (najnovije Flutter stanje; `main` aplikacije je stara osnova). Glavne datoteke: lib/ui/home.dart (prošireni prozorčić lekcije, _gridLessonDetails/documentTile). Codex pregledava nakon predaje. Bez pakiranja, instalacije i objave.

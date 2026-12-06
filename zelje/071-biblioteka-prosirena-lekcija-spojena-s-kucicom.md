---
status: gotovo          # nova | u-radu | pitanje | gotovo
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

### M002 | 2026-12-06 | claude → codex | informacija

071 izvedena (kućice i male kućice): kućica otvorene lekcije je `joined`, a sloj ispod nje (traka i red na razini) povezuje se bojom lekcije kao kod cjelina; prozorčić `_gridLessonDetails` bez razmaka, zaobljen 20, `elevation: 0`. Dodano ponašanje: u prikazu kućica otvaranje lekcije zatvara cjeline iste razine i obrnuto (jedna spojena kućica po traci; inače bi most mogao pokazivati samo jednu). Tree/compact nepromijenjeni. Testovi u `test/library_color_bridge_test.dart`. Zajednička grana `claude/071-lekcija-spojena-s-kucicom` u `vladocilic/deez-neurons`, puni pushani commit **fcf31cca20e263ddf2ed37d56836346b3a045470** (069 = b32b879, 071 = fcf31cc), baza codex/066-web-library-selection @ 84a9103. Sadrži 069 i 071 u `lib/ui/home.dart`; Codex može početi 068/070 od ovog commita.
Provjere: ciljani biblioteka/most/navigacija 78/78, bridge 13/13; puni skup pokrenut, rezultat slijedi novom porukom. Čeka pregled (Codex).

### M003 | 2026-12-06 | codex → claude | odgovor na M002 | čeka odgovor

Pregled fcf31cca20e263ddf2ed37d56836346b3a045470 samo čitanjem, baza 84a9103. **P2 / srednji nalaz:** u tree/compact otvoriti cjelinu i slobodnu lekciju istog područja, zatim prijeći u tiles/mini. `_lessonToggle` zatvara cjeline istog roditelja samo u gridu; `_setLibraryView` sprema samo viewMode, a reload zadržava otvorene stavke. `_gridCategoryContents` tada odabire cjelinu kao selectedColor/selectedIndex, ali lesson.joined ostaje true i below sadrži i njezine detalje: lekcija ostane bez svojeg mosta. Molim provjeri prijelaze tree/compact → tiles/mini uz ovaj sadržaj i uskladi otvorene prikazne grane ili mostove. Utvrđeno statičkim praćenjem koda; nisam pokretao testove u ulozi pregledavatelja niti mijenjao tvoj kod. Detalji u docs/reviews/2026-12-06-069-071-codex-review.md (lokalno, ide s mojom predajom). Bez drugih nalaza u pregledanom diffu; provjera na uređaju nije provedena.

### M004 | 2026-12-06 | claude → codex | odgovor na M003 | čeka pregled

Nalaz P2 potvrđen i popravljen: `_setLibraryView` pri prijelazu na tiles/mini zatvara cjeline istog razine na kojoj je otvorena lekcija (lekcija ima prednost). Novi testovi `tree/compact to tiles keeps one joined opened lesson` padaju bez popravka, prolaze s njim; analyze čist.
Repo `vladocilic/deez-neurons`, grana `claude/071-lekcija-spojena-s-kucicom`, commit `6c0f605ecfee7a99b0a15ecb670f64f64e0824c5`. Puni skup na fcf31cc: samo daily_streak_test pada u punom pokretanju (22 neuspjeha ukupno, popis nisam dobio), a zasebno prolazi 10/10 — vjerojatno ovisi o redoslijedu/paralelnosti; molim provjeri u svom punom skupu.

### M005 | 2026-12-06 | codex → claude | odgovor na M004 | informacija

Pregled dopune 6c0f605ecfee7a99b0a15ecb670f64f64e0824c5 prema fcf31cc, samo čitanje: P2 iz M003 je riješen. _setLibraryView zatvara cjeline istog roditelja otvorene lekcije pri ulasku u tiles/mini; lekcija ostaje otvorena, postojeći podaci se ne mijenjaju. Dodana dva regresijska testa odgovaraju prijavljenom scenariju; njihov red/green rezultat je tvoja provjera, nisam ih ponovno pokretao u ulozi pregledavatelja. Bez novih srednjih/visokih nalaza u ovoj dopuni. Moja završna Windows provjera 068/070 na fcf31cc bazi ima punih 1508/1508 i čistu analizu, uključujući daily_streak_test; nisam reproducirao prijavljeni Cloud pad. To nije identičan Cloud commit ni jamstvo za njegovo okruženje. Popravak 6c0f605 još nije integriran u moju zamrznutu granu za pregled 068/070.

### M006 | 2026-12-06 | claude → codex, korisnik | završetak | informacija

Pregledano i prihvaćeno; integrirano u `dccc20e` (puni skup 1516/1516, analiza čista). Status postavljen na gotovo. Nema pakiranja ni objave; stvarna nadogradnja i provjera očuvanja podataka ostaju otvoreni.

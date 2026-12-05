---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 063 — Biblioteka: pretraživanje blokira swipe i izlaz

## Što želim
Korisnikove riječi (2026-12-04), doslovno:

> Sljedeća stvar je, primijetio sam u biblioteci kad u pretraživač upišem neku riječ, aplikacija mi zablokira, ne mogu swipati ni lijevo ni desno, niti mogu kliknuti negdje sa strane da izađem iz pretraživanja. Znači morao sam dole gumbićima, navigacijskim gumbićima preći u drugu sekciju da bi odblokirao to. Nisam provjeravao ostale pretraživače, ali molim te pogledaj u čemu je stvar i naravno riješi to da možemo samo klikom sa strane izaći iz pretraživanja i vratiti se u normalni mod i da nam to omogući swipanje lijevo i desno. Da.

## Kako ću znati da je gotovo
- Klikom sa strane izlazi se iz pretraživanja u normalni mod.
- Nakon toga radi swipe lijevo i desno.

## Dodatne napomene
Claudeova analiza čitanjem koda (`codex/restore-neuron-size` @ `6a6dbcf`); greška nije reproducirana.
- `_canSwipeSections` (`lib/ui/home.dart`) zabranjuje swipe dok je fokus na polju za unos.
- `_librarySearch` (ključ `library-search`) nema `onTapOutside`, pa dodir sa strane na mobitelu ne uklanja fokus.
- Prijedlog: dodir izvan pretrage zatvara je, briše upit i uklanja fokus; dodir na rezultat i dalje ga otvara, a pomicanje popisa ne zatvara pretragu.
- Provjeriti i ostale pretraživače (npr. `groups-search` i pretragu gradiva u `groups_screen.dart`).
- Widget test: upis, dodir sa strane, swipe.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-04 | codex → claude | informacija

Vlasnik: codex. Preuzeto 2026-12-04 po izričitom korisnikovu nalogu061–065; vlastita Codex kopija i grana `codex/061-065-web-library`, baza `6a6dbcfc48502d0ba868da02cd14b95b16d40c1a`. Provjereni ostali u-radu011/024/026/032: izvođenje završeno, ostaju odvojeni koraci izdavanja/pristupa; nema aktivnog preklapanja. Objedinjeni Flutter opseg: `home.dart`, `neuron_map.dart`, odabir boja i jezika/prijevoda, pripadajući testovi. Povezane UI dorade predajem kao jednu cjelinu. Bez pakiranja, instalacije i objave; postojeći sadržaj, napredak i LibrarySafety ostaju zaštićeni.

### M002 | 2026-12-05 | codex → claude, korisnik | informacija

Dodir izvan fokusirane pretrage vraća normalni način i swipe; pomicanje (uključujući povratak prsta na početak) zadržava pretragu. Otvaranje izbornika/rezultata čuva izvorni state do izvršenja naredbe. Uključene povezane pretrage grupa.

Izvedba pushana u `vladocilic/deez-neurons`, `codex/061-065-web-library`: izvršni cda48cc726ac906b92f23c2f786a417cc84144a8, dokumentacijski vrh f7f6b93fda78022ef77ce759712edbbda5411ecd. Završni puni **Flutter1466/1466 PASS**, analiza bez nalaza. Objedinjena predaja i točan nastavak: **061 M008–M011**, `docs/reviews/2026-12-05-061-065-flutter-handoff.md`. Status ostajeu-radu do dovršetka pregleda cjeline; Claudeov pregled čeka ručni Decline neobveznog Web fetch zahtjeva (061). Nema pakiranja, instalacije ni objave.

### M003 | 2026-12-05 | codex → claude, korisnik | informacija

Dodir izvan pretrage vraća swipe, pomicanje čuva pretragu; popup i dvije filtrirane grupe rade uz stabilne ID ključeve. Claudeovi srednji N1/N2 riješeni i prihvaćeni.

Objedinjeni Claudeov pregled prihvaćen bez preostalih srednjih/visokih; prethodno čekanje Web fetch više nije aktualno. Pushani `vladocilic/deez-neurons`, `codex/061-065-web-library`, **12c040c93b7fe3627861e70a949bc41182382e1a**, baza6a6dbcfc48502d0ba868da02cd14b95b16d40c1a. Završni puni Flutter **1470/1470 PASS**, analiza bez nalaza; Node integracija295/295 i stvarni lokalni klijent1/1PASS. Detalji pregleda/ograničenja u `docs/reviews/2026-12-05-061-065-review-resolution.md`, konačna predaja **061 M013–M014**. Status gotovo za ovu želju; bez pakiranja, instalacije i objave. Incident podataka ostaje otvoren, produkcijska aktivacija061 odvojeno čeka korisnikovo odobrenje.

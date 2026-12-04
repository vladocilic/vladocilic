---
status: u-radu          # nova | u-radu | pitanje | gotovo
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

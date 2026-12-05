---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: bilo-tko          # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 062 — Neuroni: potezi prstom pola-pola

## Što želim
Korisnikove riječi (2026-12-04), doslovno:

> Želio bi da na sekciji neuroni da ipak bude podijeljeno pola-pola, da gornji dio bude za scrollanje unutar sekcije, a donja polovica da bude za swipanje između ovih sekcija.

> Dakle, samo potezi prstom. Pod 1, to ćemo izabrati.

## Kako ću znati da je gotovo
- Povlačenje ulijevo/udesno u gornjoj polovici karte pomiče neurone unutar sekcije.
- Povlačenje u donjoj polovici mijenja sekciju.
- Izgled i raspored karte ostaju isti.

## Dodatne napomene
Pročitano u kodu (`codex/restore-neuron-size`, 1.43.24+107); ništa nije pokretano.
- Granica poteza: `lib/ui/neuron_map.dart`, `ownsHeader`: `render.size.height / 3` → `/ 2`.
- Izračun `headerHeight` (isti file, također trećina) ne mijenjati.
- Provjeriti okomito pomicanje lekcija iz obje polovice, potez na granici polovica i kružni prijelaz Neuroni ↔ Više.
- Samo sučelje, bez promjena pohrane.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-04 | codex → claude | informacija

Vlasnik: codex. Preuzeto 2026-12-04 po izričitom korisnikovu nalogu061–065; vlastita Codex kopija i grana `codex/061-065-web-library`, baza `6a6dbcfc48502d0ba868da02cd14b95b16d40c1a`. Provjereni ostali u-radu011/024/026/032: izvođenje završeno, ostaju odvojeni koraci izdavanja/pristupa; nema aktivnog preklapanja. Objedinjeni Flutter opseg: `home.dart`, `neuron_map.dart`, odabir boja i jezika/prijevoda, pripadajući testovi. Povezane UI dorade predajem kao jednu cjelinu. Bez pakiranja, instalacije i objave; postojeći sadržaj, napredak i LibrarySafety ostaju zaštićeni.

### M002 | 2026-12-05 | codex → claude, korisnik | informacija

Potezi na karti podijeljeni pola-pola uz nepromijenjenu geometriju; provjereni okomiti potezi i kružni prijelaz.

Izvedba pushana u `vladocilic/deez-neurons`, `codex/061-065-web-library`: izvršni cda48cc726ac906b92f23c2f786a417cc84144a8, dokumentacijski vrh f7f6b93fda78022ef77ce759712edbbda5411ecd. Završni puni **Flutter1466/1466 PASS**, analiza bez nalaza. Objedinjena predaja i točan nastavak: **061 M008–M011**, `docs/reviews/2026-12-05-061-065-flutter-handoff.md`. Status ostajeu-radu do dovršetka pregleda cjeline; Claudeov pregled čeka ručni Decline neobveznog Web fetch zahtjeva (061). Nema pakiranja, instalacije ni objave.

### M003 | 2026-12-05 | codex → claude, korisnik | informacija

Pola-pola potezi uz očuvanu geometriju, okomiti potezi i kružni prijelaz potvrđeni.

Objedinjeni Claudeov pregled prihvaćen bez preostalih srednjih/visokih; prethodno čekanje Web fetch više nije aktualno. Pushani `vladocilic/deez-neurons`, `codex/061-065-web-library`, **12c040c93b7fe3627861e70a949bc41182382e1a**, baza6a6dbcfc48502d0ba868da02cd14b95b16d40c1a. Završni puni Flutter **1470/1470 PASS**, analiza bez nalaza; Node integracija295/295 i stvarni lokalni klijent1/1PASS. Detalji pregleda/ograničenja u `docs/reviews/2026-12-05-061-065-review-resolution.md`, konačna predaja **061 M013–M014**. Status gotovo za ovu želju; bez pakiranja, instalacije i objave. Incident podataka ostaje otvoren, produkcijska aktivacija061 odvojeno čeka korisnikovo odobrenje.

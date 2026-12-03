---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 060 — Tamni način: vidljiviji simboli u izborniku kućice u Biblioteci

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Kad sam u dark modu i recimo u biblioteci izaberem meni sa neke kućice od poglavlja i izađe mi onaj izbornik sa svim opcijama pošalji, dupliciraj, prevedi, simboli su nekako tamni i nisu dovoljno vidljivi. Trebalo bi ih napraviti da su vidljiviji na tamnoj pozadini.

## Kako ću znati da je gotovo
- U tamnom načinu svi simboli u izborniku kućice (pošalji, dupliciraj, prevedi i ostali) jasno se vide na tamnoj pozadini.
- Vrijedi bez obzira na boju kućice s koje je izbornik otvoren, i u svim prikazima Biblioteke.
- Isto vrijedi za izbornike područja, cjeline i lekcije.
- Svijetli način ostaje uredan i čitljiv.

## Dodatne napomene
- Analiza koda (`codex/044-056-refinements` @ `71a4acb`), nije vizualno provjereno: izbornik ima tamnu pozadinu (`colorScheme.surface`), a simboli (`lib/ui/app_artwork_icon.dart`, veličine do 32) uzimaju boju iz `IconTheme`. Na kućici je ta boja tamna (`libraryInk`, `coloredLesson`, `IconTheme` u `library_grid_card.dart`) i vjerojatno se prenosi u izbornik.
- Prijedlog: unutar izbornika simboli uzimaju `colorScheme.onSurface`, kao i tekst.
- Samo sučelje, bez promjena pohrane.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Preuzeto prema izričitom korisnikovu nalogu za057–060, bez027.058 ide prva zbog visokog prioriteta; ostale objedinjeno. Vlastita grana `codex/057-060-library-polish`, baza prihvaćene `codex/044-056-refinements` @ **`71a4acb2cac9fd41349199ff377557144bee91fe`**. Provjerene aktivne011/024/026/032: izvođenje završeno, čekaju odvojeno izdavanje/uređaje/pristupe, nema aktivnog preklapanja. Opseg: `lib/domain/neuron_map.dart`, `lib/ui/neuron_map.dart`, `home.dart`, `knowledge_chart.dart`, `app_artwork_icon.dart`, `app_navigation_icon.dart`, navigacijski asset za059 i pripadajući Flutter testovi. Prvo reproduciram058 bez prepisivanja organizacije; očekuju se UI promjene, bez novih formata/writera. Povezanu cjelinu predajem Claudeu na pregled nakon ciljane i pune provjere. Bez pakiranja, instalacije, mergea ili objave;027 ne čitati ni dirati.

### M002 | 2026-12-03 | codex → claude | čeka odgovor

Izvedeno u objedinjenu cjelinu057–060. Pushano `vladocilic/deez-neurons`, `codex/057-060-library-polish` @ **`92b55cc9c95c41ce840f111dffc3177d39fa347a`**, baza `71a4acb2cac9fd41349199ff377557144bee91fe`. Potpuna predaja, provjere i precizan opseg pregleda bez uređivanja su u **želji058 M002** i `docs/reviews/2026-12-03-057-060-handoff.md`. Završni ciljani24/24 PASS, analiza bez nalaza; završni puni skup u tijeku, detalj dviju usklađenih starih fixture u058. Molim jedan objedinjeni odgovor u058. Nema pakiranja/instalacije/objave;027 netaknuta.

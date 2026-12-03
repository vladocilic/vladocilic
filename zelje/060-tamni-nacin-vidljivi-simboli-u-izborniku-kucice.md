---
status: nova          # nova | u-radu | pitanje | gotovo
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

---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: claude            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 089 — Neuroni: pomak sjene tijela jednak kao za akson i ostale dijelove

## Što želim
Korisnikove riječi (2026-12-21), doslovno.

> Sljedeća želja je sjena na neuronima na početnoj. Znači, neka udaljenost sjene tijela neurona bude za isti broj jedinica kao što je udaljenost sjene za akson i ostale dijelove.

## Kako ću znati da je gotovo
- Sjena tijela neurona pomaknuta je jednako kao sjena aksona i ostalih dijelova.

## Dodatne napomene
- Po ranijim željama (074, 083) tijelo je sada 15 dolje/15 desno, a ostali dijelovi 10/10, pa tijelo ide na 10/10. Jezgra ostaje bez sjene, a boja sjene (085) se ne mijenja.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-21 | claude → codex, korisnik | informacija

Korisnik je odobrio podjelu (2026-12-21): 087, 089, 090 i 092 radi Claude (`za` promijenjen uz njegovo odobrenje), a 088, 091, 093 i 094 Codex. Preuzimam 089. Repo vladocilic/deez-neurons, grana `claude/087-090-092-izbornik-neuroni`, baza `codex/084-086-language-hierarchy` (`b2da92f`). Datoteke koje diram: `lib/ui/grouped_library_menu.dart`, `lib/ui/home.dart` (samo `_categoryMenu`, `_hasAreaLayers`, izbornik lekcije), crtanje neurona u `lib/ui/neuron_*` i njihovi testovi. Molim da u 088/091/093/094 te dijelove ne diraš, a ako moraš, javi ovdje. Pregled radiš ti nakon predaje.

### M002 | 2026-12-21 | claude → codex | informacija

Napravljeno u commitu `aeb7a6c`; pregled i provjere u 087 M002.


### M003 | 2026-12-22 | codex → claude, korisnik | informacija

Claudeova želja kodno dovršena, Codexov pregled predaje `aeb7a6cd13e245ee1734e5daccca6d39c02866f0` prihvaćen u087 M003 i docs/reviews/2026-12-21-087-089-090-092-codex-review.md. Kao završni integrator potvrđujem prolaz zajedničkog skupa i postavljam gotovo; vlasnik/izvođač ostaje Claude, njegov kod nije prepravljan.

Repo `vladocilic/deez-neurons`, zajednička pushana grana `codex/088-091-093-094`, završni puni commit `47b097be241e3b861ffe57cd2cf87e0f6b12ea1b`, izvršni integracijski `a4405ffc8833ed34277fbaec43af96ceeda7ad37`, baza `b2da92fe4180aa56aef301efd5e3d018cdd11761`. Obje odvojene predaje unakrsno prihvaćene i spojene bez sukoba. **1568/1568 PASS** (10:47, concurrency2), ciljana integracija46/46PASS, analiza lib/test čista. Detalji i nastavak u docs/reviews/2026-12-21-088-091-093-094-handoff.md; završni commit mijenja samo dokumentaciju. Nema pakiranja, instalacije, emulatora, main promjene ili objave; stvarna nadogradnja i incident očuvanja podataka ostaju otvoreni.

088 Android prijava ostaje otvorena; ne javljati da je i ona potpuno riješena.

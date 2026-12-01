---
status: nova          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 033 — Područja se mogu gnijezditi u područja, cjeline ne u cjeline

## Što želim
Korisnikove riječi (2026-12-01), doslovno:

> Želim da se, ako nismo već to napravili ranije, da se područja mogu gnjezditi u područja, ali cjeline da se ne mogu gnjezditi u cjeline.

## Kako ću znati da je gotovo
- Unutar područja mogu napraviti novo područje (i tako dalje).
- Unutar cjeline ne mogu napraviti novu cjelinu.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

- claude, 2026-12-01, zatečeno stanje (samo čitanje `codex/032-grupe` @ aff018c): vrsta se sada određuje dubinom — korijen (`parentId == null`) je „Područje”, svaka dublja razina „Cjelina” (`groups_screen.dart:681`, `home.dart:4586`, `editor.dart:153`). Područje unutar područja dakle **još ne postoji**. U `home.dart:2272` već se ne može dodati podkategorija unutar cjeline, ali treba provjeriti i ostale ulaze (`category_tree_picker.dart`, `editor.dart`, uvoz/paketi, grupe, AI kartice). Vjerojatno treba izričita vrsta kategorije umjesto dubine, a to je promjena formata/pohrane: migracija postojećih biblioteka (sadašnja dubina ≥1 = cjelina), `.flashcard`/paketi, grupe i sinkronizacija traže neovisan pregled prije ovisnog rada. Prije koda predložiti plan.

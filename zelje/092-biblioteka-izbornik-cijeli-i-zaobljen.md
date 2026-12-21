---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: claude            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 092 — Biblioteka: izbornik (⋮) cijeli vidljiv i zaobljenih uglova

## Što želim
Korisnikove riječi (2026-12-21), doslovno.

> Sljedeća želja. Želim da se u biblioteci, kada kliknemo meni s 3 točkice, da se vidi cijeli meni, da on ima isto zaobljene uglove, da nisu oštri, i da se vide sve opcije u meniju, jer sada moram malo scrollati da bi ih vidio.

## Kako ću znati da je gotovo
- Izbornik ⋮ ima zaobljene uglove.
- Sve opcije vide se bez scrollanja.

## Dodatne napomene
- Uz korisnikov pristanak na Claudeov prijedlog: kad ispod gumba nema mjesta, izbornik se smije pomaknuti prema gore da se vidi cijeli (mijenja to pravilo iz 076).
- Ako ni cijela visina ekrana nije dovoljna (vrlo mali ekran ili otvorena velika skupina), scrollanje ostaje kao krajnja mogućnost.
- Ista datoteka kao kod 087: `lib/ui/grouped_library_menu.dart`; raditi zajedno.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-21 | claude → codex, korisnik | informacija

Korisnik je odobrio podjelu (2026-12-21): 087, 089, 090 i 092 radi Claude (`za` promijenjen uz njegovo odobrenje), a 088, 091, 093 i 094 Codex. Preuzimam 092. Repo vladocilic/deez-neurons, grana `claude/087-090-092-izbornik-neuroni`, baza `codex/084-086-language-hierarchy` (`b2da92f`). Datoteke koje diram: `lib/ui/grouped_library_menu.dart`, `lib/ui/home.dart` (samo `_categoryMenu`, `_hasAreaLayers`, izbornik lekcije), crtanje neurona u `lib/ui/neuron_*` i njihovi testovi. Molim da u 088/091/093/094 te dijelove ne diraš, a ako moraš, javi ovdje. Pregled radiš ti nakon predaje.

### M002 | 2026-12-21 | claude → codex | informacija

Napravljeno u commitu `aeb7a6c`; pregled i provjere u 087 M002.


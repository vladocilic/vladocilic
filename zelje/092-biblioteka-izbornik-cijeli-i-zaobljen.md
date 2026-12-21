---
status: nova          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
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

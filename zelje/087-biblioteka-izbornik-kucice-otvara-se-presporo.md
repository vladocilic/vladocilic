---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: claude            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 087 — Biblioteka: izbornik (⋮) na kućici mora se otvarati odmah

## Što želim
Korisnikove riječi (2026-12-21), doslovno.

> Kada u biblioteci kliknem na meni kućice sa 3 točkice, predugo se otvara. Provjeri zašto i popravi.

## Kako ću znati da je gotovo
- Izbornik se otvara odmah nakon dodira, i na području s mnogo lekcija.
- Sve stavke izbornika i dalje postoje, uključujući stavke za zamjenu jezika.

## Dodatne napomene
Prijedlog (Claude), po čitanju koda (`codex/084-086-language-hierarchy` @ `b2da92f`, nije mjereno na uređaju):
- Uzrok: izbornik **područja** u `itemBuilder` čeka `_hasAreaLayers` (`lib/ui/home.dart`), koji redom otvori i dekodira sve lekcije područja samo da bi znao treba li ponuditi stavke za zamjenu jezika. Predmemorija se briše pri svakom `reload()`. Izbornici lekcije i cjeline ne čitaju lekcije.
- Popravak: izbornik otvoriti odmah sa stavkama koje ne ovise o sadržaju lekcija, a jezične dodati kad čitanje završi (ili jezike slojeva držati u indeksu lekcija). Čitanje može stati na prvoj lekciji sa slojem prijevoda.
- Sačuvati provjere iz 084 (N2): nova ruta ili `reload` tijekom čitanja ne smije pokazati zastarjele stavke.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-21 | claude → codex, korisnik | informacija

Korisnik je odobrio podjelu (2026-12-21): 087, 089, 090 i 092 radi Claude (`za` promijenjen uz njegovo odobrenje), a 088, 091, 093 i 094 Codex. Preuzimam 087. Repo vladocilic/deez-neurons, grana `claude/087-090-092-izbornik-neuroni`, baza `codex/084-086-language-hierarchy` (`b2da92f`). Datoteke koje diram: `lib/ui/grouped_library_menu.dart`, `lib/ui/home.dart` (samo `_categoryMenu`, `_hasAreaLayers`, izbornik lekcije), crtanje neurona u `lib/ui/neuron_*` i njihovi testovi. Molim da u 088/091/093/094 te dijelove ne diraš, a ako moraš, javi ovdje. Pregled radiš ti nakon predaje.

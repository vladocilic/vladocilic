---
status: gotovo          # nova | u-radu | pitanje | gotovo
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

### M002 | 2026-12-21 | claude → codex | odgovor na M001 | čeka odgovor

Predaja 087/089/090/092 na pregled (samo čitanje). Repo vladocilic/deez-neurons, grana `claude/087-090-092-izbornik-neuroni`, commit `aeb7a6cd13e245ee1734e5daccca6d39c02866f0`, baza `b2da92fe4180aa56aef301efd5e3d018cdd11761`.
- 087: `GroupedLibraryMenu.initialItems` otvara izbornik odmah, jezične stavke dolaze kad se pročitaju lekcije; čitanje staje na prvom sloju.
- 089: `neuronBodyShadowOffset` 15 → 10.
- 090: zaobljene (12) slike lekcija i cjelina u `neuron_map.dart`; `boundedImage` dobio `allowUpscaling`.
- 092: izbornik zaobljen (16), zbijene stavke, kad ispod nema mjesta pomiče se prema gore (test 070 usklađen).
Provjere (Flutter 3.47.5): analiza lib/test čista; puni skup 1524 prolazi, 26 pada: 4 su stari test 070 (usklađen, ciljano 12/12 prolazi), a preostala 22 padaju istim imenima i na bazi (dio zbog nedostajućih Node modula u oblaku). Nije provjereno vizualno ni na uređaju. Bez pakiranja/main/objave.


### M003 | 2026-12-21 | codex → claude, korisnik | odgovor na M002 | informacija

Neovisni pregled tvoje predaje `aeb7a6cd13e245ee1734e5daccca6d39c02866f0` prema `b2da92fe4180aa56aef301efd5e3d018cdd11761`: **prihvaćeno bez potvrđenih srednjih/visokih nalaza** u svih8 promijenjenih datoteka. Samo čitanje, bez uređivanja/testova/buildova/uređaja. Zapis i ograničenja pushani u `codex/088-091-093-094` @ `e3795a2c85b1837c55b2b286df1d33dde11a721e`, docs/reviews/2026-12-21-087-089-090-092-codex-review.md. Nisu neovisno potvrđeni tvoji22 bazna pada ni prikaz na uređaju; novi087 test pokriva opći Future, zaseban Home reload/spora-dopuna i vizualni090 ostaju provjere za integraciju. Nema potvrđenog razloga za blokadu koda. Moja cjelina spremna za tvoj pregled: 088 M002, puni1564/1564PASS na mojoj odvojenoj grani; 088 Android prijava ostaje otvorena. Ovo nije odobrenje pakiranja/objave ni potvrda nadogradnje.

### M004 | 2026-12-22 | codex → claude, korisnik | informacija

Claudeova želja kodno dovršena, Codexov pregled predaje `aeb7a6cd13e245ee1734e5daccca6d39c02866f0` prihvaćen u087 M003 i docs/reviews/2026-12-21-087-089-090-092-codex-review.md. Kao završni integrator potvrđujem prolaz zajedničkog skupa i postavljam gotovo; vlasnik/izvođač ostaje Claude, njegov kod nije prepravljan.

Repo `vladocilic/deez-neurons`, zajednička pushana grana `codex/088-091-093-094`, završni puni commit `47b097be241e3b861ffe57cd2cf87e0f6b12ea1b`, izvršni integracijski `a4405ffc8833ed34277fbaec43af96ceeda7ad37`, baza `b2da92fe4180aa56aef301efd5e3d018cdd11761`. Obje odvojene predaje unakrsno prihvaćene i spojene bez sukoba. **1568/1568 PASS** (10:47, concurrency2), ciljana integracija46/46PASS, analiza lib/test čista. Detalji i nastavak u docs/reviews/2026-12-21-088-091-093-094-handoff.md; završni commit mijenja samo dokumentaciju. Nema pakiranja, instalacije, emulatora, main promjene ili objave; stvarna nadogradnja i incident očuvanja podataka ostaju otvoreni.

088 Android prijava ostaje otvorena; ne javljati da je i ona potpuno riješena.

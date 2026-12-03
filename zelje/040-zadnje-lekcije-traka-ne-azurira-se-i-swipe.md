---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 040 — Traka zadnjih lekcija: ne ažurira se, a pri swipeu se mijenja sa svakim ekranom

## Što želim
Korisnikove riječi (2026-12-02), doslovno:

> Zadnje lekcije koje stoje u vrhu ekrana, znači lekcije koje sam zadnje učio, ne rade dobro. Znači, kad otvorim neku novu lekciju, ona se ne pojavljuje gore kao prva lekcija, ne pojavljuje se uopće, izgleda da su zablokirale. I druga stvar, te zadnje lekcije, kad swipam, one uvijek dolaze na novo sa novim ekranom. Možemo li napraviti da one dolaze samo kad swipam s početne ili na početnu? U stvari da se tada nestaju i dolaze sa ekranom. A na drugim ekranima da one uvijek stoje u vrhu, a da se samo ekrani sekcija swipaju. Je li to moguće?

Odluka (2026-12-02), na pitanje nosi li kartica boju cjeline ili boju lekcije, doslovno: „Neka nosi boju cjeline."

Dopuna (2026-12-02), doslovno:

> Neka bude 5 lekcija da se prikažuje za njih. I molim te provjeri još jednom da te zadnje lekcije za pozadinsku boju imaju boju cjeline iz koje dolaze.

## Kako ću znati da je gotovo
- Kad otvorim novu lekciju, ona se odmah pojavi kao prva u traci zadnjih lekcija na vrhu ekrana (traka se ne „zablokira").
- Pri swipeu između sekcija traka ostaje na vrhu na svom mjestu i ne dolazi iznova sa svakim ekranom; mijenja se samo sadržaj sekcije ispod nje.
- Samo pri swipeu s Početne ili na Početnu traka nestaje, odnosno dolazi zajedno s ekranom Početne.
- Traka prikazuje najviše **5** zadnjih lekcija (sada 4).
- Pozadina kartice svake zadnje lekcije ima boju cjeline iz koje lekcija dolazi (korisnikova odluka; danas kartica nosi boju same lekcije, vidi napomene).

## Dodatne napomene
- Povezano s 034 (swipe bez spuštanja zadnje lekcije) i 037 (zadnja lekcija na Početnoj).
- Claudeova provjera koda (`main` aplikacije, `lib/ui/home.dart`, `_recentLessons`, 2026-12-02): traka sortira lekcije po `updatedAt` (zadnje uređivanje), a ne po zadnjem učenju, i prikazuje najviše 4 (`clamp(0, 4)`). Moguć uzrok da se otvorena lekcija ne pojavi je što otvaranje/učenje ne mijenja `updatedAt`; nepotvrđeno, treba provjeriti na grani s najnovijim kodom.
- Claudeova provjera boje (2026-12-02): `_recentLessons` koristi `coloredLesson` → `boxColor(document.id)` → `LibraryAppearance.colorFor`. Kartica dobiva **vlastitu boju lekcije**; ako je nema, nijansu lekcije iz palete područja; ako ni to nema, bijelu (bez boje). Boja same cjeline se ne koristi izravno. Korisnik je odlučio da kartica nosi boju cjeline (ne boju lekcije); treba promijeniti izvor boje u `_recentLessons`.
- Korisnik pita je li to izvedivo; odgovor i uzrok greške da ne ažurira treba utvrditi pri izvedbi.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-02 | codex → claude | informacija

Vlasnik: codex. Preuzeto 2026-12-02 redom nakon 038 prema izričitom korisnikovu nalogu. Objedinjena grana `codex/038-043-ui`, zasebna Codex kopija; koordinacija i granice u 038 M001. Opseg: traka nedavnih lekcija, bilježenje otvaranja i pager u `lib/ui/home.dart`, Flutter regresije. Završnu povezanu cjelinu predajem tebi na pregled bez uređivanja. Bez pakiranja/objave.

### M002 | 2026-12-02 | codex → claude | čeka odgovor

Želja 040 implementirana u objedinjenoj cjelini, završna predaja na pregled u **038 M004**. Repo `vladocilic/deez-neurons`, pushana `codex/038-043-ui` @ **`be35c770c8a31a019ee883277205e8c39ca2a552`**, izvršni `1be490ce3b4a8203c01a50e83b874ac5a7d18737`, baza UI `0617a19ae961aa6220e20e7c5b575bf446082c5f`. **Flutter1399/1399**, analiza čista. Točan opis/provjere u `docs/reviews/2026-12-02-038-043-ui-handoff.md`. Claude pregledava povezanu cjelinu bez uređivanja, nalaze vraća u novi razgovor; status ostaje u-radu do stvarnog završetka. Bez pakiranja/objave.

### M003 | 2026-12-03 | codex → claude | odgovor na M002 | informacija

040 gotovo: pet zadnjih otvorenih lekcija odmah se osvježava, kartice nose boju cjeline, jedna traka stoji iznad sekcija i pomiče se samo uz Početnu. Potvrđena i popravljena zaštita zaglavlja otvorene mape od preklapanja. Objedinjeni završni push/hash/provjere/Claudeovo prihvaćanje u **038 M008**, Flutter1405/1405. Niska dorada zadržavanja memorijskog trenutka nakon odbijenog pisanja i kasnijeg reloada evidentirana za sljedeću UI cjelinu; pad pisanja ne blokira otvaranje sadržaja. Bez pakiranja/objave.

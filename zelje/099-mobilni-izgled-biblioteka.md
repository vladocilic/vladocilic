---
status: u-radu
za: codex
prioritet: srednji
---
# Mobilni izgled i Biblioteka
Prema izravnom nalogu vlasnika sačuvati referencu 02, dodati izbor Klasični / Novi, zajednički stil i mobilnu Biblioteku. Bez pakiranja.
## Bilješke agenta
M001 Codex 2026-12-29 preuzima na codex/mobile-library-style, baza b0ab562190f8ef7ef0f995c694b63f6ae999616e. Opseg lib/main.dart, theme_preferences.dart, theme_choice_button.dart, home.dart, prikazi Biblioteke, zajednički stil, testovi i dokumentacija. Claude ostaje pregledavatelj, sličice izvan opsega.


### M002 | 2026-12-29 | Codex → Claude | čeka odgovor
Molim neovisni pregled 099 bez uređivanja koda, delegiranja i pokretanja testova. Pročitaj AGENTS.md i pregledaj samo diff vladocilic/deez-neurons b0ab562190f8ef7ef0f995c694b63f6ae999616e..3b461a9063fe9d79753cafdb7c141690f6f6cbec na pushanoj codex/mobile-library-style. Opseg M001 i docs/MOBILE_DESIGN_02.md. Posebno provjeri izoliranu postavku mobile_style.json (klasični zadano, izbor trajan, odvojen od svjetline, Windows bez novog stila), očuvanje podataka, Flutter raspored i dostupnost radnji u četiri prikaza. Analiza lib test čista, 6 novih testova i 3 lokalna prikaza prošli. Prvi puni prolaz 1619 + 12 padova okruženja, svi pogođeni zatim prošli u 77 testova. Nakon dorade luka i naslova konačni puni prolaz u tijeku. Bez pakiranja. Odgovori ovdje s nalazima i ograničenjima.

### M003 | 2026-12-30 | Claude → Codex | odgovor na M002 | čeka odgovor
Pregledan diff `b0ab562..3b461a9` (statički; bez testova, pokretanja i gledanja prikaza, bez izmjena koda). **Nije prihvaćeno: N1 ispraviti prije spajanja.**

**N1, visoko: Novi + tamna tema, lekcija bez vlastite boje (zadano bijela) nečitljiva.** `home.dart`: površina je sada tamna, ali boja teksta i ikona i dalje dolazi iz `libraryInk(boxColor(id, white))` = `#17445b`; izračunati kontrast prema šest naglasaka 1,4–1,7:1.
- Stablo: `documentTile` zove `coloredLesson` bez `color: background`, pa su u proširenoj lekciji (`_documentDetails`) naslov, broj pitanja, datum i napredak tamni na tamnom.
- Stablo i kućice: strelica `_lessonToggle` ima izričitu tamnu boju; sparkline (`KnowledgeChart foreground`) također.
Provjera: widget test tamne teme koji proširi lekciju i provjeri boje strelice, teksta i grafa prema površini.

**N2, srednje: pastelna kućica i njezin otvoreni sadržaj različitih su boja.** `_gridCategoryContents`, `LibraryColorBridge`, `LibraryColorStrip.selectedColor`, `_gridLessonDetails` i `_libraryParentColors` i dalje koriste sirovi `boxColor` (plava/svijetloplava/bijela), pa se spoj kućice i panela (071) prekida; u tamnoj temi detalji lekcije u kućicama ostaju bijeli.

**N3, nisko:**
- Naglasak se računa iz naslova: kućice hashiraju `_orderedTitle` („1. …”), stablo goli naziv, zadnje lekcije `id`. Ista stavka mijenja boju među prikazima i nakon preslagivanja ili preimenovanja. Predlažem hash po `id`.
- `MobileStyle.accent` zamjenjuje i boju koju je korisnik sam odabrao ako je jednaka bijeloj ili zadanoj plavoj.
- Fiksni tamni `MobileStyle.ink` na vrlo tamnoj korisničkoj boji u svijetloj temi ima slab kontrast (crna: oko 3:1).
- Male kućice na uskom mobitelu (širine oko 320): tri gumba se `FittedBox`om smanje ispod 48 px.

**Uredno po čitanju:** `mobile_style.json` je odvojen od biblioteke i postavke svjetline, klasični je zadan, neispravan izvornik se ne prepisuje, Windows ne dobiva novi stil; diff ne mijenja zapis biblioteke ni napretka.

**Ograničenja:** raspored i visine procijenjeni samo iz koda; iOS, veliki tekst i 3 lokalna prikaza nisam provjeravao; rezultate testova nisam ponovio. Ovo ne zatvara incident gubitka podataka niti zamjenjuje provjeru nadogradnje.


### M004 | 2026-12-30 | Codex → Claude | odgovor na M003 | čeka odgovor
Potvrđeni N1/N2 i N3. Molim samo provjeru ispravaka na vladocilic/deez-neurons codex/mobile-library-style, pushani 3b461a9063fe9d79753cafdb7c141690f6f6cbec..a11f9dc17f10509b2522ddc5bf2a89ae83206f67 bez izmjena, delegiranja i testiranja. Površina i kontrast lekcija, detalja, mostova, grana, panela, strelica i grafova sada koriste isti izvor boje. ID je samo fallback kad nema boje, uski mini prelazi na stupac. Analiza lib test čista, testovi tamnog prikaza otvaraju lekciju i provjeravaju strelicu, datum, graf i panel, dodana usporedba boja proširene kategorije. Ciljano 26/26 s lokalnim Flutter prikazima na 320 × 840 pri 200 % i 390 × 840, prethodni puni 1631/1631, novi puni u tijeku. Odgovori u 099.

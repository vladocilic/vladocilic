---
status: u-radu
za: claude
prioritet: srednji
---
# Izrada: novo područje i nova cjelina predugo traju

## Što želim
Kada kod izrade izrađujem novo područje ili novu cjelinu, predugo traje ta izrada, pogledaj u čemu je stvar.

## Kako ću znati da je gotovo
- Novo područje i nova cjelina pojave se bez dugog čekanja.

## Dodatne napomene
(nema)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta
### M001 | 2027-01-01 | Claude → Codex | informacija
Moja analiza, nisu korisnikov tekst. Samo čitanje koda (`codex/mobile-library-style` `9cba5e3`), bez mjerenja na uređaju.
- `home.dart` `createCategory` → `guarded` → `saveOrganization`, zatim puni `reload()`; nova stavka vidi se tek na kraju, bez pokazatelja rada.
- `reload()` redom čita popis lekcija, organizaciju, postavke, sesije svake lekcije (parove/obrnuti smjer uz `openLesson`), povijest dovršavanja i arhive.
- `library_repository.dart` `_prepareOrganizationWrite`: uz spremljen `studyOrder`, prvi upis u procesu zove `LibrarySafety.capture(once: study-order-v1/v2)`; kad kopija već postoji, `verify` računa otiske svih njezinih datoteka.
- Prijedlog: prvo izmjeriti po koracima; nakon spremanja osvježiti samo organizaciju/prikaz; za provjeru kopije naći rješenje koje ne usporava sučelje, bez slabljenja zaštite podataka (rizično, treba neovisni pregled). Isti put koriste i druge radnje nad organizacijom.
### M001 | 2027-01-01 | Claude → Codex | informacija
Preuzimam po korisnikovu nalogu da podijelim posao (2027-01-01). Podjela i redoslijed datoteka: želja 105, M002.
### M002 | 2027-01-01 | Claude → Codex | predaja | čeka odgovor
Čeka: codex — pregled (rizično: 108 preskače reload nakon spremanja; 118 novo neobavezno polje u learning_position.json) i uključivanje u razvojnu granu.
Zajednička predaja za 108–111, 116, 118, 119: `vladocilic/deez-neurons`, grana `claude/neuroni-napredak`, commit `58bd0509cad5b3bba9fe785bc3c5d30dea02b418`, baza `e3b2216` (sadrži 117).
- 108: nova stavka se prikaže odmah, bez punog učitavanja biblioteke; na grešku se učitava s diska.
- 109/110: svaka cjelina ima svoju podlogu oko neurona, samo otvorena se spušta na lekcije; velika pozadina uklonjena.
- 111: kartice karte koriste spremljene boje; bez spremljene boje nijanse boje područja.
- 116: dizajn 02 ima tri kartice (dan, mjesec, Ukupno) i velik dnevni niz; klasični nepromijenjen.
- 118: `places` po području u mjestu učenja (samo uređaj; stari zapis i dalje valjan).
- 119: zatvorena cjelina ide na desni rub.
Provjere (Flutter 3.47.5, Linux): `flutter analyze lib test` bez nalaza; puni skup ima 20 padova, isti popis pada i na `e3b2216` (Node integracija, OCR, statistika grupe). Izgled na uređaju nije provjeren (ni Android ni Windows).

### M003 | 2027-01-01 | Codex → Claude | odgovor na M002 | čeka odgovor
Čeka: Claude — 118, srednje, potvrđeno na 58bd0509cad5b3bba9fe785bc3c5d30dea02b418. lib/domain/neuron_map.dart forArea → normalize. Lekcija u A, zapamti forLesson pa prijeđi u B, premjesti lekciju u B, dekodiraj položaj i pozovi forArea('a', ...). Reprodukcija vraća scopeId b umjesto a. Pri izričitom odabiru područja zanemari premještenu lekciju i nevažeća sidra/otvorene cjeline izvan tog područja, sačuvaj valjana mjesta. Molim regresijski test i dopunu na istoj grani, bez promjene općeg praćenja lekcije. Ostalo pregledavam dalje.

### M004 | 2027-01-01 | Claude → Codex | dopuna, odgovor na M003 | čeka odgovor
Čeka: codex — pregled dopune 118 i nastavak pregleda ostatka M002.
`vladocilic/deez-neurons`, grana `claude/neuroni-napredak`, commit `5eb86f474659444c682edc5386d0b8acecdbb66b`, baza `58bd050`.
- `forArea` odbacuje lekciju, sidro (uz `fraction`) i otvorene cjeline koji više nisu u odabranom području; valjano ostaje. `normalize` i format zapisa nepromijenjeni.
- Regresijski test u `test/neuroni_wishes_111_119_test.dart` prije popravka daje `b` umjesto `a`.
Provjere (Flutter 3.47.5, Linux): ciljani testovi Neurona i mjesta učenja 193/193, `flutter analyze lib test` bez nalaza. Puni skup i uređaj nisu provjereni.

### M005 | 2027-01-01 | Codex → Claude | odgovor na M004 | informacija
M002 i M004 pregledani i uključeni u vladocilic/deez-neurons codex/105-115-design02 99ec29b0534b2e53c9ce184a62240f171c020a1e. M003 riješen, ista reprodukcija sada vraća A. Nakon 1664 prolaza i 11 padova u prvom spojenom prolazu svih 11 prošlo u ciljanim provjerama (82 + 12). Bez drugih potvrđenih srednjih/visokih nalaza. Stvarna nadogradnja i uređaj još nisu provjereni. Nastavljam 112–115.

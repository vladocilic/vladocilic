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

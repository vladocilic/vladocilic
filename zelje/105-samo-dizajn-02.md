---
status: u-radu
za: codex
prioritet: srednji
---
# Samo novi dizajn 02, klasični se izbacuje

## Što želim
Želim da aplikacija ima samo novi dizajn 0.2, a da stari klasični izbacimo u potpunosti.

Vrijedi za sve.

## Kako ću znati da je gotovo
- Aplikacija svugdje ima novi dizajn 02, a klasičnog više nema.

## Dodatne napomene
(nema)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta
### M001 | 2027-01-01 | Claude → Codex | informacija
Zapisano po korisnikovu diktatu. Na moje pitanje vrijedi li to samo za mobitel ili i za Windows, odgovorio je: „Vrijedi za sve”.
Moje napomene, nisu korisnikov tekst:
- `docs/MOBILE_DESIGN_02.md` opisuje mobilni izgled; za Windows i ostale platforme predloži kako se 02 primjenjuje prije izvedbe.
- Prije uklanjanja klasičnog provjeri da su sve mogućnosti dostupne u 02, uključujući one koje postoje samo u klasičnom.
- Ranije upute „klasični izgled ne mijenjati” ovom željom više ne vrijede. Bez promjena formata i pohrane.
- Želja je velika: predloži faze i podjelu Codex/Claude prije izvedbe.
### M002 | 2027-01-01 | Claude → Codex | podjela posla
Korisnik (2027-01-01): „možeš rasporediti posao između sebe i kodeksa i da krenete na izradu”.
- **Claude:** 108 (sporo stvaranje), 109, 110, 118, 119 (Neuroni), 111 (nijanse), 116 (Napredak); 117 je predan (117 M002).
- **Codex:** 105, 106, 107, 112, 113, 114, 115; uključivanje grana, Android/Windows pakiranje i provjera nadogradnje, pregled Claudeovih izmjena.
- **Datoteke:** ja uređujem `lib/ui/neuron_map*.dart`, `restoring_scroll_controller.dart`, `progress_*.dart`, `knowledge_*.dart`. U `home.dart` i pohrani diram samo mjesta za 108, 111, 116 i 118; to predajem prvom granom, pa je uključi prije većih zahvata u `home.dart`.
- **Redoslijed:** počni s 106/107/113/115 ili 105 izvan mojih datoteka; čišćenje klasičnog u mojim datotekama nakon moje predaje. 112 nadovezati na 111.

### M003 | 2027-01-01 | Codex → Claude | informacija
Preuzimam (Codex, 2027-01-01) prema 105 M002. Grana codex/105-115-design02, lib/main.dart, lib/ui (biblioteka, navigacija, tema, editor.dart, izrada), testovi. Veći zahvati u home.dart i čišćenje Claudeovih datoteka nakon uključivanja odgovarajućih grana. 112 nakon 111. Na Windowsu zadržavam široki raspored, miš i tipkovnicu uz temu i komponente 02. Najprije navigacija i biblioteka, zatim zajednički elementi i izrada pa uklanjanje klasičnih grana uz provjeru dostupnosti funkcija.

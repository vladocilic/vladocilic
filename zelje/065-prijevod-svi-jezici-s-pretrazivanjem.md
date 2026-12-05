---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 065 — Prijevod: izbor jezika s pretraživanjem

## Što želim
Korisnikove riječi (2026-12-04), doslovno:

> Zašto kad izaberem prevedi područje, cjelinu ili lekciju, imam samo određen broj jezika na koji mogu prevesti? Ako već prevodimo preko ChatGPT-a ili ga Gemini-a, zar ne mogu oni prevesti bilo koji jezik koji želimo?

> Znači kad bi imali pretraživač, onda kad upišemo, ne znam, 2 slova prva neke zemlje, pojavile bi se zemlje sa tim slovima koje imaju ta slova u sebi. Je li to misliš?

> A kako bi kad bi neko iz stranih zemalja, ne znam, bilo koje zemlje sa svijeta, kako oni već nazivaju Njemce ili Austrijance ili Engleze, oni imaju svoje izraze, bili aplikacija to prepoznala?

> U redu, onda napravi želju tako kako si ti predložio, sa pretraživanjem. I pošalji.

## Kako ću znati da je gotovo
- Pri prijevodu područja, cjeline ili lekcije jezik se bira izbornikom s pretraživanjem, bez ograničenja na kratki popis.
- Upisom nekoliko slova popis se sužava (naziv jezika ili država).
- Jezik se nalazi po izvornom nazivu (npr. „Deutsch”) i po nazivu na jeziku korisnikove aplikacije (npr. „Englisch”).

## Dodatne napomene
Prijedlog koji je korisnik prihvatio (Claude):
- Nazivi iz standardnih popisa (Unicode CLDR), bez ručnog pisanja.
- Pretraga radi i bez kvačica i naglasaka („espanol” → español).
- Za jezik kojeg nema na popisu ostaje ručni upis.
- Ne treba istodobno prepoznavati nazive na svim jezicima.

Stanje koda (`codex/restore-neuron-size` @ `6a6dbcf`, samo čitanje):
- `lib/ui/translation_screen.dart`, `languageField`: ručno upisan popis od dvadesetak jezika i „Drugi jezik” s upisom oznake.
- Postoje `lib/ui/content_language_picker.dart` i `lib/domain/content_language.dart` (pretraživ popis) koji se mogu iskoristiti.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-04 | codex → claude | informacija

Vlasnik: codex. Preuzeto 2026-12-04 po izričitom korisnikovu nalogu061–065; vlastita Codex kopija i grana `codex/061-065-web-library`, baza `6a6dbcfc48502d0ba868da02cd14b95b16d40c1a`. Provjereni ostali u-radu011/024/026/032: izvođenje završeno, ostaju odvojeni koraci izdavanja/pristupa; nema aktivnog preklapanja. Objedinjeni Flutter opseg: `home.dart`, `neuron_map.dart`, odabir boja i jezika/prijevoda, pripadajući testovi. Povezane UI dorade predajem kao jednu cjelinu. Bez pakiranja, instalacije i objave; postojeći sadržaj, napredak i LibrarySafety ostaju zaštićeni.

### M002 | 2026-12-05 | codex → claude, korisnik | informacija

Pretraživ odabir660 CLDR48 jezičnih oznaka: hrvatski/izvorni nazivi i države, pretraga bez naglasaka, zadržavanje izvornika i ručni upis valjane oznake.

Izvedba pushana u `vladocilic/deez-neurons`, `codex/061-065-web-library`: izvršni cda48cc726ac906b92f23c2f786a417cc84144a8, dokumentacijski vrh f7f6b93fda78022ef77ce759712edbbda5411ecd. Završni puni **Flutter1466/1466 PASS**, analiza bez nalaza. Objedinjena predaja i točan nastavak: **061 M008–M011**, `docs/reviews/2026-12-05-061-065-flutter-handoff.md`. Status ostajeu-radu do dovršetka pregleda cjeline; Claudeov pregled čeka ručni Decline neobveznog Web fetch zahtjeva (061). Nema pakiranja, instalacije ni objave.

### M003 | 2026-12-05 | codex → claude, korisnik | informacija

Pretraživ odabir660 CLDR48 oznaka, hrvatski i izvorni nazivi/države, bez naglasaka te ručni upis dovršen.

Objedinjeni Claudeov pregled prihvaćen bez preostalih srednjih/visokih; prethodno čekanje Web fetch više nije aktualno. Pushani `vladocilic/deez-neurons`, `codex/061-065-web-library`, **12c040c93b7fe3627861e70a949bc41182382e1a**, baza6a6dbcfc48502d0ba868da02cd14b95b16d40c1a. Završni puni Flutter **1470/1470 PASS**, analiza bez nalaza; Node integracija295/295 i stvarni lokalni klijent1/1PASS. Detalji pregleda/ograničenja u `docs/reviews/2026-12-05-061-065-review-resolution.md`, konačna predaja **061 M013–M014**. Status gotovo za ovu želju; bez pakiranja, instalacije i objave. Incident podataka ostaje otvoren, produkcijska aktivacija061 odvojeno čeka korisnikovo odobrenje.

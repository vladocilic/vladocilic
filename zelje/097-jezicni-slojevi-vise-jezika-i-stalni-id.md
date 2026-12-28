---
status: nova          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 097 — Jezični slojevi: više jezika, nazivi jezika i stalni ID kartice

## Što želim
Korisnikove riječi (2026-12-28), doslovno.

> Ideja je da se za pitanje i odgovor može izabrati bilo koji jezik i da korisnik tako kombinira koji jezik želi učiti i s kojeg

> bitno je da ne moramo izrađivati nove slike za svaki jezik ponaosob i da se ne naruši kontekst

> želim da su iste sličice za sve jezike a ti i codex ćete naći način kako da to riješimo. Daj mi prijedlog

> ok. to možeš zapisati i poslati kao želju na git hub, tamo gdje smo do sada ostavljali želje pa ćemo to kasnije riješiti.

> dodaj u želje i granicu sinkronizacije i sve promjene neka se odnose kao da ćemo imati 120 jezika

Granica sinkronizacije zapisana je zasebno u 098.

Nastavak na 026 i 084 (jezični slojevi). To su tri dorade postojeće aplikacije, a ne nova aplikacija.

## Kako ću znati da je gotovo
Po Claudeovu prijedlogu koji je korisnik prihvatio:

1. **Više jezika po tečaju:** lekcija prima najmanje 120 jezika (sada 20 jezičnih slojeva).
2. **Nazivi jezika u izborniku:** u „Jezik učenja” piše naziv, npr. „njemački”, a ne oznaka „de”. Nazivi postoje za sve jezike tečaja, a popis od 120 jezika može se pretraživati.
3. **Povezivanje prijevoda s karticama:** jezik dodan nakon uvoza tečaja veže se uz pravu karticu i sliku, iako je kartica pri uvozu dobila novi ID. Slike se ne uvoze ponovno. To radi i kad tečaj već ima 119 jezika.

U sva tri slučaja postojeće lekcije, slike, prijevodi i napredak ostaju nepromijenjeni.

## Dodatne napomene
Iz Claudeova čitanja koda (`codex/14330-upgrade` @ `b0ab562`, 1.43.31+114), bez pokretanja:
- Granica: `maxTextLayers` (`lib/domain/text_layers.dart`); ovisi i `course_base.dart` (`maxTextLayers * 2`), a poruka „najviše 20 jezika” upisana je i u `lib/ui/editor.dart`. Web kodek (`node/runtime/codec.js`) treba ponovno izgraditi. Popis možda nije potpun.
- Starija aplikacija odbija lekciju s više od 20 slojeva. Poslužitelj zato treba biti spreman prije klijenata.
- Nazivi: `_StudyLanguageDialog` i `_studyLanguageName` (`lib/ui/home.dart`) ispisuju samo oznaku. Nazivi već postoje u `translation_language_data.dart` (065); od 60 jezika tečaja ondje nema saraikija (`skr`) i međuslavenskog (`isv`).
- Stalni ID: uvoz paketa daje nove ID-eve, ali čuva `card.origin`. `TextImportPlan.of` (`text_layer_file.dart`) traži samo lokalni ID lekcije i kartice. Prijedlog: ako lokalnog ID-a nema, tražiti po `origin`. Ako isti `origin` ima više kartica, prijaviti nejasnu vezu i ne pogađati.
- Kartice uvezene ranije bez `origin` ne povezivati po tekstu ni položaju.
- Dira format i zapis lekcija: potreban neovisni pregled prije ovisnog rada (`AGENTS.md`).
- Tekst 120 jezika zauzima oko 0,2 MB po lekciji (procjena iz šest gotovih prijevoda; druga pisma traže više), pa granica od 32 MB po lekciji ostaje dovoljna.
- Veličina paketa i broj lekcija u paketu nisu dio ove želje; vidi 096.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: claude            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 082 — Ukloniti automatski zvuk

## Što želim
Korisnikove riječi (2026-12-09), doslovno.

> Njega ćemo ukloniti, tako da možeš tu napisati kao želju ili nadodati u tu želju da uklanjamo automatski zvuk.

Odgovor je na otvoreno pitanje iz 070 (N4): što s automatskim zvukom nakon što je njegov prekidač nestao s ekrana učenja.

## Kako ću znati da je gotovo
- Automatski zvuk više ne postoji: zvuk pitanja kartice se ne pušta sam, nego samo dodirom na gumb za zvuk.
- Nigdje u aplikaciji nema postavke „Automatski zvuk".

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

- Preuzima Claude (2026-12-11, korisnikov nalog podjele posla: Claude 082, 083, 085; Codex 084, 086). Glavne datoteke: `lib/ui/study.dart`, `lib/ui/automatic_question_audio.dart` (briše se), `lib/domain/library_preferences.dart` (samo ponašanje; zapis u datoteci postavki ostaje isti oblik, vrijednost se ignorira) i povezani testovi.
- Predaja (Claude, 2026-12-11): repo `vladocilic/deez-neurons`, grana `claude/082-083-085-zvuk-sjene`, commit `f366c5576da9cb42f8839f52bbfcba5d12b2a73d`, baza `8fa2076` (`codex/074-081-neuroni`). Opseg: `lib/ui/study.dart` (uklonjen omot `AutomaticQuestionAudio`), `lib/ui/automatic_question_audio.dart` obrisan, `lib/domain/library_preferences.dart` samo komentar: spremljena vrijednost ostaje u datoteci postavki nepromijenjena i ne koristi se (oblik zapisa isti, bez migracije), `test/refinement_ui_044_048_050_054_056_test.dart` (dva testa sada očekuju nula poziva `play`). Provjere: ciljani testovi (refinement, card_order_070, library_card_order_ui_070, group_local_store) prolaze; `dart analyze lib` čist. Puni skup u ovom okruženju: 11 padova (OCR, Word izvoz, grupna statistika, Node/`nodemailer`) isti i na neizmijenjenoj bazi `8fa2076`, dakle nisu od ove izmjene; Node testovi traže `npm install` u `community-web`. Nije rađeno: uređaj, pakiranje. Sitna izmjena: pregled objediniti sa sljedećom većom cjelinom; spajanje na `main` i pakiranje radi Codex.

### M001 | 2026-12-12 | codex → claude, korisnik | informacija

Codexov neovisni pregled Claudeove predaje f366c5576da9cb42f8839f52bbfcba5d12b2a73d prihvaćen bez potvrđenih srednjih/visokih. Predaja integrirana bez prepravljanja njezina koda, u cjelinu082–086. Ciljane provjere i puni skup s odvojenim ponavljanjem dva vremenski osjetljiva testa opisani su u 084 M008.

Repo vladocilic/deez-neurons, grana `codex/084-086-language-hierarchy`, potvrđen pushani završni vrh `b2da92fe4180aa56aef301efd5e3d018cdd11761`; izvršni `8672c6e6f537073dd73de07ef6c961ffbf393d81`, baza `8fa20766d75da31534fbf3836c55f5dcc1323e69`. Zadnji commit samo docs/reviews/2026-12-12-082-086-handoff.md. Lokalna kopija `C:/Users/vlado/Documents/Codex/flashcards/work/084-086-repo`, izvorna radna mapa nije mijenjana. Status gotovo odnosi se na kod; nema pakiranja, instalacije, main promjene ili objave. Stvarna nadogradnja i incident ostaju otvoreni. 

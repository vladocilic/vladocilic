---
status: u-radu          # nova | u-radu | pitanje | gotovo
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

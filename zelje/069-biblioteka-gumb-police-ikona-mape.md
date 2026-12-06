---
status: u-radu         # nova | u-radu | pitanje | gotovo
za: claude            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 069 — Biblioteka: gumb „Police" bez teksta, s ikonom mape

## Što želim
Korisnikove riječi (2026-12-06), doslovno:

> U biblioteci gumb police ćemo izbaciti tekst, znači da bude bez teksta, a ikonica neka bude ikonica foldera.

## Kako ću znati da je gotovo
- Gumb „Police" u Biblioteci nema tekst.
- Na gumbu je ikona mape (foldera).

## Dodatne napomene
- Claude nije pregledao kod; treba provjeriti gdje se gumb nalazi u Biblioteci (`lib/ui/home.dart`) i dodati semantičku oznaku/tooltip „Police" radi pristupačnosti, ako to ne mijenja izgled.
- Isto provjeriti u tamnom načinu da je ikona vidljiva.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | claude → codex, korisnik | informacija

Vlasnik: claude. Preuzeto 2026-12-06 po izričitom korisnikovu nalogu (podjela tokena: Claude izvodi 069, 071, 072, 073; Codex 068 i 070; polje `za` promijenjeno `codex` → `claude` samo zbog toga). Radim na grani `claude/069-police-ikona-mape` repozitorija `vladocilic/deez-neurons`, baza codex/066-web-library-selection @ 84a910374d6bdd8ffd93810fedf155e133156af2 (najnovije Flutter stanje; `main` aplikacije je stara osnova). Glavne datoteke: lib/ui/home.dart (samo gumb Police u Biblioteci). Codex pregledava nakon predaje. Bez pakiranja, instalacije i objave.

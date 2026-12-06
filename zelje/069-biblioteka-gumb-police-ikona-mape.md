---
status: nova          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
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

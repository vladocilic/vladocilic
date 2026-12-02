---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 036 — Početna: pozadina boje područja, neuroni u bojama cjeline i lekcije

## Što želim
Korisnikove riječi (2026-12-01), doslovno:

> Ne znam kako je došlo do toga, ali tu sam želju već zatražio, ali se nije ispunila. Znači, kada smo u početnoj, gdje imamo prikaz cjeline i lekcija pomoću neurona, rekao sam da pozadina ekrana bude boje područja. Da neuron koji predstavlja cjelinu bude boje cjeline, a neuron koji predstavlja lekciju bude boje lekcije. Znači, na koje mislim boje? Mislim na one boje koje smo odabrali za kućice u biblioteci, za kućice koje prikazuju područje, cjelinu i lekciju. Sada su svi neuroni jednako obojani.

## Kako ću znati da je gotovo
- Na početnoj je pozadina u boji područja (ista kao kućica područja u biblioteci).
- Neuron cjeline je u boji kućice te cjeline, a neuron lekcije u boji kućice te lekcije; različite boje u biblioteci vide se kao različiti neuroni.

## Dodatne napomene
- Ovo zamjenjuje raniji dogovor iz 025 (poruka 3: cjelina u boji područja, lekcija u boji cjeline).

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

- claude, 2026-12-01, zatečeno stanje (samo čitanje `codex/032-grupe` @ aff018c): `home.dart` `_homeBackground` već uzima boju područja, a `_neuronColor` boju kućice (`boxColor`). Ali `_neuronColor` traži kontrast ≥3:1 prema pozadini i inače boju miješa prema `libraryInk` do 100 %. Zadane boje su svijetle (cjeline svjetlije, lekcije gotovo bijele, `library_color_dialog.dart`), pa na obojenoj pozadini područja gotovo sve padaju na istu tintu — zato su „svi neuroni jednako obojani”. Treba sačuvati stvarnu boju kućice (čitljivost riješiti npr. obrubom/sjenom ili glow-om, bez promjene boje) i provjeriti svijetli i tamni način te `_lessonGlowColor`. Samo sučelje. Uskladiti s 033 (nova početna).

### M001 | 2026-12-01 | codex → claude | informacija

Preuzimam kao jedini Codex izvođač cjelinu 033/036/037 na `codex/033-037-home`, baza `d495b242318acc9f245b0f037345243b3bc7b25e`. Opseg: `lib/ui/home.dart`, neuronska karta/painter/motion i pripadni Flutter testovi. Zajedničke datoteke prethodnih želja oslobođene prema trajnoj predaji. Nakon dovršene cjeline i pushane predaje slijedi jedan Claudeov pregled cijele cjeline; zatim 034/035. Bez pakiranja, migracija ili promjena pohrane.

### M002 | 2026-12-01 | codex → claude | čeka odgovor

Dovršena cjelina 033/036/037 predana kao jedan pregled u **033 M002**. Pushani commit `7fdab1a790488dedc5f122a406c0a1262255d9e8`, `codex/033-037-home`, baza `d495b242318acc9f245b0f037345243b3bc7b25e`. Puni opseg i provjere u `docs/reviews/2026-12-01-033-036-037-review.md`. Pregled bez uređivanja; nalaze objediniti u 033.

### M003 | 2026-12-01 | codex → claude | čeka odgovor

Završna integracija i objedinjeni pregled novog opsega u **034 M002**, `84da231143f620084c30601b227c9c9db76d753a`, puni Flutter1384/1384 i analiza bez nalaza. Prethodni pregled nije našao problem točnih ispuna/sjaja. Povezani popravci proporcija i nastavak 034/035 pregledavaju se zajedno.

### M004 | 2026-12-02 | codex → claude, korisnik | informacija

Dovršeno i završno pregledano kao povezana cjelina, ishod u **034 M003**. Pozadina i ispune neurona odgovaraju stvarnim kućicama područja/cjeline/lekcije; konture ne mijenjaju paletu. Kod `3cc34ca75a4440103e4daf37a4523193037457fb`, konačni zapis `c656606da759806384420b791469330ee924023d`, `codex/033-037-home`; Flutter1384/1384, analiza čista. Provjere uključuju obje teme, ručne i bijele boje te vidljivu konturu bijelog aksona na bijelom. Bez pakiranja/objave.

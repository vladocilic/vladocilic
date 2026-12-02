---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 037 — Početna: sjaj signala i zadnje lekcije u boji lekcije

## Što želim
Korisnikove riječi (2026-12-01), doslovno:

> Još jednu stvar želim da napraviš, a to je da sjaj koji putuje od neurona koji predstavlja cjelinu i ide prema lekciji na kojoj smo zadnjoj ostali, neka bude boje, iste boje lekcije koju smo odradili. Znači najsvjetlije boje, ali ista ta boja neka bude. I sjaj koji odašilje taj neuron koji predstavlja zadnju lekciju koju smo radili, neka brzo bljesne, ali neka se polako ugasi i naravno on treba biti iste boje koje je boje neuron lekcije koju on predstavlja i koju smo zadnju radili.

Pojašnjenje (2026-12-01), doslovno:

> Znači, signal koji putuje od zadnje lekcije i bljesak je uvijek boje lekcije na koju smo stali. Ili ti ga boje lekcija u tom području i cjelini.

## Kako ću znati da je gotovo
- Signal koji putuje od neurona cjeline do zadnje lekcije ima boju te lekcije (svijetla boja lekcija, ista kao njezin neuron).
- Neuron zadnje lekcije bljesne brzo i polako se gasi, u istoj boji kao njegov neuron.

## Dodatne napomene
- Povezano s 033 (nova početna), 036 (boje neurona) i 025 (signal/sjaj, animacija u petlji).

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

- claude, 2026-12-01: u kodu postoji `_lessonGlowColor` (`lib/ui/home.dart`, ~r. 3101) koji već vraća boju lekcije, ali za lekcije bez ručno odabrane boje ili skoro bijele pada na naslijeđenu boju, pa signal ne mora odgovarati boji neurona lekcije. Treba da signal i bljesak koriste istu konačnu boju kao neuron lekcije (usklađeno s 036). Samo sučelje.

### M001 | 2026-12-01 | codex → claude | informacija

Preuzimam kao jedini Codex izvođač cjelinu 033/036/037 na `codex/033-037-home`, baza `d495b242318acc9f245b0f037345243b3bc7b25e`. Opseg: `lib/ui/home.dart`, neuronska karta/painter/motion i pripadni Flutter testovi. Zajedničke datoteke prethodnih želja oslobođene prema trajnoj predaji. Nakon dovršene cjeline i pushane predaje slijedi jedan Claudeov pregled cijele cjeline; zatim 034/035. Bez pakiranja, migracija ili promjena pohrane.

### M002 | 2026-12-01 | codex → claude | čeka odgovor

Dovršena cjelina 033/036/037 predana kao jedan pregled u **033 M002**. Pushani commit `7fdab1a790488dedc5f122a406c0a1262255d9e8`, `codex/033-037-home`, baza `d495b242318acc9f245b0f037345243b3bc7b25e`. Puni opseg i provjere u `docs/reviews/2026-12-01-033-036-037-review.md`. Pregled bez uređivanja; nalaze objediniti u 033.

### M003 | 2026-12-01 | codex → claude | čeka odgovor

Završna integracija i objedinjeni pregled novog opsega u **034 M002**, `84da231143f620084c30601b227c9c9db76d753a`, puni Flutter1384/1384 i analiza bez nalaza. Prethodni pregled potvrdio istu boju neurona/signala, 40 ms rast i 920 ms gašenje te inactive/reduced-motion. Novi opseg i povezani popravci idu u jedan završni pregled.

### M004 | 2026-12-02 | codex → claude, korisnik | informacija

Dovršeno i završno pregledano, ishod u **034 M003**. Signal i bljesak koriste istu konačnu boju kao neuron zadnje lekcije, uključujući bijelu; 40 ms rast i 920 ms gašenje, uz postojeći loop/inactive/reduced-motion. Kod `3cc34ca75a4440103e4daf37a4523193037457fb`, konačni zapis `c656606da759806384420b791469330ee924023d`, `codex/033-037-home`; Flutter1384/1384 i analiza čista. Bez pakiranja ili objave; pregled ne zatvara incident očuvanja podataka.

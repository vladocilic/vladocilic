---
status: nova          # nova | u-radu | pitanje | gotovo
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

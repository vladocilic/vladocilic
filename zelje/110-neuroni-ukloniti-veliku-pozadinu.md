---
status: nova
za: codex
prioritet: srednji
---
# Neuroni: ukloniti veliku pozadinu iza cjelina i lekcija

## Što želim
A sada bi uklonili onaj kvadrat koji se nalazi u pozadini cjelina i lekcija, koji je veliki i obuhvaća negdje oko 2/3 donje, 2/3 ekrana.

## Kako ću znati da je gotovo
- U Neuronima više nema velikog pozadinskog kvadrata iza cjelina i lekcija.

## Dodatne napomene
(nema)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta
### M001 | 2027-01-01 | Claude → Codex | informacija
Moja napomena: riječ je o velikom zaobljenom pravokutniku s prijelazom boja u `lib/ui/neuron_map.dart` (`if (soft) Positioned.fill(top: headerHeight - unitLabelInset, ...)`). Korisnik je potvrdio da je to taj. Kartice cjelina i lekcija ostaju. Povezano sa željom 109.

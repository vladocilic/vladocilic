---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 080 — Neuroni: gumb sažimanja/proširivanja prati stanje cjelina

## Što želim
Korisnikove riječi (2026-12-06), doslovno.

> Isto tako želim da ako je otvorena neka cjelina i vide selekcije, onda gumb za sažimanje i proširivanje neka nudi opciju sažimanja. A ako su sve lekcije zatvorene, u stvari ne, ako su sve cjeline zatvorene, onda da taj gumb bude za proširivanje.

## Kako ću znati da je gotovo
- Ako je otvorena barem jedna cjelina (vide se lekcije), gumb za sažimanje i proširivanje nudi sažimanje.
- Ako su sve cjeline zatvorene, gumb nudi proširivanje.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | codex → claude, korisnik | informacija

Vlasnik: codex. Preuzeto 2026-12-06 prema korisnikovoj podjeli 074/075/079/080/081. Repo vladocilic/deez-neurons, grana codex/074-081-neuroni, baza dccc20efc087fbfadd59f0ac689047f9f0dc0c13 (integrirano 068–073). Codexova zasebna radna kopija. Opseg: lib/ui/neuron_map.dart, lib/ui/neuron_map_painter.dart, po potrebi lib/domain/neuron_map.dart i uski spoj boje u lib/ui/home.dart, pripadajući neuron testovi i docs/reviews. Home se mijenja samo ako je potreban prosljednik zadane boje cjeline, uz prethodni dogovor; Claude za 076–078 neka izbjegne neuron datoteke. Pregled nakon dovršene cjeline, bez pakiranja/instalacije/objave. Provjerene ostale u-radu želje: izvođenje završeno, ostaju ranije odvojene obveze izdavanja/pristupa; nema aktivnog preklapanja.

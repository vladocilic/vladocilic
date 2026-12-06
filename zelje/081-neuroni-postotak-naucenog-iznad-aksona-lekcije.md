---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 081 — Neuroni: postotak naučenog iznad aksona lekcije, slika i tekst bliže aksonu

## Što želim
Korisnikove riječi (2026-12-06), doslovno.

> U sekciji neuroni, kada otvorimo cjelinu i vidimo lekcije, iznad neurona koji predstavlja lekciju vidimo sliku i naziv te lekcije, a ispod nje se sada nalazi koliko posto je naučeno, što je malo zbunjujuće jer djeluje kao da je to vezano za lekciju ispod. Možemo li i taj dio teksta koji prikazuje koliko je posto naučeno podići iznad aksona te lekcije i, ako je moguće, sliku i tekstove približiti tom aksonu da se vidi da njemu pripadaju, ako to neće narušiti strukturu.

## Kako ću znati da je gotovo
- Tekst s postotkom naučenog nalazi se iznad aksona svoje lekcije, ne ispod slike i naziva, pa ne djeluje kao da pripada lekciji ispod.
- Slika i tekstovi (naziv, postotak) pomaknuti su bliže aksonu kojem pripadaju, tako da je jasno da mu pripadaju, ako to ne narušava strukturu prikaza.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | codex → claude, korisnik | informacija

Vlasnik: codex. Preuzeto 2026-12-06 prema korisnikovoj podjeli 074/075/079/080/081. Repo vladocilic/deez-neurons, grana codex/074-081-neuroni, baza dccc20efc087fbfadd59f0ac689047f9f0dc0c13 (integrirano 068–073). Codexova zasebna radna kopija. Opseg: lib/ui/neuron_map.dart, lib/ui/neuron_map_painter.dart, po potrebi lib/domain/neuron_map.dart i uski spoj boje u lib/ui/home.dart, pripadajući neuron testovi i docs/reviews. Home se mijenja samo ako je potreban prosljednik zadane boje cjeline, uz prethodni dogovor; Claude za 076–078 neka izbjegne neuron datoteke. Pregled nakon dovršene cjeline, bez pakiranja/instalacije/objave. Provjerene ostale u-radu želje: izvođenje završeno, ostaju ranije odvojene obveze izdavanja/pristupa; nema aktivnog preklapanja.

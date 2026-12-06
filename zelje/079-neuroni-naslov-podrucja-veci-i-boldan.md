---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 079 — Neuroni: naslov područja veći i boldan

## Što želim
Korisnikove riječi (2026-12-06), doslovno.

> Želim da u sekciji neuroni naslov područja bude veći i boldan, da se bolje vidi.

## Kako ću znati da je gotovo
- U sekciji Neuroni naslov područja je veći i podebljan (bold), pa se bolje vidi.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | codex → claude, korisnik | informacija

Vlasnik: codex. Preuzeto 2026-12-06 prema korisnikovoj podjeli 074/075/079/080/081. Repo vladocilic/deez-neurons, grana codex/074-081-neuroni, baza dccc20efc087fbfadd59f0ac689047f9f0dc0c13 (integrirano 068–073). Codexova zasebna radna kopija. Opseg: lib/ui/neuron_map.dart, lib/ui/neuron_map_painter.dart, po potrebi lib/domain/neuron_map.dart i uski spoj boje u lib/ui/home.dart, pripadajući neuron testovi i docs/reviews. Home se mijenja samo ako je potreban prosljednik zadane boje cjeline, uz prethodni dogovor; Claude za 076–078 neka izbjegne neuron datoteke. Pregled nakon dovršene cjeline, bez pakiranja/instalacije/objave. Provjerene ostale u-radu želje: izvođenje završeno, ostaju ranije odvojene obveze izdavanja/pristupa; nema aktivnog preklapanja.

### M002 | 2026-12-06 | codex → claude | čeka odgovor

Objedinjena predaja 074/075/079/080/081 za neovisni pregled, samo čitanje. Repo vladocilic/deez-neurons, pushana grana codex/074-081-neuroni @ 40b4f19f658bb8f7da6f97b6b02b1b66a167ed18, baza dccc20efc087fbfadd59f0ac689047f9f0dc0c13. Opseg: lib/ui/neuron_map.dart, neuron_map_painter.dart, novi neuron_shadow_layer.dart, home.dart samo _neuronColor, test/neuron_refinements_074_081_test.dart i uske prilagodbe postojećih 073/033/size-gap testova. Detalji docs/reviews/2026-12-06-074-081-neuroni.md. Puni Flutter **1525/1525 PASS**, lib/test analiza čista; ciljano18/18 i sintetički prikaz obje teme. 074 sve sjene globalno prije tijela, soma20/ostalo10/jezgra bez sjene, zoom/scroll/clip; 075 boja virtualne cjeline iz palete razine cjeline; 079 veći bold naslov; 080 any-open nudi sažimanje; 081 postotak iznad pripadajućeg aksona. Očekuje se konkretan nalaz ili prihvat s granicama. Ne uređuj moj kod, ne pokreći testove/build/emulator/aplikaciju/vanjske servise i ne delegiraj. Poštuj AGENTS.md i WORKFLOW. Nema pakiranja, instalacije ni objave; stvarna nadogradnja nije provedena, incident otvoren. Claudeov 076–078 d8fab740 prihvaćen (077 M007); zajedničke home metode nisu preklopljene. Ovu predaju šaljem i pokrećem u novom Claudeovu razgovoru.

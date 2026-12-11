---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: claude            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 083 — Neuroni: sjena tijela neurona 15 jedinica dolje i desno

## Što želim
Korisnikove riječi (2026-12-09), doslovno.

> Na području neuroni, sjena tijela neurona koja sada treba biti udaljena 20 jedinica dole i 20 jedinica desno. Tu vrijednost ćemo smanjiti na 15 jedinica. Dakle, ta sjena mora biti udaljena po 15 jedinica dolje i desno.

Dopuna (2026-12-09), doslovno.

> Dakle, ostale sjene ostaju, samo mičemo sjenu tijela neurona sa 20 na 15.

## Kako ću znati da je gotovo
- Sjena tijela neurona (najvećeg kruga) u sekciji Neuroni pomaknuta je 15 jedinica dolje i 15 jedinica desno (do sada 20/20).
- Sjene ostalih dijelova neurona ostaju kakve jesu.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

- Preuzima Claude (2026-12-11, korisnikov nalog podjele posla: Claude 082, 083, 085; Codex 084, 086). Radi se zajedno s 085. Glavne datoteke: `lib/ui/neuron_map_painter.dart` i povezani testovi.
- Predaja (Claude, 2026-12-11): repo `vladocilic/deez-neurons`, grana `claude/082-083-085-zvuk-sjene`, commit `f366c5576da9cb42f8839f52bbfcba5d12b2a73d`, baza `8fa2076` (`codex/074-081-neuroni`). Zajedno s 085 u istom commitu. `lib/ui/neuron_map_painter.dart`: `neuronBodyShadowOffset` 20 → 15, ostale sjene 10; test `test/neuron_shadow_083_085_test.dart`. Provjere: testovi sjena (073 i novi) prolaze. Sitna izmjena: pregled s idućom većom cjelinom; spajanje i pakiranje Codex.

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

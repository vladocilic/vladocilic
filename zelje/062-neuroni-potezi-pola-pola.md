---
status: nova          # nova | u-radu | pitanje | gotovo
za: bilo-tko          # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 062 — Neuroni: potezi prstom pola-pola

## Što želim
Korisnikove riječi (2026-12-04), doslovno:

> Želio bi da na sekciji neuroni da ipak bude podijeljeno pola-pola, da gornji dio bude za scrollanje unutar sekcije, a donja polovica da bude za swipanje između ovih sekcija.

> Dakle, samo potezi prstom. Pod 1, to ćemo izabrati.

## Kako ću znati da je gotovo
- Povlačenje ulijevo/udesno u gornjoj polovici karte pomiče neurone unutar sekcije.
- Povlačenje u donjoj polovici mijenja sekciju.
- Izgled i raspored karte ostaju isti.

## Dodatne napomene
Pročitano u kodu (`codex/restore-neuron-size`, 1.43.24+107); ništa nije pokretano.
- Granica poteza: `lib/ui/neuron_map.dart`, `ownsHeader`: `render.size.height / 3` → `/ 2`.
- Izračun `headerHeight` (isti file, također trećina) ne mijenjati.
- Provjeriti okomito pomicanje lekcija iz obje polovice, potez na granici polovica i kružni prijelaz Neuroni ↔ Više.
- Samo sučelje, bez promjena pohrane.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

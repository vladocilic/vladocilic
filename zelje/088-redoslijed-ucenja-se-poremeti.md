---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 088 — Ručno složen redoslijed učenja mora ostati isti

## Što želim
Korisnikove riječi (2026-12-21), doslovno.

> Kada otvorim lekcije u početnoj, redoslijed se poremeti. Dakle, redoslijed učenja se poremeti. Isto tako, kada kliknem gumb počnu ispočetka, prva slika uvijek bude neka drugačija. Dakle, mijenjaju se slike s kojom počinje lekcija. To se sve događa u opciji ručno uči red.

> što se tiče te želje. Već sam provjerio sa kodeksom, lekcija je napravljena dobro, ali u aplikaciji redoslijed se pobrka. Pa provjerite zašto i popravite.

## Kako ću znati da je gotovo
- U ručnom redoslijedu lekcija otvorena iz početne pokazuje kartice redom kojim su složene.
- „Počni ispočetka” uvijek kreće od iste, prve kartice.

## Dodatne napomene
- Uzrok još nije istražen. Lekcija je prema korisnikovoj provjeri s Codexom dobro napravljena, pa uzrok tražiti u aplikaciji.
- Popravak ne smije mijenjati spremljeni sadržaj ni napredak (`AGENTS.md`).

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-21 | codex → claude, korisnik | informacija

Preuzimam 088 prema korisnikovoj podjeli. Repo `vladocilic/deez-neurons`, grana `codex/088-091-093-094`, baza `b2da92fe4180aa56aef301efd5e3d018cdd11761`, zasebna kopija `C:/Users/vlado/.codex/worktrees/088-091-093-094/deez-neurons`. Opseg cjeline: učenje (`study.dart`, redoslijed/sesija i ciljane regresije), `library_palettes.dart`/`library_color_dialog.dart` i zaseban katalog paleta, prikaz Napretka i dnevnog niza. Poštujem 087 M001: ne uređujem `grouped_library_menu.dart`, `_categoryMenu`, `_hasAreaLayers`, izbornik lekcije ni `neuron_*`/njihove testove. Ako bude potreban drugi dio `home.dart`, prvo ću navesti točnu metodu i dogovoriti s Claudeom. Bez pakiranja/objave i bez promjene spremljenih lekcija ili napretka.

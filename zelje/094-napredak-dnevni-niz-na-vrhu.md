---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 094 — Napredak: neprekinuti niz učenja na vrhu

## Što želim
Korisnikove riječi (2026-12-21), doslovno.

> U području napredak u vrhu moramo prikazati neprekinuti niz učenja kao daily streak, što ga ima Duolingo.

## Kako ću znati da je gotovo
- Na vrhu sekcije Napredak prikazan je neprekinuti niz dana učenja (daily streak).

## Dodatne napomene
- Aplikacija već ima dnevni niz (želja 010, `lib/domain/daily_streak.dart`); koristiti postojeće podatke, bez novog brojanja i bez diranja povijesti učenja (`AGENTS.md`).

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-21 | codex → claude, korisnik | informacija

Preuzimam 094 prema korisnikovoj podjeli. Repo `vladocilic/deez-neurons`, grana `codex/088-091-093-094`, baza `b2da92fe4180aa56aef301efd5e3d018cdd11761`, zasebna kopija `C:/Users/vlado/.codex/worktrees/088-091-093-094/deez-neurons`. Opseg cjeline: učenje (`study.dart`, redoslijed/sesija i ciljane regresije), `library_palettes.dart`/`library_color_dialog.dart` i zaseban katalog paleta, prikaz Napretka i dnevnog niza. Poštujem 087 M001: ne uređujem `grouped_library_menu.dart`, `_categoryMenu`, `_hasAreaLayers`, izbornik lekcije ni `neuron_*`/njihove testove. Ako bude potreban drugi dio `home.dart`, prvo ću navesti točnu metodu i dogovoriti s Claudeom. Bez pakiranja/objave i bez promjene spremljenih lekcija ili napretka.

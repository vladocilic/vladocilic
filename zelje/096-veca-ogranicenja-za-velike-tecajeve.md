---
status: nova          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 096 — Veća ograničenja za velike tečajeve

## Što želim
Korisnikove riječi (2026-12-23), doslovno.

> Što da radim kada mi je A1 tečaj engleskog jezika nešto više od 100 megabajta i onda to komplicira malo. Kod uvoza moram uvoziti u 2 dijela.

> A da povećamo iznos na malo veći broj, tipa 150 megabajta ili ne znam, jel nam uopće trebaju ta ograničenja?

> Hajde pogledaj za ostala ograničenja koja si mi sada naveo, je li to dovoljno ili da povećavamo malo.

> Da, zapiši to kao želju.

## Kako ću znati da je gotovo
Po Claudeovu prijedlogu koji je korisnik prihvatio:

| Ograničenje | Sada | Novo |
|---|---|---|
| Veličina paketa | 100 MB | 200 MB |
| Lekcije u paketu | 100 | 500 |
| Područja i cjeline zajedno | 500 | 1000 |
| Lekcije pri sinkronizaciji računa | 100 | 1000 |

Ostaje isto: lekcija 2000 kartica i 32 MB, slika 5 MB, zvuk 10 MB, uvoz .docx/.pptx 32 MB, veličina biblioteke za sinkronizaciju 100 MB (rješava se zasebno).

## Dodatne napomene
Iz Claudeova čitanja koda (`codex/14330-upgrade`, 1.43.31+114), bez pokretanja:
- Konstante: `maxPackBytes`, `maxPackDocuments` (`lib/domain/library_pack.dart`), `maxLibraryCategories` (`library_organization.dart`).
- Granice nisu na jednom mjestu: Android (`IncomingFileReceiver.MAX_PACK_BYTES`, `SelectedMaterials`), web (`community-web/dist`, prevedeni `node/runtime/codec.js`), brojevi 100 upisani izravno (`account_library.dart`, uključujući `maxEntries: 101`; `group_bundle_publication_job.dart`; `group_drive_metadata.dart`) i poruke korisniku. Popis možda nije potpun.
- `community-web/**` po podjeli posla radi Claude.
- Paket se čita cijeli u memoriju: isprobati uvoz velikog paketa na slabijem mobitelu i brzinu s velikom bibliotekom. Te brojke nisu isprobane.
- Starije verzije aplikacije i dalje odbijaju veće pakete i biblioteke.
- Dira format i sinkronizaciju: potreban neovisni pregled (`AGENTS.md`).

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

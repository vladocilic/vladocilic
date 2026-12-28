---
status: nova          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 098 — Sinkronizacija cijelog tečaja na 120 jezika

## Što želim
Korisnikove riječi (2026-12-28), doslovno.

> dodaj u želje i granicu sinkronizacije i sve promjene neka se odnose kao da ćemo imati 120 jezika

Odnosi se na Claudeovo pitanje: „Želiš li da u želje dodam i granicu sinkronizacije od 100 lekcija? Tečaj ih ima 728, pa bi to trebalo riješiti prije javne objave.”

## Kako ću znati da je gotovo
- Prijavljeni korisnik može imati cijeli tečaj (728 lekcija, 6752 kartice, 120 jezika) i uz njega vlastite lekcije.
- Sinkronizacija radi i za tečaj i za vlastite lekcije, bez poruke da je biblioteka prevelika.
- Napredak za odabrani par jezika prenosi se na drugi uređaj.
- Postojeće lekcije, slike, prijevodi i napredak ostaju sačuvani.

## Dodatne napomene
Iz Claudeova čitanja koda (`codex/14330-upgrade` @ `b0ab562`, 1.43.31+114), bez pokretanja:
- Dvije su granice: **100 lekcija** i **100 MB** za cijelu biblioteku. Mjesta: `account_library.dart` (`maxAccountSnapshotBytes`, brojevi 100 i `maxEntries: 101`), `community-web/node/sync.mjs`, `server.mjs` (upload 100 MB) i `decks.mjs` (100 lekcija ili 500 MB). Popis možda nije potpun.
- Želja 096 predviđa 1000 lekcija pri sinkronizaciji, a veličinu od 100 MB ostavlja za zasebno rješavanje. Ova želja pokriva tu veličinu; broj lekcija uskladiti s 096.
- Samo povećanje broja lekcija nije dovoljno. Tekst cijelog tečaja na 120 jezika ima oko 143 MB bez slika (procjena iz šest gotovih prijevoda; druga pisma traže više). Slike A1 same prelaze 100 MB prema korisnikovim riječima u 096.
- Prijedlog za razmatranje: sadržaj tečaja ne slati u snimci računa. Sinkronizirati samo oznaku i verziju tečaja, napredak i korisnikove izmjene, a tečaj preuzimati zasebno i jednom.
- Dira sinkronizaciju, poslužitelj i zaštitu podataka: potreban pristup i neovisni pregled prije ovisnog rada (`AGENTS.md`). Objava poslužitelja samo uz korisnikov nalog.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

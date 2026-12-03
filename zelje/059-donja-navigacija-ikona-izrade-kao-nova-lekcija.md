---
status: nova          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 059 — Donja navigacija: ikona „Izrada” ista kao sličica nove lekcije

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Sljedeća želja, želim da gumbić izrada na dnu ekrana za sekciju izrada bude isti kao izradi novu lekciju. Znači ukloni sadašnji i zamijeni ga sa sličicom izradi novu lekciju.

Dopuna (isti dan):

> Samo što ćeš sa te sličice izradi novu lekciju ukloniti onaj plus na zelenom krugu.

## Kako ću znati da je gotovo
- Gumb „Izrada” u donjoj navigaciji ima sličicu s gumba „Nova lekcija” (narančasta kartica), ali **bez plusa i zelenog kruga**.
- Gumb „Nova lekcija” zadržava svoju sličicu s plusom.
- Sadašnja ljubičasta kartica s logotipom više se ne prikazuje u navigaciji.
- Sličica je jasna i veličinom usklađena s ostalim ikonama, u svijetlom i tamnom načinu.
- Naziv „Izrada” ostaje.

## Dodatne napomene
- Izvor: `assets/actions/new-lesson.png`. Treba zasebna inačica bez plusa; dio kartice ispod zelenog kruga mora se uredno dovršiti, a izvorna datoteka ostaje.
- Sadašnja ikona crta se u `lib/ui/app_navigation_icon.dart` (indeks 3); pregledano na `codex/044-056-refinements` @ `71a4acb`.
- Povezano s 007 i 042 (zamjenjuje ikonu izrade iz njih).
- Samo sučelje, bez promjena pohrane.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

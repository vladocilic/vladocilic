---
status: nova          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 050 — Odabir boje: kuglica odmah prati prst

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Kod odabira boje za područje, cjelinu i sekciju, kada odabirem glavnu boju, u tom color pickeru on zapinje. Kad prstom dodirujem, on nikako ga ne mogu odmah uhvatiti i povlačiti po bojama. Molim te, daj napravi da to bude učinkovitije, da čim dodirnem prstom da me slijedi ta kuglica koja ide po boji i da na taj način mogu birati boju.

Dopuna (2026-12-03), doslovno:

> Isto tako za ovu želju želim da se iznad nijanse pokaže ta skala između boja, znači cijeli spektar boja, tako kad povlačim prstom po slajderu za nijansu da odmah vidim na kojoj sam boji.

## Kako ću znati da je gotovo
- Čim dodirnem polje s bojama, kuglica skoči pod prst.
- Dok povlačim, kuglica prati prst bez zapinjanja i boja se mijenja usput, u svim smjerovima.
- Povlačenje po polju ne pomiče prozor ni stranicu ispod njega.
- Iznad slajdera za nijansu vidi se cijeli spektar boja, poravnat sa slajderom, pa pri povlačenju odmah vidim na kojoj sam boji.
- Vrijedi za odabir boje područja, cjeline i lekcije.

## Dodatne napomene
- Korisnik je rekao „sekciju”; Claude to čita kao „lekciju”.
- Polje je u `lib/ui/library_color_dialog.dart`. Povezano s 045.
- Samo sučelje, bez promjena pohrane.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

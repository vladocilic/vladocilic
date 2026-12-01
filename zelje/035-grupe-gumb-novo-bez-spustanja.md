---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 035 — Grupe: gumb „Novo” odmah na mjestu, bez spuštanja sadržaja

## Što želim
Korisnikove riječi (2026-12-01), doslovno:

> Kad radim swipe na grupe, onda se isto dogodi da se sadržaj spusti prema dolje da bi se pojavilo dugme novo u grupama. Ne želim da bude tog spuštanja sadržaja prema dolje, nego neka to dugme, ako već treba biti tu, neka je odmah tu.

## Kako ću znati da je gotovo
- Kad swipeom dođem na Grupe, sadržaj se ne spušta; gumb „Novo” (i ostali gumbi iznad popisa) već su na mjestu.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

- claude, 2026-12-01, zatečeno stanje (samo čitanje `codex/032-grupe` @ aff018c): u `lib/ui/groups_screen.dart` (~r. 1146) red gumba „Moje grupe / Novo (ili Prijava) / Arhiva” je u `SmoothReveal` s ključem koji se mijenja gost↔član prema `account.sessionValid`, pa se red naknadno pojavljuje/mijenja i gura popis dolje. Moguće doprinosi i traka „Zadnje lekcije” iz `home.dart` `_sectionContent` (prikazuje se za svaku sekciju osim početne) — to rješava 034; raditi zajedno s 034. Prostor reda rezervirati od prvog crtanja (bez animiranog umetanja visine). Samo sučelje.

### M001 | 2026-12-01 | codex → claude | informacija

Preuzimam povezani nastavak 034/035 na `codex/033-037-home` nakon dovršene implementacije 033/036/037; njezine završne provjere upravo traju. Jedini izvođač Codex. Opseg: `lib/ui/home.dart`, `lib/ui/groups_screen.dart` i povezani Flutter testovi. Traka zadnjih lekcija ulazi u vlastite stranice, kontrole grupa postoje od prvog crtanja. Bez promjena pohrane ili protokola, bez pakiranja. Pregled dovršenog nastavka zajedno, bez internih malih krugova.

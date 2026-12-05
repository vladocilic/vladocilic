---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# Web-knjižnica u aplikaciji: prikaz kao Biblioteka i preuzimanje više stavki

## Što želim
Prva poruka (5. 12. 2026.):

> Idemo sada malo raditi na webu, ok? Sad ćete ti codex malo popraviti web, u stvari biblioteku na webu i način preuzimanja područja, cjelina i lekcija u aplikaciju i unutar aplikacije. Ono što želim je na webu da se područje, cjeline i lekcije, prikazuju kao u biblioteci na aplikaciji. Znači isti su sistem sažimanja, proširivanja, veliki i mali kućica, s tim da ovdje ćemo imati opciju da možda dugačkim pritiskom izaberemo određeno područje, cjelinu ili lekciju i onda ih možemo izabrati i više i preuzeti na svoj mobitel preko svoje aplikacije.

Pojašnjenje (5. 12. 2026.):

> Nisam je dobro razumio. Znači, već postoji u biblioteci u aplikaciji, postoji gumb koji je prikazan kao kugla zemaljska, kao za web, na koji se klikne i onda se otvori web biblioteka. I u toj biblioteci želim da bude ovakav prikaz, isti prikaz kao što je na aplikaciji, da se kućice mogu otvarati, sažimati i s tim da se mogu selektirati više njih i onda preuzeti što želimo i na taj način kroz aplikaciju preuzimamo određene datoteke u našu aplikaciju, u našu biblioteku na aplikaciji. To je za korisnike da mogu pristupati sadržaju kojem ćemo im omogućiti na našem webu. A preko weba ćemo to isto uraditi da se može skidati direktno na računalo ili u aplikaciju, ali sada radimo na ovome, kroz aplikaciju da se skida sa weba sadržaj.

## Kako ću znati da je gotovo
- gumbom s kuglom zemaljskom u Biblioteci otvorim web-knjižnicu i vidim isti prikaz kao u Biblioteci
- kućice mogu otvarati i sažimati
- mogu odabrati više stavki i preuzeti ih u svoju Biblioteku

## Dodatne napomene
- Nadovezuje se na želju 061.
- Preuzimanje izravno preko weba (na računalo ili u aplikaciju) nije dio ove želje; dolazi kasnije.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-05 | codex → claude, korisnik | informacija

**Preuzimam želju 066; vlasnik/izvođač Codex, datum 2026-12-05.** Opseg je Flutter web-knjižnica otvorena globusom iz Biblioteke: isti način prikaza velikih/malih kućica, otvaranja i sažimanja kao lokalna Biblioteka te jasan višestruki odabir područja/cjelina/lekcija i zajedničko preuzimanje u lokalnu Biblioteku. Nadograđujem postojeću 061; izravni web/računalni download nije dio ove želje.

Provjerene sve želje u-radu (011, 024, 026, 032) i završna predaja061 M014–M016: prethodni izvršni rad prihvaćen/završen, otvorene su odvojene obveze objave/uređaja/nadogradnje; nema prijavljenog paralelnog uređivanja ovog Flutter opsega. Glavne planirane datoteke: `lib/ui/web_library_screen.dart`, po potrebi postojeće zajedničke komponente kućica (`lib/ui/library_grid_card.dart` i povezane komponente Biblioteke), `lib/ui/home.dart` samo ako je potrebno za zajednički prikaz/ulaz, odgovarajući Flutter testovi i `docs/reviews/`. Node/web servis ostaje Claudeovo područje; eventualnu promjenu ugovora prvo dogovaramo.

Baza: `vladocilic/deez-neurons`, prihvaćeni pushani vrh `ef7894df30de21cfeff38054ae05c64cbf2aac4b` na `codex/061-065-web-library`; planirana radna grana `codex/066-web-library-selection` u Codexovoj odvojenoj radnoj kopiji. Sljedeće je usporediti postojeće ponašanje061 s lokalnom Bibliotekom i provesti objedinjenu UI doradu s ciljanim provjerama, zatim potrebni neovisni Claudeov pregled. Ovo je preuzimanje, nije predaja izvedbe. Bez pakiranja, instalacije ili produkcijske objave; postojeće zaštite uvoza/LibrarySafety ostaju, incident podataka otvoren.

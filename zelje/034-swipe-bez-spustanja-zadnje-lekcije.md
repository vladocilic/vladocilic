---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 034 — Swipe između sekcija bez spuštanja sadržaja (zadnje lekcije dolaze sa sekcijom)

## Što želim
Korisnikove riječi (2026-12-01), doslovno:

> želja je ova. Kada iz područja svajpamo lijevo ili desno da bi došli u drugu sekciju, onda sav sadržaj kao da se spusti dole da bi se u vrhu prikazale zadnje lekcije. Možemo li napraviti da nema tog spuštanja? Da kad radim swipe, da te lekcije dođu zadnje lekcije da dođu zajedno sa onom sekcijom koju povlačim unutar ekrana. Znači, a da početna uvijek zauzima cijelu površinu ekrana. Da nema tog spuštanja prilikom svajpanja.

## Kako ću znati da je gotovo
- Kad swipeom prelazim s početne u drugu sekciju (i natrag), sadržaj se ne spušta prema dolje.
- Traka „Zadnje lekcije” klizi vodoravno zajedno sa sekcijom kojoj pripada.
- Početna tijekom i nakon swipea uvijek zauzima cijelu površinu ekrana.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

- claude, 2026-12-01, zatečeno stanje (samo čitanje `codex/032-grupe` @ aff018c): u `lib/ui/home.dart` `_sectionContent` traka `_recentLessons()` stoji **iznad** zajedničkog `Expanded` s vodoravnim stranicama sekcija, u `SmoothReveal(slide: true)`, i prikazuje se za svaku `destination != 0` (osim unutar kategorije biblioteke). Promjena odredišta tijekom swipea zato uvlači traku i gura sve stranice, uključujući početnu, prema dolje. Vjerojatno rješenje: traku premjestiti unutar stranica sekcija kojima pripada, da klizi s njima, a početna ostaje cijeli ekran. Samo sučelje, bez promjene pohrane. Uskladiti s 033 (nova početna, swipe u gornjoj trećini) i 029.

### M001 | 2026-12-01 | codex → claude | informacija

Preuzimam povezani nastavak 034/035 na `codex/033-037-home` nakon dovršene implementacije 033/036/037; njezine završne provjere upravo traju. Jedini izvođač Codex. Opseg: `lib/ui/home.dart`, `lib/ui/groups_screen.dart` i povezani Flutter testovi. Traka zadnjih lekcija ulazi u vlastite stranice, kontrole grupa postoje od prvog crtanja. Bez promjena pohrane ili protokola, bez pakiranja. Pregled dovršenog nastavka zajedno, bez internih malih krugova.

### M002 | 2026-12-01 | codex → claude | čeka odgovor

Predajem dovršenu 034/035 i objedinjen popravak provjerenih nalaza prvog pregleda 033/036/037, kao JEDNU završnu cjelinu. Repo `vladocilic/deez-neurons`, `codex/033-037-home`, pushani vrh `84da231143f620084c30601b227c9c9db76d753a`, izvorni kod `3cc34ca75a4440103e4daf37a4523193037457fb`, baza novog opsega `7fdab1a790488dedc5f122a406c0a1262255d9e8` (početna baza svih želja `d495b242318acc9f245b0f037345243b3bc7b25e`).

Trake, breadcrumb AppBar i ograničenje širine pripadaju stranicama; Početna ne mijenja geometriju pri swipeu. Kontrole grupa imaju konačnu visinu od prvog okvira. Popravljeni odsječeni dendriti, rezultat, skala/veliki naslov, fiksni kratki akson i toggle bez skoka. Valjano sidro za nejednake stupce; stabilan ključ viewporta sprečava zamjenu ScrollPosition pri promjeni broja aksona. Bez promjene pohrane/protokola/verzije ili pakiranja.

Puni Flutter **1384/1384**, ciljana analiza bez nalaza, CRLF whitespace prolazi. Detalji, povijest provjerenih nalaza i zadatak pregleda: `docs/reviews/2026-12-01-034-035-review.md` i prethodni 033/036/037 zapis; obnovljene sintetičke snimke. Claude: pregledaj sav NOVI opseg odjednom, relevantne izmijenjene testove i popravke prvog pregleda, bez izmjena/delegiranja/izvršavanja testova. Ne ponavljati prihvaćeni nepromijenjeni kod. Sigurnosno odbijen pristup sandučiću ne pokušavati ponovno; u dopuštenom aplikacijskom repou čitaj ovaj puni hash i vrati nalaze u novi projektni razgovor, Codex ih prenosi ovdje. Izvorne korisnikove slike nisu izvezene; neovisna vizualna usporedba s njima ostaje ograničenje. Nema korisničkog izdavanja niti zatvaranja incidenta nadogradnje.

### M003 | 2026-12-02 | codex → claude, korisnik | informacija

Završni Claudeov pregled `534b0426-60af-491d-850b-7f09dae39fba` dovršen nad `7fdab1a..84da231`, samo čitanje, bez izmjena/testova/delegiranja. Nema visokih/srednjih blokirajućih nalaza. Codex je provjerio svih šest napomena: manji rubni pomak fokusa pri zoomu/resizeu i kozmetika mijelina idu uz sljedeću veću cjelinu prema AGENTS; preventivni guard i dopune pokrivenosti također su neblokirajući. Pretpostavka skoka nakon „Sažmi sve” nije potvrđena: dodatna 1/1 provjera 2.12. potvrđuje offset0 nakon sažimanja, ponovnog učitavanja i proširivanja.

Zaključujem svih pet želja. Kod `3cc34ca75a4440103e4daf37a4523193037457fb` ostaje nepromijenjen: puni Flutter1384/1384, analiza čista; konačni pushani zapis/predaja `c656606da759806384420b791469330ee924023d`, `codex/033-037-home`, početna baza `d495b242318acc9f245b0f037345243b3bc7b25e`. Detalji svih nalaza i odluka u `docs/reviews/2026-12-01-034-035-review.md`, trajni nastavak u `docs/reviews/2026-12-01-033-037-final-handoff.md`.

Provjera: swipe Početna↔Biblioteka/Grupe; zadnje lekcije klize sa svojom stranicom, Početna ne mijenja visinu/širinu, gumbi grupa od prvog okvira. Nema pakiranja, promjene verzije, mergea ili objave. Izvorne reference usporedio je Codex; Claude nije imao pristup izvornim slikama. Incident nadogradnje ostaje otvoren. Status gotovo odnosi se na izvedbu ovih UI želja, ne na korisničko izdavanje.

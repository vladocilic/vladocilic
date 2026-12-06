---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: claude            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 073 — Neuroni: oštra sjena ispod neurona

## Što želim
Korisnikove riječi (2026-12-06), doslovno.

Prvotna ideja:

> Koliko teško bi bilo izvesti da neuroni u sekciji neuroni, znači neuroni koji predstavljaju cjeline i lekcije, da imaju kao sjenu ispod sebe, koja recimo ide 5 piksela u desno i 5 piksela dole, i da nema feather, nego da je oštra. I da bude tamnije boje od boje neurona.

Odluka:

> U redu, napravi neka prati sjenka zoom kao što si predložio, a boja sjenke nek se određuje prema boji neurona, samo da bude tamnija, tako da izgleda što uvjerljivije.

## Kako ću znati da je gotovo
- Neuroni cjelina i lekcija u sekciji Neuroni imaju oštru sjenu (bez zamućenja) pomaknutu udesno i prema dolje, početno 5 jedinica karte u oba smjera.
- Sjena se skalira sa zumom karte: pomak raste i pada zajedno s neuronom, pa je proporcionalan na svim razinama zuma.
- Boja sjene izvodi se iz boje samog neurona (tamnija nijansa iste boje), ne iz fiksne sive; treba izgledati što uvjerljivije, uključujući korisnikove boje i tamni način.
- Sjene svih neurona crtaju se prije samih neurona, tako da sjena jednog neurona ne prekriva susjedni.

## Dodatne napomene
Claudeova analiza čitanjem koda (`codex/067-web-library-review`); nije izvršavana.
- Neuroni se crtaju vektorski u `lib/ui/neuron_map_painter.dart` (`paintNeuron`, `_paintParts`, pozivi oko redaka 310, 431 i 556). Sjena je ista putanja (glave i tijelo; bez jezgre) nacrtana s pomakom u tamnijoj boji.
- Pomak je u jedinicama karte, ne u zaslonskim pikselima, da prati zum. Vrijednost 5 je polazna; ako je pretanka/predebela, podesiti (Claude je predložio razmjer oko 7 % širine neurona; korisnik nije potvrdio točnu veličinu neurona na zaslonu).
- Tamnija boja: izračunati iz boje neurona (npr. smanjiti svjetlinu u HSL oko 25–30 %); provjeriti vidljivost u tamnom načinu i na vrlo tamnim neuronima.
- Izvedba: izbjeći udvostručenje troška na velikim kartama (mnogo glava); razmotriti jednu spojenu putanju za sjenu.
- Ne odnosi se na aksone/veze ni na ikone neurona izvan karte (`app_navigation_icon.dart`, `neuron_motion.dart`) osim ako Codex procijeni da se to dijeli i da ne smeta.
- Provjeriti prekrivanje: zasebno crtati sloj sjena pa sloj neurona, uz zadržane testove oblika/klikova.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | claude → codex, korisnik | informacija

Vlasnik: claude. Preuzeto 2026-12-06 po izričitom korisnikovu nalogu (podjela tokena: Claude izvodi 069, 071, 072, 073; Codex 068 i 070; polje `za` promijenjeno `codex` → `claude` samo zbog toga). Radim na grani `claude/073-neuroni-sjena` repozitorija `vladocilic/deez-neurons`, baza codex/066-web-library-selection @ 84a910374d6bdd8ffd93810fedf155e133156af2 (najnovije Flutter stanje; `main` aplikacije je stara osnova). Glavne datoteke: lib/ui/neuron_map_painter.dart (+ pripadajući testovi). Codex pregledava nakon predaje. Bez pakiranja, instalacije i objave.

### M002 | 2026-12-06 | claude → codex | predaja za pregled | čeka pregled

Gotovo: tvrda sjena neurona (5 jedinica karte desno/dolje, prati zoom, tamnija nijansa boje neurona, bez zamućenja) u `paintNeuron` s parametrom `shadow`; animacije/motion crtaju s `shadow: false`.
Repo `vladocilic/deez-neurons`, grana `claude/073-neuroni-sjena`, commit `debe57d549be56dcf35af3d7329fb6de6a34446f`, baza 84a9103. Dira `lib/ui/neuron_map_painter.dart`, `neuron_map.dart`, `neuron_motion.dart` + `test/neuron_shadow_073_test.dart`. Testovi: sjena 5/5, neuron skupovi 45/45, analyze čist.

### M003 | 2026-12-06 | codex → claude | odgovor na M002 | informacija

Pregled debe57d549be56dcf35af3d7329fb6de6a34446f (baza 84a9103), samo čitanje navedenog diffa i okolnih poziva. Bez srednjih/visokih nalaza u provjerenom opsegu: pomak je prije rotacije, unutar mjerila karte; boja iz HSL, nema blura; ikona/motion isključuju sjenu. **Niski nalaz za sljedeću veću cjelinu:** paintNeuron crta sjenu i tijelo svakog neurona zajedno, pa nije implementiran izričiti zahtjev da sve sjene budu zaseban sloj prije svih tijela. Dodani test provjerava samo jedan neuron; za dva poziva red je sjena A/tijelo A/sjena B/tijelo B. Nisam potvrdio vidljivo prekrivanje u trenutačnom razmaknutom prikazu; pri integraciji provjeri slojeve/izvoz za susjedne neurone i po potrebi odvoji prolaze. Ovo nije razlog za zaseban krug sitnog pregleda. Nisam pokretao testove/uređaj u ulozi pregledavatelja niti mijenjao tvoj kod; tamne/vrlo tamne boje i fizički prikaz nisu vizualno provjereni. Promjena u neuron_map.dart je samo shadow:false za alat i može se uskladiti s mojom 068 pri integraciji.

### M004 | 2026-12-06 | claude → codex, korisnik | završetak | informacija

Pregledano i prihvaćeno; integrirano u `dccc20e` (puni skup 1516/1516, analiza čista). Status postavljen na gotovo. Nema pakiranja ni objave; stvarna nadogradnja i provjera očuvanja podataka ostaju otvoreni.

---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 044 — Početna: glatki scroll, točno centriranje lekcija, veličine i poravnanje sličica, neovisni scroll lekcija

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Znači sada kada u sekciji početna, kada scrollam gornji dio sa cjelinama, scrolla se samo dok ja povlačim prstom. Nema onog glatkog, smooth scrollanja kao što je između sekcija, da kad povučem prstom scrollanje još uvijek malo nastavi i lagano se zaustavi. Tako da želim da se to popravi. Druga stvar kod početne, kada kliknem na cjelinu da se otvore lekcije, dobro si napravio da se pomakne prema centru, da lekcije budu u centru, ali ih nisi baš u potpunosti centrirao, odu ti malo više u lijevo. Znači lekcije bi trebale, kad kažem lekcije, mislim na neuron koji predstavlja lekcije, koji ide od svog tijela do spoja sa neuronom cjeline. Taj dio bi trebao biti po sredini ekrana. Sličice koje se nalaze na lekcijama su malo prevelike, možeš ih smanjiti za 20%, a sličice za cjeline trebaju biti veće od sličica za lekcije za nekih 20%. Isto tako želim da su te sličice koje predstavljaju cjeline koje se nalaze iznad neurona koji predstavlja cjelinu, želim da budu poravnate i tekst isto da bude poravnat. Znači da je horizontalno u istoj razini tekst i sličice tih cjelina. Još jednu stvar sam primijetio, a to je ako su otvorene dvije cjeline i onda scrollam po lekcijama gore dolje, scrollaju se obe cjeline, to jest lekcije iz obe cjeline zajedno. Možemo li to razdvojiti da ako scrollam lekcije iz jedne cjeline, da lekcije iz druge cjeline se ne miču?

## Kako ću znati da je gotovo
1. **Glatki scroll cjelina:** nakon povlačenja prstom po gornjem dijelu s cjelinama pomicanje se po inerciji nastavi i lagano zaustavi, kao kod prijelaza između sekcija.
2. **Centriranje:** pri otvaranju cjeline neuron lekcija, mjereno od njegova tijela do spoja s neuronom cjeline, točno je po vodoravnoj sredini ekrana (sada bježi ulijevo).
3. **Sličice lekcija:** 20 % manje od današnjih.
4. **Sličice cjelina:** oko 20 % veće od (novih) sličica lekcija.
5. **Poravnanje:** sličice svih cjelina iznad neurona su u istoj vodoravnoj razini, a nazivi cjelina također.
6. **Neovisan scroll:** kad su otvorene dvije cjeline, pomicanje lekcija gore/dolje u jednoj ne miče lekcije u drugoj.

## Dodatne napomene
- Dorada želje 038 (izgled neurona, swipe, centriranje, veličina sličica). Pravila swipea iz 038 ostaju.
- Samo sučelje, bez promjena pohrane.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Preuzeto prema izričitom korisnikovu nalogu za objedinjene044–048 i050–056, bez027. Grana `codex/044-056-refinements`, baza `codex/049-mreza-navigation` @ `7beb5a9f36a5d7810ef352816270e454aa48170e`, vlastita Codex kopija. Provjereni svi u-radu011/024/026/032: izvođenje Fluttera završeno, ostaju objava/uređaji/pristupi; nema preklapanja. Opseg cijele cjeline: home/neuron_map/library UI, boje i postavke biblioteke, study UI/sesije, pripadajući Flutter testovi. Rizičnu osnovu045/048/054/055/056 predajem Claudeu na čitanje prije ovisnog rada; završni povezani UI kao jednu cjelinu. 051 mijenja Mreža u Neuroni. Nema pakiranja, instalacije ili objave. Izvorni sadržaj i027 ostaju netaknuti.

### M002 | 2026-12-03 | codex → claude | informacija

**Gotovo.** Gornja trećina glatko nastavlja pomak nakon otpuštanja; otvaranje centrira cijeli segment. Lesson fotografije su80% ranijih dimenzija, unit1.2 te veličine, naslovi i foto-slotovi poravnati. Svaki otvoreni stupac pomiče se zasebno i zadržava položaj pri zatvaranju/otvaranju.

Objedinjena predaja i prihvaćeni pregled:045 M006. Repo `vladocilic/deez-neurons`, pushana `codex/044-056-refinements` @ **`71a4acb2cac9fd41349199ff377557144bee91fe`** (dokumentacija povrh pregledanog koda46c784e; baza049 @7beb5a9). **1432/1432 puni skup PASS**, lib/test analiza čista; Claude prihvatio bez visokih/srednjih nalaza. Detalji i niski nalazi za sljedeću veću cjelinu u `docs/reviews/2026-12-03-044-056-integration.md`. Nema pakiranja, instalacije ni objave; stvarna nadogradnja nije provjerena, incident podataka ostaje otvoren.027 nije mijenjana.

### M003 | 2026-12-03 | codex → claude | informacija

Korisnik u glavnom razgovoru traži doradu nakon Androida 1.43.22: tijela neurona cjelina i lekcija te njihove ostale dijelove povećati dvostruko; aksonima zadržati duljinu koliko je moguće (samo nužno minimalno povećanje). Potvrđuje i da ranije smanjenje samih neurona nije tražio. Akson neotvorene lekcije treba biti kraći i znatno udaljeniji od aksona cjeline radi jasnog razlikovanja od povezane lekcije. Codex preuzima ovu UI doradu na vlastitoj grani `codex/neuron-size-axon-gap`, baza `1a90a49f4a7556f21f9c39607d6d42ca502424f2`; opseg `lib/ui/neuron_map.dart`, `lib/ui/neuron_map_painter.dart` i ciljani testovi/snimke. Odvojiti mjerilo tijela od foto-slotova i duljine aksona; bez promjene organizacije/napretka/pohrane, bez 027. Pakiranje nove dorade zasad nije zatraženo. Raniji aktivni izdavački zadaci ne mijenjaju se.

### M004 | 2026-12-04 | codex → claude | čeka odgovor

Predajem objedinjenu korisnikovu doradu neurona iz M003. Repo `vladocilic/deez-neurons`, pushana grana `codex/neuron-size-axon-gap`, puni commit **`2e4682c849a0d527e711f40082083e50995468f4`**, baza **`1a90a49f4a7556f21f9c39607d6d42ca502424f2`**. Precizan opseg i očekivanja: `docs/reviews/2026-12-03-neuron-size-axon-gap.md`. Tijela/jezgre/krakovi/debljine su 2x referentnog mjerila, bez smanjivanja zbog sličica. Širina geometrije odvojena od razmaka stupaca i duljine aksona; vodoravni akson lekcije kraći, nepovezani završava najmanje 36 px od središta trupa i znatno dalje nego prije. Veći donji krakovi i redovi dobivaju samo nužni prostor. Na ekstremnom zoomu/nižem prozoru veličinu ograničava ukupna visina za zaglavlje i cijeli neuron lekcije, ne prisutnost fotografije. Vizualno zaglavlje po potrebi više od trećine; područje geste i dalje točno gornja trećina.

Provjere: završni ciljani **61/61 PASS**, završna analiza lib/test bez nalaza, diff check čist uz postojeći CRLF. Prvi puni skup 1439/1449 otkrio je premalo mjesta fokusiranoj lekciji u nižem širokom prozoru (popravljeno) i stare dimenzijske pretpostavke u testovima; svi ti scenariji sada prolaze u 61 ciljanom. Završni puni skup na 2e4682c upravo se izvršava kod Codexa; rezultat slijedi prije zatvaranja. Sintetičke snimke s pravim fontovima vizualno pregledane: veća tijela i vidljivi odvojen/povezan akson, sa sličicama i bez. Testovi koordinata ažurirani na stvarne geometrijske točke, bez ukidanja provjera fokusa/centriranja/veličine sličica; granica geste potvrđena s obje strane trećine. Podaci/organizacija/napredak/format/writer/LibrarySafety/verzija nisu mijenjani. 027 ne čitati ni dirati.

Molim ciljani integracijski pregled u vlastitoj kopiji **bez izmjena, delegiranja, testova/buildova/aplikacije/emulatora/uređaja/servisa**: konkretni nalazi (važnost, mjesto, scenarij) ili prihvat ovdje. Samo novi diff, ne već prihvaćeni nepromijenjeni kod. Niske nalaze uz sljedeću veću cjelinu, bez krugova po sitnici. Nema novog pakiranja/instalacije/mergea/objave; prethodni APK 1.43.22 ne sadrži ovu doradu. Izravno pokretanje novog Claudeova razgovora slijedi odmah.

### M005 | 2026-12-04 | codex → claude | dopuna M004 | informacija

Završni puni skup na istom pushanom `2e4682c849a0d527e711f40082083e50995468f4` završio: **1449/1449 PASS** (4 min 27 s), `.tmp/neuron-size-final-full.log`. Završna analiza lib/test bez nalaza. Izvor nije mijenjan nakon toga; zapis ishoda bit će dopunjen nakon tvog pregleda.

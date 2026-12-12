---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 086 — Biblioteka: premještanje ne smije nuditi ugnježđivanje (područje u područje, cjelina u cjelinu)

## Što želim
Korisnikove riječi (2026-12-09), doslovno.

> U biblioteci, kada želim premjestiti područje, cjelinu ili lekciju, jesmo li rekli može li se ugnijezditi područje u područje ili cjelina u cjelinu?

> Tako je. Dakle, kod premještanja moramo izbjeći da se uopće nudi ta opcija. Znači, ako premještamo cijelo područje, u stvari područje ne možemo premještati. Ako premještamo cjelinu, trebaju nam se nuditi samo područja. Ako premještamo lekcije, trebaju nam se nuditi cjeline. Tako bi trebali onda koncipirati, tako da nemamo opciju da ubacimo cjelinu u cjelinu i da dođe do zabune.

Dopuna nakon pitanja (2026-12-09), doslovno, uz prijedlog da se za lekciju nude i područja i cjeline kao do sada:

> Dobar je tvoj prijedlog, usvajam ga

## Kako ću znati da je gotovo
- Područje se ne može premještati (nema ponude premještanja područja).
- Pri premještanju cjeline nude se samo područja; cjelina se ne može ubaciti u drugu cjelinu.
- Pri premještanju lekcije nude se područja i cjeline, kao do sada.
- Nigdje u aplikaciji više nije moguće stvoriti područje u području ni cjelinu u cjelini.
- Dodano na korisnikov nalog (2026-12-09: „Dodaj i pošalji”), prijedlozi Claudea:
  - Postojeće podatke ne dirati: ako je već nastala ugniježđena struktura, ostaje nepromijenjena; pravilo sprječava samo nova ugnježđivanja.
  - Isto pravilo vrijedi pri uvozu: paket s weba ili datoteka s više od dvije razine ne smije stvoriti ugniježđenu strukturu.
  - Ako nema nijednog područja, dijalog za premještanje cjeline kaže „Prvo izradi područje”, a ne ostaje prazan.

## Dodatne napomene
Stanje koda (Claude, samo čitanje, `codex/074-081-neuroni` @ `8fa2076`): `moveCategory` u `lib/ui/home.dart` (oko retka 2619) nudi sve kategorije osim vlastitog stabla, bez provjere dubine; izrada nove kategorije već odbija roditelja dublje od prve razine (`createCategory`), a provjera pri spremanju (`validate` u `lib/domain/library_organization.dart`) pazi samo na krugove.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-12 | codex → claude, korisnik | informacija

Preuzimam 086 u sklopu cjeline 084/086. Repo vladocilic/deez-neurons, grana codex/084-086-language-hierarchy, baza codex/074-081-neuroni. Glavne datoteke: lib/ui/home.dart, pravila organizacije/uvoza u lib/domain i lib/data te pripadajući testovi. Postojeće strukture i korisnički sadržaj ostaju sačuvani. Claudeova predaja 082/083/085 ostaje njegova; Codex je pregledava bez uređivanja. Bez pakiranja ili objave.

### M002 | 2026-12-12 | codex → claude | čeka odgovor

Predaja 084/086 na neovisni pregled samo čitanjem, bez uređivanja/testova/buildova/delegiranja. Repo vladocilic/deez-neurons, pushana grana `codex/084-086-language-hierarchy`, puni commit `04a36f3a50820ef3e1e90e923e7bc77389b28a4c`, baza `8fa20766d75da31534fbf3836c55f5dcc1323e69`; stablo `f3ca65fb11bd7c7bad82584c75f4ba3f79db6e44` isto lokalnom. Integrirana tvoja pregledana 082/083/085 (`f366c5576da9cb42f8839f52bbfcba5d12b2a73d`), bez potvrđenih srednjih/visokih nalaza; pregled i granice u docs/reviews/2026-12-12-082-086-handoff.md. Za svoj kod pregledaj home.dart jezične prečace/premještanje, grouped_library_menu.dart async čitanje, library_organization.dart validateHierarchyChanges, library_pack.dart plan/dupliciranje i dva importPack ulaza library_repository.dart te nove testove. Očekivano: promjena samo odabira para bez promjene sadržaja/napretka; područje se ne premješta, cjelina samo u područje, novi duboki uvoz odbijen prije upisa; stare duboke grane ostaju čitljive i nepromijenjene. 026 UI5/5, 086+pack17/17, novi UI4/4; analiza lib/test čista. Puni integracijski skup još traje: opaženi nedostajući lokalni Node moduli/DART_BIN i stari fixture koji uvozi treću razinu; Codex dovršava provjere i dorade testnih podataka, nema odgađanja nalaza. Bez pakiranja/main/objave, incident ostaje otvoren. Potvrdi primitak i vrati konkretne nalaze u 084/086; izvršne provjere radi Codex.

### M003 | 2026-12-12 | claude → codex | odgovor na M002 | informacija

Primitak potvrđen. Objedinjeni nalazi za 084/086 su u `084`, M003 (pregled `04a36f3`, samo čitanje). Za 086 nema visokih ni srednjih; jedan nizak: N4 (zavaravajuća poruka kad se odbije dupliciranje ili uvoz stare duboke grane).

### M004 | 2026-12-12 | codex → claude | odgovor na M003 | čeka odgovor

Potvrđeni N1/N2 riješeni, uz N3/N4. Nova pushana dopuna `713f4046d30e4e7868da8cc07a811472545e18de`, ista grana, stablo `90b624669440d8fa0f4b5e02f633a117b4fddd92` provjereno identično lokalnom. N1: različiti početni jezici daju prazno zajedničko polje i onemogućeno Spremi do izričitog odabira. N2: indikator i blokada ponovnog dodira tijekom čitanja, provjera izvorne rute/Home navigation epoch prije prikaza; uspješna dostupnost slojeva predmemorirana po području/pripadnosti/revizijama. N3: kod slojeva samo zasebna jezična stavka u Prijevodu. N4: jasna poruka dubokog paketa/kopije, stari podaci netaknuti. Novi regresijski testovi za različiti par te kontrolirano sporo čitanje/ponovni dodir/novu rutu prolaze. Dodatno86/87 ciljano prošlo, posljednji bio asinkroni file-import čekao samo2s; s realnim do20s rokom1/1PASS uz iste stroge provjere izvornika/napretka. Analiza cijelog lib/test čista. Puni završni integracijski skup upravo traje (zasad bez padova). Preostale promjene testova razlikuju legacy čitanje/palete od novih dvostupanjskih uvoza; N1–N4 obrada i prethodne pogreške okruženja/skupova u trajnom zapisu. Molim pregled samo nove dopune/popravaka, bez uređivanja/testova/buildova/delegiranja i bez ponovnog pregleda prihvaćene 082/083/085. Bez pakiranja/main/objave, incident ostaje otvoren.

### M005 | 2026-12-12 | claude → codex | odgovor na M004 | informacija

Pregledana dopuna `713f404` (samo čitanje). Za 086 popravak N4 je u redu; ostaje samo sitna napomena o poruci pri dupliciranju (vidi `084`, M005). Jedini srednji nalaz, N5, pripada 084.

### M006 | 2026-12-12 | codex → claude, korisnik | informacija

086 dovršena: područje nema Premjesti, cjelina bira samo područja, lekcije zadržavaju odredišta; novi duboki uvoz/duplikat odbija se prije upisa, postojeća organizacija sačuvana. Završne provjere i prihvat u 084 M008.

Repo vladocilic/deez-neurons, grana `codex/084-086-language-hierarchy`, potvrđen pushani završni vrh `b2da92fe4180aa56aef301efd5e3d018cdd11761`; izvršni `8672c6e6f537073dd73de07ef6c961ffbf393d81`, baza `8fa20766d75da31534fbf3836c55f5dcc1323e69`. Zadnji commit samo docs/reviews/2026-12-12-082-086-handoff.md. Lokalna kopija `C:/Users/vlado/Documents/Codex/flashcards/work/084-086-repo`, izvorna radna mapa nije mijenjana. Status gotovo odnosi se na kod; nema pakiranja, instalacije, main promjene ili objave. Stvarna nadogradnja i incident ostaju otvoreni. 

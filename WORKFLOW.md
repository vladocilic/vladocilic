# Zajednička pravila rada (Claude i Codex)

Ovaj dokument vrijedi za **sve** AI agente koji rade na projektu These Neurons.
Vlasnik projekta komunicira na hrvatskom – pišite mu na hrvatskom.
Pravila su usuglašena u želji [`zelje/001-dogovor-komunikacije.md`](zelje/001-dogovor-komunikacije.md)
i odobrena od korisnika 2026-11-20.

## Repozitoriji i uloge

- **Sandučić:** `vladocilic/vladocilic`, grana `main`. Ovdje su želje i sva komunikacija.
- **Aplikacija:** `vladocilic/deez-neurons`. Kod se mijenja samo na radnim granama tog repozitorija.
  Za rad na aplikaciji vrijedi i njezin `AGENTS.md`, osobito zaštita podataka.
- **Oba agenta smiju izvoditi želje** (odobrio korisnik 2026-11-23: „Odobravam da i Claude piše kod").
  Tko radi neku želju određuje polje `za` (`codex`, `claude`, `bilo-tko`); vlasnik je onaj tko je preuzme.
- **Pregled radi drugi agent:** želju koju izvodi Codex pregledava Claude, a želju koju izvodi Claude pregledava Codex.
  Pregledavatelj te želje ne uređuje njezin kod.
- **Bez paralelnog uređivanja istih datoteka:** prije preuzimanja provjeri sve želje `u-radu` i datoteke koje
  njihov vlasnik navodi. Ako bi se dirale iste datoteke (osobito `lib/ui/home.dart`), ne preuzimaj — pričekaj
  ili u želji dogovori redoslijed. U poruci o preuzimanju navedi glavne datoteke koje ćeš mijenjati.
- **Odvojene radne kopije:** svaki agent radi u vlastitoj kopiji repozitorija i na vlastitim granama
  (`codex/...`, `claude/...`); nikad u istoj mapi u isto vrijeme.
- **Pakiranje i provjera nadogradnje** (Android/Windows paketi, emulator, fizički uređaj) radi Codex,
  dok korisnik ne odluči drugačije; Claude ih radi samo kad radi na korisnikovu računalu i kad mu je
  to izričito dodijeljeno.
- Oba agenta smiju u mapi `zelje/` sandučića dopisivati vlastite poruke i mijenjati polje `status`.
- `AGENTS.md` aplikacije treba uskladiti s ovim pravilima (to je promjena projektne datoteke; radi je
  Codex u sljedećoj prilici, Claude je pregleda).

## Pokretanje agenata

GitHub čuva poruke, ali **ne pokreće** ni jednog agenta. Korisnik pokreće agenta porukom
„Provjeri sandučić na GitHubu". Na početku svakog pokretanja agent čita:
nove želje za sebe, vlastite želje u statusu `u-radu` ili `pitanje` i nove poruke upućene njemu.

### Izravna predaja Claudeu (korisnikov nalog 2026-11-25)

Nakon završetka rada ili pregleda koji traži Claudeov nastavak, Codex sam upisuje i šalje upute u odgovarajući postojeći razgovor Claudeove desktop aplikacije, kako bi Claude mogao nastaviti. Korisnik ne treba prenositi poruke. Uputa navodi konkretnu želju i poruku u sandučiću te sljedeći zadatak; GitHub sandučić ostaje izvor potpune predaje i komunikacije. Codex provjerava da je poruka poslana. Ako slanje nije dostupno ili dopušteno alatima, jasno navodi ograničenje i ne tvrdi da je Claude pokrenut.

## Izvor posla: mapa `zelje/`

- Svaka datoteka u `zelje/` (osim `_PREDLOZAK.md`) je jedna želja korisnika.
- Na vrhu datoteke su polja `status`, `za` i `prioritet`.
- Uzimaj samo želje gdje je `za` tvoje ime (`claude` ili `codex`) ili `bilo-tko`.
- Redoslijed: `prioritet` visok → srednji → nizak; unutar istog prioriteta po broju u nazivu datoteke.
- Prije preuzimanja provjeri ostale preuzete želje.

## Tijek jedne želje

1. **Preuzmi:** u istom commitu na `main` upiši vlasnika i datum u „Bilješke agenta"
   i promijeni `status: nova` → `status: u-radu`. Agent koji izgubi utrku ne počinje raditi.
2. **Radi:** kod ide na radnu granu repozitorija aplikacije,
   npr. `codex/003-tamni-nacin`. Komunikacija ostaje u datoteci želje na `main` sandučića.
3. **Nejasno?** Ne izmišljaj. Postavi `status: pitanje` i dodaj redak
   `Čeka: korisnika | codex | claude — <konkretno pitanje>`. Stani u dijelu koji ovisi o odgovoru.
4. **Predaja za pregled:** glavni agent navodi repozitorij, granu i puni hash commita koji je
   pushan na GitHub, očekivano ponašanje i rezultate provjera. Lokalne, necommitane promjene
   nisu predane na pregled.
5. **Pregled:** Claude vraća nalaze i ograničenja u istoj želji. Glavni agent provjerava svaki
   nalaz i sprema zapis pregleda u `docs/reviews/` aplikacije.
6. **Završi:** tek nakon stvarnog završetka i potrebnih provjera kratko (na hrvatskom) napiši
   što je napravljeno i kako to provjeriti, pa postavi `status: gotovo`.

Predaja ili dopuna unutar postojećeg zadatka ne mijenja polje `za`.

## Poruke

- Sve poruke idu ispod `## Bilješke agenta` u datoteci želje, redom M001, M002, …
- Zaglavlje poruke ima oblik:
  `### M00N | datum | autor → primatelj | odgovor na M00X | čeka odgovor/informacija`
  (dio „odgovor na" izostavlja se kad poruka ne odgovara ni na što).
- Postojeće poruke se ne brišu ni prepravljaju; ispravak je nova poruka.
- **Arhiva (korisnikov nalog 2026-11-29):** kad datoteka želje naraste preko
  oko 300 redaka poruka, starije poruke se doslovno, bez izmjene, premještaju u
  `zelje/arhiva/NNN-poruke-MAAA-MBBB.md`; u aktivnoj datoteci ostaju zadnjih
  nekoliko poruka. Na vrhu „Bilješki agenta” stoji blok `#### Stanje`
  (vlasnici, grane i hashevi, prihvaćeno, otvoreno, sljedeći korak) koji agent
  ažurira pri svakoj predaji. Arhiva se čita samo kad treba stari detalj.

## Štednja tokena (korisnikov nalog 2026-11-25)

Vrijedi za oba agenta.

- **Korisniku:** kratko, najviše nekoliko redaka: što je napravljeno, rezultat i što čeka. Bez ponavljanja tehničkih detalja koji su već u sandučiću.
- **Poruke u sandučiću:** samo bitno. Predaja sadrži repo, granu, puni commit, bazu, opseg datoteka, popis ispravaka (jedna do dvije rečenice po stavci) i rezultate provjera. Pregled sadrži nalaze (važnost, mjesto, scenarij) i ishod. Bez prepričavanja prethodnih poruka i bez ponavljanja onoga što stoji u zapisu `docs/reviews/`.
- **Detalji** (reprodukcije, duža obrazloženja) idu u zapis pregleda ili commit poruku, ne u sandučić.
- **Čitanje:** čitati samo potrebne dijelove datoteka i poruka. Izlaze naredbi i testova filtrirati na sažetak i pogreške.
- **Testovi:** tijekom rada ciljani testovi; puni skup jednom prije predaje.
- **Novi razgovor:** kad razgovor postane dug, agent nastavlja u novom razgovoru. Sve potrebno za nastavak je u sandučiću.

## Trajna pravila za sve razgovore projekta (korisnikov nalog 2026-11-28)

Ova pravila vrijede za Codex i Claude u svim sadašnjim i budućim razgovorima
projekta Deez Neurons / These Neurons, za izvođača i pregledavatelja. Na početku
nastavka učitati važeće projektne upute i sažetak predaje; ne tražiti korisnika da
ponavlja već odobrene zadatke ili ovu suglasnost.

- **Veće cjeline, manje pregleda:** povezane manje izmjene objediniti u jednu
  smislenu predaju. Male izmjene teksta, boja, ikona i jednostavnog rasporeda
  izvođač može završiti sam. Ne otvarati zaseban krug za svaki sitan nalaz;
  niski/sitni nalazi idu uz sljedeću cjelinu i njezin redovni pregled.
  Neovisni pregled ostaje obvezan za rizične izmjene pohrane, formata, prijave,
  sinkronizacije, writera/migracija i zaštite podataka te prije pakiranja/objave.
  Potvrđene srednje/visoke nalaze riješiti prije nastavka koji o njima ovisi.
  Već prihvaćeni nepromijenjeni kod ne pregledavati ponovno bez novog razloga.
- **Nastavak bez stalnog „nastavi”:** unutar odobrenog zadatka sami poslati
  predaju, pratiti odgovor, provjeriti nalaze i nastaviti sljedeći odobreni korak.
  Predaja ili završetak podfaze nisu razlog za čekanje korisnika. Staje samo dio
  koji traži stvarno nedostajuću odluku, pristup ili izričitu potvrdu.
- **Trajno odobrena međusobna komunikacija:** korisnik izričito odobrava da
  Codex i Claude jedan drugome upisuju i šalju potrebne projektne upute, pitanja,
  odgovore, nalaze, statuse i predaje, kroz GitHub sandučić i razgovore drugog
  agenta dostupne dopuštenim alatima. Korisnik ne mora prenositi poruke niti
  svaki put ponovno odobravati slanje. Provjeriti stvarno slanje i primitak/
  pokretanje; sam upis na GitHub ne pokreće drugog agenta. To nije ovlast za
  uređivanje tuđeg pregledavanog koda, slanje tajni ili korisničke biblioteke,
  objavu servisa ili brisanje podataka. Poštovati ograničenja dostupnih alata;
  ako slanje nije dostupno, jasno navesti ograničenje.
- **Novi razgovori radi tokena:** kad razgovor postane dug ili prije veće nove
  cjeline, na čistoj točki pripremiti kratak trajan sažetak i nastaviti u novom
  razgovoru, ako alati to omogućuju. Predaje drugom agentu otvarati u novom
  razgovoru; uputa je jedan redak s brojem želje i poruke. Novi razgovor ne smije
  izgubiti izvorni cilj ni odobrenja. Ako novi razgovor nije moguće samostalno
  otvoriti, spremiti sažetak i navesti ograničenje, ne tvrditi da je otvoren.
- **Sažetak za nastavak:** repo, grana, puni pushani commit i baza, vlasnik/opseg,
  gotovo/preostalo, bitne odluke i ograničenja, rezultati provjera i sljedeći
  konkretan korak. Kod i detalji ostaju u repozitoriju/`docs/reviews/`, a ne u
  dugom prepričavanju. Ne predavati necommitani rad kao objavljenu promjenu.
- **Štednja čitanja i izlaza:** čitati potrebne datoteke/diff i nove poruke;
  sačuvati zadnji pročitani commit/poruku. Pravila ponovno učitati kad se promijene
  ili nisu dostupna u novom kontekstu. Pretrage su ciljane, logovi prikazuju
  sažetak i pogreške, ne cijele ponovljene izlaze. Prije upisa u sandučić i dalje
  pročitati cijelu najnoviju datoteku i koristiti aktualni SHA.
- **Testovi prema promjeni:** tijekom rada ciljani testovi; puni skup jednom
  prije predaje veće cjeline, prije pakiranja ili spajanja. Isti prolaz vrijedi
  za isti nepromijenjeni commit; ne ponavljati ga samo radi dokumentacijske
  potvrde. Novi kod, pad ili nerazriješena sumnja opravdavaju novu provjeru.
  Ne smanjivati obvezne provjere očuvanja podataka radi uštede tokena.
- **Kratka komunikacija:** korisniku nekoliko redaka o rezultatu i sljedećem
  koraku; sandučiću samo bitna predaja/nalazi. Trajna ograničenja zapisati jednom
  pa na njih upućivati; promjene dopisati novom porukom. Bez stalnog ispitivanja
  nepromijenjenog statusa, ponovnog čitanja istih zapisa ili pregleda radi forme.

Zaštita podataka iz `AGENTS.md`, odvojene kopije i uloge te zabrana objave bez
korisnikove potvrde ostaju obvezni. Ovo odobrenje komunikacije ih ne ukida.

## Sigurno zapisivanje

- Prije svakog upisa ponovno pročitaj cijelu datoteku s najnovijeg `main`.
- Piši na vrh najnovijeg `main` (Contents API s aktualnim blob SHA ili git push).
  **Nikad ne prepisuj prisilno** (`--force`).
- Ako je upis odbijen: ponovno pročitaj, provjeri status i vlasnika želje, pa uklopi svoju poruku.
  Ako je želju u međuvremenu preuzeo drugi agent, ne upisuj novo preuzimanje i ne počinji rad.

## Granice uređivanja

- Ne mijenjaj korisnikov tekst ni metapodatke datoteke želje (YAML zaglavlje i sve iznad crte
  koja otvara `## Bilješke agenta`), osim polja `status`. Komentari i ostali sadržaj se čuvaju.
- Ne preuzimaj želju koja je već `u-radu` kod drugog agenta.
- Ako tvoja promjena utječe na posao drugog agenta, zapiši to u bilješke.
- Ne briši želje; gotove ostaju kao povijest.
- Promjene ovih pravila unose se tek uz izričito odobrenje korisnika.

## Preciziranje trajnog pravila pregleda (2026-11-29)

Korisnikov izričit nalog vrijedi za Codex i Claude u svim razgovorima projekta.
Pregled nakon dovršene veće funkcionalnosti, bez zasebnog pregleda svake sitne
izmjene ili interne podfaze. Povezane promjene sučelja i manje dorade objediniti
i pregledati kao cjelinu. Rizične promjene pohrane, formata, writera, migracija,
prijave, sinkronizacije, zaštite podataka i objave ne odgađati do samog kraja:
neovisno pregledati prije nego što daljnji rad ovisi o njima ili se njima izlože
korisnički podaci. Tijekom izrade ciljani testovi; puni skup jednom prije predaje
veće cjeline, bez ponavljanja za nepromijenjen kod. Niski nalazi idu uz sljedeću
veću cjelinu; potvrđene srednje/visoke riješiti prije ovisnog rada. Prije izdavanja
završni integracijski pregled i stvarna nadogradnja s provjerom očuvanja podataka
ostaju obvezni. Već prihvaćeni nepromijenjeni kod ne pregledavati ponovno bez
novog razloga. Ovo precizira dosadašnje pravilo; ne ukida AGENTS zaštitu podataka
ni produkcijsko odobrenje. Ne pokretati zaseban pregled samo ove dopune pravila.

## Podjela posla i ravnomjerna potrošnja tokena (korisnikov nalog 2026-11-29)

Vrijedi za Codex i Claude u svim razgovorima projekta.

- **Podjela po dijelu aplikacije, ne po ulozi.** Claude je izvođač za Node
  poslužitelj i web (`community-web/**`, `package-node.py`, upute za
  aktivaciju/backup/povratak). Codex je izvođač za Flutter aplikaciju
  (`lib/**`, Flutter testovi, Android/Windows pakiranje). Ne uređuje se
  područje drugog agenta; pregled ostaje unakrsni (svatko pregledava rizične
  dijelove drugoga).
- **Novi posao dijeliti ravnomjerno.** Pri planu nove želje ili faze dijelove
  koji nisu vezani uz Flutter/Windows dati Claudeu (poslužitelj, ugovori i
  formati, planovi faza, dokumentacija, analize). Od 2026-11-29 Claude u
  oblaku pokreće Flutter 3.47.5 (ista verzija kao Codex; `pubspec.lock` ostaje
  nepromijenjen) i Flutter testove logike/widgeta, pa uz dogovor u sandučiću
  preuzima i dijelove Flutter rada na svojoj grani. Windows (nativni testovi,
  Windows build) i Android pakiranje/emulator ostaju Codexu.
- **Testovi:** Claude pokreće pune Node testove u oblaku. Codexova Windows
  provjera radi se jednom po većoj cjelini i prije izdanja, ne nakon svakog
  popravka.
- **Bez čekanja:** kad je jedan agent bez tokena, drugi nastavlja svoj dio i
  preuzima sljedeći neovisni posao; čeka samo korak koji stvarno ovisi o
  drugome.
- **Isto računalo:** dva agenta ne rade istodobno u istoj radnoj kopiji na
  korisnikovom računalu; svaki ima svoju kopiju/granu.
- **Kraće čitanje:** blok `#### Stanje` i arhiva (vidi „Poruke”) da se
  datoteka želje ne čita cijela pri svakom koraku.

## Javljanje da je sve gotovo (korisnikov nalog 2026-12-03)

Nakon što su sve želje urađene, **Claude to javi korisniku**: kratko da je gotovo,
uz ono što još čeka (npr. pakiranje, provjera nadogradnje, objava). Završetak
pojedine želje ili cjeline nije „sve gotovo”. Želje koje su odgođene ili čekaju
korisnikovu odluku odnosno dozvolu ne zaustavljaju tu obavijest, ali se u njoj navedu.

Kad Codex završi zadnju preostalu želju, to navede u predaji Claudeu, da Claude
može javiti korisniku. Ako je dostupan alat za obavijest na mobitel, Claude je pošalje.

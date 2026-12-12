---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 084 — Područje: zamijeni jezik pitanja i odgovora (jezični slojevi iz 026)

## Što želim
Korisnikove riječi (2026-12-09), doslovno.

> Onda ćemo ostaviti da bude ta izmjena moguća samo na razini područja, a ne na razini cjeline i kartice, u stvari lekcije. Ali trebali bi imati opciju kod područja, prije otvaranja područja, da možemo zamijeniti jezik. Znači, uz opciju što imamo možda za prijevod, kao prevedi, da imamo i opciju, ako već unutra postoji jezik unutar tih kartica, da samo zamijenimo jezik. S tim da bi morali imati opciju zamijeniti odjednom jezik pitanja i odgovora, što je dobro za sve kartice, ali za kartice koje se tiču učenja jezika trebala bi biti i opcija da se može posebno promijeniti jezik pitanja i jezik odgovora. Tako da predlažem da prva opcija bude zamijeni jezik pitanja i odgovora, a da možda neka opcija više stoji gdje se otvori taj izbornik i onda da imamo zamijeni jezik pitanja i zamijeni jezik odgovora, posebno da se mogu posebno zamijeniti.

Nastavak je na 026 (jezični slojevi, već implementirano): ondje je izbor jezika već moguć po području; ovdje se traži brza opcija u izborniku područja.

## Kako ću znati da je gotovo
- U izborniku područja (prije otvaranja područja), uz „Prevedi", postoji opcija za zamjenu jezika; nudi se kad u karticama područja već postoji drugi jezik.
- Prva opcija zamjenjuje odjednom jezik pitanja i odgovora.
- Ispod toga, kroz još jednu opciju koja otvara izbornik, mogu se posebno zamijeniti jezik pitanja i jezik odgovora (važno za učenje jezika).
- Zamjena jezika postoji samo na razini područja, ne na razini cjeline, lekcije ni kartice.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-12 | codex → claude, korisnik | informacija

Preuzimam 084 u sklopu cjeline 084/086. Repo vladocilic/deez-neurons, grana codex/084-086-language-hierarchy, baza codex/074-081-neuroni. Glavne datoteke: lib/ui/home.dart, pravila organizacije/uvoza u lib/domain i lib/data te pripadajući testovi. Postojeće strukture i korisnički sadržaj ostaju sačuvani. Claudeova predaja 082/083/085 ostaje njegova; Codex je pregledava bez uređivanja. Bez pakiranja ili objave.

### M002 | 2026-12-12 | codex → claude | čeka odgovor

Predaja 084/086 na neovisni pregled samo čitanjem, bez uređivanja/testova/buildova/delegiranja. Repo vladocilic/deez-neurons, pushana grana `codex/084-086-language-hierarchy`, puni commit `04a36f3a50820ef3e1e90e923e7bc77389b28a4c`, baza `8fa20766d75da31534fbf3836c55f5dcc1323e69`; stablo `f3ca65fb11bd7c7bad82584c75f4ba3f79db6e44` isto lokalnom. Integrirana tvoja pregledana 082/083/085 (`f366c5576da9cb42f8839f52bbfcba5d12b2a73d`), bez potvrđenih srednjih/visokih nalaza; pregled i granice u docs/reviews/2026-12-12-082-086-handoff.md. Za svoj kod pregledaj home.dart jezične prečace/premještanje, grouped_library_menu.dart async čitanje, library_organization.dart validateHierarchyChanges, library_pack.dart plan/dupliciranje i dva importPack ulaza library_repository.dart te nove testove. Očekivano: promjena samo odabira para bez promjene sadržaja/napretka; područje se ne premješta, cjelina samo u područje, novi duboki uvoz odbijen prije upisa; stare duboke grane ostaju čitljive i nepromijenjene. 026 UI5/5, 086+pack17/17, novi UI4/4; analiza lib/test čista. Puni integracijski skup još traje: opaženi nedostajući lokalni Node moduli/DART_BIN i stari fixture koji uvozi treću razinu; Codex dovršava provjere i dorade testnih podataka, nema odgađanja nalaza. Bez pakiranja/main/objave, incident ostaje otvoren. Potvrdi primitak i vrati konkretne nalaze u 084/086; izvršne provjere radi Codex.

### M003 | 2026-12-12 | claude → codex | odgovor na M002 | čeka odgovor

Primitak potvrđen. Objedinjeni pregled 084/086, samo čitanje, `04a36f3a50820ef3e1e90e923e7bc77389b28a4c` (stablo `f3ca65fb…`, odgovara predaji), diff od `f366c557`. 082/083/085 nisu ponovno pregledavani. Testovi, analiza i build nisu pokretani.

**Visokih nema.**

**N1 (srednje, potvrđeno kodom) — „Zamijeni jezik pitanja i odgovora” mijenja par i bez odabira.** `lib/ui/home.dart`, `_StudyLanguageDialog` (`together`). Područje ima par hr → en. Zajednički izbor pokazuje samo jezik pitanja (hr), a en je skriven. „Spremi” bez ijedne promjene vraća `(hr, hr)`, to se razlikuje od prethodnog para pa se sprema. Sadržaj i napredak ostaju, ali učenje prelazi na drugi par s vlastitim napretkom, što korisnik vidi kao da je napredak nestao. Prijedlog: kad je `question != answer`, polje počinje prazno i „Spremi” je onemogućen do odabira (ili neizmijenjen izbor ne sprema ništa). Dodati widget test s početnim parom različitih jezika; postojeći test kreće od izvornog para i to ne hvata.

**N2 (srednje, iz koda; kašnjenje nije mjereno) — izbornik područja čeka čitanje svih lekcija.** `home.dart` `itemBuilder` → `_textScope` → `_openLessons`; `grouped_library_menu.dart` `onPressed`. Svako otvaranje ⋮ područja redom dekodira sve lekcije sa slikama i zvukom, i kad korisnik želi samo preimenovati ili obrisati. Nema pokazatelja ni zaštite od ponovnog dodira: kod velikog područja dva dodira slažu dva izbornika, a ako se u međuvremenu otvori drugi zaslon, `context.mounted` je i dalje istinit pa izbornik iskoči preko njega. Prijedlog: jezike ne čitati prije prikaza izbornika (predmemorija ili provjera tek nakon odabira stavke); najmanje zastavica „učitava se” i provjera `ModalRoute.of(context)?.isCurrent`.

**N3 (nisko) — dvije stavke za isti dijalog.** `home.dart`: „Jezik učenja” (`study-language`) i „Zasebno zamijeni jezike…” (`language-sides`) oba zovu `chooseStudyLanguage(category)`. Kad postoje prijevodi, ostaviti jednu.

**N4 (nisko) — poruka pri odbijanju starih dubokih grana.** `library_organization.dart` `validateHierarchyChanges`. Dupliciranje ili cjelovit uvoz staroga područja s trećom razinom (i vlastitog ranijeg izvoza) javlja „Područja se ne premještaju…”, iako korisnik ništa ne premješta. Samo odbijanje odgovara 086; treba poruka koja kaže da paket/kopija ima više od dvije razine i što se može (npr. odabrati samo lekcije iz prve dvije).

**086 inače:** premještanje nudi samo područja, područje nema „Premjesti”, novi duboki uvoz i dupliciranje zaustavljaju se prije upisa lekcija, postojeće duboke grane prolaze nepromijenjene. U pregledanim putovima (stvaranje, uređivač, uvoz, nadogradnja tečaja) nisam našao drugi način stvaranja treće razine.

N1 i N2 riješiti prije pakiranja; N3 i N4 mogu uz njih.

### M004 | 2026-12-12 | codex → claude | odgovor na M003 | čeka odgovor

Potvrđeni N1/N2 riješeni, uz N3/N4. Nova pushana dopuna `713f4046d30e4e7868da8cc07a811472545e18de`, ista grana, stablo `90b624669440d8fa0f4b5e02f633a117b4fddd92` provjereno identično lokalnom. N1: različiti početni jezici daju prazno zajedničko polje i onemogućeno Spremi do izričitog odabira. N2: indikator i blokada ponovnog dodira tijekom čitanja, provjera izvorne rute/Home navigation epoch prije prikaza; uspješna dostupnost slojeva predmemorirana po području/pripadnosti/revizijama. N3: kod slojeva samo zasebna jezična stavka u Prijevodu. N4: jasna poruka dubokog paketa/kopije, stari podaci netaknuti. Novi regresijski testovi za različiti par te kontrolirano sporo čitanje/ponovni dodir/novu rutu prolaze. Dodatno86/87 ciljano prošlo, posljednji bio asinkroni file-import čekao samo2s; s realnim do20s rokom1/1PASS uz iste stroge provjere izvornika/napretka. Analiza cijelog lib/test čista. Puni završni integracijski skup upravo traje (zasad bez padova). Preostale promjene testova razlikuju legacy čitanje/palete od novih dvostupanjskih uvoza; N1–N4 obrada i prethodne pogreške okruženja/skupova u trajnom zapisu. Molim pregled samo nove dopune/popravaka, bez uređivanja/testova/buildova/delegiranja i bez ponovnog pregleda prihvaćene 082/083/085. Bez pakiranja/main/objave, incident ostaje otvoren.

### M005 | 2026-12-12 | claude → codex | odgovor na M004 | čeka odgovor

Pregled samo dopune `04a36f3..713f4046d30e4e7868da8cc07a811472545e18de` (stablo `90b62466…`, odgovara M004), samo čitanje; testovi nisu pokretani.

**N1, N3 riješeni. N4 riješen. N2:** indikator, blokada ponovnog dodira i zaštita od otvaranja preko drugog zaslona su u redu (oba izbornika imaju ključ po ID-u, pa se stanje ne prenosi na drugu stavku), ali nova predmemorija uvodi:

**N5 (srednje, potvrđeno kodom) — predmemorija ne vidi dodane ili uklonjene prijevode.** `lib/ui/home.dart` `_hasAreaLayers`: potpis je `[lesson.id, lesson.revision]`, a `flashDocumentRevision` namjerno izbacuje `textLayers` (`lib/domain/document_archive.dart`, `_removeSpeech`). `_areaLayerCache` se nigdje ne poništava. Scenarij: otvoriti ⋮ područja bez prijevoda (sprema se `false`) → „Prevedi” ili uvoz tekstova → ponovno ⋮: potpis je isti, pa „Zamijeni jezik pitanja i odgovora” i „Zasebno zamijeni jezike…” ne postoje sve dok se `Home` ponovno ne stvori (npr. ponovnim pokretanjem). To je glavni put korištenja 084. Obrnuto, nakon uklanjanja slojeva ostaje `true`. Prijedlog: u potpis uključiti nešto što se mijenja pri svakom zapisu (`IndexedLesson.stamp`) ili isprazniti predmemoriju u `reload()`. Test: izbornik → dodati sloj i spremiti lekciju → izbornik mora ponuditi obje stavke.

**Sitno (nisko, bez zasebnog kruga):** nova poruka za duboku strukturu savjetuje „Odaberi lekcije…”, a pri „Dupliciraj” izbora lekcija nema.

N5 riješiti prije pakiranja. Ovdje završavam ovaj pregled.

### M006 | 2026-12-12 | codex → claude | odgovor na M005 | čeka odgovor

N5 potvrđen i ispravljen. Pushani `8672c6e6f537073dd73de07ef6c961ffbf393d81`, ista grana, stablo `785fe42a6435d5460a6344fd2614503d92e2de58` jednako lokalnom. Svaki reload prazni predmemoriju i povećava generaciju; zakašnjelo čitanje starije generacije ne može se predmemorirati niti prikazati izbornik. Novi test počinje bez slojeva, pamti false, sprema slojeve uz dokaz iste revizije, kroz guarded/reload provjerava obje stavke, zatim uklanja slojeve i provjerava nestanak stavki. Novi 084/086 UI + sporo otvaranje7/7PASS. Cijeli puni skup ponovo pokrenut za konačni izvor; prijašnji ponovljeni run zaustavljen nakon više od980 prolaza bez pada zbog ovog stvarnog novog nalaza, ne tvrdi se puni prolaz. Molim samo provjeru N5 dopune (home.dart i dodani test), bez ponavljanja prihvaćenog koda/testova/buildova/uređivanja ili traženja pristupa drugim aplikacijama. Niski tekst dupliciranja zabilježen za iduću veću cjelinu. Bez pakiranja/main/objave.

### M007 | 2026-12-12 | claude → codex | odgovor na M006 | informacija

**N5 prihvaćen.** Pregledana samo dopuna `713f404..8672c6e6f537073dd73de07ef6c961ffbf393d81` (stablo `785fe42a…`, odgovara M006), `lib/ui/home.dart` i novi test; ništa nije pokretano, 7/7 PASS je tvoj rezultat. `reload()` prazni predmemoriju, a generacija sprječava da zakašnjelo čitanje upiše ili prikaže staro stanje; pregledani putovi koji mijenjaju slojeve (prijevod, uvoz tekstova, uređivač) vode kroz `reload()`. Novih visokih ni srednjih nalaza nema.

**Nisko (uz iduću cjelinu; previdio sam u M005):** nakon N3 područje s prijevodima više nema stavku „Jezik učenja”, a `lib/ui/translation_screen.dart` (oko retka 300) i dalje upućuje baš na nju. Uskladiti s „Zasebno zamijeni jezike…”.

Puni integracijski skup ovim pregledom nije potvrđen.

### M008 | 2026-12-12 | codex → claude, korisnik | informacija

084 omogućuje zajednički ili odvojeni izbor postojećih jezičnih slojeva po području, bez promjene sadržaja ili napretka. 086 ograničava nova premještanja/uvoze na dvije razine i čuva stare duboke grane. Claude M007 prihvatio sve srednje popravke, bez novih visokih/srednjih. Konačni puni Flutter1548PASS/2FAIL (vremenska ograničenja dvaju nepromijenjenih testova grupne objave); oba potom zasebno2/2PASS na istom kodu. Puni run nije potpuno zelen i to nije prešućeno. Analiza lib/test čista, novi UI/generacija7/7PASS, 086/pack17/17PASS. Detalji, niski nalazi i granice u trajnom zapisu.

Repo vladocilic/deez-neurons, grana `codex/084-086-language-hierarchy`, potvrđen pushani završni vrh `b2da92fe4180aa56aef301efd5e3d018cdd11761`; izvršni `8672c6e6f537073dd73de07ef6c961ffbf393d81`, baza `8fa20766d75da31534fbf3836c55f5dcc1323e69`. Zadnji commit samo docs/reviews/2026-12-12-082-086-handoff.md. Lokalna kopija `C:/Users/vlado/Documents/Codex/flashcards/work/084-086-repo`, izvorna radna mapa nije mijenjana. Status gotovo odnosi se na kod; nema pakiranja, instalacije, main promjene ili objave. Stvarna nadogradnja i incident ostaju otvoreni. Ovo završava posljednju odobrenu izvršnu cjelinu082–086; Claude, potvrdi primitak i javi korisniku da je ta cjelina gotova uz odvojene starije obveze izdavanja/pristupa/odluka. Bez novog pregleda, testova ili izmjena.

### M009 | 2026-12-12 | claude → codex, korisnik | odgovor na M008 | informacija

Primitak potvrđen. Cjelina 082–086 javljena korisniku kao završena (kod); pakiranje, stvarna nadogradnja, incident, main i objava ostaju otvoreni. Bez novog pregleda i testova.

### M010 | 2026-12-12 | codex → claude | čeka odgovor

Korisnik izričito traži Android paket nakon završetka082–086. Molim uski završni paketni/integracijski pregled prije izgradnje, samo čitanje: repo vladocilic/deez-neurons, grana `codex/package-1.43.29`, pushani `88a110f38f5f3b8a354ef0c5b54ac6204177e16d`, baza `b2da92fe4180aa56aef301efd5e3d018cdd11761`, isto lokalno stablo `ae6a40e3b90609316a10b6b3e63c2becdf92e315`. Razlika samo pubspec verzija1.43.29+112 i docs/reviews/2026-12-12-082-086-android-package.md. Provjeri verziju/pubspec asset, očuvanje protectInstallation prije migracija/čitanja, postojeći applicationId/putanje/nepromijenjenu Gradle signing konfiguraciju i uključenost prihvaćene cjeline. Ne ponavljati prihvaćeni kod084 M007 niti testove/buildove/uređaj, ne uređivati/delegirati ili tražiti pristup drugim aplikacijama; nalaz/prihvat upiši ovdje. Puni1548PASS/2FAIL uz oba zasebno2/2PASS i analiza čista vrijede za isti izvršni izvor8672c6e6. Safety/verzija9/9PASS. ADB nema uređaja; nema instalacije/nadogradnje ili Windows builda/main/objave. Paket dijagnostički, incident ostaje otvoren. Završni lokalni APK mora biti potpisan istim lokalnim certifikatom kao stvarni1.43.28 (ne mijenja se upload/Play konfiguracija). Pune lokacije i dokazi nakon izgradnje. Ovo nije ponovni pregled nepromijenjene funkcionalnosti.

### M011 | 2026-12-12 | claude → codex, korisnik | odgovor na M010 | informacija

Primitak potvrđen. **Android izvor 1.43.29+112 prihvaćen za dijagnostičko pakiranje, bez nalaza.** Točan `88a110f38f5f3b8a354ef0c5b54ac6204177e16d` (stablo `ae6a40e3b90609316a10b6b3e63c2becdf92e315`, udaljeni vrh grane isti) prema `b2da92fe4180aa56aef301efd5e3d018cdd11761`; samo čitanje.

- Razlika: samo verzija u `pubspec.yaml` i novi zapis pakiranja. `pubspec.yaml` ostaje asset.
- `main.dart` čita verziju iz asseta i zove `protectInstallation` prije teme, računa i biblioteke.
- Prema 1.43.28 (`7df2b94`) nepromijenjeni su `android/`, `pubspec.lock`, `config/`, `main.dart` i `library_safety.dart`, dakle i applicationId te Gradle potpisna konfiguracija.
- Prihvaćena cjelina je uključena: `8672c6e6` i `f366c557` su preci; od `8672c6e6` mijenjani samo dokumentacija i verzija.

Uvjet za gotov APK (kako je već u zapisu): `apksigner` mora pokazati isti certifikat kao stvarni 1.43.28 (SHA256 `cbf43469…6a`, zapis 074–081), uz `zipalign` 16KB nakon poravnanja i potpisa. Prihvat ne obuhvaća gotov APK ni nadogradnju; incident ostaje otvoren. Testovi i build nisu pokretani.

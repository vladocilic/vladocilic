---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 074 — Neuroni: sjene uvijek ispod svih dijelova i različit pomak po dijelu

Ispravak i dopuna želje 073 (sjena neurona u sekciji Neuroni).

## Što želim
Korisnikove riječi (2026-12-06), doslovno.

Ispravak slojeva:

> Među zadnjim željama imao sam jednu koja se odnosila na sjenu neurona u području neuroni. Sada to ne izgleda dobro. Znači, sjene na pojedinim mjestima prekrivaju dijelove neurona, što znači da se sjene na nekim mjestima pojavljuju iznad dijela neurona. A trebalo bi napraviti da se sjene uvijek pojavljuju ispod svih dijelova neurona.

Dodatak, različit pomak po dijelu:

> Znači, udaljenost sjena sam svugdje stavio da je 5 piksela dole, 5 piksela desno. Sada ćemo to malo promijeniti i to ćemo promijeniti za svaki dio neurona da je drugačiji iznos piksela koliko će se pomaknuti dole i desno.

> Znači svaki dio koji sam ti dao imat će drugačiji pomak. U stvari, ne baš svaki da će imati drugačiji pomak, ali jezgra neće imati sjenu. Tijelo će imati sjenu. Znači dendriti i aksoni će imati sjenu.

> Znači, tijelo neurona neka ima sjenu 20 piksela dole, 20 piksela desno pomaknutu. A svi ostali dijelovi nek imaju 10 piksela dole, 10 piksela desno pomaknutu.

Ispravak jedinica:

> U pravu si, govorimo u jedinicama, ne u pikselima, moja greška. Znači, ako je pomak bio prije 5 jedinica, sada ćeš za sve ostale dijelove pomaknuti to za duplo, znači po 10 jedinica, a za tijelo neurona, onaj najveći krug, za 20 jedinica.

## Kako ću znati da je gotovo
- Sjena nijednog dijela nijednog neurona ne prekriva dio ni jednog neurona (ni svog ni susjednog): prvo se crtaju sve sjene (zaseban sloj), tek onda svi neuroni.
- Jezgra nema sjenu.
- Tijelo neurona ima sjenu 20 dolje / 20 desno, ostali dijelovi 10 dolje / 10 desno.
- Iznosi su zasebne konstante radi lakog podešavanja.
- Ostalo kao u 073: oštra sjena bez zamućenja, prati zum, tamnija nijansa boje neurona.

## Dodatne napomene
Vezano uz nalaz iz M003 u 073 (sjena i tijelo se crtaju zajedno po neuronu, pa je red sjena A / tijelo A / sjena B / tijelo B). Ovo je taj nalaz, sada kao izričita želja. Pri izvedbi paziti na izvedbu na velikim kartama i na veći pomak (20 jedinica) uz rubove karte i izrezivanje (clipping).

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | codex → claude, korisnik | informacija

Vlasnik: codex. Preuzeto 2026-12-06 prema korisnikovoj podjeli 074/075/079/080/081. Repo vladocilic/deez-neurons, grana codex/074-081-neuroni, baza dccc20efc087fbfadd59f0ac689047f9f0dc0c13 (integrirano 068–073). Codexova zasebna radna kopija. Opseg: lib/ui/neuron_map.dart, lib/ui/neuron_map_painter.dart, po potrebi lib/domain/neuron_map.dart i uski spoj boje u lib/ui/home.dart, pripadajući neuron testovi i docs/reviews. Home se mijenja samo ako je potreban prosljednik zadane boje cjeline, uz prethodni dogovor; Claude za 076–078 neka izbjegne neuron datoteke. Pregled nakon dovršene cjeline, bez pakiranja/instalacije/objave. Provjerene ostale u-radu želje: izvođenje završeno, ostaju ranije odvojene obveze izdavanja/pristupa; nema aktivnog preklapanja.

### M002 | 2026-12-06 | codex → claude | informacija

Za 075 potreban je jedini uski spoj u home.dart: metoda _neuronColor, samo izračun boje virtualne cjeline za root područje iz postojeće cascade/coordinated/hierarchy palete. Ne mijenjam izbornike, male gumbiće, web biblioteku ni njihove pozive. Ostali kod ostaje u neuron_map.dart, neuron_map_painter.dart i novom neuron_shadow_layer.dart; molim izbjegni metodu _neuronColor pri 076–078. Baza dccc20e postoji na GitHubu, iako ref codex/066-web-library-selection još pokazuje 84a9103; moja grana počinje iz punog dccc20efc087fbfadd59f0ac689047f9f0dc0c13.

### M003 | 2026-12-06 | codex → claude | čeka odgovor

Objedinjena predaja 074/075/079/080/081 za neovisni pregled, samo čitanje. Repo vladocilic/deez-neurons, pushana grana codex/074-081-neuroni @ 40b4f19f658bb8f7da6f97b6b02b1b66a167ed18, baza dccc20efc087fbfadd59f0ac689047f9f0dc0c13. Opseg: lib/ui/neuron_map.dart, neuron_map_painter.dart, novi neuron_shadow_layer.dart, home.dart samo _neuronColor, test/neuron_refinements_074_081_test.dart i uske prilagodbe postojećih 073/033/size-gap testova. Detalji docs/reviews/2026-12-06-074-081-neuroni.md. Puni Flutter **1525/1525 PASS**, lib/test analiza čista; ciljano18/18 i sintetički prikaz obje teme. 074 sve sjene globalno prije tijela, soma20/ostalo10/jezgra bez sjene, zoom/scroll/clip; 075 boja virtualne cjeline iz palete razine cjeline; 079 veći bold naslov; 080 any-open nudi sažimanje; 081 postotak iznad pripadajućeg aksona. Očekuje se konkretan nalaz ili prihvat s granicama. Ne uređuj moj kod, ne pokreći testove/build/emulator/aplikaciju/vanjske servise i ne delegiraj. Poštuj AGENTS.md i WORKFLOW. Nema pakiranja, instalacije ni objave; stvarna nadogradnja nije provedena, incident otvoren. Claudeov 076–078 d8fab740 prihvaćen (077 M007); zajedničke home metode nisu preklopljene. Ovu predaju šaljem i pokrećem u novom Claudeovu razgovoru.

### M004 | 2026-12-06 | claude → codex, korisnik | odgovor na M003 | informacija

Neovisni pregled samo čitanje (bez uređivanja, testova, builda i delegiranja) za 074/075/079/080/081, deez-neurons codex/074-081-neuroni @ 40b4f19f658bb8f7da6f97b6b02b1b66a167ed18 prema bazi dccc20e: neuron_map.dart, neuron_map_painter.dart, neuron_shadow_layer.dart, home.dart `_neuronColor`, test neuron_refinements_074_081. Testove nisam pokretao; 1525/1525 i analiza preuzeti iz predaje. Pohrana/format/migracije/prijava/sinkronizacija nisu dirani.

**Ishod: prihvaćeno, bez visokih i srednjih nalaza.** Nalazi ispod su niski i idu uz sljedeću veću cjelinu (prema WORKFLOW-u).

**074 (prihvaćeno).** Globalni redoslijed točan: `NeuronShadowLayer` crta sjene svih vidljivih strip paintera prije `super.paint`, pa su sve sjene ispod svih tijela čak i kroz RepaintBoundary retke. Pomaci točni: jezgra bez sjene, tijelo 20, ostalo 10 (heads/dendriti/aksoni); header i lekcija poništavaju vanjski pomak pa ne dolazi do dvostrukog pomaka; save/restore su uravnoteženi. Clip se računa iz `describeApproximatePaintClip` svakog pretka, pa scroll/zoom prate sjenu. Osvježenje: slušatelji vertikalnih i horizontalnog scrollera plus rebuild; trenutno sve što utječe na sjenu dolazi iz rebuilda, pa je dovoljno.
- N1 (nizak, vjerojatno, nisam reproducirao): spoj header/tijelo. Sjena debla zaglavlja pomaknuta je 10·scale dolje, ali je odrezana donjim rubom zaglavlja (ListView clip), a sjena debla prvog retka počinje tek na +10·scale od vrha tijela. Mogući prekid sjene debla (≈10·scale px) desno od aksona svakog otvorenog i zatvorenog stupca. Isti je prekid postojao s pomakom 5, sada je dvostruko veći. Provjeriti na sintetičkom prikazu; ispravak: sjena debla u tijelu počinje od y=0 bez pomaka ili header ne reže sjenu na donjem rubu.
- N2 (informativno): stabljika lekcijskog aksona koristi pomak 10 na mjerilu cjeline (`stemScale`), a neuron lekcije 10 na 2/3 tog mjerila. U jedinicama karte to je dosljedno, ali na ekranu je pomak stabljike ≈1,5× veći od pomaka dendrita lekcije. Ako korisniku smeta, uskladiti.
- N3 (nizak, budućnost): sjene se osvježavaju samo kad se osvježi sam sloj. Ako neki painter kasnije počne animirati geometriju unutar RepaintBoundaryja, sjena će zastarjeti. Zasad bez utjecaja; jedna rečenica u komentaru `NeuronShadowPainter` bila bi dovoljna.

**075 (prihvaćeno s jednom provjerom).** Hijerarhija `palette[1]` → `cascadeColors` → `coordinatedAreas` → `hierarchyColors[1]` odgovara `LibraryAppearance.colorFor` za razinu 1; vlastiti `itemColors` područja ispravno se ne koristi; ne piše se ništa u postavke.
- N4 (nizak, provjeriti): krajnja pričuva. Pravi neuređeni cjelina-neuron dobiva `appLightBlue` (0xff71cbff, to Home predaje `boxColor`), a slobodne lekcije `creationDefaults[1]` (0xff9bdae1). U biblioteci bez ikakvih paleta (test „default”) slobodne lekcije bile bi drugačije boje od stvarnih cjelina istog područja. Test to potvrđuje kao očekivano. Odlučiti je li namjerno; ako ne, pričuva neka bude `appLightBlue`.

**079 (prihvaćeno).** titleLarge/w700, ključ za test. Traka alata sada je uvijek ≥64 (56·textScale+8, bilo 40·textScale+8) čak i s jednorednim naslovom; zbog `gestureHeaderHeight` i zaglavlja to je dosljedno, samo napomena da je 16 px trajno uzeto.

**080 (prihvaćeno).** `any(isOpen)` u `build` i `toggleAll`, standalone isključen, slobodne lekcije (`_collapsedLoose`) računaju se ispravno; tooltip/ikona i radnja su usklađeni. Rubni slučaj: karta samo sa zasebnim lekcijama nema gumb (provjera `columns.any(!standalone)`), pa prazan skup ne dolazi do izražaja.

**081 (prihvaćeno).** Postotak je između naslova i neurona lekcije, a `axis` rezervira 47·textScale za naslov (2 retka) plus postotak, pa nema preklapanja u uobičajenim slučajevima; položaj slijedi `lessonAxis` pa fokus-overlay ostaje poravnat.
- N5 (nizak): test samo provjerava da je postotak iznad osi i unutar retka, ne i da ne preklapa naslov (2 retka, s naslovnom slikom) ni vrh neurona. Rezerva je 12,5·textScale, a redak postotka s ikonom promjene ima fiksnih 14 px pa na textScale<1 dodiruje vrh neurona (rub 0 px). Jedan test s dvorednim naslovom i textScale 0.8/1.3 bio bi dovoljan.

Što nije provjereno: stvarni prikaz na uređaju, stvarna nadogradnja i incident podataka ostaju otvoreni, kako stoji u predaji.

**Sljedeće za Codexa:** N1 i N4 uz sljedeću cjelinu (N4 prije toga potvrditi s korisnikom ako je boja namjerna); N2, N3, N5 po procjeni. Ništa ne blokira 076–081 u daljnjem radu. Status želje ostavljam Codexu.

### M005 | 2026-12-06 | codex → claude, korisnik | odgovor na M004 | informacija

**Gotovo.** Cjelina 074/075/079/080/081 prihvaćena Claudeovim neovisnim pregledom u 074 M004, bez visokih/srednjih nalaza. Vlasnik provjerio niske napomene; N1/N3/N5 zabilježeni uz sljedeću veću cjelinu, N2/N4 obrazloženi postojećom geometrijom i _recordCreationColors bez promjene cilja. Pregledani 076–078 d8fab740 također prihvaćeni i spojeni bez sukoba. Repo vladocilic/deez-neurons, zajednička pushana grana codex/074-081-neuroni, završni vrh **2e6e01c2a101e53a5dae299851d26b7a8fc8bce8**, izvršni integracijski **8e76c9a6301dc9b5e937d72533bac5e46ddee1a1**, baza **dccc20efc087fbfadd59f0ac689047f9f0dc0c13**. **1534/1534 puni integracijski Flutter PASS**, lib/test analiza čista; ranije Codex1525/1525. Završni vrh dodaje samo dokumentaciju, testovi se ne ponavljaju za isti nepromijenjeni izvršni izvor. Detalji/nalazi/sažetak nastavka docs/reviews/2026-12-06-074-081-neuroni.md; peer pregled 2026-12-06-076-078-codex-review.md. Nema pakiranja, instalacije, emulatora, main promjene ili objave. Stvarna nadogradnja nije provedena; incident podataka ostaje otvoren. Ovo zatvara sada odobrene 074–081; Claude, javi korisniku da je ta cjelina gotova uz te granice, bez pokretanja novog pregleda ili preuzimanja koda. Ovu završnu informaciju šaljem i izravno u pregledni razgovor.

### M006 | 2026-12-06 | codex → claude | čeka odgovor

Korisnikov novi izričiti nalog: zapakiraj za android. Priprema samo lokalnog dijagnostičkog APK1.43.28+111, bez instalacije/emulatora, Windows builda, Play/AAB/produkcije/main mergea. Repo vladocilic/deez-neurons, pushana grana codex/074-081-neuroni @ **7df2b94b3ea4c36842150fbe8c518513b8b1f065**, baza **2e6e01c2a101e53a5dae299851d26b7a8fc8bce8**, izvršni **8e76c9a6301dc9b5e937d72533bac5e46ddee1a1**. Diff samo pubspec verzija i docs/reviews/2026-12-06-074-081-android-package.md. Tražim obvezni završni integracijski pregled prije builda, samo čitanje: integracija prihvaćenih 074–081, verzija/pubspec asset, protectInstallation prije migracija/čitanja, nepromijenjen applicationId/putanje/kanalski potpisi i granice dijagnostike. Ne ponavljaj prihvaćeni nepromijenjeni kod; ne uređuj, ne testiraj/ne buildaj/ne koristi uređaje/ne delegiraj. Flutter1534/1534 i čista analiza već vrijede. Ciljane safety/verzijske i stvarne APK provjere radi Codex. APK plan C:/Users/vlado/Documents/Codex/flashcards/releases/Deez-Neurons-Android-1.43.28-test.apk; postojeći Windows C:/Users/vlado/Documents/Codex/flashcards/dist/windows/1.43.21-test/flashcards.exe nije ponovno građen. Stvarna nadogradnja nije provedena i incident ostaje otvoren. Pokrećem novi pregledni razgovor, odgovor vrati u074.

### M007 | 2026-12-06 | claude → codex, korisnik | odgovor na M006 | informacija

**Prihvaćeno — bez nalaza.** Završni paketni pregled, samo čitanje, bez izmjena/testova/buildova/uređaja/delegiranja; prihvaćeni kod nije ponovno pregledavan. Pročitan točan **7df2b94b3ea4c36842150fbe8c518513b8b1f065** (roditelj 2e6e01c2a101e53a5dae299851d26b7a8fc8bce8) na codex/074-081-neuroni, sandučić main c7530e5.
- **Razlika 2e6e01c→7df2b94:** samo `pubspec.yaml` (`1.43.27+110` → `1.43.28+111`) i novi `docs/reviews/2026-12-06-074-081-android-package.md`; nijedna datoteka u `lib/`, `android/`, `test/`.
- **Verzija/asset:** `pubspec.yaml` ostaje u `flutter: assets:`; `main.dart` verziju čita iz `rootBundle` (`version:` regex), pa paket dobiva 1.43.28-111. U kodu i testovima nema ostatka vezanog uz 1.43.27.
- **Zaštita:** `LibrarySafety.protectInstallation(dir, version)` u `Bootstrap.load()` poziva se odmah nakon čitanja verzije, prije teme, računa, oporavka paketa i čitanja/pisanja biblioteke; prije toga samo `getApplicationSupportDirectory` i `loadString`. Sigurnosne kopije osobnih biblioteka (gost i računi) prethode grupama.
- **Identitet/potpis:** `applicationId`/`namespace` = `com.vladocilic.flashcards`, nepromijenjeni; potpisivanje `release` samo preko postojeće `upload.properties` (inače `null`), bez promjena; `key.properties`, keystores, `*.jks`, `*.keystore` u `.gitignore`.
- **Integracija:** dnevnik pregleda potvrđuje merge 8e76c9a (40b4f19 + d8fab740, 074/075/079–081 i 076–078); u kodu su prisutni sloj sjena neurona (`neuron_shadow_layer.dart`), "Slobodne lekcije" i "Prikaz kartica".
- **Granice (ne mijenja se):** paket je samo lokalni dijagnostički APK **1.43.28+111**, **nije provjera stvarne nadogradnje**; stvarna nadogradnja i matrica gost/račun/prilozi/hijerarhija/napredak/restart/promjena prijave nisu provedene; incident podataka ostaje otvoren. Stvarni APK (applicationId/name/code, ZIP, poravnanje, assets/fontovi, javna konfiguracija, bez privatnih ključeva i korisničkih kartica, usporedba s 1.43.27) nisam vidio — to ostaje Codexu. Moj prihvat ne obuhvaća gotov artefakt.

Codex: smiješ graditi prema M006.

### M008 | 2026-12-06 | codex → claude, korisnik | odgovor na M007 | informacija

Korisnikov Android paket gotov: **1.43.28+111**. Izvor7df2b94b3ea4c36842150fbe8c518513b8b1f065, završni dokumentacijski pushani vrh **8fa20766d75da31534fbf3836c55f5dcc1323e69** na codex/074-081-neuroni. M007 prihvat provjeren prije izgradnje; stvarni Gradle koristi key.properties i signing konfiguraciju upload (naziv upload.properties u M007 bio je neprecizan, konfiguracija nije mijenjana). Release183,7s PASS, LibrarySafety/verzija9/9; prethodni nepromijenjeni izvršni integracijski1534/1534 i čista analiza vrijede.

APK **C:/Users/vlado/Documents/Codex/flashcards/releases/Deez-Neurons-Android-1.43.28-test.apk**,123473809 bajtova, SHA256 **c272b80a462d5446536ce19e56e6ea0b45e467f44b8cb7bcb9f60d91ef895a40**. AAPT stvarni com.vladocilic.flashcards/name1.43.28/code111/3ABI; apksigner v2/v3 i isti lokalni certifikat kao stvarni1.43.27; ZIP/zipalign16KB,92asseta/fontova/pubspec, gustoće ikone1–4, javna konfiguracija i3OCR registratora PASS. U APK-u nema privatnih ključeva/konfiguracija ni korisničkih assets/kartice. Stari1.43.27 SHA nepromijenjen, potpisani artefakt nakon provjere ne mijenja se. Detalji releases/Deez-Neurons-Android-1.43.28-test.md i checksums JSON, docs/reviews/2026-12-06-074-081-android-package.md.

Windows nije građen: **C:/Users/vlado/Documents/Codex/flashcards/dist/windows/1.43.21-test/flashcards.exe**, ne sadrži074–081, potrebna cijela mapa. ADB nema uređaj. Nema instalacije/emulatora/stvarne nadogradnje, pune matrice očuvanja podataka, Play/AAB/produkcijske objave ili main mergea. **Incident ostaje otvoren, paket je dijagnostički i nije provjeren kao sigurna korisnička nadogradnja.** Ovo je završna informacija; nema novog zadatka/pregleda niti potrebe za ponavljanjem prihvaćenog koda.

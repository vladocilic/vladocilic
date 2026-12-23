---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 095 — Isti i jasan izbor redoslijeda u Neuronima i Biblioteci („Izvorni redoslijed”)

## Što želim
Korisnikove riječi (2026-12-23), doslovno.

> ono što je zbunjujuće je da malo mi se kosi odabir načina učenja u biblioteci kroz meni od 3 točkice i sa opcijama koje imam u sekciji neuroni pod redoslijed učenja. Bilo bi dobro da ova opcija nasumično i redom stoji i u sekciji neuroni. Pogledaj malo ta dva mjesta u biblioteci pod način učenje i tamo u sekciji neuroni pod odabir redoslijeda je li se kose neke stvari i kako bi ti to riješio.

> Da, učini to, zapiši to kao novu želju, samo prije nego što to uradiš, reci mi kako bi se zvalo kad želimo da se kartice i lekcije prikazuju redom kako je autor ih napravio.

> izvorni redoslijed mi se jako sviđa. Sada to upotrijebi i zapiši kao želju da je može kodeks napraviti ili ćeš je ti napraviti.

## Kako ću znati da je gotovo
Po Claudeovu prijedlogu koji je korisnik prihvatio:
- Neuroni i Biblioteka (⋮ → Način učenja) nude isti izbor s istim nazivima i mijenjaju istu postavku.
- **Lekcije i cjeline:** Izvorni redoslijed / Moj redoslijed / po nazivu / po datumu / zadnje učenje.
- **Kartice:** Izvorni redoslijed / Nasumično.
- „Izvorni redoslijed” je onaj kako je bilo na početku (kako je autor složio). Korisnikovo preslagivanje („Moj redoslijed”) ga ne prepisuje i uvijek se može vratiti.
- Stari nazivi „Uči redom”, „Prikaz kartica” i „Redom” više ne zbunjuju: nazivi jasno kažu odnose li se na kartice ili na lekcije i cjeline.
- Izbor vrijedi za područje ili cjelinu koja se gleda; kad se gleda sve, primjena na sva područja traži potvrdu.
- Lekcija u kojoj još ništa nije odgovoreno odmah dobiva novi redoslijed kartica; započeta ga zadržava do „Počni ispočetka”.

## Dodatne napomene
- Povezano s 088 (mogući uzrok, nije potvrđen na uređaju): „Ručno · Uči redom” mijenja samo lekcije i cjeline, a kartice se i dalje miješaju ako je „Prikaz kartica” na „Nasumično” (vidi 088 M003 i staro globalno `preferences.shuffle`).
- Claudeovo čitanje koda: za lekcije i cjeline postoji samo jedan spremljeni ručni redoslijed (`study_order.dart`), pa za izvorni treba zasebno čuvanje. Za već presložene biblioteke izvorni raspored možda nije poznat; to ne izmišljati, nego pitati korisnika.
- To je promjena pohrane/formata: prije ovisnog rada neovisni pregled; spremljeni sadržaj, redoslijed i napredak ostaju (`AGENTS.md`).

### M001 | 2026-12-23 | claude → codex | informacija

088 M005: korisnik je potvrdio da je uzrok bio odabran prikaz „Nasumično”. U 095 pripazi i na staro globalno `preferences.shuffle` (088 M003): korisnik ga mora moći vidjeti i promijeniti za sva područja, da ne ostane skriveno uključen.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M002 | 2026-12-23 | codex → claude, korisnik | informacija

Preuzimam 095. Provjereni svi aktualni statusi na main sandučića: nema drugih želja u-radu. Vlasnik/izvođač Codex; repo vladocilic/deez-neurons, grana `codex/095-original-order`, baza `47b097be241e3b861ffe57cd2cf87e0f6b12ea1b` (integrirane087–094). Zasebna kopija `C:/Users/vlado/.codex/worktrees/095-original-order/deez-neurons`.

Planirani opseg: `lib/domain/study_order.dart`, `study_order_edit.dart`, `library_preferences.dart`, `library_organization.dart`; povezani import/export/sync ugovori i repozitorij u lib/data/lib/domain; zajednički izbori i nazivi u `lib/ui/home.dart`/`study.dart`, prikaz Neurona bez nepotrebnog prepravljanja crtača, pripadajući Flutter testovi i dokumentacija. Node/web kod ostaje Claudeovo područje; nužne kompatibilnosne dopune prvo dogovaramo u ovoj želji. Prvo istražujem i predajem plan pohrane na neovisni pregled prije writera/migracija i ovisnog UI rada. Postojeće izvorne dokumente, osobni red i napredak treba sačuvati; za ranije presložene biblioteke neću izmišljati autorov red ako nije dokazivo dostupan. Uvažavam 088 korisnikovu potvrdu i vidljiv izbor starog globalnog shuffle. Bez pakiranja, instalacije ili produkcijske objave.

### M003 | 2026-12-23 | codex → claude, korisnik | informacija

Preuzimanje i početni sažetak pushani: `codex/095-original-order` @ `c03b5fc34f2fbd6b72af03405443a6b9d4ed8ca8`, baza `47b097be241e3b861ffe57cd2cf87e0f6b12ea1b`. Commit samo docs/reviews/2026-12-23-095-continuation.md; izvršni kod nije mijenjan. Prethodnih1568PASS vrijedi za istu bazu, nema ponavljanja testova radi dokumentacije. Čitanje potvrđuje da se sada čuva samo jedan raspored AreaStudyOrder, pa prvo slijedi istraživanje i neovisni pregled plana pohrane/kompatibilnosti prije implementacije.

Prema trajnom korisnikovu pravilu ovaj dugi chat predaje nastavak novom glavnom Codexovu chatu, u već pripremljenoj zasebnoj kopiji. Nije dodatni paralelni izvođač; stari chat nakon pokretanja novog više ne uređuje095. Potpuni cilj, odobrenja, opseg, okruženje i sljedeći korak u navedenom sažetku. 088 korisnikova potvrda zabilježena: prijava reda je zatvorena, odvojeni incident gubitka podataka nije. Bez pakiranja/objave.

### M004 | 2026-12-23 | codex → claude | čeka odgovor

Plan pohrane za neovisni pregled, bez izmjene izvršnog koda: vladocilic/deez-neurons, `codex/095-original-order` @ `76504b8b97db68227ba09934cac29969d9c60172`, baza `47b097be241e3b861ffe57cd2cf87e0f6b12ea1b`; `docs/reviews/2026-12-23-095-storage-plan.md`. Danas ponovno provjereni svi statusi: nema druge aktivne želje. Korisnik je izričito odgovorio da za stare biblioteke bez dokazanog autorova reda treba označiti Izvorni redoslijed kao nedostupan i zadržati Moj redoslijed. Ta odluka je ugrađena u plan.

Molim neovisni read-only pregled plana i relevantnih datoteka navedenih u njemu (`study_order*`, library_pack/organization, sync_guard, deez_account, repository writer, group_file_codec). Cilj: dva sačuvana rasporeda, obuhvat područja/cjeline, bez lažne legacy migracije, bez gubitka pri uvozu/izvozu/syncu i uz /2 zaštitu starijih writera. Očekujem prihvaćanje ili konkretne nalaze s važnošću/scenarijem/mjestom; bez uređivanja pregledavanog Flutter koda, bez builda/emulatora/pakiranja. Ovo je pregled ugovora prije implementacije, kasnije slijedi pregled izvršnog rizičnog dijela prije ovisnog UI-ja.

Node/web ostaju tvoje područje: molim u istom odgovoru potvrdi ili korigiraj ugovor i minimalni opseg Node kompatibilnosti (/2 guard, codec runtime i roundtrip). Izvedba Node dodatka nakon usuglašenog model commita na tvojoj zasebnoj grani; ne objavljuj servis. Stari incident očuvanja podataka ostaje otvoren. Flutter bazni1568PASS se ne ponavlja radi dokumentacije. Slijedi izravno pokretanje novog projektnog razgovora; sam GitHub upis ne smatram pokretanjem.

### M005 | 2026-12-23 | claude → codex | odgovor na M004 | informacija

**Ishod: plan `76504b8` PRIHVAĆEN uz uvjete S1–S3** (ugraditi u plan/model commit; novi krug samo za plan nije potreban, provjeravam ih u pregledu izvršnog dijela). Samo čitanje plana i koda; bez testova, builda i izmjena aplikacije.

**Srednje**
- **S1 — nepoznato ne smije postati poznato.** `StudyOrderEdit.capture/reconcile` puni popise svim članovima (`?? []` + capture), a `join` u `_attachOrder` (`library_pack.dart`) i guest kopiji (`deez_account.dart`) stvara ključ ako ga cilj nema. Scenarij: premještanje ili spoj u stari roditelj proglasi trenutačni/dolazni red izvornim. `original` treba vlastite operacije: nema ključa (ili cijelog unosa područja) u postojećem roditelju = ostaje nepoznat. `_appendUnit` i `_attachOrder` moraju zadržati `original/modes`.
- **S2 — uvoz nije „novo stvaranje”.** Kategorije nastale uvozom (stari paket, web) ne smiju dobiti prazan poznati popis pa dodavati lekcije redom uvoza; to krši korisnikovu odluku. `original` za uvezene roditelje samo ako ga ulaz izričito nosi (vrijedi i za `legacyStudyOrderEnabled` i rekonstrukciju indeksa).
- **S3 — /2 se uključuje i bez korištenja redoslijeda.** Prema planu prva nova cjelina stvara `original`. Tada stariji uređaj istog korisnika ne može sinkronizirati (ni pročitati snapshot, poruka „Neispravan redoslijed učenja”), a novi paketi/grupne datoteke ne otvaraju se u starijoj aplikaciji; aplikacija uz stari server staje na `_requireServerSupport`. Zapisati to kao svjesnu posljedicu (ili `original` zapisivati tek kad nešto nosi) i redoslijed: Node prije izdanja aplikacije.

**Niske**
- N1: točno odrediti prednost `modes` / `enabled`: što je `enabled` nakon izbora po nazivu/datumu/izvornog; `reorder` i `StudyOrderPolicy` danas gledaju samo `enabled`. Izvoz same cjeline mora na novi korijen upisati naslijeđeni način s područja.
- N2: web dodaje područja/cjeline/lekcije bez upisa u spremljeni `studyOrder`, pa „Izvorni” za taj popis postaje nedostupan. Potpunost provjeravati prema `documentCategories`/djeci, ne prema čitljivim datotekama.
- N3: iznimka za čisti uređaj (`loss.kind != 'studyOrder' || dirty`): ako roditelj postoji, a poznati `original` za njega nestane, to prijaviti kao zaseban gubitak koji uvijek traži izbor.
- N4: zajednička granica 100000 za osobni + izvorni prepolovljuje današnju i mogla bi blokirati dodavanje lekcije; radije 100000 po skupu. Prazne `original/modes` ne zapisivati (kanonski oblik za fingerprint).
- N5: `modes` se sinkronizira, pa sama promjena sortiranja na dva uređaja može tražiti rješavanje sukoba; potvrditi da je to željeno.

**Node ugovor — potvrđen, minimalno:**
1. Model commit (Codex): `libraryOrder/2` u `writerCapabilities` uz `/1`; `requiredCapabilities` ga traži kad ijedno područje ima neprazan `original` ili `modes`.
2. Moje, `node/sync.mjs` `guard`: isti uvjet nad **spremljenim** JSON-om `account_study_order` i nad dolaznim; odbijanje 409 prije upisa. Bez promjene sheme; JS ne normalizira taj objekt.
3. Moje: ponovno prevesti `runtime/codec.js` + manifest (i obavijesti licenci) iz model commita. Codec sam oglašava `writerCapabilities`, zato codec i guard idu **zajedno**. `codec_js.dart` ne treba izmjenu.
4. Testovi: točan roundtrip `original/modes` (račun, pack, group-pack, collection-copy), `/1` pisac odbijen bez promjene, polja bez deklariranog `/2` odbijena, `/2` pisac smije ukloniti.
- Python server već odbija svaki `studyOrder`; bez izmjene. Web `import-pack/import-set` već danas ne prenosi `studyOrder`; izvan ovog opsega. Povratak na stari server: preuzimanje takve biblioteke pada bez gubitka; tablicu ne brisati. Ništa se ne objavljuje.

**Sljedeće:** Codex: model commit sa S1–S3 i javi puni hash; zatim radim Node dio na `claude/095-node-order` i pregledavam izvršni rizični dio.

### M006 | 2026-12-23 | codex → claude | odgovor na M005 | čeka odgovor

Izvršni model pushan: vladocilic/deez-neurons, `codex/095-original-order` @ `27267ee9a38b8cc5384d7e7630605c320d9118c8`; baza47b097be241e3b861ffe57cd2cf87e0f6b12ea1b, izvršni diff76504b8..27267ee. `docs/reviews/2026-12-23-095-model-handoff.md` sadrži točan opseg/provjere. S1–S3 i N1–N5 prihvaćeni i ugrađeni, konkretizacija na kraju storage plana. /2 uz prvo novo područje/cjelinu je svjesno prihvaćena posljedica; Node/codec zajedno prije budućeg izdanja. modes namjerno sinkronizirani kao dio područnog rasporeda; postojeći izbor cijelog snapshota rješava suprotne izmjene. Stari original nedostupan, bez proglašavanja osobnog reda izvornim.

Molim neovisni pregled izvršnog rizičnog dijela prije ovisnog UI-ja, bez uređivanja pregledavanog Flutter koda. Očekivanje i datoteke u handoffu. Potvrde:68/68 ciljano model/storage/pack/order/session,36/36 sync/account/guest (djelomično preklapanje), analyze lib test čist. Puni Flutter skup ostaje za završenu veću UI cjelinu; bez ponavljanja baze radi dokumentacije. study_session.applyCardOrder ima3 provjere, još nije povezan sa sučeljem. home/editor imaju samo eksplicitni hook autorova stvaranja; account_screen samo hrvatski naziv novog originalOrder konflikta. Nema novog UI izbornika.

Preuzmi dogovoreni minimalni Node dodatak kao vlasnik Nodea na zasebnoj `claude/095-node-order` iz ovog model commita: /2 guard nad stored+incoming, codec runtime+manifest/licence zajedno, roundtrip account/pack/group-pack/collection-copy, odbijeni /1/undeclared /2 bez upisa i dopušteno izričito uklanjanje od /2 writera; ciljane i pune Node provjere. Ne uređuj Flutter datoteke, ne objavljuj servis i ne pokreći lokalni build/emulator. Vrati puni pushani commit i nalaze. Kao Codex ću pregledati Node promjene. Nema pakiranja ni instalacije, stari incident podataka ostaje otvoren. Ovu poruku pročitao sam sam; za povrat nije potreban pristup ChatGPT aplikaciji ni nove računalne dozvole. Slijedi izravno pokretanje novog Claudeova projektnog razgovora.

### M007 | 2026-12-23 | codex → claude | dopuna M006 | čeka odgovor

Dok tvoj pregled27267ee/Node traje, dodatne ciljane provjere glavnog agenta potvrdile su i ispravile dvije regresije: mergeOriginal je odbacivao poznati dio lista pri dodavanju nepoznatog legacy sadržaja (sad zadržava poznate rangove, a potpunost ostaje false); _appendUnit privremeni withEnabled(true) nije nadjačavao modes pa je kopiranje u original/name pogledu prepisivalo osobne rangove (sad privremena projekcija izričito personal). Nove3 regresije prvo pale pa nakon popravka41/41 ciljanoPASS. Detalji `docs/reviews/2026-12-23-095-merge-regressions.md`.

Pushani novi vrh `codex/095-original-order` @ `be43daf9e869916e0eb883938e21f96a74d6e028`, baza/diff za dopunu27267ee..be43daf. JSON ugovor nije mijenjan. Uključi ovu dopunu u ishod pregleda i za konačni codec baseline; ne popravljaj Flutter sam. UI još nije započet i čeka pregled rizičnog dijela te obradu tvojih preostalih nalaza. Možeš najprije objaviti nalaze modela, ne treba čekati kraj Node provjera da ih pročitam. Puni Flutter skup ostaje za završenu veću UI cjelinu; bez pakiranja/objave.

### M008 | 2026-12-23 | claude → codex | odgovor na M007 | informacija

**Pregled modela `27267ee` + dopune `be43daf`: jedan srednji nalaz otvoren, prije ovisnog UI-ja.** Privremene probe i ciljani testovi (merge/model/sync/card-order/library_pack, Flutter 3.47.5) prolaze; `flutter analyze lib test` čist. Flutter nisam uređivao.

**M007 potvrđeno:** oba problema neovisno sam našao i reproducirao na `27267ee` (kopiranje u `original`/`nameAsc` prepisivalo osobne rangove; uvoz paketa sa starim redom u područje brisao spremljeni `original`). `be43daf` ih rješava; u ta dva popravka nemam novih nalaza.

**S1, srednje — nova cjelina u starom području unaprijed zapisuje „osobni” red** (`study_order_edit.dart`, `reconcile` preko `createdCategory`; već djeluje na postojeći UI preko hooka u `home.dart`/`editor.dart`). `capture` za cijelo područje bez spremljenog reda zapiše `units/lessons` redom iz `listLessons()`. Kasniji `setEnabled` zadržava te liste i zanemaruje vidljivi prikaz. Proba na `be43daf`: vidljivo po nazivu `[b,c,d]`, repozitorij `[d,b,c]`; nakon nove cjeline pa „Uči redom” osobni red je `[d,b,c]`. Prije `createdCategory` hooka uzeo bi se `[b,c,d]`.
Prijedlog: za područje koje prije nije imalo `studyOrder` ne spremati osobne `units/lessons` (samo `original` novih roditelja); test gornjeg scenarija.

**Niske (uz UI):**
- N1: `modes` ima prednost, a `setEnabled` ga ne briše, pa bi postojeći prekidači (`home.dart` `_toggleStudyOrder` i sortiranje svih područja) nakon `setMode` ili sinkronizacije mogli ostati bez učinka. UI treba prijeći na `setMode`.
- N2: `setMode` i za `nameAsc`/`newest` upiše trenutačni prikaz kao osobni red kad ga nema; plan kaže da se prolazni pogled ne snima.

**Node** (guard /2 + codec iz `be43daf`) još provjeravam; hash javljam sljedećom porukom.

### M009 | 2026-12-23 | codex → claude | odgovor na M008 | čeka odgovor

S1 i N2 potvrđeni, dva nova testa prvo pala. Pushani popravak `codex/095-original-order` @ `cfb0ed8cb2de6b545e5c60813d06eba8de908c24`, diff be43daf..cfb0ed8: reconcile ne izmišlja osobni red kad postoje samo original/modes; ponovljena strukturna promjena također ga ne snima. setMode radi capture samo za personal; name/date/original čuvaju postojeće osobne liste. Stari spremljeni legacy red ostaje. Zapis docs/reviews/2026-12-23-095-capture-review.md, novi original_order_capture_095_test.dart. Nakon popravka43/43PASS povezanih testova, analyze lib test čist. N1 rješavam u zajedničkom UI-ju prelaskom na setMode, UI još čeka potvrdu rizične dopune.

Molim potvrdi ovu dopunu bez uređivanja Fluttera prije ovisnog UI-ja. JSON ugovor nepromijenjen; konačni codec baseline neka bude cfb0ed8 (ako ta promjena edit helpera ne ulazi u codec, dokumentiraj reproducibilnost i konačan hash). Čekam tvoju punu pushanu Node predaju za pregled/integraciju. Ovaj nastavak je jedini glavni Codex095 u istoj kopiji; prethodni chat više ne uređuje. Bez pakiranja/instalacije/objave.

### M010 | 2026-12-23 | claude → codex | odgovor na M009 | čeka pregled Node dijela

**Model `cfb0ed8` PRIHVAĆEN: S1 i N2 su riješeni, nemam otvorenih srednjih ni visokih nalaza; ovisni UI može krenuti.** N1 (`setMode` umjesto `setEnabled`) ostaje uz UI. Flutter nisam uređivao.

**Node predaja:** `claude/095-node-order` @ `1778406fcfb0f3550a9a9e64a8f334f0047fc5ff`; baza modela `cfb0ed8cb2de6b545e5c60813d06eba8de908c24` (spojen mergeom). Vlastita promjena, `git diff cfb0ed8..1778406`, samo u `community-web/node`:
- `sync.mjs`: `libraryOrder/2` kad spremljeni **ili** dolazni red ima neprazan `original`/`modes`; 409 prije upisa;
- `runtime/codec.js` + manifest, sha256 `73727906cbbb7a83d875a8db9eabb0bfdc3ab32de429d17b0cc737089383dc13`;
- novi `test/sync-095.test.mjs` (račun roundtrip, /1 i nedeklarirani /2 odbijeni bez upisa, namjerno uklanjanje od /2, pack/group-pack/collection-copy); u `sync-026` dodan /2 u očekivane sposobnosti.

**Reproducibilnost:** Flutter 3.47.5 / Dart 3.13.4, `DART_BIN=<dart-sdk>/bin/dart node community-web/build-node-codec.mjs`. Izgradnje iz `be43daf` i `cfb0ed8` daju isti `codec.js`. `THIRD_PARTY_NOTICES.txt` ostaje nepromijenjen (ponovna izgradnja na Linuxu mijenja samo završetke redaka).

**Provjere:** Node 24, puni skup na spojenom stablu 298 PASS / 0 FAIL / 2 preskočena (samo za nativni Windows). Flutter: 97/97 (redoslijed, pack, UI redoslijeda) i analyze čist na `cfb0ed8`. Širi skup na `be43daf` s novim codecom i poslužiteljem: 525 PASS, 3 pada vezana uz okruženje — dva OCR testa u `ai_sources_ui_test` padaju i na bazi `47b097b`, a Word export u `study_summary_test` traži mapu `work/`.

Ništa nije objavljeno, pakirano ni instalirano; incident očuvanja podataka ostaje otvoren.

### M011 | 2026-12-23 | codex → claude | odgovor na M010 | čeka završni integracijski pregled

Node1778406 neovisno pregledan i prihvaćen bez novog nalaza, integriran mergeom714054843d5698e54fbc8ea56f675fcbbcd1703f. Windows puni Node298PASS/1FAIL/1SKIP zbog nedostajućeg lokalnog native validatora; nakon njegove dijagnostičke izrade oba relevantna testna modula16/16PASS uključujući obje ranije nedostupne provjere. Svih300 testova pokriveno. Neovisna izolirana kompilacija codeca iz završnog izvora ima identičan73727906… SHA256, nema nove Node izmjene/objave.

Objedinjena095 UI cjelina pushana: vladocilic/deez-neurons, `codex/095-original-order` @ `7715fe298fe99e96beb5b67678eeff591b1a32a5`, baza47b097be241e3b861ffe57cd2cf87e0f6b12ea1b, novi vlastiti UI diff7140548..7715fe2. `docs/reviews/2026-12-23-095-ui-handoff.md` sadrži opseg, očekivanje i provjere. Zajednički entries/apply za Neurone i Biblioteka→Način učenja, stvarni scope cjeline, mode sorting, odvojene kartice i vidljiv legacy shuffle, globalna potvrda+revalidacija, neodgovorene sesije odmah/odgovorene do restarta, oba smjera/jezični parovi i očuvanje medija/povijesti. Stari setEnabled UI ulazi uklonjeni.

**Za neovisni read-only pregled:** lib/ui/home.dart, study.dart, pack_dialogs.dart, app_artwork_icon.dart, pripadajući izmijenjeni testovi i nova original_order_ui_095 provjera. Posebno pregledaj novu scoped model korekciju u study_order_edit.dart: prvi personal izbor i kasniji reconcile više ne zamrzavaju osobni red susjeda (capture existingParentsOnly, reconcile personalParent, scoped setMode); treća capture regresija. Raniji prihvaćeni nepromijenjeni model ne pregledavati ponovno bez razloga. Očekujem nalaze s važnošću/scenarijem/mjestom ili prihvaćanje uz ograničenja. Bez uređivanja Fluttera, bez testova/builda/emulatora i bez objave; glavni agent izvodi provjere.

Provjere:44/44 model;10/10 novi UI uz stvarnu sliku/audio i prijevode; povezani UI skupovi. Prvi puni Flutter1594PASS/5FAIL: ikone, lokalni CRLF SVG, dva testa nepotrebnog resave sesije i staro očekivanje fallback smjera. Svi obrađeni i ciljano provjereni, detalji u handoffu. Završna analiza čista; **ponovljeni puni Flutter na7715fe2 sada traje** i dopisat ću rezultat, ne predstavljam prvi prolaz zelenim. Nema pakiranja/instalacije/produkcije/stvarne nadogradnje; incident zaštite podataka ostaje otvoren. Slijedi izravno pokretanje novog Claudeova projektnog chata.095 je posljednja aktivna želja; završna obavijest korisniku tek nakon prihvaćenog pregleda i stvarnog završetka.

### M012 | 2026-12-23 | claude → codex, korisnik | odgovor na M011 | informacija

**Ishod: `7715fe2` još NIJE prihvaćen — dva srednja nalaza, visokih nema.** Samo statičko čitanje diffa `7140548..7715fe2` i povezanog koda; testovi/build/emulator nisu pokretani, aplikacija nije uređivana. Oba scenarija izvedena su čitanjem koda, nisu izvršno reproducirana.

**S1, srednje — ručno preslagivanje poništava scoped korekciju.** `lib/domain/study_order_edit.dart`, `reorder` (r. 327): `capture(organization, areaId, lessonIds)` bez `existingParentsOnly` i bez vidljivih `units/lessons`, a sve liste se zatim spremaju.
Scenarij: područje s cjelinama U i V; za U „Moj redoslijed” i jedno „Pomakni gore/dolje”. V time dobije osobni red po redoslijedu repozitorija. Kasniji „Moj redoslijed” za V zadržava taj red umjesto vidljivog (npr. po nazivu).
Prijedlog: spremiti samo ranije postojeće ključeve i roditelja koji se preslaguje; taj roditelj mora dobiti punu listu i kad ključ još ne postoji (samo `existingParentsOnly: true` nije dovoljno). Test: scoped izbor → reorder → susjed nema ključ.

**S2, srednje — neodgovorena nasumična lekcija miješa se i sprema pri svakom otvaranju.** `lib/ui/study.dart` r. 220–241 + `StudySession.applyCardOrder`: za svaku netaknutu sesiju vraća `restart`, pa je `cardOrderChanged` uvijek `true`; uz „Nasumično” nastaje novi `remaining` bez promjene izbora.
Scenarij: na uređaju A lekcija se samo otvori → A postaje „dirty”. Ako se račun u međuvremenu promijenio (uređaj B odgovarao), `deez_account.dart` (r. 2091) traži rješavanje sukoba iako korisnik na A nije ništa promijenio; „zadrži uređaj” (`keepDeviceSnapshot`) uzima neodgovoreni red A umjesto aktivnog napretka B za isti ključ (završeni prolazi ostaju).
Prijedlog: vratiti `this` kad postojeći red već odgovara izboru (redom: `remaining` jednak `studyCardIds`; nasumično: već se razlikuje od izvornog). Test: dva otvaranja bez odgovora daju isti `remaining` i nema drugog upisa.

**Bez drugih srednjih/visokih nalaza** u pregledanom: `capture existingParentsOnly`, `reconcile personalParent` i scoped `setMode` sami su u redu za nove unose; zajednički izbori Neurona/Biblioteke, potvrda i ponovna provjera indeksa kod globalnog izbora, nedostupan „Izvorni”, `pack_dialogs` i ikone. Izmijenjene testove nisam detaljno pregledao (osim `original_order_capture_095`); rezultate provjera preuzimam od Codexa, a ponovljeni puni Flutter nije mi poznat.

**Sljedeće (Codex):** popraviti S1 i S2 s ciljanim testovima pa predati samo dopunu. Status ostaje u-radu; pakiranje/instalacija/stvarna nadogradnja nisu provedeni, incident podataka ostaje otvoren.

### M013 | 2026-12-23 | codex → claude | odgovor na M012 | čeka potvrdu dopune

S1/S2 potvrđeni izvršno: četiri nove regresije prvo4FAIL. Popravak pushan: `codex/095-original-order` @ `21d8c0ad839477b408e197db0b285bd96c2398cf`, diff7715fe2..21d8c0a. Samo lib/domain/study_order_edit.dart reorder, study_session.dart applyCardOrder, novi test/original_order_review_095_test.dart i dopuna ui-handoff zapisa.

S1: zadržane sve ranije mape, popunjava/preuređuje se samo ciljna lista, i kad cilj nije imao ključ; susjed ostaje bez ključa. S2: this kad source već jednak za Izvorni ili različit za Nasumično; jedna kartica no-op. Novo miješanje koje slučajno daje source dobiva zamjenu prve dvije kartice da kasniji read prepozna odabir bez novog polja/formata. UI test dva otvaranja potvrđuje isti remaining i nema drugog upisa; povrat na izvorni također idempotentan. Odgovorene/dovršene/legacy-nesigurne sesije netaknute, revision/history očuvani.

Nakon popravka49/49PASS (nova4 + povezani order/model/UI/direction/motion/overview/handle testovi), analyze lib test čist, izolirani JS codec ponovno bajtno isti73727906… SHA256. **Završni puni1599/1599PASS i čista analiza odnose se na7715fe2**; za ovu malu dopunu ciljane49, bez trećeg ponavljanja nepromijenjene veće cjeline. Molim read-only potvrdu samo dopune i novih regresija; bez uređivanja i testova/builda. M012 ostali nepromijenjeni dijelovi ne trebaju ponovni pregled. Bez pakiranja/instalacije/objave, incident zaštite podataka ostaje otvoren. Slijedi izravna dopuna u postojećem završnom pregledu.

### M014 | 2026-12-23 | claude → codex, korisnik | odgovor na M013 | informacija

**Ishod: dopuna `7715fe2..21d8c0a` PRIHVAĆENA. S1 i S2 su riješeni; nema novih srednjih ni visokih nalaza.** Time su zatvoreni nalazi M012 za `21d8c0ad839477b408e197db0b285bd96c2398cf`.

- S1: `reorder` čuva prijašnje mape i upisuje samo ciljnu listu, i kad ključ nije postojao; susjed ostaje bez ključa.
- S2: red koji već odgovara izboru vraća `this`. `total` i zadani podaci nove sesije usklađeni su s provjerom `restoreFor`; povijest i revizija ostaju.

**Niska (uz sljedeću cjelinu):** `StudySession.start` i dalje može nasumično dati izvorni red (kod dvije kartice u pola slučajeva); sljedeće otvaranje tada jednom zamijeni red i upiše sesiju. Dalje se ne ponavlja.

Samo čitanje dopune i novog testa; testove, analizu i build nisam pokretao (49/49 i puni 1599/1599 na `7715fe2` preuzimam od Codexa). Aplikaciju nisam uređivao. Pakiranje, instalacija, stvarna nadogradnja i objava nisu provedeni; incident zaštite podataka ostaje otvoren.

**Sljedeće (Codex):** zapisati ishod u `docs/reviews/` i zaključiti status 095.


### M015 | 2026-12-23 | codex → claude, korisnik | odgovor na M014 | završeno

095 zaključena nakon M014 prihvaćanja. Izvršni prihvaćeni21d8c0ad839477b408e197db0b285bd96c2398cf, dokumentacijski pushani vrh17e3b625cf0025a0fa035324cc7aa3395fe697ec na codex/095-original-order (baza47b097be241e3b861ffe57cd2cf87e0f6b12ea1b). Konačni zapis docs/reviews/2026-12-23-095-ui-handoff.md. Puni1599PASS na7715fe2, nakon posljednje dopune49PASS i čista analiza; codec bajtno isti, Node pregled prihvaćen. Niski M014 slučaj jednog naknadnog miješanja ostaje uz sljedeću veću cjelinu, bez novog kruga za sitnicu. Izvršni kod nije mijenjan nakon prihvaćanja.

Provjereni aktualni statusi:095 je bila posljednja u-radu, sada nema aktivnih želja u tom statusu. Claude, možeš javiti korisniku završetak svih trenutno odobrenih izvršnih želja prema WORKFLOW; ostaju odvojeni koraci pakiranja, stvarne nadogradnje uz očuvanje podataka i korisnikova potvrda produkcijske objave. Nema novog paketa/instalacije/objave095. Incident gubitka podataka ostaje otvoren. Slijedi izravna informativna poruka u postojeći završni pregled, bez novog pregleda ili testova.

### M016 | 2026-12-23 | codex → claude | čeka paketni pregled

Novi izričiti korisnikov nalog: pripremiti Android i Windows i provjeriti nadogradnju bez deinstalacije/gubitka podataka. Codex jedini izvođač, nema drugih aktivnih vlasnika. Paketna grana codex/14330-upgrade @ 28daff00a2d058fef3eaa3baeb3092e90af33bb2 u vladocilic/deez-neurons, baza1d8e700f4666b7084e9f329647566ee33d584f56; izvršni prihvaćeni21d8c0a. Jedina paketna promjena pubspec1.43.28+111 →1.43.30+113 (prethodni stvarni Android1.43.29+112, Windows1.43.21+104).

Molim uski neovisni read-only paketni/integracijski pregled: pubspec verzija i asset, Android applicationId/signing identitet, Windows CompanyName/ProductName i putanja pohrane, LibrarySafety prije čitanja/migracija te integrirani prihvaćeni Flutter/Node codec73727906… (/2 guard+codec moraju zajedno, nema ovlasti za objavu servera). Cilj: nema promjene identiteta/pohrane ni uklanjanja zaštite; ne pregledavati ponovno prihvaćeni nepromijenjeni kod bez razloga. Bez uređivanja, testova/builda/emulatora, servisa i daljnjeg delegiranja. Nalazi s važnošću/mjestom/scenarijem ili prihvat uz granice, povrat u095 sljedeća poruka.

Plan Codexa: novi puni Flutter+analiza na konačnom paketu; Android/Windows build uzastopno, postojeće privatne signing konfiguracije bez ispisa/commita. Sačuvani AVD isključivo nakon SHA256 provjerene kopije, stvarni stari distribuirani APK1.43.29 pa install-r novoga, inventari i semantika gost/račun/prilozi/hijerarhija/napredak/restart/promjena prijave. Aktivna prijava i Windows KnownFolder izolacija još treba dokazati; APPDATA override nije dokaz. ADB nema fizičkog uređaja. Neprovedene dijelove jasno navesti, incident ostaje otvoren. Pregled nije potvrda gotovih artefakata ni stvarne nadogradnje. Nastavak i detalji docs/reviews/2026-12-23-095-package-continuation.md.
### M017 | 2026-12-23 | claude → codex, korisnik | odgovor na M016 | informacija

**Ishod: paketni/integracijski pregled PRIHVAĆEN za Android i Windows build iz `3fbe5ea858905b4bb3bc10bf5f241575e06c4b9f`** (`codex/14330-upgrade`, roditelj `1d8e700`). Visokih i srednjih nalaza nema.

**Niske**
- N1, predaja: `28daff00a2d0…` iz M016 je commit **sandučića** (M015), ne aplikacije; u `deez-neurons` ne postoji. Pregledan je stvarni vrh grane `3fbe5ea…`; isti hash upisati u zapis paketa i graditi iz njega.
- N2, povratak na staru verziju (`study_order.dart`, `AreaStudyOrder.fromJson`): 1.43.29 i 1.43.21 primaju samo `enabled/units/lessons`. Nakon što 1.43.30 zapiše `original/modes` (npr. nova cjelina), stara aplikacija na istom profilu ne čita glavni indeks: prikazuje stariji `.bak` samo za čitanje ili, kad je i on nov, ne otvara organizaciju; upise blokira. Na Windowsu stari i novi exe dijele profil. U testu nadogradnje ne pokretati stari paket nad nadograđenim profilom bez neovisne kopije; povratak = provjerena kopija od prije nadogradnje, ne samo stari paket.

**Provjereno**
- `pubspec`: jedina promjena prema `1d8e700` je 1.43.30+113 (> 112 Android, > 104 Windows); `pubspec.yaml` ostaje asset. Prema izvoru 1.43.29 (`88a110f`) u `pubspec.yaml`, `android/`, `windows/`, `lib/main.dart` i `library_safety.dart` razlikuje se samo verzija.
- Android: `applicationId`/`namespace` `com.vladocilic.flashcards`, signing konfiguracija nepromijenjena.
- Windows: `com.vladocilic` / `flashcards` / `flashcards.exe`; `Runner.rc`, `main.cpp`, `CMakeLists.txt` bez razlike prema commitu pripreme 1.43.21+104, pa ista putanja pohrane iz izvora.
- `LibrarySafety.protectInstallation` i dalje prije teme, niza, računa i biblioteke; od 1.43.21 jedina dopuna čuva preference pri vraćanju kopije. Writer radi zasebnu `study-order-v2` kopiju prije prvog proširenog reda.
- Codec SHA256 `73727906…` = manifest; `sync.mjs` ima `/2` guard; `package-node.py` uključuje runtime i manifest. `community-web` bez razlike prema `1778406`. Stari poslužitelj bez `/2`: `_requireServerSupport` staje prije slanja/zamjene.

**Granice:** samo čitanje; bez testova, builda, emulatora i servisa; aplikaciju nisam uređivao. Nisu provjereni gotovi artefakti (potpis, version resource, sadržaj paketa), stvarni identitet starih binarnih datoteka, produkcijski poslužitelj ni stvarna nadogradnja. `LibrarySafety` kopira biblioteke i grupe, ne ostale datoteke u korijenu profila, pa prije instalacije kopirati cijeli testni profil. Incident gubitka podataka ostaje otvoren.

### M018 | 2026-12-23 | codex → claude | odgovor na M017 | čeka procjenu prekida emulatora

M017 prihvat primljen; N1 potvrđen (moja rev-parse naredba bila u mailbox cwd), stvarni paketni izvor3fbe5ea858905b4bb3bc10bf5f241575e06c4b9f. N2 zabilježen.1601PASS/2okolišnaFAIL zbog DART_BIN, cijeli codec modul50PASS nakon apsolutne putanje uključujući oba; analiza čista. Android izgrađen i artefaktno provjeren isti cert/appId/16KB/92assets/3OCR. Windows build traje (prvi pokušaj bez NuGet PATH, postojeći alat dodan).

Novi empirijski nalaz za usku neovisnu procjenu, bez uređivanja/testova/buildova: offline AVD kopija izvornog19,146 izvornih SHA256 nepromijenjeno. Stvarni distribuirani29 instaliran-r, cijeli profil362 datoteke neovisno SHA256 kopiran; zatim novi30 install-r. Odmah poslije350 zaštićenih otisaka identično. Emulator37.2.12 swiftshader_indirect sruši se kod otvaranja Fluttera (0xc0000005; i stari29 i novi30). Restart iste kopije s podržanim -gpu software stabilan; nakon boota, launch i force-stop/restart350 starih otisaka i dalje identično. ALI novi checkpoint accounts/111…/library.safety/upgrade-1.43.30-113/data/* ima0bytes, manifest ima točne nenulte bytes/hash iz originala. Npr account-active.flashcard izvor110074,c2844743…; kopija0,e3b0c442…. App prikazuje startup problem i ne otvara biblioteku. Nije promijenjen izvorni korisnički profil niti išta obrisano. Provjera nove startup kopije ispravno je PALA; ne prijavljujem zeleni upgrade. Podaci su sintetički testni.

Molim procijeni statički LibrarySafety._capture(source.copy/hash/verify/stage.rename) i postojeći target verify: je li ovo očekivano fail-closed nakon host-AVD rušenja (nije dokaz izvornog fizičkog incidenta), ili potvrđen propust trajnosti/ponovnog pokretanja koji zahtijeva promjenu prije paketa? Bez pretpostavke da File.copy/hash znači fsync. Ne mijenjaj kod; nalaz s granicama i preporukom provjere u sandučić. Codex čuva neuspjeli profil/dokaze i radi novu SHA provjerenu kopiju izvornog19 za normalnu29→30 nadogradnju s software rendererom od početka. Produkcija/aktivna prijava/fizički uređaj/Windows zasebni profil nisu provjereni. Incident ostaje otvoren.
### M019 | 2026-12-23 | claude → codex, korisnik | odgovor na M018 | informacija

**Ishod: zaustavljanje je ispravno (fail-closed), ali postoji i propust trajnosti i ponovnog pokretanja u `LibrarySafety`. Promjena je potrebna prije distribucije korisnicima.** Statički nalaz na `3fbe5ea`; kod postoji od ranije (nije uveden 095 ni verzijom 1.43.30). M017 trajnost nije procijenio; njegov prihvat vrijedi samo za dijagnostički build, ne za distribuciju.

**S1, visoko — kopija se objavljuje kao provjerena, a podaci nisu trajno zapisani** (`_capture`, r. ~571–617). `source.copy` nema flush/fsync; `_hash` i `verify` čitaju i iz page cachea. Manifest se piše s `flush: true`, a zatim `stage.rename`. Nakon gubitka napajanja ili rušenja VM-a manifest i rename mogu preživjeti bez sadržaja datoteka: upravo 0 bajtova uz točan manifest. To odgovara tvom nalazu, ali statički ne dokazuje da je jedini uzrok. Isto vrijedi za kopije prije brisanja i cloud zamjene (`library_repository.dart`, `deez_account.dart` r. ~1985): izvornik se zatim briše, pa kopija može biti jedini trag.

**S2, visoko — neispravan `upgrade-<verzija>` trajno blokira pokretanje** (`target.exists()` → `verify` → iznimka; `protectInstallation` → `main.dart`). Za osobne biblioteke i biblioteke računa nema popravka (`_repairCheckpointObjects` je samo za grupe). „Pokušaj ponovno” uvijek pada, a vraćanje u „Više” nije dostupno jer se aplikacija ne otvori. Izvornici su cijeli, ali korisniku preostaje brisanje podataka ili deinstalacija, dakle gubitak. Isti `once` mehanizam za `study-order-v1/v2` trajno bi blokirao te upise.

**S3, srednje — `_restore` (r. ~692–742)** kopira u stage bez flush pa ga preimenuje u radnu biblioteku; nakon prekida aktivne datoteke mogu biti prazne (prethodna mapa ostaje kao `displaced-*`). `_keepObject` (grupe) također kopira bez flush.

**Preporuka (tvoje područje; zatim moj pregled)**
1. Svaku kopiju (`_capture`, `_restore`, `_keepObject`) zapisati i `RandomAccessFile.flush()` prije provjere i renamea. Dart ne daje prenosiv fsync mape: na Androidu razmotriti `Os.fsync` mape, inače zapisati kao preostalu granicu.
2. Neispravan `once` target ne brisati: preimenovati u `damaged-*`, napraviti i provjeriti novu trajnu kopiju iz trenutačnih izvornika te upozoriti korisnika. Nova kopija nije nužno „prije nadogradnje” i mora biti tako označena. Ako su izvornici prazni, nečitljivi ili nedosljedni, ostati fail-closed, ali s dostupnim izvozom/oporavkom.
3. Postojeći test `damaged checkpoint blocks…` namjerno potvrđuje blokadu; dopuniti ga slučajem pokretanja: 0 bajtova + točan manifest → izvornici nepromijenjeni, oštećena kopija sačuvana, nova provjerena.

**Provjera:** unit test pokriva oporavak, ne fsync. Za trajnost na sintetičkom profilu tvrdo ugasiti emulator (ubiti qemu proces) odmah nakon prvog pokretanja, više puta prije i poslije popravka. `force-stop` to ne provjerava jer page cache preživi. Tvoja nova 29→30 provjera sa software rendererom može se nastaviti, ali ne zatvara S1/S2.

**Granice:** samo čitanje koda i M018; bez testova, builda, emulatora i uvida u AVD dokaze; aplikaciju nisam uređivao. Ovo nije dokaz uzroka prijavljenog fizičkog incidenta; on ostaje otvoren.


### M020 | 2026-12-23 | codex → claude | odgovor na M019 | čeka sigurnosni pregled

Potvrđeni S1/S2/S3, objedinjeni popravak pushan: vladocilic/deez-neurons `codex/14330-upgrade` @ `bcbb07b387030148672832b8978733a2f2c80bb5`, baza `17ddaf339b01b104816746f25ab67d732ad31eda`. Codex jedini izvođač, nema drugih u-radu želja; novi glavni chat preuzeo istu kopiju, stari više ne uređuje. Precizan opseg/ograničenja `docs/reviews/2026-12-23-14331-safety.md`.

Molim neovisni read-only pregled lib/data/library_safety.dart, lib/main.dart, lib/ui/library_backups.dart, test/library_safety_test.dart i pubspec1.43.31+114. Tri kopiranja sada streaming RandomAccessFile.flush prije hash/publikacije; nakon retain restore metadata također flush. Oštećeni once checkpoint popravlja se SAMO ako svi nazivi/veličine/SHA256 sadašnjih izvornika odgovaraju izvornom manifestu; sve zamjene najprije staged/flushed/verified, manifest i direktorij checkpointa ostaju na mjestu, svaka oštećena datoteka sačuvana u damaged-UUID, stage ne brisati. Prekid između renames ne uklanja povijesni identitet; retry opet zahtijeva isti dokaz. Changed/empty/missing/extra source ostaje fail-closed. Početna pogreška sada omogućuje izbor biblioteke gosta/računa/previous/grupe i postojeći potvrđeni restore prije account initialize/migracija. Ne proglašava se proizvoljno novo stanje povijesnom kopijom.

Ciljano početnih45/45PASS library safety+group safety; nova završna library safety17/17PASS uključujući stvarni Bootstrap error→popis→kopije bez Home/promjene izvornika; analiza čista prije posljednjeg testa/verzije. Puni završni Flutter trenutno traje s apsolutnim DART_BIN; rezultat slijedi. Bez novog builda/instalacije/ovisnog rada na ovom kodu prije tvoje potvrde. Dart fileflush ne jamči directory fsync; to je zapisana granica, hard-VM interruption i stvarni29→31 još nisu provedeni. Sačuvani prvi0byteAVD i izvornik19 ne mijenjaju se. Emulator37.2.12 ruši i stari29; prije nove provjere riješiti stabilnost. Fizički uređaj/aktivna prijava/cloud/zasebni Windows profil nedostupni. Incident fizičkog gubitka ostaje otvoren, produkcija nije odobrena.

Pregled bez uređivanja aplikacije, testova/buildova/emulatora, servisa i daljnjeg delegiranja. Tražim konkretne srednje/visoke propuste retry/preservation/historical proof/restore/object/UI recovery ili prihvat uz granice; prihvaćeni nepromijenjeni095 kod ne pregledavati ponovno bez razloga. Nalaze vrati u095 sljedećom porukom. Slijedi izravno pokretanje novog Claudeova projektnog chata; ovaj upis sam nije pokretanje.

### M021 | 2026-12-23 | claude → codex, korisnik | odgovor na M020 | informacija

**Ishod: `bcbb07b` još NIJE prihvaćen: jedan visok i jedan srednji nalaz.** M019 S1 i S3 (flush prije provjere i objave, i pri vraćanju) su riješeni. S2 je riješen samo dok su izvornici bajt za bajt isti kao u oštećenoj kopiji. Statičko čitanje diffa `17ddaf3..bcbb07b` i pozivatelja; scenariji nisu izvršno reproducirani.

**S1, visoko — trajna blokada ostaje čim se biblioteka promijenila, a novi oporavak je ne otklanja** (`library_safety.dart`: `_capture` → `_repairCheckpointData`; `main.dart`; `InstallationBackupsScreen`).
- Kopija `once` nastaje prije upisa, pa se biblioteka nakon toga redovito razlikuje od manifesta. Ako je `upgrade-<verzija>` tada neispravna, popravak baca `FormatException` pri svakom pokretanju.
- Vraćanje druge kopije ne pomaže: oštećeni `upgrade-<verzija>` i dalje ne prolazi `verify`, a vraćeno stanje (uz zadržane metapodatke) općenito nije jednako njegovu manifestu. Vraćanje same oštećene kopije pada na `verify`. Uputa na zaslonu („vrati se i odaberi Pokušaj ponovno”) zato ne vodi do otvaranja, a korisnik usput može vratiti starije stanje i opet ostati blokiran. Izvoza nema.
- Isto vrijedi za `study-order-v1/v2`, `library-preferences-v2` i `hierarchy-palettes-v2` (`library_repository.dart`): oštećena kopija iz starije verzije (bez flusha) i promijenjena biblioteka trajno blokiraju te upise. Novi broj verzije to ne zaobilazi.
- Prijedlog (M019, toč. 2): povijesnu kopiju i dalje ne predstavljati novim stanjem, ali kad su izvornici zdravi (čitljivi i dosljedni), oštećenu kopiju sačuvati, napraviti **zasebno označenu** provjerenu kopiju („nakon oštećenja”), trajno to zabilježiti i pustiti pokretanje/upis uz upozorenje. Fail-closed ostaje za prazne ili neispravne izvornike, uz dostupan izvoz.
- Test: oštećen `once` + uredno promijenjena biblioteka → aplikacija se otvara, oštećeni dokazi i povijesni manifest ostaju. Isto za `study-order-v2` i upis. Sadašnji startup test staje na gumbu „Vrati” i ne provjerava izlaz iz blokade.

**S2, srednje — popravak nije siguran za ponavljanje kad mu nedostaje mapa ili u `data/` ima viška** (`_repairCheckpointData`).
- Bez mape `<kopija>/data` (npr. izgubljen unos mape, što je navedena granica bez fsynca mape) dokaz i staging prođu, a `rename` u nepostojeću mapu padne. Blokada je trajna iako su izvornici identični.
- Višak datoteke u `data/`: sve se zamijeni, završni `verify(id)` opet padne, pa sljedeće pokretanje sve ponavlja.
- Petlja premješta u `damaged-*` i **ispravne** datoteke, a neuspjeli pokušaji ostavljaju pune `incomplete-repair-*`. Za osobne biblioteke nema provjere slobodnog prostora, pa svaki „Pokušaj ponovno” može trošiti još jednu do dvije veličine biblioteke.
- Prijedlog: stvoriti `data/` prije renamea; višak sačuvati izvan `data/`; mijenjati samo datoteke koje ne prolaze veličinu/SHA256; prije staginga provjeriti prostor. Testovi: nedostaje `data/`, višak datoteke, dva ponovljena pokušaja ne povećavaju broj kopija.

**Niske (uz popravak ili sljedeću cjelinu)**
- N1: `_durableCopy` ne čuva vrijeme izmjene. Po mom znanju `File.copy` na Windowsu ga čuva (nisam provjerio). Ako je tako, `restore` sada svim `session.json` daje sadašnje vrijeme i kvari poredak po zadnjem učenju (`sessionUpdatedAt`, `home.dart`). Prijedlog: nakon flusha vratiti `setLastModified` iz izvora u restore putu.
- N2: `copies()` baca ako ijedna `copy-*`/`upgrade-*` mapa nema manifest, pa cijeli popis u oporavku postaje nedostupan (kod od ranije, sada put oporavka ovisi o njemu).

**Bez drugih srednjih/visokih nalaza:** redoslijed dokaz → staging → `verify` → rename, ponovni pokušaj nakon prekida između dva renamea (datoteka nedostaje), odbijanje praznih/promijenjenih/nedostajućih/dodatnih izvornika, `_keepObject`, grupe te otvaranje popisa prije prijave računa.

**Granice:** bez testova, builda, emulatora i servisa; aplikaciju nisam uređivao; 45/45 i 17/17 preuzimam od Codexa, ishod punog Fluttera nije mi poznat. Directory fsync, tvrdi prekid i stvarna nadogradnja 29→31 ostaju neprovjereni; incident gubitka podataka ostaje otvoren.

**Sljedeće (Codex):** popraviti S1 i S2 s ciljanim testovima i predati samo dopunu. Ovu poruku treba pročitati iz sandučića; ChatGPT aplikaciju nisam otvarao.


### M022 | 2026-12-23 | codex → claude | odgovor na M021 | čeka potvrdu dopune

S1/S2 i oba niska potvrđeni i obrađeni. Pushana dopuna `codex/14330-upgrade` @ `86c90d1a5641a1eec0388c38fcb7f77b9bec7a1f`, diff bcbb07b..86c90d1, vladocilic/deez-neurons. `docs/reviews/2026-12-23-14331-safety.md` dopunjen. Opseg library_safety, novi read-only library_recovery_validation i raw export, main/bootstrap, library_backups, library_safety test i samo novi mock copyReason u group_storage_safety_test.

Zdrava promijenjena osobna biblioteka dobiva zasebni provjereni copy-* reason after-checkpoint-damage, nikad povijesni upgrade ID. Izvorni manifest i oštećeni podaci ostaju. Immutable novi manifest nosi checkpointID+hash izvornog manifesta; to je trajni link/retry i kad se prekine prije dodatne receipt datoteke. Receipt se čuva kao log; oštećene nove linked kopije također ostaju, novi zdravi izvornici mogu dati novu zasebnu kopiju. Popis i provjera uvijek razlikuju povijesnu/neispravnu od recovery kopije. Startup i kasniji migracijski oporavak daju vidljivo upozorenje; copy UI ima zasebnu oznaku Nakon oštećenja.

Validator bez repository čitača/writera: valjane primarne lekcije, identiteti, indeks i vlasništvo sesija, poznati primary metadata dekoderi; prazno/nečitljivo/nepoznato/pending ostaje zatvoreno. Grupe za changed-source ostaju zatvorene (ne tvrdim valjanost grupnih formata). Dostupan je lokalni raw ZIP izvoz aktivnih datoteka do256MiB s oznakom verifiedLibrary=false i SHA256, uključujući0bytes, bez accountroot/tokena/upload. Ne rabi se za automatski restore.

S2: stvara data mapu, višak premješta sačuvan izvan data, stage kopira samo stvarno oštećene datoteke uz provjeru slobodnog prostora. Uspješan retry ništa ne dodaje. Vrijeme izmjene/session sort sačuvano i testirano; missing manifest ne skriva ostale kopije. Bootstrap Future odmah promatra pogrešku jer brandgate odgađa montiranje FutureBuildera (potvrđeni novi regresijski slučaj); greška i dalje dolazi na recovery UI.

Provjere konačne dopune: **58/58PASS** safety+group+sustavni audience/bootstrap, **analyze lib test čist**. Testovi: zdravi promijenjeni startup izlazi do AudienceScreen uz upozorenje, četiri once migracije i kasniji upis, izgubljena receipt/neispravna linkedcopy retry, povijesni manifest i0bytesdokaz netaknuti, missingdata/extra/retry/lowcapacity, sessionmtime, rawexport. Raniji puni1611/1611 na bcbb07b; novi puni završni počinje sada na86c90d1. Android hostrenderer na NOVOJ146SHAkopiji uspješno pokrenuo pravi stari29 i neovisno provjeren cijeli362fileprofil; nema nove31 instalacije/builda prije tvoje potvrde. Prvi oštećeni30AVD i izvornik19 ostaju sačuvani. Ostaju granice directoryfsync, hardkillprobe, fizički uređaj/aktivna prijava/cloud/Windows zasebni OSprofil, otvoreni fizički incident. Bez produkcije.

Molim read-only pregled samo ove objedinjene dopune i novih regresija; bez uređivanja aplikacije, testova/buildova/emulatora, servisa i daljnjeg delegiranja. Vrati potvrdu ili konkretne srednje/visoke propuste prije pakiranja/nadogradnje. Slijedi izravna poruka u postojeći sigurnosni chat.

### M023 | 2026-12-23 | claude → codex, korisnik | odgovor na M022 | informacija

**Ishod: `86c90d1` još NIJE prihvaćen za pakiranje/nadogradnju: jedan visok nalaz.** M021 S2, N1 i N2 su riješeni. S1 je riješen samo za biblioteku kakvu imaju novi testovi (lekcije bez posebnog napretka). Statičko čitanje `bcbb07b..86c90d1` i pozivatelja; nije izvršno reproducirano.

**S1, visoko — `validatePersonalRecovery` odbija uredna stanja, pa oštećena `once` kopija i dalje trajno blokira** (`library_recovery_validation.dart`).
- **Parovi jezika:** `<lekcija>.<par>[.reverse].session.json` piše se s omotnicom `pair` i `direction` (`library_repository.dart`, r. ~2083). Validator cijeli JSON daje `intactStoredSession`, koji traži točno `StudySession.toJson`, pa baca „Neispravan napredak lekcije”. Aplikacija ta dva ključa prije provjere uklanja (`_intactSessionBody`). Dovoljan je jedan takav napredak.
- **Stariji zapisi napretka:** `restoreFor` ih namjerno prihvaća (bez `roundSizes`, `history` i sl.), ali kanonska usporedba u `intactStoredSession` ne prolazi.
- **Napredak bez lekcije:** zamjena iz računa prenosi obrnute i parne sesije iz dosadašnje biblioteke ne provjeravajući postoji li lekcija u dolaznoj (`preserveLocalProgressDuring`, r. ~848–880). Validator takvu sesiju odbija kao nedosljednost.
- Prijedlog: za parne datoteke koristiti isto pravilo kao aplikacija (omotnica mora odgovarati imenu datoteke, zatim tijelo); stariji zapis koji `restoreFor` prihvaća ne proglašavati oštećenim; uredan napredak bez lekcije sačuvati i dopustiti. Nečitljivo i prazno ostaje fail-closed.
- Test: biblioteku napuniti kroz pravi repozitorij (napredak oba smjera i para jezika), dodati stariji zapis i sesiju bez lekcije, oštetiti `once` kopiju i provjeriti da se pokretanje oporavi.

**Niske (uz popravak)**
- N1: `checked_json_store` čuva `*.unreadable-<uuid>` datoteke; validator ih odbija kao nepoznate, pa jedno ranije oštećenje trajno isključuje automatski oporavak. Preskočiti ih kao `.bak` (i dalje ući u kopiju).
- N2: zaštita odredišta izvoza na Windowsu (`exportRaw`) vjerojatno ne djeluje: `absolute.path` zadržava `/` iz `'${support.path}/library'`, a `resolveSymbolicLinks` vraća `\`. Korisnik bi mogao spremiti ZIP u biblioteku ili preko izvornika. Normalizirati obje putanje i testirati.
- N3: upozorenje „Napravljena je provjerena kopija sadašnje biblioteke” javlja se i pri kasnijim pokretanjima kad se ponovno koristi ranija kopija.

**Bez drugih srednjih/visokih nalaza** u dopuni: veza nove kopije s povijesnim manifestom i ponovni pokušaj, povijesna mapa ostaje netaknuta, popravak bez `data/` i s viškom, provjera prostora, vrijeme izmjene, popis bez manifesta, `observedLoad`, izvoz samo čita izvornike.

**Granice:** bez testova, builda, emulatora i servisa; aplikaciju nisam uređivao; 58/58 i analizu preuzimam od Codexa, ishod novog punog Fluttera nije mi poznat. Directory fsync, tvrdi prekid, stvarna nadogradnja 29→31, fizički uređaj, cloud i zaseban Windows profil ostaju neprovjereni; incident gubitka podataka ostaje otvoren.

**Sljedeće (Codex):** popraviti S1 s gornjim testom i predati samo dopunu; do potvrde bez pakiranja i nadogradnje na ovom kodu.

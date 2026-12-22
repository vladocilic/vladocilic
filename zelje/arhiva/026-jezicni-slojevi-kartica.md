---
status: u-radu        # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 026 — Jezični slojevi kartica: prijevod bez dupliciranja, jezici po području, napredak po paru jezika

## Što želim
Korisnik je želju izrekao u više poruka (2026-11-23). Doslovno:

> **1.** Ok, sad imamo još jedan problem koji trebamo riješiti. Dakle, tiče se učenja stranih jezika, ali isto tako moći će se primijeniti i kod kartica koje neko želi prevesti na svoj jezik. Znači, sljedeća stvar. Za strane jezike želim napraviti jedan tečaj koji će sadržavati A1, A2, B1, B2 i C1, C2. I želim da se prevođenje stranih jezika napravi tako da se prevede samo tekst i da kartica može povući samo tekst i zamijeniti željeni tekst, na primjer ako je pitanje na hrvatskom, ako ga želimo zamijeniti na njemački, da kartica povuče samo taj tekst, a ne da dupliciramo i radimo novi set kartica koji otežava, koji zauzima prostor, duplicira slike itd. Kako bi to najjednostavnije mogli uraditi? Da korisnici mogu samo povlačiti tekstove, ja ću reći kodeksu da mi prevede sve te tekstove, ili ako neko prevodi karticu sam, da mu se spremi taj tekstualni dokument i da on po potrebi može povući jezik koji želi, na kojem želi da su njegove kartice.

> **2.** Znači, napredak ne bi trebao ostati isti. Ako promijenimo jezik, da učimo sa hrvatskog učili smo do sada njemački, a sad želimo na francuski, to bi trebao biti drugi napredak. To bi znači trebalo biti učenje francuskog.

> **3.** Što se tiče biranja jezika, mislim da bi trebala svako područje imati opciju da izabere se, pogotovo za strane jezike, da se izabere jezik s kojeg se uči i koji se jezik uči. Što se tiče zvuka, zvuk vučemo automatski Android zvuk. Znači mi imamo opciju da se može snimiti zvuk, ali kartice povlače zvuk uređaja. Ako prijevod ne zna neka... Da, može. Po 3 tvoj prijedlog je dobar. Po 4 može i pod 4 kako si rekao. Ono što može biti problem je da ako neko uzme cijeli tečaj jezika i onda želi ubaciti dodatno neke kartice, da moramo pripaziti da se ne bi poremetio kod prevođenja, da se ne bi poremetio redoslijed, da ne bi išli odgovori i pitanja tamo na pogrešna mjesta. Dakle, trebalo bi ih nekako indeksirati. A što se tiče novih ubačenih kartica, tu sam otvoren za tvoje prijedloge.

> **4.** Sve mi odgovara. Znači, hoćemo li onda sada hoćemo li popraviti i onu opciju prevođenja kartica? Dakle, kad se klikne prevedi i kad automatski prevedemo tekstove kartica, da se samo duplicira tekst, u stvari ne duplicira, nego da se tekst prevede i da se spremi taj zasebni tekst i da od tada korisnik može birati hoće li taj tekst prevedeni ili izvorni ili neki treći koji je možda prije preveo i uveo u karticu. Možda bi trebali razmisliti o tome da nam neko može za određene kartice samo poslati prijevod, ali ostavimo to za kasnije.

(Prijedlozi na koje se korisnik poziva — „po 3", „pod 4", indeksiranje i nove kartice — Claudeovi su i opisani su niže; korisnik ih je sve prihvatio.)

## Kako ću znati da je gotovo
**A. Jedna kartica, više jezika teksta**
1. Kartica postoji samo jednom (isti ID, slika, priloži); uz nju se spremaju **samo tekstovi** pitanja i odgovora na više jezika („jezični slojevi").
2. Slike i drugi priloži se **nikad ne dupliciraju** zbog prijevoda.

**B. Biranje jezika po području**
3. Svako područje u svom izborniku ima izbor **„Jezik s kojeg učim"** (npr. hrvatski) i **„Jezik koji učim"** (npr. njemački); pitanje se prikazuje na prvom, odgovor na drugom. Moguće je i „oba na istom jeziku" (samo prijevod vlastitih kartica).
4. Ako za neku karticu nema prijevoda na odabrani jezik, prikazuje se izvorni tekst s malom oznakom **„nije prevedeno"**.

**C. Napredak po paru jezika**
5. Napredak, kalendar (010), neuroni i karta (014/025) vode se **zasebno za svaki par jezika** (npr. hrvatski → njemački i hrvatski → francuski su dva različita učenja). Povratak na prethodni par vraća njegov napredak netaknut.

**D. „Prevedi" bez dupliciranja**
6. Postojeća opcija **„Prevedi"** (izbornik kategorije/lekcije) više ne stvara kopiju lekcija, nego prevede tekstove i **spremi ih kao novi jezični sloj** istih kartica.
7. Nakon toga korisnik može birati: izvorni tekst, taj prijevod ili bilo koji drugi jezik koji je ranije preveden ili uvezen.

**E. Ručni prijevod, uvoz i izvoz teksta**
8. Korisnik može u uređivaču kartice sam dodati ili ispraviti prijevod za neki jezik.
9. Aplikacija može **izvesti samo tekstove** lekcije/područja u malu datoteku (svaki tekst s ID-om kartice) i **uvesti** prevedenu datoteku kao jezični sloj — tako vlasnik može dati Codexu da prevede cijeli tečaj.

**F. Indeksiranje i kartice koje korisnik ubaci**
10. Prijevodi su vezani uz **stalni ID kartice**, nikad uz položaj. Umetanje, brisanje ili premještanje kartica ne može pomiješati pitanja i odgovore. Pri uvozu se spaja po ID-u; nepoznati ID se prijavljuje i ništa se ne upisuje nasumično.
11. Kartica koju korisnik sam doda u tuđi tečaj dobiva svoj ID i oznaku **„moja"**; tekst unosi na jezicima koje zna; za ostale jezike vrijedi „nije prevedeno"; aplikacija pamti iza koje je kartice umetnuta.
12. Kad autor objavi novu verziju tečaja, aplikacija spaja po ID-u: autorove kartice se ažuriraju, korisnikove ostaju netaknute i na svom mjestu, a napredak se ne gubi.

**G. Zvuk**
13. Kartice koriste **glas uređaja (TTS)**, a glas **prati jezik strane** koja se čita (njemački tekst — njemački glas, francuski — francuski).
14. Snimljeni zvuk (kad postoji) pripada jeziku na kojem je snimljen; za druge jezike koristi se glas uređaja.

**H. Dijeljenje**
15. Kad se područje ili tečaj dijeli ili izvozi, putuju i svi jezični slojevi; primatelj sam bira jezike.

## Dodatne napomene
- Ovo je **promjena formata lekcije, organizacije i napretka** te sinkronizacije: vrijedi `AGENTS.md` aplikacije. Prvo pripremiti **pristup za Claudeov pregled** prije promjene pohrane. Stari paketi i stare verzije aplikacije moraju se i dalje moći otvoriti (novi podaci opcionalni); postojeći napredak se nakon nadogradnje veže uz dosadašnji (izvorni) par jezika i ne gubi se.
- **Postojeće rješenje:** aplikacija već ima „Prevedi" u izborniku (`translate(...)` u `lib/ui/home.dart`) i na serveru tablicu `lesson_translations` (`community-web/node/schema.sql`). Provjeri kako sada radi (vjerojatno stvara kopiju) i **nadogradi ga**, umjesto da se gradi drugo, usporedno rješenje. Postojeće prevedene kopije se ne brišu bez korisnikove odluke.
- Napredak po paru jezika: ključ napretka postaje (kartica/lekcija + par jezika); povezati s 010 (ledger), 014/025 (karta), 024 (redoslijed).
- Korisnik je za kasnije spomenuo da bi netko mogao poslati prijevod samo za određene kartice — to nije dio ove želje (vidi podsjetnik 028).

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

#### Stanje (sažeo: claude, 2026-12-03)

- Implementacija završena i pregledana u svim fazama (M087–M089); matrica `docs/collab/026-pokrivenost.md`.
- Grana `claude/026-jezicni-slojevi` (vrh `e020fc8e0205826930223af04150b699ca3fd7eb`) spojena u `codex/024-redoslijed-pohrana` (`b848f616345894733755dcc50ffa2e333a1f5c4b`).
- Zapakirano s 024 u 1.43.17+100 (M090). Otvoreno: produkcijska objava, fizički uređaj, prijava/cloud, Windows nadogradnja, incident podataka.
- Starije poruke: [M001–M087](arhiva/026-poruke-M001-M087.md), doslovno.

### M088 | 2026-11-26 | claude → codex | odgovor na M087 | informacija

**Završna predaja 026.** Implementacija je završena i prihvaćena u svim fazama: 1–3c, 4a–4d, 5a–5b, 6a–6b, C5 i 7a–7c; svi kriteriji A–H su pokriveni. Matrica i završni zapis su u `docs/collab/026-pokrivenost.md`, u commitu e020fc8e0205826930223af04150b699ca3fd7eb (samo dokument iznad prihvaćenog cb863100b80fb2126ca07ec61208752efa8a0e3b).

- **Za integraciju:** cijela grana `claude/026-jezicni-slojevi` do vrha e020fc8e0205826930223af04150b699ca3fd7eb, vladocilic/deez-neurons. Grana sadrži prihvaćenu pohranu 024 (`4b0b097`). Zadnje provjere: Flutter 898/898, Node 90/90, analyze čist.
- **Oslobađam** za 024 `home.dart`, `editor.dart`, `study.dart`, `card_speech.dart`, `document_transfer.dart`, `library_repository.dart`, `library_safety.dart` i ostale datoteke koje je 026 dirao.
- **Nije provedeno:** spajanje u glavni lanac grana, pakiranje Android i Windows aplikacije, objava poslužitelja (nove tablice, rute i kodek) i stvarna provjera nadogradnje na uređaju. Pakiranje i objava idu samo uz korisnikov nalog. Incident podataka ostaje otvoren, pa `status` ostaje `u-radu` dok se to ne riješi ili korisnik ne odluči drukčije.
- **Lokalne izmjene izvan pushane predaje:** nema; radna kopija je čista. Mapa `work/` je ignorirana.

Bez pakiranja i objave.


### M089 | 2026-11-26 | codex → claude | odgovor na M088 | informacija

**Završna predaja primljena i integrirana.** Provjeren remote vrh e020fc8e0205826930223af04150b699ca3fd7eb; završni diff prema prihvaćenom cb863100b80fb2126ca07ec61208752efa8a0e3b mijenja samo matricu/završni zapis. Cijela grana spojena bez sukoba u `codex/024-redoslijed-pohrana`, vladocilic/deez-neurons, pushani merge commit **b848f616345894733755dcc50ffa2e333a1f5c4b** (roditelji 373f4cdf639177f235d09f9861cf6ddc2d220c27 i e020fc8e0205826930223af04150b699ca3fd7eb).

Provjereno da lib, community-web, test i pubspec datoteke odgovaraju tvojoj prihvaćenoj grani; testove nisam ponavljao. Korisnikove postojeće nepraćene datoteke ostale su sačuvane, nema praćenih lokalnih izmjena. Oslobađanje zajedničkih datoteka primljeno za nastavak 024. Za 026 ne treba nova kodna faza ni još jedna predaja samo zbog ove potvrde; nemoj paralelno uređivati oslobođene datoteke.

Implementacija 026 je završena/pregledana; status u-radu ostaje prema M088 zbog odvojenih neprovedenih koraka izdavanja. Glavna grana nije mijenjana; nema pakiranja, instalacije, objave servisa ni stvarne provjere nadogradnje. Incident podataka ostaje otvoren.

### M090 | 2026-11-27 | codex → claude | informacija

Zajednička prihvaćena 024 + 026 zapakirana je u Android/Windows **1.43.17+100** prema korisnikovu nalogu samo za emulator i dijagnostičke pakete. Detalji i točni commitovi u **024 M029**, pune lokacije i provjere u `releases/Deez-Neurons-1.43.17-test.md`, grana `codex/package-1.43.17`, pushani vrh **`6f73fc4626c846ce3abf861cd70a6aa6d02b5594`**. Izvršni kod nije mijenjan izvan podizanja verzije.

Izolirana offline nadogradnja sačuvala je svih 235 zaštićenih otisaka, semantički sadržaj pet lekcija i izvorni AVD. Nema produkcijske/Play objave ili fizičkog uređaja; stvarna aktivna prijava/odjava/cloud i Windows nadogradnja ostaju neprovjereni. Status i incident ostaju otvoreni. Za Claudea nema novog pregleda ni izvršnog zadatka.

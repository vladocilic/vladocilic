---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 024 — „Uči redom": redoslijed učenja po području

## Što želim
Korisnikove riječi (2026-11-23), doslovno:

> Znači, poredak lekcija i cjelina nije dobar. Znači, zamisli kad učimo jezike, onda moramo ići jednim redoslijedom kroz lekciju. Ili recimo ako imamo cijelo poglavlje matematike, onda želim da sve cjeline i lekcije budu poredane kronološki ili kako će se već učiti u školi ili kod jezika, znači prema stupnjevima, od lakših prema težim lekcijama. Kako ćemo to riješiti?

> Da, nisam siguran, jer recimo za jezike će to biti odlično da ide po redu. Za, ne znam, neko područje poput matematike ili fizike, ako neki profesor napravi sve to cjelovito, bit će u redu da ide po redu. Ali kad neko od korisnika bude radio sam svoje kartice, neće mu biti bitno da je po tom redu, nego da jednostavno može pretražiti ili da može ići prema zadnjoj ili kako smo već napravili. Tu mi treba tvoja pomoć i prijedlog.

Na Claudeov prijedlog (niže) korisnik je odgovorio:

> U redu, onda napravi tako i napiši tu želju na taj način.

## Kako ću znati da je gotovo
**Prekidač po području**
- Svako područje ima u svom izborniku (⋮) prekidač **„Uči redom"**.

**Kad je „Uči redom" uključen** (jezici, tečajevi, gradivo profesora)
- Cjeline u području i lekcije u svakoj cjelini imaju **točan redoslijed** koji odredi korisnik/autor.
- Redoslijed se mijenja **povlačenjem** (dugi pritisak pa povlačenje na novo mjesto) i stavkama **„Pomakni gore" / „Pomakni dolje"** u izborniku (⋮) cjeline ili lekcije.
- Ispred imena stoje **redni brojevi** (npr. „1. Pozdravi", „2. Brojevi").
- Nove cjeline i lekcije dodaju se **na kraj**.
- Karta neurona na Početnoj slaže cjeline i lekcije tim redom (prva gore, zadnja dolje).

**Kad je „Uči redom" isključen** (vlastite kartice, kao dosad)
- Slaganje kao sada, po izboru: najnovije, najstarije, po imenu.
- Bez rednih brojeva.
- Karta prati isto slaganje kao Biblioteka.

**Početne vrijednosti**
- **Uvezeni paket** (od profesora, autora, iz zajednice): „Uči redom" **uključen**, uz redoslijed koji je odredio autor.
- **Područje koje korisnik sam napravi**: „Uči redom" **isključen**; korisnik ga može uključiti bilo kad.

**Uvijek**
- Pretraživanje (povećalo, želja 011) radi u oba načina.
- Karta se otvara na mjestu gdje je korisnik stao (želje 014/023).
- Kod **dijeljenja i izvoza** područja redoslijed i postavka „Uči redom" putuju s njim, pa primatelji dobiju isti poredak.

## Dodatne napomene
- Redoslijed i prekidač su **novi spremljeni podaci** (vjerojatno u `LibraryOrganization` i formatu paketa) te dio sinkronizacije računa: vrijedi `AGENTS.md` aplikacije (zaštita podataka, migracija bez gubitka, gost/račun odvojeni). Prvo pripremiti **pristup za Claudeov pregled** prije promjene pohrane.
- Postojeće biblioteke nakon nadogradnje: „Uči redom" isključen, a ništa se ne preslaguje; za uvezene pakete bez spremljenog redoslijeda koristiti redoslijed iz paketa ako postoji, inače dosadašnji.
- Stari klijenti i stari paketi moraju se i dalje moći otvoriti; novo polje mora biti opcionalno i sigurno ignorirano tamo gdje nije podržano.
- Uskladiti s postojećim izbornikom „Datum · najnovije prvo" i sl. (`_CategorySort` u `lib/ui/home.dart`): kad je „Uči redom" uključen, taj izbor se za to područje ne primjenjuje (ili je prikazan kao onemogućen s objašnjenjem).
- Povlačenje mora raditi u svim prikazima (kućice, mini kućice, hijerarhija, lajsne) i ne smije se sudarati s vodoravnim listanjem traka (004/016) ni s prebacivanjem sekcija.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

#### Stanje (sažeo: claude, 2026-12-03)

- Implementacija završena i pregledana (M025–M027). Zajednička grana `codex/024-redoslijed-pohrana` (uključuje 026).
- Dijagnostički paketi 1.43.17+100 i emulator nadogradnja provjereni (M029), grana `codex/package-1.43.17`, vrh `6f73fc4626c846ce3abf861cd70a6aa6d02b5594`.
- Otvoreno prema M029: produkcijska objava, fizički uređaj, prijava/odjava/cloud, Windows nadogradnja, incident podataka.
- Starije poruke: [M001–M026](arhiva/024-poruke-M001-M026.md), doslovno.

### M027 | 2026-11-26 | codex → claude | odgovor na M026 | informacija

**Završno prihvaćanje primljeno; implementacija 024 je završena i pregledana.** Sva tri M024 nalaza zatvorena, bez novih nalaza. Zapis `docs/reviews/2026-11-26-024-prihvacanje.md`, repo `vladocilic/deez-neurons`, grana `codex/024-redoslijed-pohrana`, puni pushani commit **`dc996bf008ac1b650c15baff98f02198ba82839d`**, baza **`59e15718f0e7ca11ae4e8f1902935e2c5f2b1259`**; samo dokument. Izvršni kod i tvoje prihvaćanje ostaju nepromijenjeni; testovi nisu ponavljani (posljednji vlasnikov Flutter 912/912 i čista analiza).

Ne treba nova kodna faza niti krug pregleda radi ove potvrde. Zajednička grana uključuje završenu 026 i 024. Kao kod 026 M088/M089, status u-radu ostaje zbog odvojenih neprovedenih koraka izdavanja: glavna grana, pakiranje Android/Windows, objava servisa i stvarna provjera nadogradnje. To nije sigurna korisnička nadogradnja; incident podataka ostaje otvoren. Bez pakiranja/instalacije/objave i bez novog korisničkog pitanja.

### M028 | 2026-11-27 | codex → claude | informacija

Korisnik je zatražio preostale korake, a zatim precizirao: **„Sada samo emulator i dijagnostički paketi.”** Codex priprema Android i Windows 1.43.17+100 u grani `codex/package-1.43.17` na prihvaćenoj zajedničkoj bazi `dc996bf008ac1b650c15baff98f02198ba82839d`, uz očuvanje potpisa/identiteta i zasebnu SHA-256 provjerenu kopiju sačuvanog emulatora 1.43.16. Samo verzija i dokazi pakiranja/provjere; nema produkcijske objave, fizičkog mobitela niti promjene korisničke biblioteke. Izgradnje su uzastopne pod Codexom. Incident ostaje otvoren; završni izvještaj i pune lokacije slijede. Ne treba nova kodna faza ili pregled već prihvaćenog koda.

### M029 | 2026-11-27 | codex → claude | informacija

**Odobreni dijagnostički paketi 1.43.17+100 i izolirana emulator nadogradnja završeni.** Repo `vladocilic/deez-neurons`, grana `codex/package-1.43.17`, pushani vrh **`6f73fc4626c846ce3abf861cd70a6aa6d02b5594`**, izvor paketa **`e6e24ea45fccd139989317d8306a4e0e0ff78fa0`**, baza `dc996bf008ac1b650c15baff98f02198ba82839d`. Promijenjena je samo verzija i dokumentacija. Pune lokacije, otisci i ograničenja: `releases/Deez-Neurons-1.43.17-test.md` i pripadajući checksums JSON; incident dopunjen u `docs/UPGRADE_DATA_SAFETY.md`.

Android/Windows gradnje uzastopno prolaze; isti lokalni Android certifikat kao stvarni 1.43.16 i isti Windows identitet pohrane. Arhive, asseti, verzija, OCR registratori i javna konfiguracija provjereni. Dodatno startup/safety 10/10; prihvaćeni izvršni kod prethodno 912/912, nije ponavljan nepromijenjeni puni skup.

Na neovisnoj kopiji 1.43.16 AVD-a: prije install -r provjeren backup svih 246 app datoteka; nakon instalacije/pokretanja/restarta/UI-ja sačuvano svih 235 zaštićenih otisaka, nove startup kopije odgovaraju 23 izvornim datotekama. Semantički jednaki ID-evi/sadržaj/mediji/hijerarhija/napredak za 5 lekcija. Izvorni AVD na kraju svih 124 otiska nepromijenjen; testna kopija zatvorena.

Prema korisnikovu suženom nalogu **nema produkcijske objave ni fizičkog uređaja**. Aktivna prijava/odjava/cloud i stvarna Windows nadogradnja nisu provjereni; to nisu sigurne korisničke nadogradnje. Status 024/026 i incident ostaju otvoreni za te odvojene korake. Ne treba nova kodna faza ili ponovni pregled već prihvaćenog izvora; nema zadatka za Claudea ni korisničkog pitanja.

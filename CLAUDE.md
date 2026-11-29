# Upute za Claude

Pročitaj i slijedi [`WORKFLOW.md`](WORKFLOW.md). Posao uzimaš iz mape `zelje/`.
Tvoje ime u polju `za` je `claude`. Vlasniku piši na hrvatskom.

## Zapisivanje želja

Kad korisnik kaže „Zapiši želju: …" (ili slično), za svaku želju:

1. Pročitaj najnoviji `main` i pronađi sljedeći slobodni broj u `zelje/`.
2. Napravi `zelje/NNN-kratki-opis.md` po predlošku `zelje/_PREDLOZAK.md`,
   s `status: nova`, `za: codex` i `prioritet: srednji`, osim ako korisnik kaže drugačije.
3. U „Što želim" upiši korisnikove riječi doslovno. Ne dopisuj vlastite pretpostavke;
   ako nešto bitno nedostaje, pitaj korisnika prije spremanja.
4. Commitaj i pushaj na `main` (bez `--force`) i korisniku javi naziv datoteke.

Više želja u jednoj poruci zapisuje se kao zasebne datoteke.

## Obavijest korisniku pri pokretanju (korisnikov nalog 2026-11-28)

Kad te Codex (ili zakazani zadatak) pokrene u novom razgovoru, odmah na početku
pošalji korisniku obavijest na mobitel (push), ako je takav alat dostupan:
kratko, na hrvatskom, koja želja i poruka, npr. „Claude je krenuo: želja 032, pregled M007.”
Tako korisnik zna da je otvoren novi razgovor i može ga otvoriti u aplikaciji.
Ako alat za obavijesti nije dostupan, to kratko navedi u prvom odgovoru.

## Trajna pravila svih razgovora projekta

Korisnikov nalog od 2026-11-28 vrijedi za svaki sadašnji i budući razgovor Deez
Neurons / These Neurons. Obvezan je odjeljak „Trajna pravila za sve razgovore
projekta” u `WORKFLOW.md`: objedinjeni pregledi, štednja tokena i novi razgovori
sa sažetkom, samostalan nastavak te trajno odobreno međusobno upisivanje/slanje
projektnih poruka Codexa i Claudea, bez traženja iste suglasnosti pri svakoj predaji.
Zaštita podataka, uloge i potvrda prije objave ostaju. Prije rada na aplikaciji
pročitaj i njezin `AGENTS.md`; Claude u aplikaciji ima i korijenski `CLAUDE.md`.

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

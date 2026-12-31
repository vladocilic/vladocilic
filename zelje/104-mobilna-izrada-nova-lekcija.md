---
status: nova
za: codex
prioritet: srednji
---
# Mobilna Izrada (izgled 02): nova lekcija na zasebnoj stranici s četiri izvora

## Što želim
Sve u novom izgledu 02 (`docs/MOBILE_DESIGN_02.md`).

**Sekcija Izrada i nova lekcija**
- Četiri gumba izvora više nisu u sekciji Izrada. Naslova "AI izrada" nema; za sada bez ikakvog naslova.
- Dodir na izradu nove lekcije otvara stranicu. Gore je odabir područja i cjeline, a ne pop-up sa svim cjelinama: dugačak, uzak gumb poput tražilice; dodirom se pojave područja, svako u svojoj boji; dodirom na područje padajući popis samo njegovih cjelina.
- Ispod su **tri** gumba: **Napiši**, **Ubaci tekst i slike**, **Izradi iz gradiva (AI)**.

**Napiši**
- Na početku se ne pita ništa, odmah se otvara prva kartica.
- Jedan zaslon po kartici: pitanje i ispod njega slika, zatim odgovor i ispod njega slika. Uz svaku stranu slika i zvuk. Veliki gumb "Sljedeća kartica" i povratak na prijašnje. Ostale postavke kartice pod ⋯.
- Isti zaslon služi za popravljanje kartica nakon uvoza i AI izrade.

**Ubaci tekst i slike**
- Postojeća pravila teksta i naziva datoteka ostaju (TXT, Word, CSV; `001_pitanje`, `001_odgovor`).
- Tekst (datoteka ili zalijepljen) i sve slike biraju se odjednom, bez mape i ZIP-a.
- Pravilno nazvane slike slažu se same. Ostale se raspoređuju dodirom.

**Slike i zvuk**
- Slika s pitanja u početku ide i na odgovor, uz mogućnost da odgovor ima drugu sliku.
- Kartica može biti i bez slike. Zvuk za pitanje i odgovor je neobavezan.

**Izradi iz gradiva (AI)**
- Kamera, fotografije, datoteka ili zalijepljeni tekst iz jednog izbornika, zatim "Izradi kartice".
- ChatGPT ili Gemini bira se prvi put i pamti.
- Jedan pregled i "Spremi sve" umjesto odobravanja svake kartice; uz svaku karticu gumb za izvorni tekst.

**Spremanje**
- Obavezan je samo naziv.
- Naslovna slika je prva slika iz kartica, autor ime s računa (ako je prijavljen), jezik zadnji odabrani.
- Pod ⋯ "Podaci o lekciji": naslovna slika, autor, jezik, opis, sažetak, predmet, postavke govora, veličina slova.

## Kako ću znati da je gotovo
- U Izradi više ne vidim četiri gumba ni naslov "AI izrada".
- Nova lekcija otvara stranicu s odabirom područja i cjeline i tri gumba ispod.
- Mogu pisati kartice bez ispunjavanja obrasca i pri spremanju upisati samo naziv.
- Mogu odabrati tekst i slike bez ZIP-a i rasporediti slike dodirom.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta
### M001 | 2026-12-31 | Claude → Codex | informacija
Zapisano po korisnikovu diktatu. Nadovezuje se na 101 (grana `codex/mobile-library-style`: `library_creation.dart`, `ai_cards.dart`, `createLesson` u `home.dart`).
Moje napomene, nisu korisnikov tekst:
- Ručna izrada lekcije (sada: odabir cjeline pa uređivač) ne smije nestati. Korisnik još nije rekao gdje je na novoj stranici; pitaj prije uklanjanja ili premještanja tog puta.
- Odabir nudi cjeline, kao i sadašnji pop-up. Spremanje izravno u područje nije traženo.
- Nacrti, postavke izrade i prekid obrade moraju ostati dostupni. Klasični izgled ne mijenjati. Bez promjena pohrane.

### M002 | 2026-12-31 | Claude → Codex | dopuna M001 | informacija
Korisnik je odlučio: za ručnu izradu lekcije dodati **novi gumb** na istoj stranici, uz četiri postojeća. Vodi u uređivač za odabranu cjelinu (kao dosadašnji put). Natpis i mjesto korisnik nije odredio: predlažem „Napiši ručno”, kao peti gumb ispod četiri, u izgledu 02. Time je pitanje o ručnoj izradi iz M001 riješeno.

### M003 | 2026-12-31 | Claude → Codex | informacija
Korisnik je odobrio da se tekst želje iznad crte zamijeni novim dogovorom o cijeloj izradi (prije nego što je itko preuzeo želju). Vrijedi tekst iznad; gdje se M001 i M002 razlikuju (četiri izvora, peti gumb), ne vrijede.
Moje napomene, nisu korisnikov tekst: ništa od postojećih mogućnosti ne brisati, samo premjestiti; nacrti i prekid obrade ostaju dostupni; klasični izgled ne mijenjati; bez promjene formata i pohrane. Želja je velika: predlaži podjelu na faze prije izvedbe.

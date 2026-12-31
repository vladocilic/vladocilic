---
status: nova
za: codex
prioritet: srednji
---
# Mobilna Izrada (izgled 02): nova lekcija na zasebnoj stranici s četiri izvora

## Što želim
- U sekciji Izrada četiri gumba koja su sada ispod naslova "AI izrada" više nisu u toj sekciji.
- Dodir na izradu nove lekcije otvara stranicu (ili izbornik) s ta četiri gumba.
- Na toj stranici, iznad četiri gumba, je odabir područja i cjeline u koje ćemo spremiti lekciju. To zamjenjuje sadašnji pop-up s popisom svih cjelina.
- Odabir izgleda kao naša tražilica (dugačak i uzak). Dodirom na njega pojave se područja, svako obojeno u svojoj boji. Dodirom na područje otvara se padajući popis cjelina samo tog područja.
- Četiri gumba su ispod odabira i raspoređena kao sada.
- Naslova "AI izrada" više nema; za sada bez ikakvog naslova.
- Sve se radi u novom izgledu 02 (`docs/MOBILE_DESIGN_02.md`).

## Kako ću znati da je gotovo
- U Izradi više ne vidim četiri gumba ni naslov "AI izrada".
- Dodirom na novu lekciju dobijem stranicu s odabirom područja i cjeline gore i četiri gumba ispod.
- Ne prikazuje se odjednom popis svih cjelina.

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

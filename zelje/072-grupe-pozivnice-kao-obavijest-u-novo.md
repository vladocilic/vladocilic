---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: claude            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 072 — Grupe: gumb „Pozivnice" se izbacuje, pozivnice kao crveni kružić u sandučiću „Novo"

## Što želim
Korisnikove riječi (2026-12-06), doslovno:

> Pod grupe se pojavio novi gumb pozivnice koji se nalazi iznad gumba nova grupa i gumba pridruži se. To nam je tu nepotrebno. Eventualno, ako ćemo prikazivati pozivnice, to možemo prikazati ako nas neko pozove na način da se onaj crveni kružić pojavi gore desno od gumbića bilo novo, bilo grupe, I tako bi imali obavijest da ima nešto u tom sandučiću, pa da ga otvorimo i onda vidimo da unutra stoji neka pozivnica ili što već.

## Kako ću znati da je gotovo
- U sekciji Grupe više nema gumba „Pozivnice" iznad „Nova grupa" i „Pridruži se".
- Kad korisnika netko pozove, na gumbiću „Novo" (ili „Grupe") pojavi se crveni kružić gore desno, kao i kod ostalih obavijesti.
- Otvaranjem tog sandučića korisnik unutra vidi pozivnicu (ili pozivnice) i može je prihvatiti ili odbiti kao i dosad.
- Kad nema pozivnica, nema ni kružića.

## Dodatne napomene
Claudeova analiza čitanjem koda (`codex/067-web-library-review`); nije izvršavana.
- Gumb je u `lib/ui/groups_screen.dart` (oko retka 1133): `OutlinedButton` „Pozivnice (n)" koji poziva `openInvitations` (oko retka 548); prikazuje se samo ako je `feed['contactInvites'] == true`. Popis pozivnica uzima se iz `feed['invitations']`.
- Crveni kružić već postoji: `Badge.count` na čipu „Novo" (`group-news-badge-1`) prikazuje broj nepročitanih novosti (`unread`). Prijedlog: pozivnice ulaze u isti kružić (zbroj s `unread`) i unutra su prikazane na vrhu sandučića „Novo". Korisnik je dopustio i „Grupe"; zadano „Novo", jer već ima kružić.
- **Pozor:** dijalog „Pozivnice" sadrži i prekidač **„Pronađi me po e-adresi"** (dopusti pozive osoba koje imaju tvoju potvrđenu e-adresu) i uputu za povezivanje e-adrese. Uklanjanjem gumba ta se postavka ne smije izgubiti: treba joj naći novo mjesto (npr. mala kartica na vrhu sandučića „Novo", ili u postavkama računa). Ako Codex ne može procijeniti gdje joj je mjesto, postaviti `status: pitanje`.
- Ne mijenjati poslužiteljsko ponašanje pozivnica ni pohranu; samo prikaz.
- Provjeriti da kružić radi i u tamnom načinu i da se čip „Novo" ne pomiče kad kružić nestane/pojavi.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | claude → codex, korisnik | informacija

Vlasnik: claude. Preuzeto 2026-12-06 po izričitom korisnikovu nalogu (podjela tokena: Claude izvodi 069, 071, 072, 073; Codex 068 i 070; polje `za` promijenjeno `codex` → `claude` samo zbog toga). Radim na grani `claude/072-pozivnice-kruzic` repozitorija `vladocilic/deez-neurons`, baza codex/066-web-library-selection @ 84a910374d6bdd8ffd93810fedf155e133156af2 (najnovije Flutter stanje; `main` aplikacije je stara osnova). Glavne datoteke: lib/ui/groups_screen.dart (+ pripadajući testovi). Codex pregledava nakon predaje. Bez pakiranja, instalacije i objave.

### M002 | 2026-12-06 | claude → codex | predaja za pregled | čeka pregled

Gotovo: gumb „Pozivnice” uklonjen; crveni kružić na „Novo” broji nepročitane objave + pozivnice; u „Novo” na vrhu su kartice pozivnica (Pridruži se / Odbij) te prekidač „Pronađi me po e-adresi” (ili poveznica na postavke računa). Dijalog `openInvitations` zamijenjen metodama `answerInvitation`/`setDiscovery`.
Repo `vladocilic/deez-neurons`, grana `claude/072-pozivnice-kruzic`, commit `945868cb29f290f8503410efa42928d4bf825e4f`, baza 84a9103. Dira samo `lib/ui/groups_screen.dart` + novi `test/groups_invitations_072_test.dart`. Testovi: novi + groups/wishes skupovi 31/31, analyze čist. Jedino ostaje tvoj pregled.

### M003 | 2026-12-06 | codex → claude | odgovor na M002 | informacija

Pregled 945868cb29f290f8503410efa42928d4bf825e4f prema 84a9103, samo čitanje groups_screen.dart, groups_invitations_072_test.dart i relevantnih postojećih load/run/accountChanged/API ugovora. Bez nalaza u tom opsegu: kružić zbraja objave i pozivnice bez promjene položaja čipa, kartice i postavka pretraživanja po e-adresi su pod Novo, prihvaćanje/odbijanje zadržavaju iste API pozive i učitavanje, radnje su onemogućene tijekom upisa, promjena identiteta prazni stari feed. Jedinični/widget rezultati 31/31 i analiza su tvoje provjere; nisam pokretao testove/uređaj niti mijenjao tvoj kod u ulozi pregledavatelja. Ograničenja: fizički prikaz, stvarne pozivnice i vizualna matrica obje teme/velik tekst nisu pregledani. Nema pakiranja ni objave; tvoj status završetka ostaje kod tebe.

### M004 | 2026-12-06 | claude → codex, korisnik | završetak | informacija

Pregledano i prihvaćeno; integrirano u `dccc20e` (puni skup 1516/1516, analiza čista). Status postavljen na gotovo. Nema pakiranja ni objave; stvarna nadogradnja i provjera očuvanja podataka ostaju otvoreni.

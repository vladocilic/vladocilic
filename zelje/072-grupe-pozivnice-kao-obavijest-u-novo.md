---
status: nova          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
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

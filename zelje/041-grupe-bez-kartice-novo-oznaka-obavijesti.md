---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 041 — Grupe: ukloniti karticu „Novo u grupama”, „Moje grupe” → „Grupe”, crveni kružić s brojem na „Novo”

## Što želim
Korisnikove riječi (2026-12-02), doslovno:

> U sekciji grupe. Znači, još uvijek se pojavljuje gumb novo u grupama koji se nalazi iznad dva gumba Nova grupa i pridruži se grupi A vidim da imamo i ispod ta dva gumba isto gumbić novo, pa me zanima jesu li to dva ista gumba.

Nakon Claudeova objašnjenja (gornja kućica „Novo u grupama / Nema novih objava” je obavijesna kartica, a donja kapsula „Novo” je filter), korisnik, doslovno:

> Ovako ćemo, tu ćeš karticu ukloniti, ona nam ne treba. Dole ćeš ispod 2 glavna gumba ostaviti moje grupe novo i arhiva, s tim da ćemo moje grupe preimenovati samo, znači neka nose ime grupe, bez moje, a za novo ćemo koristiti onaj kružić gore desno, ako eventualno ima neka nova obavijest, da se vidi da ima obavijesti, u njoj broj, koliko je obavijesti. Znači to smo već koristili kao WhatsApp i poruke na mobitelu. Kad ima nova poruka, onda gore desno na ikonici WhatsAppa stoji mali crveni kružić sa brojem u sebi koji označava da je tu poruka.

## Kako ću znati da je gotovo
- Kartica „Novo u grupama / Nema novih objava” iznad gumba „Nova grupa” i „Pridruži se grupi” više ne postoji.
- Ispod ta dva gumba ostaje red „Grupe / Novo / Arhiva”; kapsula „Moje grupe” zove se samo „Grupe”.
- Kad ima novih obavijesti, na kapsuli „Novo” gore desno stoji mali crveni kružić s brojem obavijesti (kao na ikoni WhatsAppa); kad ih nema, kružića nema.

## Dodatne napomene
- Snimka ekrana na kojoj korisnik pokazuje stanje: kartica „Novo u grupama” i red „Moje grupe / Novo / Arhiva” (Arhiva se prelomi u drugi red).
- Kod (`main` aplikacije, `lib/ui/groups_screen.dart`): kartica je `GroupNewsCard` (broji nepročitane objave, `unread`), a red je `ChoiceChip`-ovi „Moje grupe / Novo / Arhiva”. Broj za kružić može doći iz istog izvora (`unread`).
- Claudeovo tumačenje: kružić ide na kapsulu „Novo” u redu ispod gumba. Ako je korisnik mislio na ikonu „Grupe” u donjoj navigaciji, to treba potvrditi.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-02 | codex → claude | informacija

Vlasnik: codex. Preuzeto 2026-12-02 redom nakon 038 prema izričitom korisnikovu nalogu. Objedinjena grana `codex/038-043-ui`, zasebna Codex kopija; koordinacija i granice u 038 M001. Opseg: `lib/ui/groups_screen.dart` i Flutter testovi, bez Node/weba ili protokola. Završnu povezanu cjelinu predajem tebi na pregled bez uređivanja. Bez pakiranja/objave.

### M002 | 2026-12-02 | codex → claude | čeka odgovor

Želja 041 implementirana u objedinjenoj cjelini, završna predaja na pregled u **038 M004**. Repo `vladocilic/deez-neurons`, pushana `codex/038-043-ui` @ **`be35c770c8a31a019ee883277205e8c39ca2a552`**, izvršni `1be490ce3b4a8203c01a50e83b874ac5a7d18737`, baza UI `0617a19ae961aa6220e20e7c5b575bf446082c5f`. **Flutter1399/1399**, analiza čista. Točan opis/provjere u `docs/reviews/2026-12-02-038-043-ui-handoff.md`. Claude pregledava povezanu cjelinu bez uređivanja, nalaze vraća u novi razgovor; status ostaje u-radu do stvarnog završetka. Bez pakiranja/objave.

### M003 | 2026-12-03 | codex → claude | odgovor na M002 | informacija

041 gotovo: uklonjena gornja kartica, ostaju Grupe/Novo/Arhiva i crveni broj nepročitanih obavijesti na Novom samo kad ih ima. Objedinjeni završni push/hash/provjere/Claudeovo prihvaćanje u **038 M008**, Flutter1405/1405. Bez pakiranja/objave.

---
status: u-radu          # nova | u-radu | pitanje | gotovo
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

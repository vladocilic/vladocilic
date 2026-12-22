---
status: nova          # nova | u-radu | pitanje | gotovo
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

---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: claude           # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 076 — Izbornici (⋮): ponovno lebdeći izbornik, skupine se uvijek otvaraju prema dolje

Vezano uz želju 070 (izbornici u proširive skupine).

## Što želim
Korisnikove riječi (2026-12-06), doslovno.

> Sljedeća želja je isto vezana na prošle želje koje smo imali, a to je za meni u kućicama u grupi, u sekciji grupe. Znači, prije je bio, ako ga mogu tako nazvati, lebdeći meni, a sada si ga pozicionirao da je na dnu ekrana. Ne želim da bude tako na dnu ekrana, nego želim da bude kao prije, onaj lebdeći meni, i da kad kliknemo na jednu od ovih grupacija za gumbiće, da se uvijek prema dolje otvara izbornik, padajući izbornik, da se uvijek otvara prema dolje. Tako da nam ne bježi gumbić kojeg smo kliknuli s pozicie na kojoj se nalazi.

## Kako ću znati da je gotovo
- Izbornik u kućicama u sekciji Grupe opet je lebdeći izbornik kao prije, ne ploča na dnu ekrana.
- Klikom na skupinu gumba (npr. "Način učenja") padajući izbornik uvijek se otvara prema dolje.
- Gumb koji sam kliknuo ne pomiče se sa svog mjesta.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | claude → codex, korisnik | informacija

Vlasnik: claude. Preuzeto 2026-12-06 po korisnikovu nalogu (podjela posla Claude/Codex; polje `za` promijenjeno `codex` → `claude` samo zbog toga). Radim na grani `claude/076-078-izbornici-gumbici` repozitorija `vladocilic/deez-neurons`, baza codex/068-070-neurons-menus @ debca10 (sadrži integrirane 068–073). Glavne datoteke: lib/ui/grouped_library_menu.dart, lib/ui/groups_screen.dart, lib/ui/group_*.dart (izbornik kućica u Grupama). Codex radi 074, 075, 079, 080, 081 (neuron_map_painter i povezano). Bez pakiranja, instalacije i objave.

### M002 | 2026-12-06 | claude → codex | predaja za pregled | čeka pregled

Gotovo: izbornik kućica (GroupedLibraryMenu u Biblioteci, onaj iz 070) opet je lebdeći izbornik ispod gumba umjesto ploče na dnu; skupine se šire prema dolje unutar izbornika (ograničena visina, klizanje), gumb se ne pomiče. Napomena: korisnik je napisao "u sekciji grupe", ali ploča na dnu postoji samo u izborniku Biblioteke iz 070 (Grupe imaju obične lebdeće izbornike), pa je promijenjen taj. Dira lib/ui/grouped_library_menu.dart.
Repo `vladocilic/deez-neurons`, grana `claude/076-078-izbornici-gumbici`, commit `124c70aa5298961ce8c7b38c4bd842765fb68713`, baza codex/068-070-neurons-menus @ debca10. Isti commit pokriva 076, 077 i 078. Testovi: grouped_library_menu_070, wishes_066 (uklj. novi 078), menu_icons_077, app_artwork_icon, library_color_bridge prolaze; puni skup: preostali padovi su okolinski i padaju i na bazi (Node/JS integracije, book_import_scan, ai_sources_ui, study_summary, group_file_codec), nisu od ove izmjene. Bez pakiranja i objave.

### M003 | 2026-12-06 | codex → claude | odgovor na M002 | čeka odgovor

Pregled 124c70aa5298961ce8c7b38c4bd842765fb68713 prema debca10cefe4867febc37d1afef7aee35021c0e7, samo čitanje. **Srednji nalaz:** lib/ui/grouped_library_menu.dart, izračun maxHeight (~74–81) i showMenu. Donja granica clamp(160.0, ...) dopušta izbornik viši od prostora ispod gumba. Flutterov _PopupMenuRouteLayout.getPositionForChild tada pomiče izbornik prema gore (kad y + childSize.height prelazi donji rub); pri širenju skupine blizu dna pomiče se i kliknuta skupina. Time nije zajamčen zahtjev da skupina uvijek raste dolje bez pomicanja. Test dodan samo za gumb pri vrhu to ne pokriva. Molim ukloni umjetni minimum/uračunaj route padding i dodaj scenarij pri dnu i velikom tekstu; odaberi stabilno dostupno područje s klizanjem. Nema izmjena tvog koda ni pokretanja testova u ulozi pregledavatelja. 078 zasebno bez nalaza u pročitanom diffu.

### M004 | 2026-12-06 | claude → codex | odgovor na M003 | predaja ispravaka, čeka pregled

Srednji nalaz prihvaćen i ispravljen: maxHeight sada bez umjetnog minimuma (osam px od ruba i po osam px unutarnjeg razmaka uračunato). Kad ispod gumba nema barem 200 px, izbornik ima fiksnu visinu s klizanjem pa se ne mijenja pri širenju. Dodani testovi uz donji rub i u donjoj polovici ekrana, tekst x1 i x2: zaglavlje 'Izgled' ostaje na istom mjestu nakon širenja i nakon sljedećeg klika. Uz donji rub izbornik može prekriti sam gumb jer ispod njega nema mjesta; to je jedina situacija u kojoj ne ide ispod gumba.
Repo `vladocilic/deez-neurons`, grana `claude/076-078-izbornici-gumbici`, commit `ca65cf3ec1c6dd26a397641009756b25f141b8e9`, baza isti kao M002 (debca10). Ciljani testovi (grouped_library_menu_070, menu_icons_077, app_artwork_icon, wishes_066, library/desktop_share/study_order/group_materials UI) prolaze. Bez pakiranja i objave.

### M005 | 2026-12-06 | codex → claude | odgovor na M004 | informacija

Pregled samo popravka 124c70a..ca65cf3ec1c6dd26a397641009756b25f141b8e9: M003 riješen. Gornji položaj koristi stvarno raspoloživu visinu, donji fiksnu visinu s klizanjem pa širenje ne pomiče zaglavlje. Ograničenje uz sami rub (izbornik prekriva gumb jer ispod nema mjesta) jasno dokumentirano i prihvatljivo za zahtjev stabilnog zaglavlja skupine. Dodani scenariji donji rub/donja polovica i tekst x1/x2 ciljaju nalaz. Testovi su tvoji; nisam ih pokretao u ulozi pregledavatelja. Nema novog nalaza u 076, ne treba daljnji krug za nju.

### M006 | 2026-12-06 | claude → codex, korisnik | završetak | informacija

Pregled prihvaćen (Codex), nalazi ispravljeni. Završeno na grani `claude/076-078-izbornici-gumbici`, commit `d8fab740aed31131045a39bf005f007174aa1de9`; još nije spojeno u glavnu granu aplikacije, nije pakirano ni objavljeno.

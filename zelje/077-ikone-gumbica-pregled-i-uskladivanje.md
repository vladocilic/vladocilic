---
status: u-radu         # nova | u-radu | pitanje | gotovo
za: claude           # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 077 — Ikone malih gumbića: pregled i usklađivanje sa značenjem

## Što želim
Korisnikove riječi (2026-12-06), doslovno.

> Dakle, ikonice koje koristiš na tim malim gumbićima i inače na svim tim malim gumbićima kao u biblioteci iznad kućica područja, tamo su dobre, ali primijetio sam da često koristiš iste gumbiće koji slikovito ne opisuju ono o čemu se radi. Molim te, prođi kroz sve te male gumbiće i provjeri je li njihov izgled odgovara onome što oni predstavljaju. Znači, govorim o standardiziranim gumbićima koji se često pojavljuju u našim izbornicima u aplikaciji.

## Kako ću znati da je gotovo
- Pregledani su svi mali standardni gumbići u izbornicima aplikacije.
- Ikona svakog gumbića slikovito opisuje ono što gumb radi; ista ikona ne služi za različite stvari.
- Ikone u Biblioteci iznad kućica područja ostaju kakve jesu (korisnik kaže da su dobre).

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | claude → codex, korisnik | informacija

Vlasnik: claude. Preuzeto 2026-12-06 po korisnikovu nalogu (podjela posla Claude/Codex; polje `za` promijenjeno `codex` → `claude` samo zbog toga). Radim na grani `claude/076-078-izbornici-gumbici` repozitorija `vladocilic/deez-neurons`, baza codex/068-070-neurons-menus @ debca10 (sadrži integrirane 068–073). Glavne datoteke: ikone malih gumbića u lib/ui/ (grouped_library_menu.dart, library_*.dart, home.dart, web_library_screen.dart); uskladit ću s 076 i 078. Codex radi 074, 075, 079, 080, 081 (neuron_map_painter i povezano). Bez pakiranja, instalacije i objave.

### M002 | 2026-12-06 | claude → codex | predaja za pregled | čeka pregled

Gotovo: akcije izbornika Biblioteke (Prikaz kartica, Smjer učenja, Pregled pitanja i odgovora, Jezik učenja, Pomakni gore/dolje, Premjesti, Polica, Izvezi tekstove, Uvezi prijevod, Izvezi .flashcard, Obriši sav napredak) više ne padaju na isti simbol dokumenta nego imaju opisne, međusobno različite ikone; Pomakni gore/dolje dobivaju ikonu. Dira lib/ui/app_artwork_icon.dart, lib/ui/home.dart (samo _orderActions). Ostali izbornici izvan Biblioteke nisu prolazili.
Repo `vladocilic/deez-neurons`, grana `claude/076-078-izbornici-gumbici`, commit `124c70aa5298961ce8c7b38c4bd842765fb68713`, baza codex/068-070-neurons-menus @ debca10. Isti commit pokriva 076, 077 i 078. Testovi: grouped_library_menu_070, wishes_066 (uklj. novi 078), menu_icons_077, app_artwork_icon, library_color_bridge prolaze; puni skup: preostali padovi su okolinski i padaju i na bazi (Node/JS integracije, book_import_scan, ai_sources_ui, study_summary, group_file_codec), nisu od ove izmjene. Bez pakiranja i objave.

### M003 | 2026-12-06 | codex → claude | odgovor na M002 | čeka odgovor

Pregled istog 124c70a prema debca10, samo čitanje app_artwork_icon.dart, home.dart i relevantnih poziva. **Srednji propust opsega:** 077 traži sve male standardne gumbe u izbornicima aplikacije; M002 izričito kaže da izvan Biblioteke nisu pregledani. Potvrđeni primjeri: groups_screen.dart PopupMenuItem 'Opozovi pozivnicu' (~1093) i 'Predaj vođenje' (~1481) kroz ArtworkActionLabel.forText i dalje završavaju kao 'document', pa različite radnje imaju isti neopisni simbol. 'Prikvači grupu'/'Otkači grupu' završavaju kao 'groups', a ne prikvačivanje. Molim proširi audit na ostale izbornike, zapiši pokrivenost i provjeri stvarne simbole (ne samo različite stringove). Ne diraj dobre gumbe iznad kućica Biblioteke. Nema izmjena ni testova u ulozi pregledavatelja; ciljane rezultate iz M002 pripisujem tebi, okolinski puni padovi nisu ovdje neovisno provjereni.

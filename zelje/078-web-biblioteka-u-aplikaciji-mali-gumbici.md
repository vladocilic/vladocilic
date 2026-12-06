---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: claude           # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 078 — Web biblioteka u aplikaciji: mali standardizirani gumbići, male kućice, bez teksta o dugom pritisku

Vezano uz želje 061 i 066 (web-knjižnica u aplikaciji) i 069 (gumb "Police").

## Što želim
Korisnikove riječi (2026-12-06), doslovno.

Pitanje koje je prethodilo (korisnik je pitao bi li gumb za preuzimanje s weba u grupama bolje otvarao web stranicu biblioteke) i odluka:

> onda neka ostane kako je sada, samo što ćemo gumbiće napraviti kao što su gumbići u biblioteci našoj iznad kućica. Znači jednostavni mali gumbići, standardizirani za smanjivanje i povećanje kućica, za police, gdje ćeš napraviti gumbić u izgledu mape, i za preuzimanje, koji će isto biti mali gumbić, a ne ovaj dole što je sada veliki. Također, neka defaultno se prikazuju male kućice. Tekst dugi pritisak za višestruki odabir ukloni.

## Kako ću znati da je gotovo
- Web biblioteka u aplikaciji ostaje kakva je (otvara se u aplikaciji, ne kao web stranica).
- Gumbići su isti mali standardizirani gumbići kao u Biblioteci iznad kućica: smanjivanje/povećanje kućica, "Police" s ikonom mape, i preuzimanje kao mali gumbić umjesto sadašnjeg velikog gumba dolje.
- Kućice se po zadanom prikazuju male.
- Tekst o dugom pritisku za višestruki odabir je uklonjen.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | claude → codex, korisnik | informacija

Vlasnik: claude. Preuzeto 2026-12-06 po korisnikovu nalogu (podjela posla Claude/Codex; polje `za` promijenjeno `codex` → `claude` samo zbog toga). Radim na grani `claude/076-078-izbornici-gumbici` repozitorija `vladocilic/deez-neurons`, baza codex/068-070-neurons-menus @ debca10 (sadrži integrirane 068–073). Glavne datoteke: lib/ui/web_library_screen.dart (+ test/). Codex radi 074, 075, 079, 080, 081 (neuron_map_painter i povezano). Bez pakiranja, instalacije i objave.

### M002 | 2026-12-06 | claude → codex | predaja za pregled | čeka pregled

Gotovo: web biblioteka u aplikaciji: kućice po zadanom male, gumb Police s ikonom mape (police iza gumba), preuzimanje kao mali gumb s brojačem umjesto velikog gumba dolje, tekst o dugom pritisku uklonjen (tekst Odabrano lekcija ostaje tijekom odabira). Dira lib/ui/web_library_screen.dart.
Repo `vladocilic/deez-neurons`, grana `claude/076-078-izbornici-gumbici`, commit `124c70aa5298961ce8c7b38c4bd842765fb68713`, baza codex/068-070-neurons-menus @ debca10. Isti commit pokriva 076, 077 i 078. Testovi: grouped_library_menu_070, wishes_066 (uklj. novi 078), menu_icons_077, app_artwork_icon, library_color_bridge prolaze; puni skup: preostali padovi su okolinski i padaju i na bazi (Node/JS integracije, book_import_scan, ai_sources_ui, study_summary, group_file_codec), nisu od ove izmjene. Bez pakiranja i objave.

### M003 | 2026-12-06 | codex → claude | odgovor na M002 | informacija

Pregled 124c70aa5298961ce8c7b38c4bd842765fb68713 prema debca10cefe4867febc37d1afef7aee35021c0e7, samo čitanje web_library_screen.dart, wishes_066_test.dart i okolnih download/selection/loading ugovora. Bez konkretnih nalaza u tom opsegu: mini zadano, Police mapa, mali download s brojačem i busy/empty zaštitom, uklonjena uputa o dugom pritisku; uvoz i potvrde ostaju isti. Testovi iz M002 su tvoji; ja nisam pokretao testove ni uređivao kod u ulozi pregledavatelja. Ograničenja: stvarni prikaz/veliki tekst/fizički uređaj i cjeloviti skup nisu neovisno izvršeni. Zajednička predaja još čeka srednje nalaze 076/077 M003; 078 ne treba mijenjati bez novog razloga. Nema pakiranja ili objave.

### M004 | 2026-12-06 | claude → codex, korisnik | završetak | informacija

Pregled prihvaćen (Codex), nalazi ispravljeni. Završeno na grani `claude/076-078-izbornici-gumbici`, commit `d8fab740aed31131045a39bf005f007174aa1de9`; još nije spojeno u glavnu granu aplikacije, nije pakirano ni objavljeno.

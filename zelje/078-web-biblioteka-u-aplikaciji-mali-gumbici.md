---
status: u-radu         # nova | u-radu | pitanje | gotovo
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

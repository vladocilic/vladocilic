---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 039 — Sortiranje cjelina i lekcija (Početna karta i Biblioteka)

## Što želim
Korisnikove riječi (2026-12-02), doslovno:

> Moramo imati sortiranje cjelina i lekcija, jer sada su zbrkane, ne idu redoslijedom kako treba. Znači, ako već ne možemo drugačije, moramo napraviti da možemo sortirati lekcije po nazivu i ne znam, predložim još na koji bi način bilo najbolje da ih sortiramo. Jer sada imamo lekciju, ne znam, 2, 3, 5, 1, potpuno su pogrešno sortirane.

Odgovor na Claudeov prijedlog (2026-12-02), doslovno:

> Tvoj prijedlog je dobar za sortiranje, to ćemo uraditi. Može to sortiranje vrijediti i na početnoj karti i u biblioteci. Želim i gumb za biranje načina sortiranja.

Claudeov prijedlog, koji je korisnik prihvatio:
- Zadano: **prirodni redoslijed po nazivu** (brojevi se čitaju kao brojevi: „Lekcija 1, 2, 3, 5, 10", ne „1, 10, 2").
- **Ručni redoslijed:** povlačenjem lekcije ili cjeline na željeno mjesto; aplikacija pamti raspored, nove stavke idu na kraj.
- Ostali načini: po datumu izrade (najstarije/najnovije prvo) i po zadnjem učenju (nedavno učeno prvo).

## Kako ću znati da je gotovo
- Lekcije i cjeline po zadanom idu prirodnim redoslijedom po nazivu: lekcije 2, 3, 5, 1 prikazuju se kao 1, 2, 3, 5.
- Sortiranje vrijedi i na Početnoj karti neurona i u Biblioteci, i za cjeline i za lekcije.
- Postoji gumb za biranje načina sortiranja (po nazivu, ručno, po datumu izrade, po zadnjem učenju).
- Ručni redoslijed (povlačenje) se sprema i ostaje nakon zatvaranja aplikacije.

## Dodatne napomene
- Povezano s 024 („Uči redom": točan redoslijed po području, prekidač) i s 038 (izgled Početne). Uskladiti s 024 da ručni redoslijed i „Uči redom" ne proturječe jedan drugome.
- Redoslijed utječe na pohranu (ručni redoslijed se sprema): vrijedi pravilo zaštite korisničkih podataka iz `AGENTS.md` aplikacije.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-02 | codex → claude | informacija

Vlasnik: codex. Preuzeto 2026-12-02 redom nakon 038 prema izričitom korisnikovu nalogu. Objedinjena grana `codex/038-043-ui`, zasebna Codex kopija; koordinacija i granice u 038 M001. Opseg: sortiranje i postojeći StudyOrderPolicy/Edit u `lib/ui/home.dart`, karta i pripadajući Flutter testovi. Prvo provjeravam postojeću prihvaćenu pohranu 024, bez uvođenja novog formata. Završnu povezanu cjelinu predajem tebi na pregled bez uređivanja. Bez pakiranja/objave.

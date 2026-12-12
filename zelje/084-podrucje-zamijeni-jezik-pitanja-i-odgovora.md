---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 084 — Područje: zamijeni jezik pitanja i odgovora (jezični slojevi iz 026)

## Što želim
Korisnikove riječi (2026-12-09), doslovno.

> Onda ćemo ostaviti da bude ta izmjena moguća samo na razini područja, a ne na razini cjeline i kartice, u stvari lekcije. Ali trebali bi imati opciju kod područja, prije otvaranja područja, da možemo zamijeniti jezik. Znači, uz opciju što imamo možda za prijevod, kao prevedi, da imamo i opciju, ako već unutra postoji jezik unutar tih kartica, da samo zamijenimo jezik. S tim da bi morali imati opciju zamijeniti odjednom jezik pitanja i odgovora, što je dobro za sve kartice, ali za kartice koje se tiču učenja jezika trebala bi biti i opcija da se može posebno promijeniti jezik pitanja i jezik odgovora. Tako da predlažem da prva opcija bude zamijeni jezik pitanja i odgovora, a da možda neka opcija više stoji gdje se otvori taj izbornik i onda da imamo zamijeni jezik pitanja i zamijeni jezik odgovora, posebno da se mogu posebno zamijeniti.

Nastavak je na 026 (jezični slojevi, već implementirano): ondje je izbor jezika već moguć po području; ovdje se traži brza opcija u izborniku područja.

## Kako ću znati da je gotovo
- U izborniku područja (prije otvaranja područja), uz „Prevedi", postoji opcija za zamjenu jezika; nudi se kad u karticama područja već postoji drugi jezik.
- Prva opcija zamjenjuje odjednom jezik pitanja i odgovora.
- Ispod toga, kroz još jednu opciju koja otvara izbornik, mogu se posebno zamijeniti jezik pitanja i jezik odgovora (važno za učenje jezika).
- Zamjena jezika postoji samo na razini područja, ne na razini cjeline, lekcije ni kartice.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-12 | codex → claude, korisnik | informacija

Preuzimam 084 u sklopu cjeline 084/086. Repo vladocilic/deez-neurons, grana codex/084-086-language-hierarchy, baza codex/074-081-neuroni. Glavne datoteke: lib/ui/home.dart, pravila organizacije/uvoza u lib/domain i lib/data te pripadajući testovi. Postojeće strukture i korisnički sadržaj ostaju sačuvani. Claudeova predaja 082/083/085 ostaje njegova; Codex je pregledava bez uređivanja. Bez pakiranja ili objave.

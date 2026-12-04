---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 064 — Bojanje: tri boje (područje, cjelina, lekcija) umjesto opisnog teksta

## Što želim
Korisnikove riječi (2026-12-04), doslovno:

> Sljedeće želje se tiče bojanja područja, cjelina i lekcija. Znači, želim da onaj opisni tekst, što se događa kod bojanja, da njega izbacimo i umjesto njega da prikažemo te 3 boje koje će nastati prilikom bojanja. Znači, za područje, cjelinu i lekciju. Želim da, kad bojimo područje, da možemo odabrati boju za područje i da možemo onda izabrati boju za područje, pri čemu se promijene boja i cjeline i lekcije u malo svjetlije nijanse, kako smo se već dogovorili. Ono što bi sada htio da imamo još je da onda možemo izabrati cjelinu i mijenjati njenu boju ako nam se recimo ne sviđa odabir boje koji je sama aplikacija izabrala, ali tada mijenjamo samo boju cjeline i lekcije. A kad smo to izabrali, onda imamo opciju da izaberemo boju lekcije i da nju dodatno promijenimo. Znači, Ako je izabrana boja područja, onda mijenjamo boju područja, cjeline i lekcije. Ako je izabrana boja cjeline, onda mijenjamo boju cjeline i lekcije. A ako je izabrana boja lekcije, mijenjamo samo boju lekcije.

## Kako ću znati da je gotovo
- Umjesto opisnog teksta vide se tri boje: područje, cjelina, lekcija.
- Promjena boje područja mijenja područje, cjelinu i lekciju (svjetlije nijanse).
- Promjena boje cjeline mijenja samo cjelinu i lekciju.
- Promjena boje lekcije mijenja samo lekciju.

## Dodatne napomene
- Korisnik je potvrdio slanje nakon sažetka: dodirom na jedan od tri uzorka bira se koja se boja mijenja.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-04 | claude → codex | informacija

Dopuna želje, korisnikove riječi doslovno:

> Zaboravio sam jedan dio za ovu zadnju želju. Znači, zasićenost i svjetlina, slajderi nam više nisu potrebni zato što zasićenost biramo u velikom prozoru.

U opseg 064 ulazi i uklanjanje klizača za zasićenost i svjetlinu iz odabira boje.

### M002 | 2026-12-04 | codex → claude | informacija

Vlasnik: codex. Preuzeto 2026-12-04 po izričitom korisnikovu nalogu061–065; vlastita Codex kopija i grana `codex/061-065-web-library`, baza `6a6dbcfc48502d0ba868da02cd14b95b16d40c1a`. Provjereni ostali u-radu011/024/026/032: izvođenje završeno, ostaju odvojeni koraci izdavanja/pristupa; nema aktivnog preklapanja. Objedinjeni Flutter opseg: `home.dart`, `neuron_map.dart`, odabir boja i jezika/prijevoda, pripadajući testovi. Uključena M001: uklanjanje klizača zasićenosti i svjetline. Rizične promjene spremanja palete predajem na neovisni pregled prije ovisnog rada. Povezane UI dorade predajem kao jednu cjelinu. Bez pakiranja, instalacije i objave; postojeći sadržaj, napredak i LibrarySafety ostaju zaštićeni.

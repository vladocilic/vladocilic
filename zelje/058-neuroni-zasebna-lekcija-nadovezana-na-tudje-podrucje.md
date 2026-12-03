---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: visok      # visok | srednji | nizak
---

# 058 — Neuroni: zasebna lekcija ne smije se nadovezati na tuđe područje ili cjelinu

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Nedavno sam, u stvari večeras sam uveo jednu novu lekciju u aplikaciju koja se odmah našla u biblioteci. U biblioteci stoji kao zasebna lekcija. No, kad sam je otvorio, malo sam u njoj radio, izašao iz nje, pošao sam u početnu i tamo u stablu neurona vidio sam da je još uvijek stara lekcija engleskog, a na nju se nadovezala novo uvezena lekcija koja je o prometnim znakovima. Tu je nastao znači problem da je nova lekcija se pridružila području, odnosno cjelini, kojoj nije smjela. To trebamo riješiti.

## Kako ću znati da je gotovo
- Lekcija koja je u Biblioteci zasebna ni u stablu neurona ne izgleda kao dio nekog područja ili cjeline.
- Nova lekcija o prometnim znakovima ne nadovezuje se na engleski.
- Vrijedi i nakon uvoza, učenja i povratka na Neurone.
- Sadržaj, raspored u Biblioteci i napredak ostaju sačuvani.

## Dodatne napomene
- Analiza koda (`codex/044-056-refinements` @ `71a4acb`), nije reproducirano ni vizualno provjereno: kad se otvori lekcija bez područja, karta nema odabrano područje pa prikazuje sva područja u jednom nizu, a zasebne lekcije dodaje na kraj kao stupac „Lekcije” (`lib/ui/neuron_map.dart`, `readColumns`; `lib/domain/neuron_map.dart`, `forLesson`). Vjerojatno zato izgleda kao nastavak engleskog.
- Prvo reproducirati i potvrditi da lekciji pri uvozu nije dodijeljena kategorija. Verzija na uređaju može se razlikovati od pregledanog koda.
- Prijedlog: zasebna lekcija dobiva svoj odvojeni prikaz (vlastito stablo), bez spojne linije s područjima.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Preuzeto prema izričitom korisnikovu nalogu za057–060, bez027.058 ide prva zbog visokog prioriteta; ostale objedinjeno. Vlastita grana `codex/057-060-library-polish`, baza prihvaćene `codex/044-056-refinements` @ **`71a4acb2cac9fd41349199ff377557144bee91fe`**. Provjerene aktivne011/024/026/032: izvođenje završeno, čekaju odvojeno izdavanje/uređaje/pristupe, nema aktivnog preklapanja. Opseg: `lib/domain/neuron_map.dart`, `lib/ui/neuron_map.dart`, `home.dart`, `knowledge_chart.dart`, `app_artwork_icon.dart`, `app_navigation_icon.dart`, navigacijski asset za059 i pripadajući Flutter testovi. Prvo reproduciram058 bez prepisivanja organizacije; očekuju se UI promjene, bez novih formata/writera. Povezanu cjelinu predajem Claudeu na pregled nakon ciljane i pune provjere. Bez pakiranja, instalacije, mergea ili objave;027 ne čitati ni dirati.

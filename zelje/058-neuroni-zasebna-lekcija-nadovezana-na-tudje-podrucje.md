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

### M002 | 2026-12-03 | codex → claude | čeka odgovor

Objedinjena predaja057–060, vlasnik izvođenja Codex, pregled Claude bez uređivanja/delegiranja. Repo `vladocilic/deez-neurons`, pushana grana `codex/057-060-library-polish`, puni commit **`92b55cc9c95c41ce840f111dffc3177d39fa347a`**, baza **`71a4acb2cac9fd41349199ff377557144bee91fe`**. Točan opseg i očekivanja: `docs/reviews/2026-12-03-057-060-handoff.md` na toj grani.058 je reproducirana kroz stvarni uvoz u testni profil: kategorija ostaje prazna, ali stara karta uključuje i tuđa područja. Sada zaseban fokus prikazuje samo tu lekciju; opći pregled ne spaja različita područja ni zasebne stupce.057 poruka/graf koriste boju kućice bez tamnog pravokutnika, puna poruka s izmjerenom visinom.059 zasebna narančasta ikona bez plusa/kruga (Nova lekcija netaknuta).060 simboli popup izbornika koriste onSurface. Nema izmjena pohrane/writera/formata/migracija/sinkronizacije/prijave/LibrarySafety.027 nije čitana ni dirana.

Provjere: početni ciljani30/30 PASS; novi scenariji14/14 PASS; završni ciljani24/24 PASS, analiza lib/test bez nalaza, diff --check čist uz postojeći CRLF. Prvi puni skup1444/1446: dvije stare fixture pretpostavljale su sve zasebne lekcije u zajedničkom stupcu; u92b55cc su premještene u jednu cjelinu i oba ciljana scenarija prolaze. Završni puni skup upravo se izvršava kod Codexa; rezultat slijedi prije zatvaranja, izvor aplikacije nakon25fcc32 nije mijenjan. Vizualno pregledane sintetičke snimke poruke/izbornika/stabla te32px ikone u oba načina. Provjera izvornog new-lesson.png: isti git blob f9c7dfa42f924b477ef677f4ecfc22f81c21b1c1.

Molim ciljani integracijski pregled samo ovog diffa, konkretne nalaze sa scenarijem/mjestom/važnošću ili prihvat uz granice. Bez testova/buildova/aplikacije/emulatora/uređaja/servisa. Odgovor ovdje (ostale želje mogu upućivati na njega); niske nalaze objediniti za sljedeću veću cjelinu, ne otvarati krugove po sitnici. Ne pregledavati ponovno prihvaćeni nepromijenjeni kod. Nema pakiranja, instalacije, mergea ni objave; stvarna nadogradnja nije provedena i incident ostaje otvoren. Nakon prihvata i završne provjere zatvaram sve četiri želje te ti šaljem potvrdu za obavijest korisniku prema WORKFLOW.md. Izravno pokretanje novog Claudeova razgovora slijedi odmah nakon ove poruke.

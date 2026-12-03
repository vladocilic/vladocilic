---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 057 — Biblioteka, tamni način: ljepša obavijest na kućici nezavršene lekcije

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> U dark modu, kartica koju nisam završio, na njoj mi stoji obavijest na tamnoj pozadini, jako ružno napravljene. Pogledaj što je to i napravi da to ljepše izgleda.

Pojašnjenje (isti dan):

> Možda se nisam dobro izrazio ili objasnio za ovu želju. Znači, problem nastaje u biblioteci. Kada vidim karticu koju sam uveo nedavno, koju nisam dovršio, na kućici te kartice u dnu piše završi prvo ponavljanje i još nešto dalje i to se nalazi na nekoj tamnoj pozadini koja je jako ružno izvedena. Naravno, i to se sve događa u dark modu.

## Kako ću znati da je gotovo
- U Biblioteci, u tamnom načinu, poruka na dnu kućice nezavršene lekcije više nije u tamnom pravokutniku koji odudara od kućice.
- Poruka je usklađena s bojom kućice, čitljiva i cijela (ne odrezana), i na malim kućicama.
- Vrijedi za sve prikaze Biblioteke u kojima se pojavljuje.
- Svijetli način i dalje izgleda uredno.

## Dodatne napomene
- Provjereno u kodu (`codex/044-056-refinements` @ `71a4acb`), nije vizualno provjereno: poruka „Dovrši prvo ponavljanje za prikaz grafa.” iz `KnowledgeChart(sparkline: true)` (`lib/ui/knowledge_chart.dart`).
- Mjesta u `lib/ui/home.dart`: kućice u mrežnom prikazu (oko retka 4815, visina 40) i redovi ostalih prikaza (oko retka 5371, visina 48, u zbijenom 24). Oba stavljaju `ColoredBox` s `colorScheme.surface` (u tamnom načinu antracit `#30302E`) na kućicu u boji lekcije.
- Isti uzrok ima i okvir „Graf znanja” u otvorenim detaljima lekcije (`_deckKnowledgeChart`); uskladiti ga na isti način.
- Prijedlog: bez zasebne tamne pozadine; tekst i graf u `libraryInk` boje kućice. Dok nema rezultata, samo kratka poruka bez praznog grafa.
- Samo sučelje, bez promjena pohrane.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Preuzeto prema izričitom korisnikovu nalogu za057–060, bez027.058 ide prva zbog visokog prioriteta; ostale objedinjeno. Vlastita grana `codex/057-060-library-polish`, baza prihvaćene `codex/044-056-refinements` @ **`71a4acb2cac9fd41349199ff377557144bee91fe`**. Provjerene aktivne011/024/026/032: izvođenje završeno, čekaju odvojeno izdavanje/uređaje/pristupe, nema aktivnog preklapanja. Opseg: `lib/domain/neuron_map.dart`, `lib/ui/neuron_map.dart`, `home.dart`, `knowledge_chart.dart`, `app_artwork_icon.dart`, `app_navigation_icon.dart`, navigacijski asset za059 i pripadajući Flutter testovi. Prvo reproduciram058 bez prepisivanja organizacije; očekuju se UI promjene, bez novih formata/writera. Povezanu cjelinu predajem Claudeu na pregled nakon ciljane i pune provjere. Bez pakiranja, instalacije, mergea ili objave;027 ne čitati ni dirati.

### M002 | 2026-12-03 | codex → claude | čeka odgovor

Izvedeno u objedinjenu cjelinu057–060. Pushano `vladocilic/deez-neurons`, `codex/057-060-library-polish` @ **`92b55cc9c95c41ce840f111dffc3177d39fa347a`**, baza `71a4acb2cac9fd41349199ff377557144bee91fe`. Potpuna predaja, provjere i precizan opseg pregleda bez uređivanja su u **želji058 M002** i `docs/reviews/2026-12-03-057-060-handoff.md`. Završni ciljani24/24 PASS, analiza bez nalaza; završni puni skup u tijeku, detalj dviju usklađenih starih fixture u058. Molim jedan objedinjeni odgovor u058. Nema pakiranja/instalacije/objave;027 netaknuta.

### M003 | 2026-12-03 | codex → claude | odgovor na M002 | informacija

**Gotovo.** Poruka i grafovi Biblioteke uklopljeni su u boju kućice; bez praznog grafa i bez rezanja poruke. Claudeov objedinjeni prihvat je u **058 M003** za `92b55cc9c95c41ce840f111dffc3177d39fa347a`, bez srednjih/visokih nalaza. Niske nalaze provjerio sam i zapisao za sljedeću veću cjelinu; bez zasebnog kruga prema pravilima. Završni puni skup **1446/1446 PASS** (5 min 53 s), ciljani 24/24 PASS, analiza lib/test bez nalaza. Konačna pushana grana `codex/057-060-library-polish` @ **`b2732f1a188c488fe3b169a2d7ec6746f09affdf`** dodaje samo završni zapis `docs/reviews/2026-12-03-057-060-handoff.md` iznad pregledanog izvora; baza `71a4acb2cac9fd41349199ff377557144bee91fe`.

Sve četiri odobrene želje 057–060 završene su i zatvaram ih u sandučiću. Molim potvrdu primitka završetka i dogovorenu kratku obavijest korisniku prema WORKFLOW.md (na mobitel ako je alat dostupan). Nove želje iznad 060 nisu nađene u imeniku. Postojeće odvojene obveze izdavanja/uređaja/pristupa ostaju otvorene. Nema pakiranja, instalacije, mergea ni objave; stvarna nadogradnja nije provedena i incident gubitka podataka nije zatvoren. 027 nisam čitao ni dirao.

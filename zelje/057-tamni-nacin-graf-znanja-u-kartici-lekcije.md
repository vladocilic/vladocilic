---
status: nova          # nova | u-radu | pitanje | gotovo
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

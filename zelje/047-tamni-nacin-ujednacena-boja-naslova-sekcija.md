---
status: nova          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 047 — Tamni način: ujednačena boja naslova svih sekcija

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Primijetio sam u noćnom modu da jedan od naziva sekcija ima drugačiju boju. Mislim da su grupe, da imaju više, da je drugačija nijansa boje nego na ostalim, tipa biblioteka, i da je provjeri to. I ako je tako, onda zapiši želju da budu sve ujednačene.

## Kako ću znati da je gotovo
- U tamnom načinu naslov „Grupe” ima istu boju kao naslovi ostalih sekcija (npr. „Biblioteka”).
- Svi naslovi sekcija su ujednačeni; svijetli način ostaje kakav je.

## Dodatne napomene
- Provjereno u kodu (grana `codex/038-043-ui`, `f4a1ea7`): `lib/ui/groups_screen.dart` (oko retka 1035) koristi `SectionHeading.style`, čija je boja uvijek `appBlue`. „Biblioteka” i `SectionHeading` koriste `colorScheme.primary`, u tamnom načinu `#87CFFF`.
- Isti `Text` prikazuje i naziv otvorene grupe, pa vrijedi i za njega.
- Samo sučelje, bez promjena pohrane.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

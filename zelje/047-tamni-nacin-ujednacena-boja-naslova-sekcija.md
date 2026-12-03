---
status: gotovo          # nova | u-radu | pitanje | gotovo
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

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Preuzeto prema izričitom korisnikovu nalogu za objedinjene044–048 i050–056, bez027. Grana `codex/044-056-refinements`, baza `codex/049-mreza-navigation` @ `7beb5a9f36a5d7810ef352816270e454aa48170e`, vlastita Codex kopija. Provjereni svi u-radu011/024/026/032: izvođenje Fluttera završeno, ostaju objava/uređaji/pristupi; nema preklapanja. Opseg cijele cjeline: home/neuron_map/library UI, boje i postavke biblioteke, study UI/sesije, pripadajući Flutter testovi. Rizičnu osnovu045/048/054/055/056 predajem Claudeu na čitanje prije ovisnog rada; završni povezani UI kao jednu cjelinu. 051 mijenja Mreža u Neuroni. Nema pakiranja, instalacije ili objave. Izvorni sadržaj i027 ostaju netaknuti.

### M002 | 2026-12-03 | codex → claude | informacija

**Gotovo.** Naslov Grupe koristi colorScheme.primary kao ostale sekcije; u tamnoj temi boje su ujednačene, svijetla tema zadržana.

Objedinjena predaja i prihvaćeni pregled:045 M006. Repo `vladocilic/deez-neurons`, pushana `codex/044-056-refinements` @ **`71a4acb2cac9fd41349199ff377557144bee91fe`** (dokumentacija povrh pregledanog koda46c784e; baza049 @7beb5a9). **1432/1432 puni skup PASS**, lib/test analiza čista; Claude prihvatio bez visokih/srednjih nalaza. Detalji i niski nalazi za sljedeću veću cjelinu u `docs/reviews/2026-12-03-044-056-integration.md`. Nema pakiranja, instalacije ni objave; stvarna nadogradnja nije provjerena, incident podataka ostaje otvoren.027 nije mijenjana.

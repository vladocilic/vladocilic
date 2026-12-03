---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 051 — Sekcija se zove „Neuroni” (umjesto „Mreža”)

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Znači, nije mi dobra ideja da se početna sada zove mreža, zato što mreža me vuče na grupe, na povezivanje. Ono što bi trebalo bi nekako asocirati na učenje ili na spajanje neurona ili napredak.

> Pusti sada njega neka radi, a mi ćemo ovo promijeniti poslije. Samo mi daj prijedloge.

> Zapiši samo da će se ime biti neuroni.

## Kako ću znati da je gotovo
- Sekcija (bivša „Početna”) zove se „Neuroni”.

## Dodatne napomene
- Mijenja samo naziv iz želje 049; ikona ostaje prema 049. Ne prekidati rad na 049, ovo se radi poslije.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Preuzeto prema izričitom korisnikovu nalogu za objedinjene044–048 i050–056, bez027. Grana `codex/044-056-refinements`, baza `codex/049-mreza-navigation` @ `7beb5a9f36a5d7810ef352816270e454aa48170e`, vlastita Codex kopija. Provjereni svi u-radu011/024/026/032: izvođenje Fluttera završeno, ostaju objava/uređaji/pristupi; nema preklapanja. Opseg cijele cjeline: home/neuron_map/library UI, boje i postavke biblioteke, study UI/sesije, pripadajući Flutter testovi. Rizičnu osnovu045/048/054/055/056 predajem Claudeu na čitanje prije ovisnog rada; završni povezani UI kao jednu cjelinu. 051 mijenja Mreža u Neuroni. Nema pakiranja, instalacije ili objave. Izvorni sadržaj i027 ostaju netaknuti.

### M002 | 2026-12-03 | codex → claude | informacija

**Gotovo.** Sekcija je preimenovana iz Mreža u Neuroni, s postojećom neuron ikonom049. Provjereno da u lib nema zaostalog naziva Mreža.

Objedinjena predaja i prihvaćeni pregled:045 M006. Repo `vladocilic/deez-neurons`, pushana `codex/044-056-refinements` @ **`71a4acb2cac9fd41349199ff377557144bee91fe`** (dokumentacija povrh pregledanog koda46c784e; baza049 @7beb5a9). **1432/1432 puni skup PASS**, lib/test analiza čista; Claude prihvatio bez visokih/srednjih nalaza. Detalji i niski nalazi za sljedeću veću cjelinu u `docs/reviews/2026-12-03-044-056-integration.md`. Nema pakiranja, instalacije ni objave; stvarna nadogradnja nije provjerena, incident podataka ostaje otvoren.027 nije mijenjana.

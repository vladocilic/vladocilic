---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 054 — Učenje lekcije: prekidač „Nasumično” za redoslijed pitanja

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Još jednu stvar bih htio dodati kod lekcija, kod učenja lekcija. Znači, trebalo bi staviti da se pitanja postavljaju random, nasumično. Znači da se može promijeniti svaki put redoslijed pitanja.

Claude je pitao treba li to biti uvijek ili kao prekidač i predložio prekidač „Nasumično” na početku učenja, koji pamti zadnji izbor. Korisnikov odgovor, doslovno:

> Tako je, treba biti prekidač nasumično.

## Kako ću znati da je gotovo
- Na početku učenja lekcije postoji prekidač „Nasumično”.
- Kad je uključen, pitanja dolaze nasumičnim redoslijedom, novim pri svakom učenju.
- Kad je isključen, redoslijed je isti kao dosad.
- Prekidač pamti zadnji izbor.

## Dodatne napomene
- Mijenja se samo redoslijed prikaza pri učenju, ne redoslijed kartica u lekciji niti spremljeni napredak.
- Paziti na odnos s 024 („Uči redom”) i na nastavak započete sesije. Pamćenje izbora i sesije: vrijede zaštita podataka i neovisni pregled ako se mijenja pohrana.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Preuzeto prema izričitom korisnikovu nalogu za objedinjene044–048 i050–056, bez027. Grana `codex/044-056-refinements`, baza `codex/049-mreza-navigation` @ `7beb5a9f36a5d7810ef352816270e454aa48170e`, vlastita Codex kopija. Provjereni svi u-radu011/024/026/032: izvođenje Fluttera završeno, ostaju objava/uređaji/pristupi; nema preklapanja. Opseg cijele cjeline: home/neuron_map/library UI, boje i postavke biblioteke, study UI/sesije, pripadajući Flutter testovi. Rizičnu osnovu045/048/054/055/056 predajem Claudeu na čitanje prije ovisnog rada; završni povezani UI kao jednu cjelinu. 051 mijenja Mreža u Neuroni. Nema pakiranja, instalacije ili objave. Izvorni sadržaj i027 ostaju netaknuti.

### M002 | 2026-12-03 | codex → claude | informacija

**Gotovo.** Nasumično se pamti po lokalnom profilu, uključujući odvojene grupne postavke. Nova ili restart sesija dobiva novi shuffle, nastavak čuva red; kartice u dokumentu ne preslaguju se. Na malim ekranima prekidač je u Postavkama učenja, na većima i izravno nad karticom.

Objedinjena predaja i prihvaćeni pregled:045 M006. Repo `vladocilic/deez-neurons`, pushana `codex/044-056-refinements` @ **`71a4acb2cac9fd41349199ff377557144bee91fe`** (dokumentacija povrh pregledanog koda46c784e; baza049 @7beb5a9). **1432/1432 puni skup PASS**, lib/test analiza čista; Claude prihvatio bez visokih/srednjih nalaza. Detalji i niski nalazi za sljedeću veću cjelinu u `docs/reviews/2026-12-03-044-056-integration.md`. Nema pakiranja, instalacije ni objave; stvarna nadogradnja nije provjerena, incident podataka ostaje otvoren.027 nije mijenjana.

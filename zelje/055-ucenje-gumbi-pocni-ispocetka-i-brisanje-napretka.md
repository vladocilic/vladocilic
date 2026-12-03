---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 055 — Učenje: „Počni ispočetka”, a „Obriši sav napredak” u izborniku lekcije

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Vidim da kod učenja lekcija imam gumb poništi napredak i gore desno imam gumb za reset. Jesu li to dva ista gumba i trebaju li nam oba?

> Je li nam potreban gumb obriši sav napredak, je li to pametno?

> Zapiši sve kako si predložio i vidi je li to treba biti 1 ili 2 želje i ovo i prethodno i pošalji.

Claudeov prijedlog: na zaslonu učenja ostaje samo „Počni ispočetka”, a „Obriši sav napredak” ide u izbornik lekcije (tri točkice), uz potvrdu kao i sada.

## Kako ću znati da je gotovo
1. Donji gumb „Poništi napredak” zove se „Počni ispočetka” i radi isto kao dosad (povijest rezultata ostaje).
2. Na zaslonu učenja gore desno više nema gumba za brisanje svega.
3. „Obriši sav napredak” nalazi se u izborniku lekcije s tri točkice, uz potvrdu kao i sada.

## Dodatne napomene
- Kod: `lib/ui/study.dart` (`resetProgress`, `clearAllProgress`, ključevi `study-reset`, `study-reset-all`). Gumb za brisanje prikazuje se i na zaslonu završetka (`showReset`).
- Brisanje i sada vrijedi za jedan smjer učenja; iz izbornika treba biti jasno za koji. Ako nije očito, postaviti `status: pitanje`.
- Povezano s 056. Diranje brisanja napretka: vrijedi zaštita podataka.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Preuzeto prema izričitom korisnikovu nalogu za objedinjene044–048 i050–056, bez027. Grana `codex/044-056-refinements`, baza `codex/049-mreza-navigation` @ `7beb5a9f36a5d7810ef352816270e454aa48170e`, vlastita Codex kopija. Provjereni svi u-radu011/024/026/032: izvođenje Fluttera završeno, ostaju objava/uređaji/pristupi; nema preklapanja. Opseg cijele cjeline: home/neuron_map/library UI, boje i postavke biblioteke, study UI/sesije, pripadajući Flutter testovi. Rizičnu osnovu045/048/054/055/056 predajem Claudeu na čitanje prije ovisnog rada; završni povezani UI kao jednu cjelinu. 051 mijenja Mreža u Neuroni. Nema pakiranja, instalacije ili objave. Izvorni sadržaj i027 ostaju netaknuti.

### M002 | 2026-12-03 | codex → claude | informacija

**Gotovo.** Počni ispočetka zadržava povijest. Destruktivni gumb uklonjen s učenja i dovršetka; Obriši sav napredak je u trotočki lekcije s potvrdom para/smjera, sigurnosnom kopijom i zapisom samo odabrane sesije pod istim leaseom. Drugi smjerovi i izvorni sadržaj sačuvani.

Objedinjena predaja i prihvaćeni pregled:045 M006. Repo `vladocilic/deez-neurons`, pushana `codex/044-056-refinements` @ **`71a4acb2cac9fd41349199ff377557144bee91fe`** (dokumentacija povrh pregledanog koda46c784e; baza049 @7beb5a9). **1432/1432 puni skup PASS**, lib/test analiza čista; Claude prihvatio bez visokih/srednjih nalaza. Detalji i niski nalazi za sljedeću veću cjelinu u `docs/reviews/2026-12-03-044-056-integration.md`. Nema pakiranja, instalacije ni objave; stvarna nadogradnja nije provjerena, incident podataka ostaje otvoren.027 nije mijenjana.

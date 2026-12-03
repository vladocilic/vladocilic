---
status: u-radu          # nova | u-radu | pitanje | gotovo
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

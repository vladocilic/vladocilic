---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 048 — Biblioteka: „Police” za grupiranje područja

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Sada mi treba tvoj prijedlog. Znači u biblioteci bilo bi dobro da napravimo kategorije, da Među gumbima koji se nalaze iznad svih područja da stavimo i mali gumbić za kategorije ili neki sličan naziv, ti mi predloži, kojim bi mogli napraviti grupiranje određenih područja po kategorijama. Znači da možemo staviti kategoriju sažeci knjiga, osobni rast, osnovno znanje, jezici i sl.

Claude je predložio naziv „Police” i ponašanje opisano niže, uz dva prijedloga: jedno područje za početak samo na jednoj polici i police kao filtar. Korisnikov odgovor, doslovno:

> Prihvaćam tvoje prijedloge, zapiši želju i pošalji.

Dopuna (2026-12-03), doslovno:

> Za one kategorije u grupama o čemu smo govorili, bilo bi dobro da se naziv kategorije nalazi odmah ispod onih malih gumbića, a iznad kućica područja.

Claude „kategorije u grupama” čita kao police za grupiranje područja iz ove želje.

## Kako ću znati da je gotovo
1. Među gumbima iznad područja u Biblioteci postoji mali gumb „Police”.
2. Kad se uključi, vidi se red oznaka: „Sve”, korisnikove police (npr. Sažeci knjiga, Osobni rast, Osnovno znanje, Jezici) i „+” za novu policu.
3. Dodir na policu filtrira prikaz na samo njezina područja.
4. Područje se stavlja na policu preko svog izbornika s tri točkice.
5. Jedno područje može biti najviše na jednoj polici.
6. Područja bez police vide se pod „Sve”.
7. Brisanje police ne briše ni područja ni lekcije.
8. Police samo grupiraju: ne mijenjaju boje ni hijerarhiju.
9. Naziv police (kategorije) stoji odmah ispod malih gumbića, a iznad kućica područja.

## Dodatne napomene
- „Police” nisu isto što i `categories` u kodu (to su područja i cjeline).
- Traži novu pohranu (police i dodjele), pa vrijede zaštita podataka i neovisni pregled. Postojeća biblioteka mora ostati netaknuta.
- Nije izričito dogovoreno: preimenovanje police i prenose li se police sinkronizacijom/sigurnosnom kopijom. Ako treba, postaviti `status: pitanje`.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Preuzeto prema izričitom korisnikovu nalogu za objedinjene044–048 i050–056, bez027. Grana `codex/044-056-refinements`, baza `codex/049-mreza-navigation` @ `7beb5a9f36a5d7810ef352816270e454aa48170e`, vlastita Codex kopija. Provjereni svi u-radu011/024/026/032: izvođenje Fluttera završeno, ostaju objava/uređaji/pristupi; nema preklapanja. Opseg cijele cjeline: home/neuron_map/library UI, boje i postavke biblioteke, study UI/sesije, pripadajući Flutter testovi. Rizičnu osnovu045/048/054/055/056 predajem Claudeu na čitanje prije ovisnog rada; završni povezani UI kao jednu cjelinu. 051 mijenja Mreža u Neuroni. Nema pakiranja, instalacije ili objave. Izvorni sadržaj i027 ostaju netaknuti.

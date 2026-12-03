---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 056 — Smjer učenja pamti se i može se zadati za lekciju, cjelinu i područje

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> A kako bi riješili to da zamjenu pitanja i odgovora jednom kad se napravi da ostane tako svaki put kad se ta lekcija otvori do sljedećeg puta dok se ne promijeni, jeli? I bi li to možda mogli napraviti za cijelo područje ili cjelinu nekako? Jer ako učimo jezike, bilo bi dobro ako odlučimo sada prvo slušati na stranom jeziku, a onda odgovarati na domaćem ili obrnuto, da to možemo učiniti za cijelo područje, da ne moramo stalno ulaziti u lekciju i to raditi. Kako bi to uradio?

> Zapiši sve kako si predložio i vidi je li to treba biti 1 ili 2 želje i ovo i prethodno i pošalji.

## Kako ću znati da je gotovo
1. **Lekcija:** zamjena pitanja i odgovora pamti se i vrijedi pri svakom otvaranju lekcije dok je ne promijenim.
2. **Područje i cjelina:** u izborniku s tri točkice postoji „Smjer učenja”: „Pitanje → odgovor” ili „Odgovor → pitanje”. Ako su jezici zadani, piše npr. „Engleski → hrvatski”.
3. Izbor na području vrijedi za sve cjeline i lekcije unutra i pregazi ranije izbore; izbor na cjelini za sve njezine lekcije.
4. Cjelina i pojedina lekcija mogu poslije dobiti svoj smjer; vrijedi zadnja promjena.
5. Uvezene i premještene lekcije preuzimaju smjer od onoga iznad.
6. Napredak ostaje odvojen po smjeru, kao dosad; promjenom smjera ništa se ne gubi.
7. Slušanje prati smjer: prvo se čuje strana postavljena kao pitanje.
8. Zaseban prekidač određuje pušta li se zvuk sam čim se kartica pojavi.

## Dodatne napomene
- Isto hijerarhijsko pravilo kao za boje u 045.
- Sada se smjer ne pamti (`bool reverse = false` u `lib/ui/study.dart`). Povezano s 026 (jezični parovi) i 055.
- Nije dogovoreno gdje stoji prekidač za automatski zvuk ni je li zadano uključen; provjeriti postojeće postavke govora i, ako treba, postaviti `status: pitanje`.
- Nova pohrana izbora: vrijede zaštita podataka i neovisni pregled.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Preuzeto prema izričitom korisnikovu nalogu za objedinjene044–048 i050–056, bez027. Grana `codex/044-056-refinements`, baza `codex/049-mreza-navigation` @ `7beb5a9f36a5d7810ef352816270e454aa48170e`, vlastita Codex kopija. Provjereni svi u-radu011/024/026/032: izvođenje Fluttera završeno, ostaju objava/uređaji/pristupi; nema preklapanja. Opseg cijele cjeline: home/neuron_map/library UI, boje i postavke biblioteke, study UI/sesije, pripadajući Flutter testovi. Rizičnu osnovu045/048/054/055/056 predajem Claudeu na čitanje prije ovisnog rada; završni povezani UI kao jednu cjelinu. 051 mijenja Mreža u Neuroni. Nema pakiranja, instalacije ili objave. Izvorni sadržaj i027 ostaju netaknuti.

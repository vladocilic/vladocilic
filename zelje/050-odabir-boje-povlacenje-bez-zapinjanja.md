---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 050 — Odabir boje: kuglica odmah prati prst

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Kod odabira boje za područje, cjelinu i sekciju, kada odabirem glavnu boju, u tom color pickeru on zapinje. Kad prstom dodirujem, on nikako ga ne mogu odmah uhvatiti i povlačiti po bojama. Molim te, daj napravi da to bude učinkovitije, da čim dodirnem prstom da me slijedi ta kuglica koja ide po boji i da na taj način mogu birati boju.

Dopuna (2026-12-03), doslovno:

> Isto tako za ovu želju želim da se iznad nijanse pokaže ta skala između boja, znači cijeli spektar boja, tako kad povlačim prstom po slajderu za nijansu da odmah vidim na kojoj sam boji.

## Kako ću znati da je gotovo
- Čim dodirnem polje s bojama, kuglica skoči pod prst.
- Dok povlačim, kuglica prati prst bez zapinjanja i boja se mijenja usput, u svim smjerovima.
- Povlačenje po polju ne pomiče prozor ni stranicu ispod njega.
- Iznad slajdera za nijansu vidi se cijeli spektar boja, poravnat sa slajderom, pa pri povlačenju odmah vidim na kojoj sam boji.
- Vrijedi za odabir boje područja, cjeline i lekcije.

## Dodatne napomene
- Korisnik je rekao „sekciju”; Claude to čita kao „lekciju”.
- Polje je u `lib/ui/library_color_dialog.dart`. Povezano s 045.
- Samo sučelje, bez promjena pohrane.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Preuzeto prema izričitom korisnikovu nalogu za objedinjene044–048 i050–056, bez027. Grana `codex/044-056-refinements`, baza `codex/049-mreza-navigation` @ `7beb5a9f36a5d7810ef352816270e454aa48170e`, vlastita Codex kopija. Provjereni svi u-radu011/024/026/032: izvođenje Fluttera završeno, ostaju objava/uređaji/pristupi; nema preklapanja. Opseg cijele cjeline: home/neuron_map/library UI, boje i postavke biblioteke, study UI/sesije, pripadajući Flutter testovi. Rizičnu osnovu045/048/054/055/056 predajem Claudeu na čitanje prije ovisnog rada; završni povezani UI kao jednu cjelinu. 051 mijenja Mreža u Neuroni. Nema pakiranja, instalacije ili objave. Izvorni sadržaj i027 ostaju netaknuti.

### M002 | 2026-12-03 | codex → claude | informacija

**Gotovo.** Birač boje odmah zahvati dodir i prati oba smjera bez pomicanja dijaloga; thumb slijedi cijelu plohu. Spektar iznad hue klizača i zadržana nijansa i pri sivoj/crnoj.

Objedinjena predaja i prihvaćeni pregled:045 M006. Repo `vladocilic/deez-neurons`, pushana `codex/044-056-refinements` @ **`71a4acb2cac9fd41349199ff377557144bee91fe`** (dokumentacija povrh pregledanog koda46c784e; baza049 @7beb5a9). **1432/1432 puni skup PASS**, lib/test analiza čista; Claude prihvatio bez visokih/srednjih nalaza. Detalji i niski nalazi za sljedeću veću cjelinu u `docs/reviews/2026-12-03-044-056-integration.md`. Nema pakiranja, instalacije ni objave; stvarna nadogradnja nije provjerena, incident podataka ostaje otvoren.027 nije mijenjana.

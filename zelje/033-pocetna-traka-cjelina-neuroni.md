---
status: pitanje       # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 033 — Nova struktura početne: traka cjelina kao neurona

## Što želim
Korisnik je želju izrekao u više poruka (2026-12-01). Doslovno:

> **1.** Znači ovako, na početnoj želim da promijenimo potpuno strukturu kako izgleda sada. Želim da cjeline se prikazuju u vrhu početne i da stoje jedna do druge s lijeve i s desne strane. I želim da možemo svajpati lijevo i desno, tako da možemo ići od prve prema zadnjoj i obrnuto, ali da pritom ne svajpamo između cjelina, u stvari između sekcija. Što znači da bi gornja trećina ekrana na početnoj služila samo za swipe unutar početne, a donje 2/3 bi se moglo svajpati gore i dolje, jer bi se na tom području otvarale cjeline, a kad bi se svajpalo lijevo i desno, onda bi prelazili sa sekcije na sekciju. Još ću ti dodati par stvari na ovu želju, a to bi bile sljedeće. Dakle, cjeline koje se nalaze u vrhu ekrana bit će izgledati kao neuroni i iznad njih će biti slika i tekst naziva cjeline. I onda ispod toga neuron. I oni će stajati jedan do drugoga. I kad kliknemo na neuron, onda će se prema dolje otvoriti sve cjeline koje se nalaze, sve lekcije koje se nalaze u toj cjelini. I onda kad kliknemo opet taj isti neuron, one će se zatvoriti. Znači, samo će struktura izgledati drugačije. Za ovu želju ću ti još napraviti sličicu, pa ću ti je dati tako da možeš to ostaviti otvoreno. I još ću ti dodatno objasniti ako ti nešto nije jasno.

Na Claudeova pitanja (1. koje cjeline idu u traku, 2. redoslijed, 3. slika iznad neurona, 4. izgled otvorenih lekcija, 5. prazna početna) korisnik je odgovorio:

> **2.** Ok, da ti odgovorim na tvoja pitanja. Pod 1. Koje cjeline idu u traku? Sve cjeline iz biblioteke ili samo one koje se počeo učiti? Znači, u traku idu sve cjeline iz područja. Kad otvorimo neko područje, u njoj će biti sve cjeline. Ali ako smo eventualno otvarali područje tako što smo kliknuli na neku cjelinu, onda će ta cjelina biti na sredinu ekrana. Ali istodobno sve ostale cjeline iz tog područja će se pokazati njoj s lijeve ili s desne strane, ovisno o tome kako su poredane. Pod broj 2, redoslijed u traci, evo ga. Znači, redoslijed ćemo držati uvijek kontinuirani, isti. Znači, kad radimo u početnoj, držimo se defaultnog redoslijeda, tipa imaju u glavi kao da učimo jezik. Znači, imamo kontinuirani slijed do kud smo došli sa poglavljem i lekcijama. I tu nastavljamo u stvari. Pod 3. Slika iznad neurona. Tako je, to je slika koja pripada cjelini, a ako nema, ne mora uopće biti nikakva slika. Neka bude samo tekst. Kako izgleda otvorena lekcija? Otvorena lekcija će izgledati kao i sada. Znači, pružit će se akson dole i s njegove desne strane će biti mali neuroni lekcija kao i do sada, samo što nisi lijepo napravio raspored sličica i tekstova, pa ću ti sada reći kako trebamo. U stvari, napravit ću ti tu sličicu kako će izgledati, pa ću ti je pokazati. Pod 5, što s početnom? Znači, na početnoj, kad još nema nijene cjeline, ostaje onaj usamljeni animirani neuron s porukom.

Na pitanja (koje se područje prikaže pri otvaranju; smije li biti otvorena samo jedna cjelina):

> **3.** Ok, evo ti odgovor na ova dva pitanja. Znači, koje područje se prikaže točno tako, ono koje sam zadnje učio. Neka se ono prikaže na početku. Drugo stvar, može li istodobno biti otvoreno samo jedna cjelina? Pa ne mora. Napravi da ima gore sažimanje i proširivanje, tako da ako je više cjelina otvoreno, a korisnik želi ih sve zatvoriti, samo klikne na onaj gumb sažimanje i sve se zatvori. A kad klikne na neuron koji prikazuje cjelinu, onda se jednostavno cjelina otvori.

## Kako ću znati da je gotovo
- Na vrhu početne vidim cjeline zadnjeg područja kao neurone jednu do druge (slika i naziv iznad, neuron ispod) i swipeom lijevo-desno se krećem kroz njih, bez prelaska u drugu sekciju.
- Klik na neuron otvara/zatvara lekcije te cjeline (akson prema dolje, mali neuroni lekcija desno); gumb gore sažima/proširuje sve.
- U donje 2/3 swipe gore-dolje pomiče sadržaj, a lijevo-desno prelazi na drugu sekciju.
- Raspored slika i teksta odgovara korisnikovoj sličici.

## Dodatne napomene
- **Čeka korisnikovu sličicu** rasporeda (slika/tekst cjeline, lekcije uz akson). Ne započinjati dok sličica nije priložena u `slike/` i status vraćen na `nova`.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

- claude, 2026-12-01: zapis prema razgovoru; status `pitanje` dok korisnik ne preda sličicu. Povezano s 025 (nova početna, neuroni, prazna početna), 023 (zadnje lekcije vode na kartu), 024 (redoslijed učenja), 029 (swipe na početnoj).

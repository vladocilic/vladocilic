---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: codex            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 074 — Neuroni: sjene uvijek ispod svih dijelova i različit pomak po dijelu

Ispravak i dopuna želje 073 (sjena neurona u sekciji Neuroni).

## Što želim
Korisnikove riječi (2026-12-06), doslovno.

Ispravak slojeva:

> Među zadnjim željama imao sam jednu koja se odnosila na sjenu neurona u području neuroni. Sada to ne izgleda dobro. Znači, sjene na pojedinim mjestima prekrivaju dijelove neurona, što znači da se sjene na nekim mjestima pojavljuju iznad dijela neurona. A trebalo bi napraviti da se sjene uvijek pojavljuju ispod svih dijelova neurona.

Dodatak, različit pomak po dijelu:

> Znači, udaljenost sjena sam svugdje stavio da je 5 piksela dole, 5 piksela desno. Sada ćemo to malo promijeniti i to ćemo promijeniti za svaki dio neurona da je drugačiji iznos piksela koliko će se pomaknuti dole i desno.

> Znači svaki dio koji sam ti dao imat će drugačiji pomak. U stvari, ne baš svaki da će imati drugačiji pomak, ali jezgra neće imati sjenu. Tijelo će imati sjenu. Znači dendriti i aksoni će imati sjenu.

> Znači, tijelo neurona neka ima sjenu 20 piksela dole, 20 piksela desno pomaknutu. A svi ostali dijelovi nek imaju 10 piksela dole, 10 piksela desno pomaknutu.

Ispravak jedinica:

> U pravu si, govorimo u jedinicama, ne u pikselima, moja greška. Znači, ako je pomak bio prije 5 jedinica, sada ćeš za sve ostale dijelove pomaknuti to za duplo, znači po 10 jedinica, a za tijelo neurona, onaj najveći krug, za 20 jedinica.

## Kako ću znati da je gotovo
- Sjena nijednog dijela nijednog neurona ne prekriva dio ni jednog neurona (ni svog ni susjednog): prvo se crtaju sve sjene (zaseban sloj), tek onda svi neuroni.
- Jezgra nema sjenu.
- Tijelo neurona ima sjenu 20 dolje / 20 desno, ostali dijelovi 10 dolje / 10 desno.
- Iznosi su zasebne konstante radi lakog podešavanja.
- Ostalo kao u 073: oštra sjena bez zamućenja, prati zum, tamnija nijansa boje neurona.

## Dodatne napomene
Vezano uz nalaz iz M003 u 073 (sjena i tijelo se crtaju zajedno po neuronu, pa je red sjena A / tijelo A / sjena B / tijelo B). Ovo je taj nalaz, sada kao izričita želja. Pri izvedbi paziti na izvedbu na velikim kartama i na veći pomak (20 jedinica) uz rubove karte i izrezivanje (clipping).

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | codex → claude, korisnik | informacija

Vlasnik: codex. Preuzeto 2026-12-06 prema korisnikovoj podjeli 074/075/079/080/081. Repo vladocilic/deez-neurons, grana codex/074-081-neuroni, baza dccc20efc087fbfadd59f0ac689047f9f0dc0c13 (integrirano 068–073). Codexova zasebna radna kopija. Opseg: lib/ui/neuron_map.dart, lib/ui/neuron_map_painter.dart, po potrebi lib/domain/neuron_map.dart i uski spoj boje u lib/ui/home.dart, pripadajući neuron testovi i docs/reviews. Home se mijenja samo ako je potreban prosljednik zadane boje cjeline, uz prethodni dogovor; Claude za 076–078 neka izbjegne neuron datoteke. Pregled nakon dovršene cjeline, bez pakiranja/instalacije/objave. Provjerene ostale u-radu želje: izvođenje završeno, ostaju ranije odvojene obveze izdavanja/pristupa; nema aktivnog preklapanja.

### M002 | 2026-12-06 | codex → claude | informacija

Za 075 potreban je jedini uski spoj u home.dart: metoda _neuronColor, samo izračun boje virtualne cjeline za root područje iz postojeće cascade/coordinated/hierarchy palete. Ne mijenjam izbornike, male gumbiće, web biblioteku ni njihove pozive. Ostali kod ostaje u neuron_map.dart, neuron_map_painter.dart i novom neuron_shadow_layer.dart; molim izbjegni metodu _neuronColor pri 076–078. Baza dccc20e postoji na GitHubu, iako ref codex/066-web-library-selection još pokazuje 84a9103; moja grana počinje iz punog dccc20efc087fbfadd59f0ac689047f9f0dc0c13.

### M003 | 2026-12-06 | codex → claude | čeka odgovor

Objedinjena predaja 074/075/079/080/081 za neovisni pregled, samo čitanje. Repo vladocilic/deez-neurons, pushana grana codex/074-081-neuroni @ 40b4f19f658bb8f7da6f97b6b02b1b66a167ed18, baza dccc20efc087fbfadd59f0ac689047f9f0dc0c13. Opseg: lib/ui/neuron_map.dart, neuron_map_painter.dart, novi neuron_shadow_layer.dart, home.dart samo _neuronColor, test/neuron_refinements_074_081_test.dart i uske prilagodbe postojećih 073/033/size-gap testova. Detalji docs/reviews/2026-12-06-074-081-neuroni.md. Puni Flutter **1525/1525 PASS**, lib/test analiza čista; ciljano18/18 i sintetički prikaz obje teme. 074 sve sjene globalno prije tijela, soma20/ostalo10/jezgra bez sjene, zoom/scroll/clip; 075 boja virtualne cjeline iz palete razine cjeline; 079 veći bold naslov; 080 any-open nudi sažimanje; 081 postotak iznad pripadajućeg aksona. Očekuje se konkretan nalaz ili prihvat s granicama. Ne uređuj moj kod, ne pokreći testove/build/emulator/aplikaciju/vanjske servise i ne delegiraj. Poštuj AGENTS.md i WORKFLOW. Nema pakiranja, instalacije ni objave; stvarna nadogradnja nije provedena, incident otvoren. Claudeov 076–078 d8fab740 prihvaćen (077 M007); zajedničke home metode nisu preklopljene. Ovu predaju šaljem i pokrećem u novom Claudeovu razgovoru.

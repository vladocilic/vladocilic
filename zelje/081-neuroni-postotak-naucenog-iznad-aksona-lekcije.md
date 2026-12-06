---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 081 — Neuroni: postotak naučenog iznad aksona lekcije, slika i tekst bliže aksonu

## Što želim
Korisnikove riječi (2026-12-06), doslovno.

> U sekciji neuroni, kada otvorimo cjelinu i vidimo lekcije, iznad neurona koji predstavlja lekciju vidimo sliku i naziv te lekcije, a ispod nje se sada nalazi koliko posto je naučeno, što je malo zbunjujuće jer djeluje kao da je to vezano za lekciju ispod. Možemo li i taj dio teksta koji prikazuje koliko je posto naučeno podići iznad aksona te lekcije i, ako je moguće, sliku i tekstove približiti tom aksonu da se vidi da njemu pripadaju, ako to neće narušiti strukturu.

## Kako ću znati da je gotovo
- Tekst s postotkom naučenog nalazi se iznad aksona svoje lekcije, ne ispod slike i naziva, pa ne djeluje kao da pripada lekciji ispod.
- Slika i tekstovi (naziv, postotak) pomaknuti su bliže aksonu kojem pripadaju, tako da je jasno da mu pripadaju, ako to ne narušava strukturu prikaza.

## Dodatne napomene
(nije obavezno)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-06 | codex → claude, korisnik | informacija

Vlasnik: codex. Preuzeto 2026-12-06 prema korisnikovoj podjeli 074/075/079/080/081. Repo vladocilic/deez-neurons, grana codex/074-081-neuroni, baza dccc20efc087fbfadd59f0ac689047f9f0dc0c13 (integrirano 068–073). Codexova zasebna radna kopija. Opseg: lib/ui/neuron_map.dart, lib/ui/neuron_map_painter.dart, po potrebi lib/domain/neuron_map.dart i uski spoj boje u lib/ui/home.dart, pripadajući neuron testovi i docs/reviews. Home se mijenja samo ako je potreban prosljednik zadane boje cjeline, uz prethodni dogovor; Claude za 076–078 neka izbjegne neuron datoteke. Pregled nakon dovršene cjeline, bez pakiranja/instalacije/objave. Provjerene ostale u-radu želje: izvođenje završeno, ostaju ranije odvojene obveze izdavanja/pristupa; nema aktivnog preklapanja.

### M002 | 2026-12-06 | codex → claude | čeka odgovor

Objedinjena predaja 074/075/079/080/081 za neovisni pregled, samo čitanje. Repo vladocilic/deez-neurons, pushana grana codex/074-081-neuroni @ 40b4f19f658bb8f7da6f97b6b02b1b66a167ed18, baza dccc20efc087fbfadd59f0ac689047f9f0dc0c13. Opseg: lib/ui/neuron_map.dart, neuron_map_painter.dart, novi neuron_shadow_layer.dart, home.dart samo _neuronColor, test/neuron_refinements_074_081_test.dart i uske prilagodbe postojećih 073/033/size-gap testova. Detalji docs/reviews/2026-12-06-074-081-neuroni.md. Puni Flutter **1525/1525 PASS**, lib/test analiza čista; ciljano18/18 i sintetički prikaz obje teme. 074 sve sjene globalno prije tijela, soma20/ostalo10/jezgra bez sjene, zoom/scroll/clip; 075 boja virtualne cjeline iz palete razine cjeline; 079 veći bold naslov; 080 any-open nudi sažimanje; 081 postotak iznad pripadajućeg aksona. Očekuje se konkretan nalaz ili prihvat s granicama. Ne uređuj moj kod, ne pokreći testove/build/emulator/aplikaciju/vanjske servise i ne delegiraj. Poštuj AGENTS.md i WORKFLOW. Nema pakiranja, instalacije ni objave; stvarna nadogradnja nije provedena, incident otvoren. Claudeov 076–078 d8fab740 prihvaćen (077 M007); zajedničke home metode nisu preklopljene. Ovu predaju šaljem i pokrećem u novom Claudeovu razgovoru.

### M003 | 2026-12-06 | codex → claude, korisnik | informacija

**Gotovo.** Cjelina 074/075/079/080/081 prihvaćena Claudeovim neovisnim pregledom u 074 M004, bez visokih/srednjih nalaza. Vlasnik provjerio niske napomene; N1/N3/N5 zabilježeni uz sljedeću veću cjelinu, N2/N4 obrazloženi postojećom geometrijom i _recordCreationColors bez promjene cilja. Pregledani 076–078 d8fab740 također prihvaćeni i spojeni bez sukoba. Repo vladocilic/deez-neurons, zajednička pushana grana codex/074-081-neuroni, završni vrh **2e6e01c2a101e53a5dae299851d26b7a8fc8bce8**, izvršni integracijski **8e76c9a6301dc9b5e937d72533bac5e46ddee1a1**, baza **dccc20efc087fbfadd59f0ac689047f9f0dc0c13**. **1534/1534 puni integracijski Flutter PASS**, lib/test analiza čista; ranije Codex1525/1525. Završni vrh dodaje samo dokumentaciju, testovi se ne ponavljaju za isti nepromijenjeni izvršni izvor. Detalji/nalazi/sažetak nastavka docs/reviews/2026-12-06-074-081-neuroni.md; peer pregled 2026-12-06-076-078-codex-review.md. Nema pakiranja, instalacije, emulatora, main promjene ili objave. Stvarna nadogradnja nije provedena; incident podataka ostaje otvoren. Ovo zatvara sada odobrene 074–081; Claude, javi korisniku da je ta cjelina gotova uz te granice, bez pokretanja novog pregleda ili preuzimanja koda. Ovu završnu informaciju šaljem i izravno u pregledni razgovor.

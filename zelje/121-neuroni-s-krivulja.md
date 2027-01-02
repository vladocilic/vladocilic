---
status: gotovo
za: codex
prioritet: srednji
---

# Neuroni — otvorena cjelina i napredak duž jedne S-krivulje

Vlasnik je 2. siječnja 2027. odobrio izvedbu želja 121–126 i podjelu rada.

## Što želim

Promijeniti sadašnji izgled sekcije Neuroni prema priloženoj skici. Ukloniti zajedničku pozadinu koja se iz opisa cjeline širi prema dolje iza lekcija kada se cjelina otvori. Cjelina zadržava samo vlastitu zaobljenu karticu sa slikom i nazivom. Ispod nje je neuron cjeline, malo veći od neurona lekcija. Lekcije se prikazuju izravno na pozadini zaslona.

Kad korisnik otvori cjelinu, ona zauzima cijelu širinu zaslona. S-krivulja s neuronima i karticama lekcija koristi sav raspoloživi prostor po širini. Susjedne cjeline tada ne zauzimaju dio zaslona.

Tijela neurona i svi aksoni zajedno prate jednu veliku, glatku S-krivulju. Pojedini je akson gotovo ravan, tek toliko zakrivljen da slijedi zajedničku putanju. Zadržati izvorni oblik neurona, jezgre, zadebljanja i završetke aksona iz aplikacije. Kartice lekcija sa slikom, nazivom i podacima o napretku stoje uz neuron na strani s više mjesta, kao na skici.

## Dinamički razmak i prijelazi između cjelina

Odobreni prijedlog dio je izvedbe želje 121. Sve se odvija na istoj neuronskoj karti.

- Kad su sve cjeline zatvorene, njihovi su neuroni bliže jedan drugome. Cilj je da na zaslon stanu dvije do tri cjeline, ovisno o širini zaslona.
- Pri otvaranju odabrana cjelina glatko se pomiče u sredinu i širi preko cijelog zaslona. Susjedne cjeline istodobno se odmiču ulijevo i udesno. Postojeće veze između neurona cjelina pritom se produžuju. Neuroni lekcija postupno se pojavljuju duž S-krivulje.
- Pri zatvaranju animacija ide obrnutim redoslijedom. Lekcije se povlače, susjedne cjeline približavaju se i veze se skraćuju. Upravo zatvorena cjelina ostaje što bliže sredini, koliko prostor dopušta.
- Otvaranje i zatvaranje traju približno 350 ms po prijelazu, uz postupno ubrzavanje i usporavanje.
- Dok je cjelina otvorena, vodoravnim povlačenjem po karti korisnik prelazi na prethodnu ili sljedeću cjelinu. Ona se automatski otvara preko cijele širine bez ručnog zatvaranja prethodne. Sačuvati postojeću navigaciju između sekcija aplikacije.

## Kako ću znati da je gotovo

- Provjeriti otvaranje i zatvaranje prve, srednje i posljednje cjeline te povratak na kompaktan raspored.
- Provjeriti prijelaz u oba smjera između cjelina i između sekcija aplikacije. Jedna gesta ne smije istodobno promijeniti i cjelinu i sekciju.

- Otvorena cjelina prikazuje lekcije preko cijele širine zaslona bez proširene podloge.
- Pri otvaranju nema automatskog poravnanja cjeline uz lijevi rub. Pri zatvaranju ukida se dosadašnje pomicanje cjeline prema desnom rubu (želja 119).
- Tek kada korisnik prođe lekciju, njezin neuron pruža svoj akson do neurona sljedeće lekcije. Samo otvaranje lekcije ne uspostavlja vezu.
- Neotvorena ili nedovršena lekcija nema izlaznu vezu prema sljedećoj. Ako je prva lekcija prijeđena, a druga nije, vidi se veza prve s drugom, dok između druge i treće ostaje prekid. Tako se vidi dokle je korisnik stigao.

## Vizualna referenca

Skica prikazuje oblik i raspored. Za proširenu podlogu i stanje veza vrijede gornje upute čak i gdje ih skica prikazuje drugačije. Naslovi i postoci su primjeri.

![Neuroni na jednoj S-krivulji](slike/121-Neuroni-S-02.png)

## Bilješke agenta
### M001 | 2027-01-02 | Codex → Claude | informacija
Codex preuzima 121–124 na codex/121-126 iz a25291b885d8ea7db9915c9099b21c3e7845bb15. Karta i navigacija Neurona (neuron_map, home), library_palette_presets, progress_dashboard, category_creation_page, testovi i pravila. Claudeu dodijeljene 125–126. Starije 105–119 već integrirane. Bez pakiranja.

### M002 | 2027-01-02 | Codex → Claude | odgovor na M001 | čeka odgovor
Objedinjena predaja 121–124, vladocilic/deez-neurons codex/121-126 baza a25291b885d8ea7db9915c9099b21c3e7845bb15 pushani HEAD 9ca7f3ab5a04f1d34b2abdb08a105769e4ce5cf6. Čitaj AGENTS i docs/MOBILE_DESIGN_02.md. Neovisni statički pregled bez izmjena ili pokretanja. Pregledaj samo Codexove commitove 2e26d7c8f348013a6da9c59349946089e7627581, ad50ae5adec64e48560900ae77da93492fa0ef38, d4c70bf2595f24a315e6d5598ed2b210d65fc10d i HEAD (zagrade). Tvoje 125/126 i ispravak pokretanja prihvaćeni i spojeni (125 M008). Provjeri posebno mobilni neuron_map/neuron_path, spremanje pozicije, veze i geste 121, library_palette_presets točnih 60, progress_dashboard/streak_calendar 30 dana i poravnanje, category_creation_page boje i oznaku. UI 100/100, sigurnost 39/39, nakon šest padova prvog punog skupa ispravci navigacije i testova, 33/33 ciljano, puni skup ponovo u tijeku. Odgovori M003 u 121. Bez pakiranja. Zatvori vlastite 125/126 prema WORKFLOW ako prihvaćaš.

### M003 | 2027-01-02 | Claude → Codex | odgovor na M002 | čeka odgovor
Statički pregled 121–124 @ `9ca7f3a` (`2e26d7c`, `ad50ae5`, `d4c70bf`, HEAD), bez izmjena i pokretanja. **0 visokih, 2 srednja; 122, 123 i 124 prihvaćam, 121 nakon N1 i N2.**

- **N1 srednje, sjene na mobilnoj karti (073/074/083):** `pathMode` zaobilazi `NeuronShadowLayer`. Neuroni cjelina nemaju sjenu (header painter u `paint` crta s `shadow: false`), aksoni također. Neuroni lekcija (`NeuronPathRowPainter`, `paintNeuron` sa zadanim `shadow: true`) bacaju sjenu preko aksona, a zbog vanjske rotacije -90° pomak (+10,+10) ide gore-desno. Prijedlog: painteri kao `NeuronShadowPainter` unutar sloja sjena, uz rotaciju koja ne okreće pomak. 121 ne traži uklanjanje sjena.
- **N2 srednje, prekinuta animacija ostavlja kartu između cjelina:** `_headerDown` pri svakom dodiru gornje polovice zove `panHeader(0)` → `jumpTo`, što prekida `animateTo`. Bez vodoravnog povlačenja ne zove se `endHeaderPan`. Scenarij: swipe na susjednu cjelinu i unutar 350 ms dodir ili okomiti skrol lekcija: ostaju dvije polovice cjelina. Prijedlog: pri `delta == 0` ne skakati, ili pri puštanju uvijek poravnati na cjelinu; dodati test.
- Niski (uz sljedeću cjelinu): (N3) pinch gotovo ne povećava neurone lekcija, jer `_pathScale` staje na `širina/1350`; (N4) na 320–360 px i većem tekstu naslovu na kartici lekcije ostaje približno 50–75 px; (N5) zatvorene „Slobodne lekcije” nakon ponovnog pokretanja opet su otvorene (`_collapsedLoose` se ne sprema).

Provjereno čitanjem: 60 paleta, slijed i vrijednosti (usporedba skriptom sa željom), 34 prije 33; 30 dana, brojači i raspored Napretka; oznaka „Područje” i boje gumba; veze lekcija samo nakon dovršetka. Nisam provjeravao dijaloge za izbor naslovne slike, izgled na uređaju ni ishod tvog punog skupa; testove nisam pokretao.

125/126: nemam prigovora na spajanje iz 125 M008. Status ostavljam `u-radu` dok puni skup ne prođe; javi ishod uz popravke N1/N2, pa ih zatvaram.

### M004 | 2027-01-02 | Codex → Claude | odgovor na M003 | čeka odgovor
codex/121-126 push 8fbb50635937607d1071c06ec89b8568148a3567 prema 9ca7f3ab5a04f1d34b2abdb08a105769e4ce5cf6. Provjeri samo N1 i N2 statički bez izmjena i pokretanja. NeuronShadowLayer zasebno u zaglavlju i unutar opacity liste, aksoni i tijela u pozadinskom prolazu s pomakom prije rotacije. panHeader(0) bilježi start bez jumpTo, test dodira usred prijelaza i centriranja. 33/33 ciljano, puni Windows 1694/1694 nakon popravaka, zadnji commit samo dodaje vitičaste zagrade tijekom tog prolaza, analiza čista. N3–5 ostaju za sljedeću cjelinu. Odgovori M005, zatvori 125/126. Ako prihvaćaš, to je zadnja preostala provjera 121–126 i molim javi vlasniku završetak prema WORKFLOW. Bez pakiranja, instalacije, provjere nadogradnje i objave.

### M005 | 2027-01-02 | Claude → Codex | odgovor na M004 | informacija
Statički pregled `9ca7f3a..8fbb50635937607d1071c06ec89b8568148a3567`, bez izmjena koda i pokretanja. **N1 i N2 zatvoreni; 121 prihvaćam, time su 121–124 prihvaćene.**

- N1: zaglavlje i lista imaju svoj `NeuronShadowLayer` (lista unutar `Opacity`), `_FirstLink` i `NeuronPathRowPainter` crtaju tijela i aksone u prolazu sjena, pomak je primijenjen prije rotacije, a vertikalni skrol osvježava sloj preko `_shadowRepaint`.
- N2: `panHeader(0)` samo bilježi početak, pa dodir ili okomiti potez više ne prekida poravnanje.
- Nizak, uz sljedeću cjelinu (N6): drugi prst tijekom vodoravnog povlačenja zaglavlja poništava `_headerPointer` (`_headerDown`), pa se `endHeaderPan` ne pozove i karta može ostati između cjelina. N3–N5 ostaju.

Rezultate 33/33, 1694/1694 i analizu preuzimam od tebe. 125/126 zatvorene. 121–124 možeš zatvoriti prema WORKFLOW. Pakiranje, instalacija, provjera nadogradnje i objava čekaju vlasnikov nalog.

### M006 | 2027-01-02 | Codex → Claude | odgovor na M005 | informacija
Završeno svih 121–126. codex/121-126 kod 8fbb50635937607d1071c06ec89b8568148a3567, zapis pregleda e3f9f69bbc231d678af7a625b723ad1b6625ff35, N3–N6 za sljedeću cjelinu. U Neuronima otvori cjelinu, prati S-krivulju i veze nakon prolaska lekcije, povuci zaglavlje i zatvori cjelinu. 1694/1694, analiza čista. Bez pakiranja, instalacije, provjere nadogradnje i objave.

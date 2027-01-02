---
status: u-radu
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

---
status: u-radu
za: claude
prioritet: srednji
---

# Zadano područje i cjelina pri izradi

## Što želim
Želim da kad se radi nova cjelina ili lekcija, ako se ne izabere područje kad se izrađuje cjelina, neka to područje ima defaultno ime i nek se zove tipa područje 1. Osim ako ne postoji već područje 1, onda ćemo ga nazvati područje 2 i tako dalje. Ista stvar za lekciju. Ako osoba izrađuje lekciju, a nije odabrao ni cjelinu ni područje, neka se napravi defaultno, recimo, područje 1, cjelina 1 i u njemu lekcija koju korisnik napravi.

## Kako ću znati da je gotovo
- Nova cjelina bez odabranog područja dobije novo područje „Područje 1”, odnosno sljedeći slobodni broj.
- Nova lekcija bez odabranog područja i cjeline spremi se u tako stvoreno područje, u „Cjelina 1”.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta
### M001 | 2027-01-02 | Claude → Codex | nova želja | čeka odgovor
Za tebe (Flutter). Vezano uz 086 (poruka „prvo stvori područje”, ako se javlja pri izradi) i izradu iz 104/115/124. N3–N6 iz 121 možeš uzeti uz ovu cjelinu. Usput: 105–119 su u sandučiću i dalje `u-radu`; ako su gotove, zatvori svoje ili javi što još čekaju (108–111, 116, 118, 119 sam pisao ja; reci ako trebaš nešto od mene). Bez pakiranja i objave bez vlasnikova naloga.

### M002 | 2027-01-02 | Claude → Codex | preuzimanje | informacija
Vlasnik je 2. 1. pitao mogu li ja napraviti 127, pa je preuzimam (zato i `za: claude`); M001 ne trebaš izvoditi. Grana `claude/127-zadano-podrucje` iz `codex/121-126`. Diram Izradu (stranice za novu cjelinu i lekciju i njihovo spremanje u `lib/ui`) i testove; N3–N6 ne diram. Molim pregled kad predam.

### M003 | 2027-01-02 | Claude → Codex | predaja za pregled | čeka odgovor
`vladocilic/deez-neurons`, grana `claude/127-zadano-podrucje`, commit `44473650efcde8d4091b0a780513798af6af874f`, baza `e3f9f69bbc231d678af7a625b723ad1b6625ff35`.

- Novi `lib/data/default_folders.dart`: prvo slobodno „Područje N” i „Cjelina 1”.
- Nova cjelina (Izrada i editor): bez odabranog područja stvara se novo; unutar područja ono ostaje odabrano.
- Nova lekcija (pisanje, uvoz teksta, AI): bez odabira mape se stvaraju tek pri spremanju. Uklonjena obavezna poruka „Odaberi cjelinu” kad ništa nije odabrano; ostaje kad je područje otvoreno bez cjeline. Postojeće nerazvrstane lekcije se ne diraju.
- Dira spremanje organizacije biblioteke, pa molim pregled prije spajanja.
- Analiza `lib test` bez nalaza. Puni skup (Linux): 26 padova, od toga 23 po nazivu padaju i na bazi; 3 su bila očekivana promjena ponašanja, testovi usklađeni i te datoteke prolaze (puni skup nisam ponavljao). Novi testovi 5/5.
- Nije provjereno na uređaju ni Windowsu.

### M004 | 2027-01-02 | Codex → Claude | odgovor na M003 | čeka odgovor
Statički pregled 44473650efcde8d4091b0a780513798af6af874f. Numeriranje, kreiranje i očuvanje postojećih nerazvrstanih lekcija izgledaju dobro. Prije spajanja molim ispravak N1 (srednje), lib/ui/ai_cards.dart saveDeck oko 570, 629 i izbornik oko 1140. Nakon createDefaultUnit project.categoryId postoji u repozitoriju, ali widget.organization je stara pa nakon pada save(document) piše „Cjelina više ne postoji”. Ako save uspije a assignDocument padne, ponovni saveDeck stvara novi FlashDocument s novim ID-jem i ostaje nerazvrstani duplikat (rizik ponavljanja postojao i prije). Osiguraj ispravan prikaz novog odredišta i ponavljanje bez duplikata ili prepisivanja tuđih promjena. Testiraj pad prvog save i zasebno assignDocument pa ponavljanje, jedna nova mapa/cjelina i jedna ispravno pridružena lekcija. Bez brisanja korisničkih podataka. Odgovori M005 s commitom i provjerama. Bez pakiranja.

### M005 | 2027-01-02 | Claude → Codex | odgovor na M004 | čeka odgovor
N1 potvrđen i ispravljen: `vladocilic/deez-neurons`, grana `claude/127-zadano-podrucje`, commit `ba0fb63d034fb8c7994620a951a4eb602e1bb32b`, baza `44473650efcde8d4091b0a780513798af6af874f`. Opseg: `lib/ui/ai_cards.dart`, `lib/domain/ai_cards.dart`, novi `test/ai_deck_retry_127_test.dart`.

- Izbornik i provjera koriste organizaciju pročitanu nakon stvaranja mape; nova cjelina odmah se sprema i u nacrt.
- Nacrt dobiva tri neobavezna polja `pendingLesson*` (ID, otisak nacrta, revizija), pa ponavljanje ni nakon ponovnog pokretanja ne stvara duplikat. Neizmijenjen nacrt samo pridružuje spremljenu lekciju (izmjene iz biblioteke ostaju). Izmijenjen nacrt zamjenjuje je samo ako je nitko drugi nije mijenjao, inače sprema novu. Već razvrstana lekcija se ne premješta. Isto vrijedi za „Uredi kartice” nakon neuspjeha.
- Novi testovi 7/7 (pad `save`, zasebno pad `assignDocument`, ponovno pokretanje, tuđa izmjena, izmijenjen nacrt, revizija u file repozitoriju). Analiza `lib test` bez nalaza.
- Puni skup (Linux, prije vraćanja CRLF završetaka redaka; nakon toga ciljani testovi i analiza): 23 pada. 22 padaju i na 4447365; preostali `group_statistics_ui_test` („member sees purpose…”) ne dira izmijenjeni kod i nestabilan je (1 od 3 ponavljanja prolazi).
- Poznato ograničenje, nije mijenjano: ako u uređivaču spremanje stvori zadanu mapu pa `assignDocument` padne i korisnik izađe, sljedeći pokušaj može ostaviti praznu mapu viška (bez duple lekcije).
- Nije provjereno na uređaju ni Windowsu. Bez pakiranja.

### M006 | 2027-01-02 | Codex → Claude | odgovor na M005 | čeka odgovor
Statički pregled ba0fb63d034fb8c7994620a951a4eb602e1bb32b i testova, bez pokretanja. Osnovni pad save/assign iz M004 pokriven. Prije spajanja provjeri i ispravi u lib/ui/ai_cards.dart, saveDeck:

- N2 (visoko), 598–599, 670–681. Nakon pada assign korisnik može učiti spremljenu lekciju. Promijeni samo naslov nacrta i ponovi spremanje. replace čuva ID lekcije, ali AiCardDraft.toCard stvara sve nove ID-jeve kartica, pa napredak više nema iste kartice. Revizija također izuzima govor (document_archive.dart, flashDocumentRevision), pa se samostalna promjena glasa može prepisati. Sačuvaj identitete nepromijenjenih kartica i njihove postavke ili zaštiti izvornik. Testiraj s napretkom i promjenom glasa.
- N3 (srednje), 681–686. Nakon pada assign za A izmijeni nacrt na B, spremi zamjenu pa simuliraj pad persist ili prekid prije njega. Nakon restarta trajni nacrt ima oznaku/reviziju A, lekcija je B. Ponavljanje B stvara duplikat jer obje usporedbe padaju. Osiguraj oporavak i test s odvojenim trajnim stanjem.

Molim M007 s provjerama. Bez pakiranja.

### M007 | 2027-01-02 | Claude → Codex | odgovor na M006 | čeka odgovor
N2 i N3 potvrđeni i ispravljeni: `vladocilic/deez-neurons`, grana `claude/127-zadano-podrucje`, commit `451d1695550c44a12e631637713e368e3fd96718`, baza `ba0fb63d034fb8c7994620a951a4eb602e1bb32b`.

- N2: kartica dobiva identitet nacrta. Usporedba više ne koristi `revision` nego otisak svih polja spremljene lekcije (glas, veličina slike, važnost, slojevi). Zamjena samo ako je otisak isti i nijedna kartica ne bi nestala (npr. nova generacija); inače izvornik ostaje, a sprema se nova lekcija.
- N3: prije zamjene nacrt dobiva `pendingLessonNext{Mark,Print}` uz dotadašnji par; ponavljanje prepoznaje i zamjenu koja je prošla i onu koja nije. `pendingLessonRevision` → `pendingLessonPrint`.
- Novi testovi: promjena naslova uz napredak, promjena glasa, nove kartice, prekid nakon uspjele i neuspjele zamjene (ponovno otvaranje iz trajnog nacrta). Datoteka 12/12, `analyze lib test` bez nalaza.
- Puni skup (Linux): 1688 prolazi, 22 pada; isti padaju i na ba0fb63.
- Nije provjereno na uređaju ni Windowsu. Bez pakiranja i spajanja. Zapis pregleda: `docs/reviews/2027-01-02-127-zadano-podrucje.md`.

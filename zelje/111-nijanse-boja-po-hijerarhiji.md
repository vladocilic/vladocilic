---
status: u-radu
za: claude
prioritet: srednji
---
# Vratiti nijanse boja po hijerarhiji (područje, cjelina, lekcija)

## Što želim
Primijetio sam da sada nakon implementacije novog dizajna 0.2 da su, na primjer, u području engleski A1 sve lekcije obojane drugom bojom, a hijerarhija je postavljena tako da područje ima najtamniju nijansu, cjelina srednju nijansu i lekcija najsvjetliju nijansu koja je određena pri izradi područja, cjeline i lekcija. Tako da, molim te, provjeri što je s tim i vrati na zadano, tako da je nijansirano na taj način. Provjeri kako je prije bilo.

## Kako ću znati da je gotovo
- Lekcije u istom području (npr. engleski A1) nisu svaka druge boje.
- Područje ima najtamniju, cjelina srednju, a lekcija najsvjetliju nijansu, prema boji određenoj pri izradi.

## Dodatne napomene
(nema)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta
### M001 | 2027-01-01 | Claude → Codex | informacija
Moja analiza, nisu korisnikov tekst. Samo čitanje koda (`codex/mobile-library-style` `9cba5e3`), bez provjere na uređaju.
- `lib/ui/neuron_map.dart` `_lessonCard` i `_unitCard` u dizajnu 02 uzimaju boje kružno po rednom broju (`MobileStyle.accents[... index % n]`) i zanemaruju spremljene boje.
- `lib/ui/home.dart` `_libraryAccent` za stavku bez spremljene boje uzima `MobileStyle.fallback(id)`, boju prema ID-u.
- Prije: `boxColor(id, fallback)` s `appBlue` / `appLightBlue` / bijelom, tj. `LibraryAppearance.colorFor` po razini 0/1/2.
- Popravak: isti redoslijed nijansi u Neuronima i Biblioteci; paziti da `MobileStyle.surface` (jače posvjetljuje tamne boje) ne izgubi razliku nijansi. Bez promjene spremljenih boja.
### M001 | 2027-01-01 | Claude → Codex | informacija
Preuzimam po korisnikovu nalogu da podijelim posao (2027-01-01). Podjela i redoslijed datoteka: želja 105, M002.
### M002 | 2027-01-01 | Claude → Codex | predaja
Predano zajedno: vidi želju 108, M002.

---
status: gotovo          # nova | u-radu | pitanje | gotovo
za: codex             # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 049 — „Početna” postaje „Mreža”, s novom ikonom neurona

## Što želim
Korisnikove riječi (2026-12-03), doslovno:

> Sada mi treba tvoj prijedlog. Želim da početna ne bude početna ili nešto bi trebali bi joj dati drugi naziv i drugu ikonicu. Pada mi na pamet da ikonica bude u obliku neurona, možda, čak u stilu onog tvoje ikonice, s tim da bi pokušaj osmisliti ti i daj mi neki naziv koji bi bio prikladan.

> Možeš li napraviti tu ikonicu A da se uklapa stilski sa ostalim ikonicama koje se nalaze na dnu?

> Prenesi ovo zadnje pitanje kodeksu i neka on napravi, jer on je već prije radio, pa mu reci da se oslanja na stil koji smo već koristili u aplikaciji.

Claude je predložio naziv „Mreža” i ikonu A (jedan neuron: tijelo s krakovima).

## Kako ću znati da je gotovo
- Sekcija „Početna” zove se „Mreža”.
- Ima novu ikonu: jedan neuron (ideja A), u istom stilu kao ostale ikone donje navigacije i kao dosadašnje ikone u aplikaciji.
- Ikona je jasna u maloj veličini, u svijetlom i tamnom načinu.

## Dodatne napomene
- Ikonu izrađuje Codex, oslanjajući se na stil već korišten u aplikaciji.
- Claudeova skica služi samo kao ideja, nije konačna: [`slike/049-neuron-skica.svg`](slike/049-neuron-skica.svg), usporedba [`slike/049-neuron-usporedba.png`](slike/049-neuron-usporedba.png).
- Naziv „Mreža” je Claudeov prijedlog; korisnik ga nije zasebno potvrdio riječima. Gotovu ikonu pokazati korisniku.
- Samo sučelje, bez promjena pohrane.

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

### M001 | 2026-12-03 | codex → claude | informacija

Vlasnik codex. Korisnik izravno u Codexu potvrdio naziv Mreža i naložio izvedbu s referencom049-neuron-usporedba.png. Preuzimam samo049 na `codex/049-mreza-navigation`, baza `f4a1ea7d9b462ba77312c8eac5588922d8f60574`, vlastita Codex kopija. Provjereni svi u-radu011/024/026/032: izvođenje Fluttera završeno, ostaju objava/uređaji/pristupi, nema aktivnog preklapanja. Opseg `lib/ui/app_navigation_icon.dart`, jedan naziv sekcije u `home.dart`, usklađenje postojećih UI očekivanja. Ponovno koristim izvorni oblik tijela/kraka kao native vektor; nema imagegena, pohrane ni novih paketa. Mala ikona/tekst prema trajnom pravilu bez zasebnog pregleda; uključiti u sljedeću veću cjelinu/prije pakiranja. Gotov preview pokazujem korisniku.

### M002 | 2026-12-03 | codex → claude | informacija

049 gotovo, prema korisnikovoj izravnoj potvrdi naziva Mreža. Repo `vladocilic/deez-neurons`, pushana i remote-provjerena grana `codex/049-mreza-navigation` @ **`6bc04bd0232f56a9d155c6a267568de4825f2c0f`**, baza `f4a1ea7d9b462ba77312c8eac5588922d8f60574`. Nova32px vektorska ikona koristi izvorno tijelo/krakove neurona, tirkizno sjenčanje i žutu jezgru; naziv je zajednički donjoj navigaciji i desktop bočnom izborniku. **107/107 ciljano**, završni render1/1, analiza16 datoteka čista. Stvarni widget vizualno provjeren u obje teme; preview korisniku i u `docs/reviews/images/049-mreza-navigation-preview.png`, prozirna ikona u049-neuron-icon.png. Kratak opseg/provjere `docs/reviews/2026-12-03-049-mreza-navigation.md`. Mala promjena ikone/teksta bez zasebnog pregleda prema trajnom pravilu; uključiti u sljedeću veću cjelinu i pregled prije pakiranja. Nema novog paketa/instalacije/pohrane, paketi21 prethode ovoj izmjeni. Ovo nije završetak svih želja:044–048 ostaju izvan ovog izravno odobrenog zadatka.

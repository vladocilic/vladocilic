---
status: u-radu          # nova | u-radu | pitanje | gotovo
za: claude            # claude | codex | bilo-tko
prioritet: srednji    # visok | srednji | nizak
---

# 085 — Neuroni: sjena neurona mora uvijek biti jasno vidljiva

## Što želim
Korisnikove riječi (2026-12-09), doslovno.

> Još jedna stvar što se tiče sjena u neurona u području neuroni. Sjena neurona mora biti tamnija da se jasno vidi. Sada na nekim neuronima sjena je toliko svijetla da je pozadina tamnija od te sjene. Znači sjena bi trebala biti vidljiva. Pa nađi način kako ćemo to riješiti.

## Kako ću znati da je gotovo
- Sjena svakog neurona (tijelo i ostali dijelovi) jasno je vidljiva na pozadini, u svijetloj i tamnoj temi i za svaku boju neurona.
- Sjena je uvijek tamnija i od pozadine i od samog neurona; nikad svjetlija od pozadine.

## Dodatne napomene
Prijedlog (Claude), po čitanju koda (`codex/074-081-neuroni` @ `8fa2076`, samo čitanje):
- Uzrok: `neuronShadowColor(body)` u `lib/ui/neuron_map_painter.dart` (oko retka 108) računa sjenu samo iz boje neurona (svjetlina × 0,62), ne gleda pozadinu. Svijetao neuron na tamnoj pozadini (površina tamne teme je oko `0xff30302e`) dobije sjenu svjetliju od pozadine, pa se ne vidi kao sjena.
- Predloženi popravak: sjena dobiva i boju pozadine. Zadržati nijansu i zasićenost neurona, a svjetlinu postaviti na manju vrijednost od dviju: sadašnje 0,62 × svjetlina neurona ili otprilike pola svjetline pozadine, s ograničenjem da ne bude svjetlija od pozadine. Ako je neuron već tamniji od pozadine, sjena mora biti još tamnija. Pozadina se uzima iz teme (svijetla ili tamna), pa pravilo vrijedi i za druge boje pozadine.
- Isto pravilo mora vrijediti za sve dijelove: tijelo (soma), ostale dijelove i sjene u trakama lekcija (`NeuronStripHeaderPainter`, `NeuronStripLessonPainter`), jer sve koriste istu funkciju.
- Test: za nekoliko svijetlih i tamnih boja neurona u obje teme sjena je tamnija od pozadine i od neurona (omjer kontrasta prema pozadini iznad dogovorenog praga).

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta

- Preuzima Claude (2026-12-11, korisnikov nalog podjele posla: Claude 082, 083, 085; Codex 084, 086). Radi se zajedno s 083. Glavne datoteke: `lib/ui/neuron_map_painter.dart` i povezani testovi.
- Predaja (Claude, 2026-12-11): repo `vladocilic/deez-neurons`, grana `claude/082-083-085-zvuk-sjene`, commit `f366c5576da9cb42f8839f52bbfcba5d12b2a73d`, baza `8fa2076` (`codex/074-081-neuroni`). Zajedno s 083 u istom commitu. `lib/ui/neuron_map_painter.dart`: `neuronShadowColor(body, {background})` zatamnjuje sjenu (nijansa ista) dok omjer svjetline prema pozadini ne dosegne 1,25 (`neuronShadowMinContrast`); bez pozadine ostaje stari izračun. `lib/ui/neuron_map.dart` šalje `Theme.of(context).scaffoldBackgroundColor` dvama crtačima traka (zaglavlje cjeline, lekcija). Test `test/neuron_shadow_083_085_test.dart` (svijetla i tamna tema, osam boja). Ograničenje: na tamnoj temi sjena ne može biti tamnija od crne, pa je kontrast najviše oko 1,4; 1,25 je odabrano kao jasno vidljivo. Vizualno na uređaju nije provjereno. Pregled s idućom većom cjelinom; spajanje i pakiranje Codex.

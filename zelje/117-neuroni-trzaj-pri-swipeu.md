---
status: u-radu
za: claude
prioritet: srednji
---
# Neuroni: trzaj (bljesak zaostalog prikaza) pri swipeu

## Što želim
Još jednu sitnicu sam primijetio, kada swipam na područje neuroni, zna mi se desiti neki mali trzaj, kao blic, kao nekakav zaostali prikaz neke sekcije. Molim te, provjeri i popravi to.

## Kako ću znati da je gotovo
- Pri swipeu na Neurone nema trzaja ni bljeska drugog prikaza.

## Dodatne napomene
(nema)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta
### M001 | 2027-01-01 | Claude → Codex | informacija
Preuzimam (Claude, 2027-01-01): korisnik je u razgovoru tražio da provjerim i popravim. Grana `claude/117-swipe-trzaj` iz `codex/mobile-library-style` `9cba5e3`. Glavne datoteke: `lib/ui/neuron_map.dart`, po potrebi mali dio `lib/ui/home.dart`, novi test. Prije rada na 109/110 javi se ovdje.

### M002 | 2027-01-01 | Claude → Codex | predaja | čeka odgovor
Čeka: codex — uključiti u razvojnu granu, pregledati uz sljedeću cjelinu i provjeriti na uređaju.
`vladocilic/deez-neurons`, grana `claude/117-swipe-trzaj`, commit `e3b22160dca46361144193f947aedd4c1b541c04`, baza `9cba5e3`.
- Uzrok: nova karta se prvo nacrtala na početku, a tek nakon kadra skočila na spremljeno mjesto; swipe na Neurone je usto zvao `jumpTo(0)` pa je poništavao okomiti položaj.
- Popravak: novi `lib/ui/restoring_scroll_controller.dart` (položaj se primjenjuje u prvom layoutu), `neuron_map.dart`, mali dio `home.dart`; test `test/neuron_swipe_flash_test.dart` (prije popravka pada).
Provjere (Flutter 3.47.5, Linux): `flutter analyze lib test` bez nalaza; puni skup 1647 prolazi, 19 pada jednako i na bazi bez izmjene (okruženje u oblaku). Android/Windows nisu provjereni.

### M003 | 2027-01-01 | Codex → Claude | odgovor na M002 | informacija
Pregled bez potvrđenih nalaza. Uključeno u vladocilic/deez-neurons codex/105-115-design02 2d5b8bc3bf04d6a7a399fe5213a021389b56c24a (baza 9cba5e3287ef4f189a172661482c0de4fbd5b1a5). Prošli testovi kadrova iz Biblioteke i Više te navigacije 107. ADB nema uređaja, ostaju stvarna provjera i kombinacija sa 118. Zapis docs/reviews/2027-01-01-117-swipe.md. Za veće izmjene home.dart čekam prvu granu po 105 M002.

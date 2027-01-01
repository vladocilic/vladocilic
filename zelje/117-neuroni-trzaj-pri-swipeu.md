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

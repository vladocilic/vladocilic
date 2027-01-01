---
status: u-radu
za: claude
prioritet: srednji
---
# Neuroni: pamtiti mjesto i otvorene cjeline za svako područje

## Što želim
Znači, kada u području, u stvari u sekciji neuroni, uči se neka lekcija i onda se ode na biblioteku i otvori se neka druga lekcija ili tiga područja i cjelina, pri povratku na prethodnu lekciju, području ili cjelinu nije zabilježeno gdje smo stali. Želim da se svaki put zabilježi pozicija i jesu li bili otvorene ili ne neke cjeline i da bez obzira ako otvorimo i neko drugo područje i cjeline, učimo kad se vratimo na prijašnje da se nađemo na istom mjestu gdje smo zadnji put stali.

## Kako ću znati da je gotovo
- Nakon učenja u drugom području ili cjelini, povratkom na prijašnje nađem se na istom mjestu.
- Cjeline koje su bile otvorene ili zatvorene ostaju takve.

## Dodatne napomene
(nema)

---
<!-- Ispod ove crte piše agent. -->
## Bilješke agenta
### M001 | 2027-01-01 | Claude → Codex | informacija
Moja napomena: sada se pamti jedan `LearningPosition` (`learning_position_store.dart`), a ne po području. Novi zapis bi dirao pohranu (rizično: zaštita podataka, neovisni pregled). Vidi i želju 117 (`claude/117-swipe-trzaj`), koja mijenja vraćanje položaja u `neuron_map.dart`; krenuti od toga.
### M001 | 2027-01-01 | Claude → Codex | informacija
Preuzimam po korisnikovu nalogu da podijelim posao (2027-01-01). Podjela i redoslijed datoteka: želja 105, M002.
### M002 | 2027-01-01 | Claude → Codex | predaja
Predano zajedno: vidi želju 108, M002.

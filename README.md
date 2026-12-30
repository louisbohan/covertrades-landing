# Covertrades — Landing (multi-page)

Progressive-disclosure landing for the Covertrades AI phone receptionist.

## Pages
- `index.html` — Step 1: pick your trade (full-screen).
- `demo.html` — Step 2: auto-plays the live demo for that trade, cuts off at the "wow moment", then gates on a phone number.
- `offer.html` — Step 3: the full pitch + pilot signup form.

## Backend
Calls the live Worker (`trades-ai-receptionist`):
- `POST /api/create-call` — starts the Retell web-call demo.
- `POST /api/pilot` — captures a lead / pilot signup.

Pixels: Meta `1936195821068099` + Vibe `AZgBF2` (events: `page_view`, `trade_selected`, `demo_started`, `lead`).

## Hosted
GitHub Pages. Live at `https://louisbohan.github.io/covertrades-landing/`.

# AveFold Profile Card

[**View the live card on Vercel ↗**](https://avefold-jade.vercel.app/)

I built a digital ID card for the AveFold Software Engineer practical assignment. It introduces me, Vaishnavi Awadhiya, and highlights three areas I work in — Python/FastAPI, React/TypeScript, and AI/LLM integration.

## Design and interaction

- **Responsive layout** — On desktop, the VA monogram and engraved wave pattern sit beside my profile. At 760px and below, the artwork moves above the details so the card reads vertically.
- **Light and dark modes** — The sun-and-moon switch starts with the device theme. An explicit choice takes priority on future visits when browser storage is available.
- **Copy email** — Visitors can copy my address without opening a mail app. If the browser blocks copying, the card selects the address and prompts the visitor to copy it manually.

## Implementation

The entire page lives in [index.html](./index.html). CSS Grid handles the layout, inline SVG draws the artwork, and vanilla JavaScript manages theme preferences and clipboard feedback. The controls have accessible names, copy feedback uses a live status region, and animations respect reduced-motion preferences.

I used OpenAI Codex to build and refine the page. Vercel serves the static file directly, with no package installation or build step.

## Run locally

From the project folder, start a local server with Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local card](http://127.0.0.1:8000/). Press `Ctrl+C` in the terminal to stop the server.

## Manual checks

| Try this | Expected result |
| --- | --- |
| Resize from 761px to 760px, then down to 320px | The card stacks vertically and stays within the screen width. |
| Switch themes and reload | The chosen theme stays active when storage is enabled. |
| Copy the email and paste into a text editor | The confirmation appears and the pasted address matches the card. |
| Tab through the controls and press Space on each button | Focus is visible and each button works without a mouse. |

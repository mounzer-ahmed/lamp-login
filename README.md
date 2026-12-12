# Lamp Login

A login screen you switch on. Pull the cord hanging under the lamp, the lamp lights up, the room brightens and the sign-in card fades in.

**Live page:** https://mounzer-ahmed.github.io/lamp-login/

![The page with the lamp switched on](https://github.com/user-attachments/assets/a263d40a-99dc-4e99-8c50-faa44e74f540)

## What is in it

- One file, `index.html`. HTML, CSS and JavaScript together. No libraries, no build step, no network requests.
- The cord is the control: a 2 px cord with a 12 by 18 px bulb, 110 px long, that stretches to 135 px while pulled.
- One class on `body` drives the whole change. The shade goes from `#1c2a44` to `#f6c85f` with a 40 px glow, a clipped light beam fades in, the page background lifts from `#050a14` to `#1a2238`, and the card goes from 25% opacity and `pointer-events: none` to fully visible and focusable.
- The form is a demo. Submitting it prints "Logged in (demo)". There is no backend and nothing is stored.
- On a phone the lamp and the card stack, the card goes full width and the beam narrows, below 600 px.

## Run it

Open `index.html` in any browser. For GitHub Pages: Settings, Pages, Deploy from a branch, main, root.

## Files

- `index.html` the whole page.
- `preview.png` the screenshot above.

## Credit

Built by Mounzer Ahmed, renewable energy engineering student at Tanta University.

# Cineverse

A prototype cinema site for Islamabad: browse films, then pick seats in a 3D model of the hall before booking.

> Prototype only. Hall layout, seat availability and prices are made up, and the booking button does not book anything.

## What's in it

- **Film grid**: the top picks first (Avengers, Dune, You Can See Everything, Hexed, Minions & Monsters), then Pakistani 2026 releases, then the rest, with search and language / genre filters (including Urdu, Punjabi and a "Pakistani" filter).
- **Seat studio**: a Three.js model of an IMAX hall.
  - **Hall view**: orbit the auditorium and tap a seat. It picks a group of seats side by side and never crosses an aisle.
  - **From my seat**: the camera flies to your seat so you see the screen as you would from there. Drag to look around, scroll to zoom.
  - **Best seats** finds the free group with the highest view score.
- **View score**: every seat has a position in metres. Its score combines how much of your view the screen fills, how far off-centre you sit, distance, and neck tilt. The top fifth of seats in a hall are marked "best view".
- **Shared state**: the 3D hall, a keyboard-accessible 2D plan and a tilting 3D ticket all stay in step.
- **3D ticketing design system**: the page documents its own seat states, colour tokens, score formula, camera and motion values, interaction rules and type.

## Run it

It's a single static file with no build step. Three.js and the fonts load from CDNs.

```bash
npx serve .
# or
python -m http.server 5180
```

Then open http://localhost:5180 (or whichever port `serve` prints).

## Deploy

```bash
npx vercel --prod
```

## Credits

- 3D: [Three.js](https://threejs.org) 0.170
- Fonts: Bricolage Grotesque and JetBrains Mono (Google Fonts)
- Indian film posters load from their distributors' public image server and belong to their owners. Pakistani film posters come from Wikipedia and Bol News and are stored in `posters/`.
- The original page structure was studied with [REA](https://github.com/morluto/rea).

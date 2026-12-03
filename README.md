# Tactical Gaming Loadout & Stats Planner

Interactive Fortnite-themed loadout planning prototype for CMPA-Capstone Project 01.

## Live prototype

The repository can be served through GitHub Pages at:
`https://cohaywoo.github.io/CMPA-Capstone/`

## Run locally

Open `index.html` directly in a browser, or run:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Prototype behavior

- Filter and search catalog items.
- Equip weapons, mobility items, and support items.
- Remove equipped items or reset the full build.
- View live DPS, mobility, shield, and filled-slot summaries.
- Save and reload named builds with browser `localStorage`.
- Compare a captured Build A snapshot with the current Build B.
- Clear or refill empty loadout slots with explicit visual affordances.

## Dataset note

The item names and numeric values are demonstration data for the prototype. They are not official Fortnite data and are not retrieved from a live API.

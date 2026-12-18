# Crown & Cinder — a woodland card duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/c/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/toananh718/makefun-crown-and-cinder/rank.svg)](https://make.fun/c/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/toananh718/makefun-crown-and-cinder/reward.svg)](https://make.fun/c/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

A complete card duel in one static page: you are the Stag, heir of the grove, against the Raven, keeper of the ash. Both hands are face up, so every turn is a readable decision. You get 3 embers a turn; attack, guard, heal and trick cards cost 1–3. Damage strikes persistent guard first, guard stays until broken, and each unspent ember banks into 2 guard at turn end (Crownfire) — spending everything now versus banking defence is the core choice. The Raven plays its own hand with readable intent, the combat log narrates every blow, and the first side reduced from 24 life to 0 loses the crown.

Entry for the [make.fun best card game bounty](https://make.fun/c/best-card-game-20261218-0000).

## Play it

Open `game/index.html` in desktop Chrome, or serve the folder:

```sh
node serve.ts
```

then open http://localhost:8080. No network needed — every file the game loads lives under `game/`.

## Controls

- Click a card in your hand, or press 1–5 — play it
- Space / End Turn button — end your turn and bank unspent embers as guard
- Hover or focus a card — forecast what it will do
- New Duel — restart

## Screens

- `?screen=title` — title screen
- `?screen=table` — mid-duel table, both hands face up
- `?screen=win` — victory screen
- `?screen=loss` — defeat screen

## Layout

- `game/index.html` — the whole game: cards, turn flow, Raven AI, screens
- `screenshots/` — real renders of the game (table, title, win, loss)
- `main.ts` — copies `game/` and `screenshots/` to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>

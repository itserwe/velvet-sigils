# Velvet Sigils — Duel of the Gilded Table

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/itserwe/velvet-sigils/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/itserwe/velvet-sigils/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

Thirty-six enchanted sigils, four suits, one candlelit table — outwit Madame Nocturne.

**Velvet Sigils** is a complete card duel in a single offline HTML file: no images,
no libraries, no network. Every card is drawn in code (layered SVG skies, moons,
peaks and suit glyphs), dealt with flip-and-slide animation over a green velvet
table with gold filigree, portraits, life gems, energy crystals and a duel log.

## How to play

- Both duelists start at ♥ 30 with a 36-card deck. Energy ◆ refills and grows
  each round (2 → 7); you draw a card each round, and an empty deck bites back.
- Click a card in hand to summon it (row of 4). Blue gem = cost, orange = power,
  red = guard. Click a green-rimmed sigil, then an enemy sigil or Madame herself.
- Four suits, four keywords: **Ember** bursts for 2 on arrival, **Tide** wards off
  the first hit, **Thorn** drains life for its owner, **Star** strikes at once.
- Madame Nocturne summons her biggest affordable sigils, finishes wounded
  targets, and races your face when you are low. Reduce her to 0 to take the crown.
- Keyboard: `1–7` summon, `Enter` end turn, `H` help, `M` mute. Soft WebAudio chimes.

## Run it

Serve the `game/` folder with any static server (or `node serve.ts` from the
repo root) and open it in a desktop browser. It plays fully offline.

## Structure

- `game/index.html` — the whole game: card art, table, duel logic, AI, sound.
- `main.ts` — hands `game/` and `screenshots/` to the grader and writes the dossier.
- `screenshots/` — real renders: title, mid-duel, victory and defeat.

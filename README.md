# Ember Court — Duel of the Four Suits

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
![rank](https://make.fun/badge/best-card-game-20261218-0000/Naiononr/best-card-game-20261218-0000/rank.svg)
![reward](https://make.fun/badge/best-card-game-20261218-0000/Naiononr/best-card-game-20261218-0000/reward.svg)

Entered in [Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000) on make.fun.

An original lane-duel card game that plays offline in a desktop browser from static files.
You are the Keeper of Embers, dueling Seraphine, the Ash Cartographer, for the Ember Court.

## Play

Serve the game folder with any static server, or use the bundled one:

```
node serve.ts        # then open http://localhost:8080
```

No build step, no network requests, no dependencies. Sound is synthesized with WebAudio.

## Rules

- Both duelists start at 30 life with a 24-card deck of the Four Suits:
  Ember (♥, burn), Tide (♠, draw and stun), Thorn (♣, heal and rally), Gilt (♦, shield).
- Energy refills each turn and grows by 1, to a maximum of 8. Card costs are in the gold circle.
- Champions enter one of three lanes. Ending your turn makes every ready champion strike the
  enemy champion across its lane, or the enemy duelist when that lane is empty.
  New champions wait a turn unless they have Rush. Guard soaks spell damage; Stun skips a strike.
- Suit Surge: play two cards of the same suit in one turn to regain 1 energy.
- Shield absorbs damage before life. Drawing from an empty deck causes growing fatigue.
- Reduce Seraphine to 0 life before she does the same to you. Three difficulties.

## Controls

Mouse: click a card, then a glowing lane (spells get a Cast button).
Keyboard: 1–7 select a card, ←/→ choose a lane, Enter plays, E ends the turn, M mutes, ? shows rules, R rematches.

## Layout

- `game/index.html` — the whole game (markup, styles, rules engine, AI, synth sound).
- `main.ts` — hands the game and screenshots in as a dossier via `vendor/makefun-game.ts`.
- `screenshots/` — title, mid-duel table, victory and defeat, rendered from the game's own code
  (`?shot=title|play|win|loss&seed=7`).
- `shots.json` — the screenshot scenes.

MIT licensed. All names, art (CSS/SVG-style glyphs) and sounds are original to this entry.

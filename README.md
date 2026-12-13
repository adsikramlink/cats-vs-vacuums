# Cats vs Vacuums — Kitchen Table Tactics

[![make.fun](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600) [![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/adsikramlink/cats-vs-vacuums/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard) [![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/adsikramlink/cats-vs-vacuums/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

A turn-based tactics game on a kitchen table, built for the make.fun bounty
[Make the best turn-based tactics game](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600).
Sir Whiskers, a Pea-Shooter Cat, a Catnip Wizard and a Milk Nurse defend the
fish bowl across three missions on a checkered tablecloth (10×8 grid) against
Roombas, Toasters and the dreaded Mega-Vac.

## The tactics

- **Cover** — yarn balls 🧶 and milk saucers 🥛 shave 3 damage off every hit;
  a saucer also heals its occupant 4 HP at the start of each turn.
- **High ground** — cookbook stacks 📚 extend a ranged unit's range by 1.
- **The sink** 🫧 blocks movement outright, splitting the table in two.
- **Catnip splash** — the Wizard's hit also singes every appliance standing
  next to the target.
- **Counterattacks** — a defender who survives with the attacker in range
  hits back for half damage, so read the forecast before you charge.
- **Danger paint** — press **T** to see every tile the appliances can reach
  and hit on their turn before you commit a cat to it.
- **Appliance AI** — Roombas rush, Toasters snipe from cover, and all of them
  prefer a killing blow and hold a grudge against the Milk Nurse.
- **Stars** — each mission has a par; clear it fast for ★★★, nine across the
  campaign.

## How to play

Open `game/index.html` in a desktop browser — fully offline, no assets, no
build step. (Or `node serve.ts`, then http://localhost:8080.)

Click a cat, click a gold tile to move, then click a red-ringed appliance to
attack or a green-ringed ally to heal. Hovering a target shows the damage
forecast and whether it will counterattack. **TAB** cycles to the next cat,
**W** waits, **U** undoes a move, **T** toggles danger tiles, **R** restarts
the mission, **M** mutes, and **SPACE** (or the END TURN button) hands the
table to the appliances. On the title screen, **1 · 2 · 3** jump straight to
a mission.

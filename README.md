# neon-tactics-raid

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/rixie712/neon-tactics-raid/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/rixie712/neon-tactics-raid/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

⚡ **Neon Tactics Raid** — a turn-based tactics battle on a glowing 10×7 grid.
Command four cyan heroes (Vanguard, Ranger, Medic, Striker), each with 2 action
points, move/attack ranges and HP bars, against the Magenta Legion and its
Overlord. Flank an enemy (+3 DMG when an ally pins it), hide behind cover
(−2 ranged DMG), heal with Mira, then survive the enemy AI phase. Win by
wiping out the Legion before Turn 10.

- ◉ Click a hero → blue move tiles, pink attack tiles, big readable HUD
- ⚡ Flanking, cover, healing, battle log, turn counter, auto-play button
- ♛ Five enemies including a 34-HP Overlord boss; win/lose screens
- Fully offline static files, no network, keyboard: M move · A attack · E end turn

## Play it

```sh
node serve.ts
# then open http://localhost:8080
```

## Hand it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>

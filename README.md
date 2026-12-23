# MIne BotArena

[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/eevextyva/mine-botarena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/eevextyva/mine-botarena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

A replayable duel arena for autonomous bots, in one self-contained HTML file.
The discipline is **sealed-bid delivery orders**: a duel is exactly 30 orders,
each needing 1–5 capacity units and paying at most an 8–28 point price ceiling.
Each bot starts with 24 capacity, sees the order size, the ceiling and its own
remaining capacity, and submits a hidden integer bid or passes. A valid bid is
above the bot's cost (3 pts/unit), at or below the ceiling, with enough
capacity. The lowest valid bid wins (ties go to fixed seat priority), spends
the capacity and earns bid − cost. Every order sequence is played twice with
seats swapped; the higher total wins, equal totals draw. Same seed + bots =
identical duel log, identified by a short hash shown on screen.

## How to open

Open `game/index.html` in desktop Chrome (works offline, no network requests),
or serve the `game/` folder with any static server.

- **Arena** — pick bot A, bot B and a seed; play/pause/step forward/back
  through all 60 orders (30 × 2 seat orders), watching both sealed bids,
  the winner, capacity left and the running score.
- **Replay** — reopen any finished duel from its seed and step order by
  order, with a table explaining why each order was won or lost.
- **Leaderboard** — round-robin league over all 8 bots (each pair, 5 seeds,
  both seat orders inside every duel): wins/draws/losses, 3/1 league points,
  average score.
- **Compare versions** — version X vs Y against the same 3 opponents on the
  same seeds: score difference plus the orders where the result changed.
- **Developer** — bot interface docs and JSON export/import of the full
  duel log (hash-verified on import).

## Built-in bots

Four deterministic families, two versions each: **Sprint** (low bids, volume),
**Marge** (margin guardian), **Taktik** (adaptive to capacity and orders
left) and **Zufall-fix** (seeded pseudo-random — chaotic but replayable).

## Bot interface

A bot is one JavaScript function receiving only the visible state and
returning an integer bid or `null` to pass:

```js
const myBot = {
  id: 'my-bot', name: 'My Bot', version: 'v1',
  decide(state, rng) {
    // state = { order:{size, ceiling}, ordersLeft, ownCap, oppCap,
    //           ownScore, oppScore, seat, matchIndex, history }
    const cost = 3 * state.order.size;
    if (state.ownCap < state.order.size) return null;
    const bid = cost + (state.ordersLeft < 6 ? 1 : 4);
    return bid <= state.order.ceiling ? bid : null;
  }
};
```

To add a bot, register it next to the built-ins in `BOTS` inside
`game/index.html`; it then appears in Arena, Replay, Leaderboard and Compare
automatically. Bots must be deterministic — use the supplied seeded `rng()`,
never `Math.random()`.

## Layout

- `game/index.html` — the whole arena, self-contained
- `screenshots/` — 1-duel, 2-replay, 3-leaderboard, 4-compare
- `main.ts` — copies `game/` + `screenshots/` to `$MAKEFUN_OUTPUT_DIR`
  (default `/output`) and writes `dossier.json` via `vendor/makefun-game.ts`
- `vendor/makefun-game.ts` — make.fun kit library, unmodified

## Licence

MIT — see `LICENSE`.

---

Entered on make.fun for the "Build BotArena: a replayable duel arena for autonomous bots" bounty.

# AETHER DUEL — 星尘对决

An original single-file card battler. Chain cards of the same element to build
**Resonance** combos (+2 power per link), read the guardian's telegraphed intent
(attack / heavy strike / shield / heal), and decide when to strike and when to
defend. Clear 5 guardians, draft 1 of 3 cards after each victory, and grow
your deck as your energy cap rises from 3 to 6.

- 20-card pool across 4 elements (Flame / Tide / Grove / Void) plus neutral cards
- Effects: shield-piercing, burn damage-over-time, card draw, energy gain, healing
- Rarities (common / rare / epic / legendary) with distinct frames and glows
- 3 difficulties (Story / Normal / Hard, Hard multiplies score)
- Synthesized WebAudio sound effects with a mute toggle
- Keyboard: `1`–`8` play a card, `Space` ends the turn; mouse works too

## Run it

Open `game/index.html` in a desktop browser. No build step, no network, no
external assets — everything is in that one file.

## Entry build

`main.ts` (Node.js 22+, standard library only) copies `game/` and
`screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
`dossier.json` via `vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`. `vendor/makefun-game.ts` is the make.fun kit file,
copied unchanged.


[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/txert6/aether-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/txert6/aether-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

Bounty: https://make.fun/bounty/best-card-game-20261218-0000

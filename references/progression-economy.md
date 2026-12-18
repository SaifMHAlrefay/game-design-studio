# Progression, economy and balance

## Progression curves

| Curve | Formula (XP to reach level n) | Feel |
|---|---|---|
| Linear | `a·n` | Levels come at a steady pace — fine for short games |
| Polynomial | `a·n^k` (k ≈ 1.5–2.5) | Gentle slowdown — common RPG default |
| Exponential | `a·r^n` (r ≈ 1.05–1.15) | Rapid slowdown; must be matched by rising income or levels stall |
| Piecewise | different curve per tier | Fast early hook, slower mid-game, prestige reset |

Rules: first rewards within the first minute; first level-up within the first few minutes;
check **time-to-next-level** at each level given expected income, not XP alone. Plot it.

**Prestige/rebirth**: reset progress for a permanent multiplier — extends idle/simulator games;
make each run faster and add new decisions, not only bigger numbers.

## Economy: sources and sinks

- **Sources** (faucets): drops, quests, passive income, daily rewards, purchases.
- **Sinks** (drains): upgrades, consumables, repairs, fees, crafting, cosmetics, taxes on trades.
- If sources exceed sinks over time, prices and currency balances inflate, new players fall
  behind and rewards feel worthless. Track **total currency in circulation per active player**
  over time; it should rise slowly, not exponentially.
- Multiple currencies: soft (earned, plentiful), hard/premium (bought, scarce), event tokens.
  More currencies = more confusion; justify each.
- **Player trading** creates markets: add trade taxes/limits, untradeable starter items, and
  server-side logs (dupe protection — see security skill if installed).
- Model the economy in a spreadsheet or a simulation (Machinations.io is a common visual tool):
  simulate 1,000 players for 30 days with different play patterns.

## Random rewards, gacha and pity — the maths

- Probability of at least one success in n independent tries with chance p:
  `P = 1 − (1 − p)^n`. With p = 1%, 50% of players need ≥69 pulls; 10% need ≥230.
- Expected pulls for one item = 1/p; **variance is huge** — the unlucky tail is what players
  remember and complain about.
- **Pity system**: guarantee after N pulls (hard pity) and/or rising odds after a threshold
  (soft pity). Expected cost becomes bounded; disclose it.
- **Duplicate protection**: convert duplicates into upgrade materials or currency.
- **Grind path**: let every paid random item also be earnable through play at a known rate
  (fairness, and required feel for "not pay-to-win"). Publish both rates.
- Always compute **expected spend to obtain** each top-tier item; if it's absurd, players will
  feel cheated even when the odds are disclosed.
- Use server-side RNG; log rolls; disclose exact odds where platform rules or law require it
  (Roblox requires disclosure — see `engine-roblox.md`).

## Creature-collection design (Pokémon-, Palworld-style)

What makes collection satisfying:
- **Distinct silhouettes and a clear "type" identity** per creature; variants that are
  recognisably rarer (colour, size, effects).
- **Multiple acquisition verbs** (catch, hatch, breed, evolve, trade, event) so collection
  doesn't feel like one slot machine.
- **Usefulness, not only rarity**: each creature should do something (combat role, work skill,
  traversal, base job — Palworld's workers are a strong example).
- **Trait/perk rolls** add replayability but multiply the grind: limit stat variance so
  ordinary creatures stay viable; let players reroll or breed toward perks.
- **Collection UI**: a codex with silhouettes of the unknown, completion %, rewards for
  milestones — completionist motivation is strong.
- **Roster scope**: every creature costs modelling, animation, balancing. A launch roster of
  dozens, with variants via colour/material swaps and shared skeletons, beats 100+ unfinished
  ones; add more in updates.

## Balancing methods

- **Spreadsheet first**: DPS = damage × rate × hit chance; time-to-kill; cost-efficiency
  (stat per unit cost) curves for items/units at each tier.
- **Transitive vs intransitive**: tiers (better costs more) plus rock-paper-scissors relations
  to avoid one dominant choice.
- **Telemetry**: pick rate, win rate, time-to-complete, where players quit. Balance changes
  should target outliers with small steps (5–15%) and be measured.
- **Power creep** control: new content offers sideways options, not strictly better ones.

## Meta-progression (roguelites)

Permanent unlocks between runs should **widen options** (new weapons, routes, modifiers) more
than raw stat boosts, so skill still matters (Hades' Mirror and weapon aspects are a model).

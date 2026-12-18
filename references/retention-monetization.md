# Onboarding, retention, live ops and monetisation

## First-time user experience (FTUE)

- The first 30 seconds decide most mobile/Roblox sessions: put the player **in control doing
  the core verb immediately**; no long intros, menus or text walls.
- Teach by doing (see `level-world.md`); show the long-term goal early (a glimpse of the meta:
  the legendary creature, the hypercar garage, the city skyline).
- First reward fast; first "wow" moment within minutes; end the first session with a reason to
  return (a timer, an unfinished goal, a tease).
- Measure the FTUE funnel step by step (spawned → moved → first action → first reward → first
  upgrade → ended session) and fix the steepest drop first.

## Retention metrics

- **D1 / D7 / D30 retention**: % of new players who return on day 1/7/30 after install/first play.
- **Session length and sessions per day**; **stickiness** = DAU/MAU.
- Benchmarks vary widely by genre and platform and change yearly; published mobile benchmarks
  (e.g. GameAnalytics reports) have typically put a strong mobile game around 35–45%+ D1,
  ~15–20% D7 and single-digit D30, with median games far lower. Treat any number as indicative
  and compare against the platform's own analytics benchmarks (Roblox's analytics shows how your
  experience compares to similar experiences). Ask for the date and source of any benchmark.
- Retention problems usually come from: confusing FTUE, a core loop that isn't fun, progression
  walls, lack of long-term goals, or no social hooks.

## Live operations

- Regular **content cadence** (weekly small updates, monthly bigger ones on Roblox; seasons
  for larger games), **limited-time events**, **battle/season passes**, **daily goals**.
- Events work best when they change *how* people play (new mode, rule twist) rather than only
  adding currency.
- Communicate: changelogs, roadmaps, community (Discord), respond to feedback visibly.
- Avoid FOMO overload: too many timers and streak punishments cause burnout and churn.

## Monetisation models

| Model | Fits | Notes |
|---|---|---|
| Premium (one-time price) | PC/console indies, narrative, single-player | Price signals quality; discounts drive long tail |
| Premium + DLC/expansions | Games with replayable systems | DLC must feel like more game, not a removed piece |
| Free-to-play + cosmetics | Social/competitive games | Fairest model; needs big audience |
| Battle/season pass | Live-service games | Should be completable with reasonable play; avoid paywalled power |
| Game passes / permanent perks (Roblox) | Roblox experiences | One-off purchases: VIP, extra slots, cosmetics, convenience |
| Developer products / consumables | Roblox, mobile | Currency packs, boosts — watch for pay-to-win resentment |
| Subscriptions | Live games with ongoing value | Roblox offers experience subscriptions |
| Ads (rewarded, immersive) | Mobile, Roblox immersive ads, web portals | Rewarded ads opt-in only |
| Paid random items (loot boxes, gacha) | Collection games | Heavy regulation and ethical risk — see below |

**Principles**: sell **identity and convenience**, not victory; let money save time, not buy
exclusive power in competitive modes; make the free experience complete and fun; price anchors
and bundles are fine, deception isn't.

## Loot boxes / paid random items — rules and research

- **Disclosure**: Apple App Store and Google Play require odds disclosure for paid random
  items; Roblox requires all possible outcomes and their numerical odds to be shown, including
  for items bought indirectly with paid in-game currency, and requires using `PolicyService`
  (`ArePaidRandomItemsRestricted`) to restrict them where law requires.
- **Regional restrictions**: Belgium's gaming commission (2018) treats paid loot boxes as
  gambling; the Netherlands had a similar position (later narrowed by a 2022 court ruling);
  the UK chose industry self-regulation (2023 principles), and Roblox restricts paid random items
  for UK users under 18; Brazil's Digital ECA (2025) bars them for under-18s and Roblox applies
  that restriction. China requires published odds. Rules change — check current platform docs.
- **Research**: studies (e.g. Zendle & Cairns, PLOS ONE 2018 onward; UK Gambling Commission and
  DCMS-commissioned reviews) consistently find an association between loot-box spending and
  problem-gambling scores; causality is debated, but the association is robust — a reason for
  caution, especially with children.
- **Ethical practice**: disclose odds clearly, add pity, offer direct purchase of key items or a
  grind path, set spending limits for younger players, never use fake "near misses" or
  manipulated odds, avoid limited-time pressure on random items.

## Dark patterns to avoid (they also invite regulation and platform action)

Obfuscated currency conversion (e.g. 1,000 gems priced so packs never match costs), fake
scarcity timers, pay-to-skip artificial waits that were designed to annoy, nagging purchase
pop-ups, guilt messages, hiding the close button, "friends" pressure mechanics targeting
children, misleading "only X left" counters. The US FTC's 2022 Epic Games settlement
(US$245M refund for dark-pattern purchases plus US$275M for children's privacy) is the
landmark warning.

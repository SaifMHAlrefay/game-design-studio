# Design foundations

## MDA (Hunicke, LeBlanc & Zubek, 2004)

- **Mechanics**: rules and data (jump height, drop rates, damage).
- **Dynamics**: behaviour that emerges when players use the mechanics (camping, rushing, trading).
- **Aesthetics**: the emotional responses — sensation, fantasy, narrative, challenge, fellowship,
  discovery, expression, submission (relaxing pastime).
Designers build from M → D → A; players experience A first. Start design discussions from the
target aesthetic ("players should feel like a fearless acrobat above a dangerous city") and work
back to mechanics that produce it.

## Loops

- **Core loop** (seconds): the repeated action — e.g. aim → swing → release → land.
- **Session loop** (minutes): a goal per session — finish a mission, complete a race, hatch eggs.
- **Meta loop** (days/weeks): long-term progress — unlock suits, build a zoo, climb ranks.
Each loop should feed the next: core actions earn resources that unlock meta upgrades that make
the core action more interesting (not just bigger numbers). Draw it as a cycle; if an arrow is
"grind", ask what new decision the player makes there.

**Compulsion vs. engagement**: variable-ratio rewards (random drops) are powerful and easy to
abuse. Use them to add surprise to a loop that is already fun, not to replace fun.

## Player motivation

- **Self-Determination Theory** (Ryan, Rigby & Przybylski; PENS model): players stay when a game
  satisfies **competence** (mastery, clear feedback), **autonomy** (meaningful choices,
  self-expression) and **relatedness** (connection with others). Research links these to
  enjoyment and retention better than "fun" alone.
- **Quantic Foundry motivation model** (Nick Yee, survey data from 1.25M+ gamers): 12
  motivations in 6 pairs — Action (destruction, excitement), Social (competition, community),
  Mastery (challenge, strategy), Achievement (completion, power), Immersion (fantasy, story),
  Creativity (design, discovery). Use it to define the target audience.
- **Bartle's taxonomy** (achievers, explorers, socialisers, killers) was based on MUDs; useful
  vocabulary but not validated for modern audiences — prefer Quantic Foundry for audience work.

## Flow and difficulty

Csíkszentmihályi's flow: challenge matched to skill with clear goals and immediate feedback.
Practical tools: a **difficulty curve with saw-teeth** (tension rises, then a release/reward
beat, then a slightly higher baseline); optional challenge (side content, hard modes, assist
options) rather than one difficulty for everyone; dynamic difficulty only if invisible and fair.

## Koster, *A Theory of Fun*

Fun is learning — mastering patterns. A game becomes boring when the pattern is fully learned
(and frustrating when it can't be learned). Keep introducing new patterns or new combinations of
known ones.

## Schell's lenses (*The Art of Game Design*)

Ask these questions in reviews (a few of Schell's 100+ lenses):
- **Essential Experience**: what experience should the player have, and how do mechanics deliver it?
- **Surprise**: what will surprise players, and do the rules leave room for surprising each other?
- **Problem Solving**: what problems does the player solve; are there hidden ones?
- **Meaningful Choices**: are choices real (trade-offs) or dominant strategies?
- **Reward / Punishment**: are rewards frequent, varied and earned; is failure informative?
- **Elegance**: what are the simple elements producing deep play; what can be cut?
- **Curiosity / Toy**: is it fun to play with even without goals?

## Design pillars and one-page design doc

Write 3 pillars (short phrases) that every feature must serve, e.g. *"Momentum is everything ·
The city is the playground · Style over damage"*. Reject features that serve none.

One-page design doc:
```
Title / one-line pitch (genre + hook + fantasy):
Target player (Quantic Foundry motivations, platform, session length):
Core verb + core loop diagram:
Pillars (3):
Session loop and meta loop:
Unique selling point vs 3 named comparable games:
Scope: vertical slice contents; launch contents; what is explicitly NOT in v1:
Monetisation (if any) and ethics notes:
Risks (design, tech, market) and the cheapest test for each:
```

## "Easy to learn, hard to master"

Low floor (clear first action, forgiving early tuning), high ceiling (skill expression: timing,
routing, combos, optimisation), wide walls (many ways to play/express). Teach one thing at a
time; let depth come from combinations, not from more buttons.

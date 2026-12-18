# Marketing and launch

**Marketing starts at concept stage**: choose a genre and hook that an audience already wants,
then show it early and often. The best marketing asset is a game that looks interesting in a
3-second clip.

## Market research before production

- Look at comparable games on Steam (tags, review counts, price, release date). Review count ×
  roughly 30–60 is a common, rough estimate of units sold (the "Boxleiter" method; it varies a lot
  by genre and price — use as an order-of-magnitude check only).
- Chris Zukowski (howtomarketagame.com) data: genres with dependable demand on Steam include
  horror, roguelites, cosy/farming, survival-crafting, strategy, deck-builders, co-op games;
  some genres sell poorly relative to effort (e.g. many puzzle-platformers). Data changes yearly.
- GameDiscoverCo (newsletter and Plus data), VG Insights/Gamalytic estimates, SteamDB.
- Reality check: more than half of the ~19,000 games released on Steam in 2025 got fewer than 10
  reviews; breakouts exist but are rare (`case-studies.md`).

## Steam

- Steam Direct fee US$100 per app (recoupable after US$1,000 revenue). Valve's revenue share:
  30%, falling to 25% after US$10M and 20% after US$50M per game.
- **Store page early** (months before launch): capsule art that reads at small sizes, a
  gameplay-first trailer (show the game in the first seconds), 5+ screenshots of real gameplay,
  short description with genre + hook, correct tags (they drive recommendations).
- **Wishlists** are the main pre-launch metric. They come from: store page traffic, festivals,
  demos, press/streamers, social posts. Valve's algorithm favours games that convert visitors and
  sell well around launch; a game that gathers enough wishlists tends to enter the "Popular
  Upcoming" list (practitioners often cite a few thousand to ~7,000+ wishlists — not an official
  number).
- First-week sales are commonly a fraction of launch-day wishlists (practitioner data often
  cited around 0.1–0.2× in week one); treat as a rough planning range.
- **Steam Next Fest** (three times a year): launch a good demo; one Next Fest per game; play-time
  and wishlist adds during the festival matter.
- **Demos**: a separate demo app; strong, short, ends on a high; collect feedback.
- Early Access: good for systemic games that improve with feedback; bad for story-heavy ones.
- **Pricing**: compare to comparable games; regional pricing via Steam's suggested matrix;
  launch discount 10–20% is common; avoid underpricing quality work.
- Launch timing: avoid weeks with giant releases in your genre and major sales; weekdays
  (Tue–Thu) mornings US time are common choices.

## Roblox growth

- Icon and thumbnails are the store page: test variants with Roblox's thumbnail testing;
  readable at tiny sizes; show the fun, not a logo.
- First session retention drives discovery (`engine-roblox.md` → Discovery).
- Paid traffic: Roblox Ads Manager (sponsored experiences, search ads) to start the flywheel —
  measure retention of paid players before scaling spend.
- Update cadence (weekly), events and limited items drive returns; group/community for
  announcements; codes rewards for social follows.
- Collaborations with Roblox YouTubers/TikTokers; clips of funny social moments.

## Web portals and itch.io

- **itch.io**: devlogs, jams (Ludum Dare, GMTK Game Jam, Brackeys) build an audience and test ideas.
- **CrazyGames, Poki**: free-to-play web games with ad revenue share; they have quality bars,
  SDKs and size/performance requirements; mobile-friendly controls matter.

## Short-form video and community

- TikTok/YouTube Shorts/Instagram Reels: show gameplay in the first second, one idea per clip,
  native captions, consistent posting (devlogs, "watch this mechanic", before/after polish).
- Build a Discord once there are players or regular followers to talk to; collect emails/wishlists.
- Press: a press kit (presskit() format), personalised short emails to relevant writers/YouTubers
  2–4 weeks before launch with keys (use a key distributor like Keymailer/Lurkit to reduce scams).
- Streamers: games that generate surprising moments and work with chat are easiest to stream.

## Realistic revenue maths

Gross → minus platform fee (30% Steam/Roblox/console; Epic 12%) → minus refunds, VAT/taxes,
regional pricing → minus engine royalties (Unreal 5% above US$1M lifetime) → minus marketing.
For Roblox, convert Earned Robux to money at DevEx rates (`engine-roblox.md`).
Plan the project so a modest outcome is survivable and the next game benefits (audience, tech).

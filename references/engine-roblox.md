# Roblox (Luau) — current practice (December 2026; check create.roblox.com/docs for changes)

## Architecture

- **Server** (`Script` in `ServerScriptService`, assets in `ServerStorage`) owns game state,
  economy, DataStores, purchases and validation.
- **Client** (`LocalScript` in `StarterPlayerScripts`/`StarterCharacterScripts`/`StarterGui`)
  handles input, camera, UI, local effects.
- **Shared** code in `ReplicatedStorage` as `ModuleScript`s (visible to clients — no secrets or
  authoritative logic there).
- Communicate with `RemoteEvent` (fire-and-forget), `RemoteFunction` (request/response;
  avoid `InvokeClient`), `UnreliableRemoteEvent` (high-frequency cosmetic data like look
  direction). Validate every remote on the server (see the security skill if installed:
  type → value → context → rate).
- **StreamingEnabled** (default for new places) streams parts of the map in/out — code must
  handle instances not existing yet on the client (`WaitForChild` with timeouts, `StreamingEnabled`
  persistent models via `ModelStreamingMode`). Essential for big worlds on mobile.
- A common structure: single-script architecture with modules ("services" on the server,
  "controllers" on the client), or frameworks such as Knit (now in maintenance) — plain modules
  with clear ownership are fine.

## Luau features worth using

- Type checking: `--!strict` at the top of modules; type annotations for function signatures and
  data shapes catch bugs early. Roblox's new type solver is rolling out — check current status.
- `task.wait`, `task.spawn`, `task.defer`, `task.delay` (not the deprecated `wait`/`spawn`).
- **Native code generation**: `--!native` or `@native` on hot functions for CPU-heavy code.
- **Parallel Luau**: `Actor`s with `task.desynchronize()` for parallel work (e.g. creature AI
  pathing maths); state changes require `task.synchronize()`.
- `table.freeze` for constant data; `buffer` library for compact binary data/networking.
- Profiling: MicroProfiler (Ctrl+F6), Script Profiler, Developer Console (F9) memory and
  network stats.

## Data persistence

- `DataStoreService`: use `UpdateAsync` for read-modify-write; wrap calls in `pcall` with
  retries and exponential backoff; respect request budgets (`GetRequestBudgetForRequestType`).
- **Session locking** to stop item duplication when a player joins another server before the
  previous save finished — the community module **ProfileStore** (successor to ProfileService)
  implements this; or implement a lock field with timestamps.
- Save on `Players.PlayerRemoving`, periodically (autosave every few minutes), and in
  `game:BindToClose` (limited time — save all players in parallel).
- Versioned data schema with migration functions; validate loaded data; never trust old data shape.
- `MemoryStoreService` for cross-server short-lived data (matchmaking queues, global events,
  leaderboards refreshing); `MessagingService` for cross-server messages; `OrderedDataStore`
  for leaderboards.

## Performance (mobile-first: most players are on phones)

- Part count and draw calls: use MeshParts, instancing (same mesh + material), avoid thousands
  of unanchored parts; anchor everything static.
- Physics: network ownership for player-controlled objects; avoid physics on decorative parts.
- Textures: keep sizes sensible (≤1024 for most); use SurfaceAppearance PBR sparingly.
- Scripts: avoid per-frame loops over many instances on the server; use `CollectionService`
  tags; event-driven code; `RunService.Heartbeat` only where needed.
- Test on a low-end phone and with the Device Emulator; watch memory in Developer Console.

## Monetisation (official mechanics)

- **Game passes**: one-time purchases (VIP, permanent perks). Creator receives 70% of the
  price (Roblox's 30% marketplace fee).
- **Developer products**: repeatable purchases (currency, boosts). Grant in
  `MarketplaceService.ProcessReceipt`, idempotent by `PurchaseId`, return
  `PurchaseGranted` only after saving.
- **Subscriptions** (experience subscriptions, monthly), **private servers**, **immersive ads**
  (Ads Manager / rewarded video where available), **Premium Payouts** (engagement-based
  payouts from Premium subscribers' playtime), **avatar item sales** and **creator affiliate**
  links. Regional pricing for passes/products exists.
- **DevEx**: standard rate **US$0.0038 per Earned Robux** for Robux earned since 5 Sept 2025
  (US$114 per 30,000 — the minimum cash-out); Robux earned before that date cash out first at the
  old US$0.0035. A higher **US$0.0054** rate applies to qualifying spend by age-verified US
  players 18+ (in-game purchases like passes, subscriptions, private servers) since 8 June 2026.
  Requirements: 13+, verified email, minimum balance, tax form; purchased Robux can't be cashed out.
  Revenue reality: from a player paying ~US$0.0125 per Robux, the creator nets far less after the
  30% fee and DevEx — plan finances on DevEx-converted figures.

## Policies that shape design

- **Paid random items**: must show all possible outcomes and exact numerical odds before
  purchase (including random items bought with paid in-game currency, and luck boosts/pity
  items); use `PolicyService:GetPolicyInfoForPlayerAsync` → `ArePaidRandomItemsRestricted` and
  hide them for restricted players (e.g. UK and Brazil under-18s). Declare it in the experience
  questionnaire.
- **Maturity/content labels**: complete the questionnaire honestly; it controls who can see the experience.
- **Age checks** for chat were made mandatory across the platform in 2025–26 and affect social
  features — design around restricted chat (emotes, quick-chat, non-text cooperation).
- **Moderation**: avatar/marketing assets and generated content must meet Community
  Standards; realistic violence/gore, sexual content, real-world brands and copyrighted
  characters get removed. Stylised art reduces moderation risk.
- Policies change — re-read the Creator Docs policy pages before monetisation launches.

## Avatar items / UGC (Marketplace)

- Eligibility requirements apply (e.g. ID verification, Premium, upload/listing fees,
  publishing advances) — check the current Creator Docs "Marketplace requirements" pages.
- Technical specs: rigid accessories, **layered clothing** (cage meshes: inner and outer
  cages, matching the R15 avatar), **bodies/heads** (R15 parts, FACS facial animation for heads,
  triangle and texture limits). Use Roblox's Blender add-ons and the Accessory Fitting Tool;
  run the validation in Studio before upload.
- Pricing: price floors exist by item type; creators get a share of each sale (with extra
  share to the experience when sold inside an experience) — check current split.
- What sells (observed patterns): distinct silhouettes readable at small thumbnail size,
  meme/seasonal timing, bundles and sets, strong thumbnail and naming, limited items. Marketing
  via TikTok/YouTube Shorts showing the avatar in motion.

## Discovery

Roblox states its recommendation system rewards experiences that people **choose to play and
keep playing** (engagement and retention signals such as playtime, return rate, session quality,
and conversion from impressions), plus social signals (friends playing). Practical levers:
great thumbnails and icon (A/B test with Roblox's thumbnail tests), a fast hook, retention,
regular updates, Sponsored experiences/ads for initial traffic, and creator/YouTuber partnerships.
Copies of hits appear fast; speed of updates and community are the defence.

## Workflow tools

Roblox Studio (Assistant AI, Script Editor, Team Create, collaborative editing), Studio MCP
server for external AI agents, **Rojo** + Git + VS Code with the Luau Language Server for
code in version control, **Wally** package manager, Selene/StyLua for linting/formatting,
TestEZ/Jest-Lua for tests, Roblox Cube for AI 3D generation (check moderation/quality).

## Common beginner mistakes

Trusting the client; `SetAsync` without session locking (dupes); no `pcall` around DataStores;
`while true do wait() end` loops everywhere; giant unanchored maps; ignoring mobile UI scaling
(use `UIScale`/`Scale` sizing and test on phones); unvalidated free models with backdoors;
monetisation that blocks fun in the first session; missing odds disclosure.

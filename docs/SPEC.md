# Specifications Document: Pig Squad Cow Shooter Game

> Source of truth for product requirements. The condensed sprint plan in
> [`SPRINTS.md`](SPRINTS.md) derives from this document.

## 1. Product Context

A lightweight arcade game in which the player controls a pig character, recruits
or hires allied pig companions, and fights cows using projectile weapons. The
build should feel fast, humorous, visually readable, and immediately playable
in-browser. Target output: a web game with a polished front-end, a minimal but
production-ready back-end, persistent player progression, and optional
leaderboard support. Core experience in a short session: move, shoot, earn
currency, hire pig allies, survive waves of cows, upgrade the squad.

## 2. Product Goal

Browser-playable arcade shooter where: the player controls a pig protagonist;
recruits pig allies during gameplay; player and allies shoot cow enemies; cows
spawn in waves and attempt to damage/overwhelm the squad; player earns
coins/points; coins buy allies, weapon upgrades, health, or fire rate; the
session ends on death or completing all waves; the game records score, survival
time, enemies defeated, upgrades purchased, and optional leaderboard ranking.

## 3. Target Platform

- Primary: desktop web browser. Secondary: mobile browser if time allows.
- Rendering: 3D via Three.js / React Three Fiber. Phaser 3 with 2.5D sprites is
  acceptable if speed is preferred over fidelity.
- Stack: **FE** Next.js, React, TypeScript, R3F, Zustand, Tailwind. **BE**
  Node.js, NestJS or Express, TypeScript. **DB** PostgreSQL. **Cache** Redis
  (optional). **Auth** anonymous guest by default, optional email/social later.
- Deploy: Vercel/Netlify (FE); Railway/Render/Fly.io/AWS ECS (BE);
  Supabase/Neon/RDS (Postgres).

## 4. Core Gameplay Loop

Start in a small farm arena → cows spawn from the edges → move and shoot →
defeated cows drop coins/XP → spend coins on allies/upgrades → allies follow and
auto-shoot → each wave adds more/faster/tank/ranged cows → session ends at 0 HP
or after the final wave → results screen shows score, waves cleared, cows
defeated, coins earned, allies recruited, time survived.

## 5. Game Mode Requirements

### 5.1 MVP Game Mode
Single-player survival; one playable pig; one enemy (basic melee cow); one ally
(basic pig shooter); one weapon (basic projectile gun); one arena; ten
escalating waves; score and coins; local + server-side leaderboard.

### 5.2 Extended Game Modes
Endless (infinite waves); challenge (fixed difficulty); boss wave every five
waves; daily seed mode (shared spawn pattern + leaderboard). Co-op is not MVP
unless explicitly requested.

## 6. Player Character Specification

Entity: **PlayerPig**. Cartoon pig with weapon. Camera: third-person follow or
top-down isometric.

- Movement: WASD/arrows (desktop), virtual joystick (mobile); smooth and
  responsive; bounded to arena.
- Combat: auto-fire at nearest enemy in range (MVP recommendation) or manual via
  mouse/spacebar.
- Stats: Health 100 · Speed 5 u/s · Projectile damage 10 · Fire rate 1/s ·
  Range 12 u · Collision radius 0.6 u. Death at HP ≤ 0.

## 7. Ally Pig Specification

Entity: **AllyPig**. Bought with coins. Default cost 50, ×1.35 per ally, max 8
(MVP). Recommended: allies cannot die in MVP.

- Behaviour: follow player at soft formation distance; avoid overlap;
  auto-target nearest cow in range; fire; return to formation if no enemy.
- Stats: Damage 5 · Fire rate 0.75/s · Range 10 u · Speed 4.5 u/s.
- Formation: circular slots around player; radius grows with count; lerp to slot
  to prevent jitter.

## 8. Cow Enemy Specification

| Cow    | When        | HP  | Damage | Speed | Coin | Score | Notes |
|--------|-------------|-----|--------|-------|------|-------|-------|
| Basic  | MVP         | 20  | 10/hit | 2.5   | 10   | 100   | contact dmg, 1s cooldown |
| Tank   | wave 4+/post| 80  | 20     | 1.5   | 25   | 300   | |
| Fast   | wave 6+/post| 12  | 8      | 4.2   | 15   | 150   | |
| Boss   | post-MVP    | 500 | 25     | 1.8   | 150  | 2000  | charge/stomp special |

Basic cow: spawn at edge, move toward player or nearest ally, deal contact
damage.

## 9. Weapons and Projectiles

MVP weapon: basic blaster. Projectiles spawn at muzzle, travel toward target,
destroy on impact / max range / lifetime. Speed 15 u/s · lifetime 1.5s ·
collision radius 0.2 u. Track damage source (player vs ally). **Use object
pooling.** Optional upgrades: damage +20%, fire rate +15%, projectile size +10%,
piercing, shotgun spread, explosive.

## 10. Upgrade System

Currency: coins from the current run. Categories: Hire Ally · Player Damage ·
Player Fire Rate · Player Max Health · Heal · Ally Damage · Ally Fire Rate. UI
appears between waves (MVP) or as an always-available shop.

| Upgrade        | Base cost | Scaling |
|----------------|-----------|---------|
| Hire Ally      | 50        | ×1.35   |
| Damage         | 40        | ×1.5    |
| Fire Rate      | 45        | ×1.5    |
| Max Health     | 60        | ×1.4    |
| Heal (+30 HP)  | 30 flat   | —       |

## 11. Wave System

Each wave: number, enemy count, composition, spawn interval, difficulty
multiplier.

| Wave | Composition |
|------|-------------|
| 1 | 5 basic |
| 2 | 8 basic |
| 3 | 12 basic |
| 4 | 16 basic (+ tank if implemented) |
| 5 | 20 basic |
| 6 | 24 basic (+ fast if implemented) |
| 7 | 30 mixed |
| 8 | 36 mixed |
| 9 | 45 mixed |
| 10 | boss + 30 basic (or 60 basic) |

Spawn rules: spawn outside immediate view where possible; min spawn distance 12
u from player; distribute around arena edges; never spawn inside obstacles.

## 12. Arena Specification

MVP: simple farm arena. Flat ground, fence/invisible wall boundary, barn/props,
optional hay/rock obstacles, clear combat space. Size 40×40 u, player at centre,
enemies near perimeter. Collisions: player↔boundary, enemies↔each other (light /
steering separation), projectiles↔enemies; allies do not block player movement.

## 13. Camera Specification

Preferred: third-person elevated chase. Alternative: top-down isometric. MVP:
offset x=0, y=18, z=14; look at player; smooth interpolated follow; no manual
rotation; keep player + nearby enemies visible. Mobile: higher angle.

## 14. Visual Style

Humorous, toy-like, readable. Player pig visually distinct from allies (allies
smaller / wear hats). Cows enemy-coded via movement + UI, not gore. Exaggerated
non-realistic weapons. Bright farm colours, low-poly/stylised, high contrast.
VFX: muzzle flash, projectile trail, hit spark, coin pickup, wave banner,
low-health vignette. Arcade toy-box, not a violent shooter.

## 15. Audio Specification

BG loop, player shot, ally shot, cow hit, cow defeat, coin pickup, upgrade
purchase, player damage, game over. Mute toggle; volume persists locally.

## 16. Front-End Application Structure

Directories: `/app` (routes), `/components`, `/game` (`/entities`, `/systems`,
`/ui`, `/assets`), `/state`, `/lib`, `/types`. Core modules: GameCanvas,
GameLoop, InputSystem, CameraSystem, PlayerSystem, AllySystem, EnemySystem,
ProjectileSystem, WaveSystem, CollisionSystem, EconomySystem, UpgradeSystem,
UISystem, AudioSystem, ApiClient, LeaderboardView, ResultsScreen.

## 17. Front-End State Management

Local game state for high-frequency updates — never store per-frame in React.
Zustand for global UI/session state; mutable refs / ECS store for entities.
React renders menus, HUD, shop, pause, results. Three.js/Phaser owns rendering.
Global fields: `gameStatus` (menu|playing|paused|waveComplete|gameOver|victory),
score, coins, waveNumber, playerHealth, playerMaxHealth, allyCount, upgrades,
sessionId, settings.

## 18. Front-End Screens

- **18.1 Main Menu:** title, Play, Leaderboard, Settings, instructions, optional
  Continue.
- **18.2 Gameplay HUD:** health bar, coins, score, wave, enemies remaining, ally
  count, pause, upgrade indicators.
- **18.3 Between-Wave Shop:** wave cleared message, coins, upgrade cards (name,
  description, level, cost, disabled state), hire ally, start next wave.
- **18.4 Pause Menu:** resume, restart, settings, exit to menu.
- **18.5 Results Screen:** final score, waves cleared, cows defeated, survival
  time, coins, allies hired, leaderboard rank, play again, return to menu.

## 19. Input Requirements

Desktop: WASD/arrows move, mouse optional aim, space/click manual shoot, Esc
pause. Mobile: virtual joystick, tap buttons, auto-fire. Accessibility:
remappable later; do not rely solely on colour for critical states.

## 20. Back-End Scope

Persistent users, run history, leaderboard submission, basic anti-cheat
validation, configurable balancing. MVP: anonymous profile, start session,
submit + store result, return leaderboard, return remote config. Optional:
authed accounts, daily seed, cloud save, admin balance editor, name moderation.

## 21. Back-End Architecture

Services: API gateway, player, session, leaderboard, config, validation, DB
layer, cache. FE owns real-time simulation in MVP; server stores metadata and
validates submitted results — it does NOT simulate every projectile/enemy.
Anti-cheat = sanity checks on score/wave/duration/kills. Multiplayer (future)
would require authoritative server simulation.

## 22. API Specification

Base URL `/api/v1`.

- **22.1 `POST /players/anonymous`** → `{ deviceId, displayName? }` ⇒
  `{ playerId, accessToken, displayName }`.
- **22.2 `GET /game/config`** ⇒ `{ version, player{...}, ally{baseCost,
  costMultiplier, maxAllies}, waves[...], upgrades[] }`.
- **22.3 `POST /sessions`** (Bearer) → `{ mode, clientVersion }` ⇒
  `{ sessionId, serverSeed, startedAt }`.
- **22.4 `POST /sessions/:id/result`** (Bearer) → `{ score, wavesCleared,
  cowsDefeated, coinsCollected, alliesHired, upgradesPurchased[], survivalTimeMs,
  outcome, clientTelemetryHash }` ⇒ `{ accepted, leaderboardRank, personalBest }`.
- **22.5 `GET /leaderboard?mode=&period=&limit=`** ⇒ `{ entries[{ rank, playerId,
  displayName, score, wavesCleared, survivalTimeMs, createdAt }] }`.
- **22.6 `GET /players/me`** (Bearer) ⇒ `{ playerId, displayName, createdAt,
  bestScore, totalRuns }`.

## 23. Database Schema

- **players:** id (uuid pk), display_name (varchar 32), device_id_hash,
  created_at, updated_at, last_seen_at, is_banned (default false).
- **game_sessions:** id, player_id (fk), mode, client_version, server_seed,
  started_at, ended_at (nullable), status (started|submitted|rejected).
- **session_results:** id, session_id (fk), player_id (fk), score, waves_cleared,
  cows_defeated, coins_collected, allies_hired, survival_time_ms, outcome,
  validation_status (accepted|rejected|flagged), created_at.
- **leaderboard_entries:** id, player_id (fk), session_result_id (fk), mode,
  period, score, rank_cache (nullable), created_at.
- **game_configs:** id, version, config_json (jsonb), is_active, created_at,
  created_by (nullable).

## 24. Result Validation Rules

Reject/flag impossible results. Checks: session exists, belongs to player, no
existing submitted result; survival time plausible; score ≤ max plausible for
waves/kills; cows plausible for waves; coins plausible for cows; allies plausible
for coins; client version supported. Outcome: **accepted** (plausible),
**flagged** (stored, excluded from public board), **rejected** (not stored).

## 25. Leaderboard Requirements

Types: all-time, daily, weekly survival score. Ranking: score desc → waves desc
→ survival time desc → earliest submission. Return top 100; return player's own
rank after submission. Sanitize display names; profanity filter recommended.

## 26. Analytics Events

game_started, wave_started, wave_completed, player_damaged, cow_defeated,
ally_hired, upgrade_purchased, player_died, game_completed, result_submitted.
Payload: sessionId, timestamp, waveNumber, score, coins, allyCount,
playerHealth. Never send per-frame or per-projectile events.

## 27. Performance Requirements

FE: target 60 FPS desktop, min 30 FPS low-end; object pooling for
projectiles/enemies; no per-frame React re-render; batch VFX; dispose Three.js
resources. BE: P95 < 250 ms standard, leaderboard < 500 ms for top 100; support
≥ 1,000 DAU for MVP.

## 28. Security Requirements

HTTPS in prod; JWT/secure session tokens; rate-limit session creation + result
submission; validate all submitted fields; sanitize display names; never trust
client scores; store only hashed device ids; collect no unnecessary PII.

## 29. Error Handling

FE handles: API/leaderboard unavailable, submission failure, asset load failure,
unsupported browser. BE codes: 400 invalid, 401 unauth, 403 forbidden, 404 not
found, 409 duplicate, 422 validation failed, 429 rate limited, 500 server error.

## 30. Asset Requirements

MVP assets: player pig, ally pig, basic cow, projectile, coin, farm ground
texture, fence/boundary, barn/props; weapon/hit/coin sounds + BG music. **All
assets must be original, licensed, or generated for this project. Do not copy
assets, UI, music, logos, or character designs from the source reel.**

## 31. MVP Acceptance Criteria

Open in browser; start a session; pig moves; cows spawn in waves and approach;
shoot and defeat cows; cows grant coins + score; hire allies; allies follow and
shoot; player HP drops when hit; game ends at 0 HP; results screen shows score /
waves / cows / time / coins / allies; result submits to back-end; leaderboard
displays stored scores; restart without page refresh.

## 32. Non-MVP Features

Multiplayer, account registration, NFTs/crypto, complex inventory, procedural
maps, multiple biomes, advanced physics, voice chat, real-money purchases,
mobile app packaging.

## 33. Suggested Implementation Milestones

1. **FE Prototype:** Next.js + render layer, arena, player movement, camera,
   cow spawning, shooting + projectile collision.
2. **Core Gameplay:** waves, score/coins, health + game over, ally hiring,
   ally follow + shoot, between-wave shop.
3. **Back-End MVP:** API server, DB schema, anonymous player, session start,
   result submission, leaderboard, config endpoint.
4. **Polish:** models/sprites, animations, sound, VFX, UI, responsive layout,
   loading screen.
5. **Validation & Deployment:** sanity checks, rate limiting, production deploy,
   monitoring, cross-browser + mobile testing.

## 34. Front-End Engineering Notes

Fixed timestep where possible; simulation state separate from React; clamp delta
time; pool enemies/projectiles/coins/effects; spatial partitioning / distance
checks for moderate counts; avoid per-frame allocations; simple steering for
enemies/allies; declarative UI separate from the engine.

## 35. Back-End Engineering Notes

Migrations for schema; env vars for secrets; server-driven balance config;
indexes on leaderboard score, player_id, created_at, mode; idempotent result
submission; configurable validation rules; log rejected/flagged results; no
real-time multiplayer infra in MVP.

## 36. Testing Requirements

- **FE:** movement, projectiles damage cows, cows damage player, wave
  progression, coin awards, ally cost scaling, upgrade purchase, game-over
  trigger, results display.
- **BE:** anonymous creation, session start, result submission, duplicate
  rejection, implausible score flagged/rejected, leaderboard sorting, auth
  required on protected endpoints.
- **Integration:** full session start→submission, submit + verify leaderboard
  update, graceful API outage handling.

## 37. Definition of Done

Playable end-to-end, deployed to a public URL, persistent leaderboard via the
back-end. Final build: stable gameplay loop, clear UI, basic A/V polish,
server-side score storage, documented setup for local dev and production.

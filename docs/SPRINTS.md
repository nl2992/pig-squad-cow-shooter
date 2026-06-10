# Sprint Plan — Pig Squad Cow Shooter

Six sprints from empty repo to deployed, leaderboard-backed MVP. Each sprint is
shippable on its own. Checkboxes are the live status — tick them as work lands.

Legend: **DoD** = Definition of Done for the sprint.

---

## Sprint 0 — Foundations & Tooling

Goal: a clean monorepo that builds and lints, with shared types in place, so all
later sprints share one source of truth for config and DTOs.

- [ ] pnpm workspace: `apps/web`, `apps/api`, `packages/shared`
- [ ] `apps/web`: Next.js + TypeScript + Tailwind + React Three Fiber + Zustand
- [ ] `apps/api`: NestJS + TypeScript skeleton, health endpoint
- [ ] `packages/shared`: `GameConfig`, API request/response DTOs, validation
      constants, base stat tables
- [ ] ESLint + Prettier + tsconfig base, shared across packages
- [ ] CI (GitHub Actions): typecheck + lint + test on PR
- [ ] `.env.example` for both apps

**DoD:** `pnpm install && pnpm -r build` succeeds; CI green; shared types
importable from both apps.

---

## Sprint 1 — Playable Core (Front-end prototype)

Maps to spec Milestone 1. Goal: you can move a pig and shoot cows.

- [ ] Fixed-timestep `GameLoop` with delta clamping
- [ ] Arena render (40×40 ground, boundary walls, basic farm props)
- [ ] Elevated chase camera (offset 0/18/14, smooth follow)
- [ ] `InputSystem`: WASD + arrows; player bounded to arena
- [ ] `PlayerSystem`: movement, stats from config
- [ ] `EnemySystem`: BasicCow spawn at edges, steer toward player, contact damage
- [ ] `ProjectileSystem`: pooled projectiles, travel, lifetime, collision
- [ ] Auto-fire at nearest enemy in range

**DoD:** player moves smoothly, cows spawn and approach, projectiles kill cows,
runs at 60 FPS desktop with ~50 entities.

---

## Sprint 2 — Core Gameplay Systems

Maps to Milestone 2. Goal: a full loop with waves, economy, allies, and shop.

- [ ] `WaveSystem`: 10-wave table, spawn intervals, wave start/clear states
- [ ] `EconomySystem`: coins + score on kill, coin pickup
- [ ] Player health, damage, game-over + victory states
- [ ] `AllySystem`: hire (50×1.35, max 8), circular formation, lerp-to-slot,
      auto-target + shoot, return to formation
- [ ] `UpgradeSystem`: damage / fire-rate / max-health / heal / ally upgrades
- [ ] Between-wave shop UI (upgrade cards w/ cost, level, disabled state)
- [ ] Gameplay HUD (health, coins, score, wave, enemies left, ally count, pause)
- [ ] Zustand `gameStatus` machine: menu→playing→waveComplete→…→gameOver/victory

**DoD:** full single-player run start→10 waves→results is playable; restart
without page refresh works. Tank/fast cows optional behind a flag.

---

## Sprint 3 — Back-End MVP

Maps to Milestone 3. Goal: persistence + leaderboard.

- [ ] PostgreSQL schema + migrations: `players`, `game_sessions`,
      `session_results`, `leaderboard_entries`, `game_configs`
- [ ] `POST /players/anonymous` (device-id hash → playerId + JWT)
- [ ] `GET /game/config` (server-driven balance)
- [ ] `POST /sessions` + `POST /sessions/:id/result`
- [ ] `GET /leaderboard` (top 100, sort: score→waves→time→earliest)
- [ ] `GET /players/me`
- [ ] JWT auth guard on protected routes
- [ ] `ApiClient` in `apps/web`; submit result + show rank on results screen
- [ ] Idempotent result submission (409 on duplicate)

**DoD:** a finished run submits, persists, and appears on the leaderboard;
config is fetched from server at boot.

---

## Sprint 4 — Polish

Maps to Milestone 4. Goal: it looks and feels like a toy-box arcade game.

- [ ] Original low-poly models/sprites: player pig, ally pig (distinct), cow,
      projectile, coin
- [ ] Animations (idle/move/hit)
- [ ] Audio: BG loop, player/ally shots, cow hit/defeat, coin, upgrade, damage,
      game-over; mute toggle + persisted volume
- [ ] VFX: muzzle flash, projectile trail, hit spark, coin pickup, wave banner,
      low-health vignette
- [ ] Screens: Main Menu, Pause, Results, Leaderboard view
- [ ] Responsive layout + loading screen
- [ ] Analytics events (game_started, wave_*, cow_defeated, ally_hired, etc.)

**DoD:** all five screens present and styled; audio + VFX wired; loads cleanly.

---

## Sprint 5 — Validation & Deployment

Maps to Milestone 5. Goal: shipped, hardened, public URL.

- [ ] Server validation rules (plausibility: time/score/kills/coins/allies),
      flag vs reject vs accept
- [ ] Rate-limit session creation + result submission
- [ ] Sanitize/profanity-filter display names
- [ ] Test suites: FE (movement, collision, waves, economy, ally scaling,
      upgrades, game-over, results) · BE (player/session/result, dup reject,
      implausible flag, leaderboard sort, auth) · integration (full run→submit)
- [ ] Deploy: FE → Vercel; API → Railway/Render/Fly; DB → Neon/Supabase
- [ ] Basic monitoring + structured logging of flagged/rejected results
- [ ] Cross-browser smoke: Chrome, Firefox, Safari, mobile

**DoD:** game playable end-to-end at a public URL with a working persistent
leaderboard; setup + deploy docs written.

---

## Cut line (NOT in MVP)

Multiplayer · accounts/registration · crypto/NFT · inventory · procedural maps ·
multiple biomes · advanced physics · voice chat · real-money purchases · mobile
app packaging. Boss cow, endless/challenge/daily-seed modes are post-MVP.

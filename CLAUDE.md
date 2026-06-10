# CLAUDE.md — Pig Squad Cow Shooter

Guidance for working in this repo. Read this before making changes.

## What this is

A browser-playable arcade shooter. You control a **pig**, hire **pig allies**,
and fight waves of **cows** with projectile weapons. Earn coins, buy upgrades,
survive 10 waves. Polished front-end, minimal production back-end, persistent
leaderboard.

Full product spec lives in [`docs/SPEC.md`](docs/SPEC.md). Sprint breakdown and
acceptance criteria live in [`docs/SPRINTS.md`](docs/SPRINTS.md). This file is
the quick-reference; the spec is the source of truth.

## Stack

- **Front-end:** Next.js + React + TypeScript, React Three Fiber (Three.js),
  Zustand for UI/session state, Tailwind CSS.
- **Back-end:** Node.js + TypeScript, NestJS (Express acceptable), PostgreSQL,
  optional Redis.
- **Auth:** anonymous guest profile + JWT by default.
- **Layout:** pnpm workspace monorepo — `apps/web`, `apps/api`,
  `packages/shared` (shared TS types + game config schema).

## Repo layout (target)

```
apps/
  web/                 # Next.js front-end + R3F game
    app/               # routes (menu, game, leaderboard)
    components/        # React UI (HUD, shop, menus)
    game/
      entities/        # PlayerPig, AllyPig, BasicCow, Projectile...
      systems/         # GameLoop, Input, Camera, Wave, Collision,
                       #   Economy, Upgrade, Audio, Player/Ally/Enemy
      ui/              # in-canvas overlays
      assets/
    state/             # Zustand stores
    lib/               # ApiClient, helpers
  api/                 # NestJS back-end
    src/
      players/ sessions/ leaderboard/ config/ validation/
    migrations/
packages/
  shared/              # GameConfig types, API DTOs, validation constants
docs/
  SPEC.md  SPRINTS.md
```

## Golden rules (engineering)

- **Simulation state is NOT React state.** Run gameplay in mutable refs / an
  ECS-style store. React only renders menus, HUD, shop, results. Never
  `setState` per frame.
- **Fixed timestep** for the game loop; clamp delta time to avoid physics jumps
  after a tab switch.
- **Pool** projectiles, enemies, coins, and hit effects. No per-frame allocation
  in hot paths. Dispose Three.js geometries/materials on teardown.
- **Server never trusts the client score.** Back-end stores session metadata and
  runs sanity checks (score/wave/duration/kills plausibility). No authoritative
  simulation in MVP.
- **Game balance is server-driven** via the `/game/config` endpoint; shared
  defaults live in `packages/shared`.
- **Original assets only.** Do not copy art, audio, UI, or character designs
  from any source reel.

## Base stats (MVP defaults — see SPEC for full tables)

| Entity     | HP  | Speed | Damage | Fire rate | Range |
|------------|-----|-------|--------|-----------|-------|
| PlayerPig  | 100 | 5     | 10     | 1.0/s     | 12    |
| AllyPig    | n/a | 4.5   | 5      | 0.75/s    | 10    |
| BasicCow   | 20  | 2.5   | 10     | 1.0/s     | melee |

Ally cost: 50 coins, ×1.35 each. Projectile: speed 15, lifetime 1.5s.
Arena: 40×40 units, player at centre.

## Workflow

- Per the user's standing preference: **commit + push to `main` after every
  fix/unit of work.** Author as Nigel, no co-authors.
- Conventional-ish commit messages (`feat:`, `fix:`, `chore:`, `docs:`).
- Keep PRs/commits scoped to one sprint task where possible.

## Status

Project is at **Sprint 0 (scaffolding)**. See [`docs/SPRINTS.md`](docs/SPRINTS.md)
for the live checklist.

# 🐷 Pig Squad Cow Shooter

A browser-playable arcade shooter. Control a pig, hire a squad of pig allies,
and blast through waves of cows. Earn coins, buy upgrades, survive, and climb
the leaderboard.

> Status: **Sprint 0 — scaffolding.** See [`docs/SPRINTS.md`](docs/SPRINTS.md).

## Gameplay loop

Move → auto-shoot cows → collect coins → hire allies & upgrade between waves →
survive 10 escalating waves → submit your score to the leaderboard.

## Tech

- **Front-end:** Next.js · React · TypeScript · React Three Fiber · Zustand · Tailwind
- **Back-end:** Node.js · NestJS · TypeScript · PostgreSQL (· Redis optional)
- **Monorepo:** pnpm workspace — `apps/web`, `apps/api`, `packages/shared`

## Docs

- [`docs/SPEC.md`](docs/SPEC.md) — full product specification (source of truth)
- [`docs/SPRINTS.md`](docs/SPRINTS.md) — six-sprint delivery plan + acceptance criteria
- [`CLAUDE.md`](CLAUDE.md) — engineering guardrails & quick reference

## Local development

```bash
pnpm install
pnpm -r build      # build all packages
pnpm --filter web dev   # run the game (once scaffolded in Sprint 0)
pnpm --filter api dev   # run the API
```

> Scaffolding lands in Sprint 0; commands above are the target workflow.

## License

MIT — see [`LICENSE`](LICENSE). All game assets are original / generated for this
project.

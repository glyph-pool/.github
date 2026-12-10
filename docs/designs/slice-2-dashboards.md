# Slice 2: real-data dashboards and separate layouts

Status: implementation plan. EGM tier: feature under the approved architecture;
design-review with the global unslop/Emil skills before the final pass.

## Product direction

Read and apply:

- `skill://unslop` — remove AI-looking UI, derive the direction from the product.
- `skill://emil-design-eng` — interaction, motion, and component polish.
- `skill://apple-design` — hierarchy, spacing, fluidity.
- `skill://break-ui` — worst-case data before calling it done.

Direction: graphite instrument panel meets a restrained pixel-game control room.
Use pixel-grid geometry, chunky stepped progress, sprite-like status marks, and
rig-console panels without turning the product into a toy. No invented screenshots,
fake game scenes, purple gradients, glows, emoji labels, or GitHub marketing.
Motion only for state changes and feedback. Landing and app must feel like one
product, not a template.

## Layout split

| Group | Path | Layout |
| --- | --- | --- |
| Marketing | `/`, `/protocol`, `/download` | `(marketing)/+layout.svelte`: public header, footer, no app sidebar |
| Auth | `/login`, `/register` | `(auth)/+layout.svelte`: centered, minimal, no app chrome |
| App | `/dashboard`, `/miners`, `/payouts`, `/ops`, `/settings` | `(app)/+layout.svelte`: sidebar, account menu, live pool status |

Route groups keep URLs unchanged. The app shell is not rendered on marketing or
auth pages. Mobile: sidebar becomes a sheet; tables become cards.

## Design system

- Install `shadcn-svelte` with Tailwind 4 (`components.json`, `$lib/utils`,
  `src/lib/components/ui/*`). Use the existing graphite/bone tokens as the
  source of truth; adapt shadcn variables to them, never the reverse.
- Components needed: button, input, label, card, badge, separator, table, tabs,
  dropdown-menu, sheet, tooltip, skeleton, alert, sonner/toast, avatar.
- Icons: Solar icon set via `@solar-icons/svelte`. Never lucide. If a needed
  glyph is missing, add a local Solar SVG wrapper; do not mix icon families.
- Typography: Space Grotesk display, Geist body, Geist Mono data/labels. Data
  uses tabular numerals; no faux-terminal body copy.
- Motion: 120–220 ms, ease-out entrances, no looping/ambient animation, honor
  reduced motion. No animated numbers.
- Accessibility: keyboard paths, focus rings, contrast, 44px touch targets on
  mobile, visible empty/loading/error states.

## Real data contracts

`pool` provides:

### `GET /v1/me/overview`

Session required. Returns the authenticated account and actual persisted
counts; no invented mining values.

```json
{
  "user": { "id": "...", "username": "...", "displayUsername": "...", "role": "user", "createdAt": "..." },
  "miner": { "displayName": "...", "createdAt": "..." },
  "miners": 0,
  "session": { "expiresAt": "..." },
  "pool": { "status": "ok", "version": "0.1.0", "environment": "production" }
}
```

### `GET /v1/admin/overview`

Admin role required (403 otherwise). Real counts and configuration state only.

```json
{
  "users": { "total": 0, "admins": 0, "banned": 0 },
  "sessions": { "active": 0 },
  "miners": { "profiles": 0 },
  "system": {
    "environment": "production",
    "version": "0.1.0",
    "uptimeSeconds": 0,
    "providerConfigured": true,
    "scorerConfigured": false,
    "turnstileConfigured": true
  },
  "recentUsers": [{ "username": "...", "role": "user", "createdAt": "...", "banned": false }]
}
```

Admin bootstrap: `ADMIN_USERNAMES` env (comma-separated) grants admin on user
creation and reconciles an existing matching user. Never hardcode an admin.

## Pages

### Landing

- Hero: what Glyph Pool is, who it is for, install command, primary CTA.
- Live pool status from `GET /v1/public/status`; unknown/offline is explicit.
- How it works: provider lifecycle, local re-score, epoch payout ledger.
- Fee/payout facts once set; if unset, say "published before launch" not a fake number.
- Miner install: `curl -fsSL https://pool.glyphq.org/install.sh | sh` (once the
  installer is published) and a link to `/download`.
- No GitHub links, repo tables, star counts, or developer vanity sections.

### Miner dashboard

- Account identity, auth session, linked miner profile, pool status.
- Empty states for mining session, hashrate, shares, credit, payouts until the
  pool exposes real state. Never show zero as if it were measured data.
- Operations quick link only for admins.

### Operations dashboard

- Admin-only. Real totals: users, admins, banned, active sessions, miner profiles.
- System configuration: provider/scorer/Turnstile configured or missing (boolean,
  never secret values).
- Recent users table; no fake charts/trends. Export/actions only when implemented.

## Acceptance

- `bun run check`, `bun run lint`, `bun run test`, `bun run build` green.
- Browser desktop and mobile pass; no overflow with long usernames/counts.
- Marketing/auth/app layouts render independently; no app sidebar on landing.
- No fake metrics, no GitHub links, no marketplace/slop tropes.
- Auth and pool API flows continue to work; same-origin `/api/*` preserved.

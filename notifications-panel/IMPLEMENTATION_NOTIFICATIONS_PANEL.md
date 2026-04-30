# Implementation plan — Smart notification preferences panel (fitness SaaS)

Living document for **what we build**, **in what order**, and **technical guardrails**. This repo is a **single-purpose frontend demo**: a notification preferences panel for a fictional fitness SaaS product. No backend, no database—dummy copy and defaults only.

---

## Product snapshot

- **Problem:** Users need one place to control how they hear about workouts, goals, billing, community activity, and wellness reminders across email, push, and in-app channels—without managing server-side accounts in this prototype.
- **Primary users:** Members of a fitness app (coaching + tracking narrative); personas can stay implicit in dummy labels.
- **MVP outcome:** A polished dark-mode UI with orange accents where users can toggle channels per notification type, mute everything at once, and see preferences restored after refresh via browser persistence.
- **Non-goals (for now):** Real auth, APIs, push/email delivery, analytics, multi-device sync, accessibility audit beyond sensible defaults, internationalization.

---

## Dummy domain content (fitness context)

Use consistent IDs and friendly labels so the nested state stays predictable:

| Notification type ID | User-facing label | Sample subtitle (optional) |
|---------------------|-------------------|----------------------------|
| `workout_reminders` | Workout reminders | Before scheduled sessions |
| `goal_progress` | Goal progress | Weekly summaries & milestones |
| `coach_messages` | Coach messages | Tips and check-ins |
| `billing_subscription` | Billing & subscription | Receipts and renewal notices |
| `community_social` | Community activity | Likes, mentions, challenges |

Minimum **five types** satisfied above; adding a sixth (e.g. `recovery_wellness`) is optional polish.

---

## Architecture

| Layer | Choice |
|-------|--------|
| **Client** | SPA (recommended: **Vite + React + TypeScript**) for fast local dev and predictable component boundaries. Vanilla or another framework is acceptable if the same state/persistence contract is preserved. |
| **API / services** | None. |
| **Data stores** | `localStorage` only (single JSON blob per agreed key). |
| **Auth** | None; no login UI required. |
| **Hosting / CI** | Optional later (e.g. static host); not required for MVP completion on localhost. |

---

## Data model & state rules

### Nested preferences object

Store **one serializable tree** (conceptually):

```ts
type ChannelKey = 'email' | 'push' | 'inApp';

type NotificationPreferences = {
  mutedAll: boolean;
  types: Record<
    NotificationTypeId,
    Record<ChannelKey, boolean>
  >;
};
```

- **`mutedAll`:** When `true`, the UI treats all channels as off for delivery semantics **or** visually disables toggles while preserving underlying per-type values (pick one behavior in implementation and document it in UI copy—recommended: preserve underlying toggles but show global “muted” banner and block effective notifications in copy only).
- **`types`:** Each notification type has **three independent booleans**; updating one channel must not flip others unless “mute all” explicitly applies.

### Persistence

- **Key:** e.g. `fitness-notification-preferences` (single repo-wide constant).
- **Serialize:** `JSON.stringify` on change (debounced ~100–250 ms acceptable).
- **Hydrate:** On app load, `JSON.parse`; if missing or invalid, seed defaults (all channels on per type, `mutedAll: false` unless product prefers stricter defaults).
- **SSR:** N/A for static SPA; guard `typeof window !== 'undefined'` if ever reused in SSR.

---

## Design system (UI)

- **Theme:** Dark mode baseline (near-black / charcoal surfaces).
- **Accent:** Bright orange for primary actions, focus rings, toggle emphasis, and key dividers—use sparingly for hierarchy.
- **Components:** Panel layout with clear sections: header (“Notifications”), optional short fitness-themed subtitle, global **Mute all** control, then a list/card per notification type with three toggles (Email / Push / In-app).
- **Responsive:** Readable on mobile width; stacked toggles or compact row per breakpoint.

---

## Step-by-step implementation plan

Use this order so persistence and layout stay stable before polish.

### Phase 1 — Scaffold

1. Initialize the SPA toolchain (e.g. `npm create vite@latest` with React + TS).
2. Add baseline tooling: ESLint + Prettier (or template defaults), `npm` scripts for `dev`, `build`, `preview`.
3. Strip boilerplate to a single route/view: **Notification preferences**.
4. Apply global styles: dark background, typography, CSS variables for orange accent and neutrals.

### Phase 2 — State shape & hooks

5. Define `NotificationTypeId`, `ChannelKey`, and `NotificationPreferences` types (and default factory).
6. Implement `useNotificationPreferences()` (or equivalent) that:
   - Holds React state initialized from defaults.
   - On mount, reads `localStorage`; merges or replaces state using validation (ignore unknown keys; clamp missing types/channels).
   - Exposes `setChannel(typeId, channel, value)`, `setMutedAll(value)`, and optionally `resetToDefaults()`.
7. Subscribe to state changes and persist with `localStorage.setItem` (handle quota errors gracefully with `console.warn`).

### Phase 3 — UI wiring

8. Build presentational rows: label + description + three toggle controls bound to nested state.
9. Implement **Mute all** control bound to `mutedAll`; align behavior with Phase 2 choice (overlay mute vs overwriting channels—document in README or inline comment once chosen).
10. Add fitness-themed dummy subtitle under the panel title for atmosphere.

### Phase 4 — Verification & polish

11. Manual QA: toggle channels independently; refresh browser; confirm hydration matches last interaction.
12. QA **Mute all**: toggle on/off; refresh; confirm persistence.
13. Corrupt `localStorage` string intentionally in DevTools; confirm app falls back to defaults without crash.
14. Light pass on focus styles and contrast using orange accent on interactive elements.

---

## Milestones

| Milestone | Goal | Exit criteria |
|-----------|------|----------------|
| M0 — Foundations | Tooling + theme shell | App runs locally; dark + orange shell renders |
| M1 — State & persistence | Nested model + `localStorage` | Preferences survive refresh; invalid storage handled |
| M2 — MVP | Full panel UX | ≥5 types; email/push/in-app per type; mute all; dummy fitness copy |

---

## Technical decisions

| Decision | Options considered | Choice | Date |
|----------|-------------------|--------|------|
| Framework | Vite+React, CRA, vanilla | **Vite + React + TS** (recommended) | 2026-04-30 |
| Persistence | `localStorage` vs `sessionStorage` | **`localStorage`** (survive refresh) | 2026-04-30 |
| Mute-all semantics | Hide toggles vs preserve values | **Preserve values; global mute flag** (recommended—restores intent after unmute) | 2026-04-30 |

---

## Risks & open questions

- **`localStorage` quota:** Rare for this payload; catch errors when saving.
- **Mute-all UX:** Ensure users understand whether per-type toggles are dormant vs erased—prefer clear helper text under **Mute all**.
- Optional follow-up (new issue): export/import JSON for preferences demo.

---

## References

- Repository: https://github.com/aaronjorgreen/notifications-panel
- Issues workflow: see `GITHUB_ISSUES_GUIDE.md`

---

*Implementation begins after tracking issue is filed; PRs should reference the GitHub issue per `GITHUB_ISSUES_GUIDE.md`.*

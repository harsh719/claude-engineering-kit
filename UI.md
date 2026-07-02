# UI.md — Frontend Architecture

> The UI renders state and captures intent. It holds no business logic. A screen can look perfect and still be wrong if it's deriving truth it shouldn't own.

---

## Core rules

- **No business logic in the UI.** Rules that can change an outcome live in the Domain, exposed via the API (`ARCHITECTURE.md`). The UI displays results and sends intent.
- **Server owns truth; client owns presentation.** Don't recompute authoritative values (totals, permissions, prices) on the client. Fetch them.
- **One source of state per concern.** Server state (from the API) and UI state (open/closed, hovered) are different things — don't tangle them. Cache server state through a dedicated data layer.

---

## Component architecture

- **Composition over duplication.** Shared UI lives in one reusable component with a clear prop contract — no copy-pasted variants that drift.
- **Presentational vs. container split.** Presentational components take data and render; container/logic components fetch and coordinate. Keep rendering pure and predictable.
- **A design system / component library** is the single source of visual truth: tokens (color, spacing, type), primitives (button, input, modal), and patterns. Don't reinvent a button per feature. If one exists and is frozen, *reuse the design language — don't redesign.*
- **Contained state.** Lift state only as far as it needs to go. Global state is for genuinely global concerns, not convenience.

---

## Every screen answers a question

Product-grade UI (see `PRODUCT.md`):

- **Every screen answers a user question.** If you can't say what question it answers, it shouldn't exist.
- **Empty states explain the reason and the next action** — not a blank box. ("No campaigns yet — create your first" beats emptiness.)
- **Loading states** are explicit and don't cause layout shift.
- **Error states are honest about *why*** and offer a way forward, never a dead end or a generic "something went wrong" with no recourse.
- **Optimistic updates** only when you can reconcile/rollback on failure.

---

## Performance (`PERFORMANCE.md`)

- Code-split by route; lazy-load heavy/below-the-fold components.
- Minimize and defer JavaScript; avoid shipping the whole app for one page.
- Memoize expensive derived values; avoid needless re-renders and layout thrash.
- Size and optimize images/assets; use modern formats.

---

## Accessibility & correctness

- Semantic HTML first; ARIA only to fill gaps.
- Keyboard navigable; visible focus; sufficient contrast.
- Forms: label every input, validate inline, and surface server validation errors clearly.
- Respect reduced-motion and other user preferences.

---

## Multi-tenant UI

- The UI never assumes a single tenant; tenant context is explicit and every request carries it.
- Never cache one tenant's data where another could read it (`SECURITY.md`).

---

## Before you ship UI

- [ ] No business logic or authoritative computation in the client.
- [ ] Reuses design-system components; no drifted duplicates.
- [ ] Empty, loading, and error states are designed and honest.
- [ ] The screen clearly answers a user question.
- [ ] Accessible (keyboard, contrast, labels).
- [ ] Performance budget respected (bundle, render).

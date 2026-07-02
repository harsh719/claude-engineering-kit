# PRODUCT.md — Product Design Principles

> Hard-won product lessons that apply to every SaaS. Engineering excellence is wasted if the product confuses the user or the model of the domain is muddled. These principles keep the *product* as clean as the code.

---

## Model the domain cleanly

- **Separate state from classification.** *Where* an entity is in its lifecycle (state) is not the same as *what kind* of entity it is (classification). Don't overload one field to mean both. (`ARCHITECTURE.md` §3)
- **Separate lifecycle from messaging.** What has happened to an entity over time (its timeline) is distinct from the current message/state you show. Keep the history append-only.
- **One entity owns one responsibility.** When an entity starts doing three jobs, split it. Tangled entities produce tangled screens.
- **Name things as the user thinks of them.** The domain model and the UI vocabulary should match the customer's mental model, not the database's convenience.

---

## Respect the user's intent

- **Every screen answers a user question.** If you can't state the question, cut the screen. (`UI.md`)
- **Empty states explain the reason and the next step** — never a blank void. An empty state is a teaching moment.
- **Error states are honest and actionable.** Say what went wrong and what to do, not "something went wrong."
- **The customer workflow matters more than the individual screen.** A collection of perfect screens that don't connect into a completable job is a broken product. Design and QA the whole workflow (`AUDIT.md` layer 8).

---

## AI in the product (`AI.md`)

- **AI recommends, never silently mutates.** Users must trust that the system won't change their data behind their back. Surface suggestions; let humans confirm — or make autonomy explicit and reversible.
- **Show the reasoning.** When AI suggests something, let the user see why. Trust comes from transparency.
- **Confidence is part of the UX.** A low-confidence guess presented as certainty erodes trust fast.

---

## Trust is the real product

- **Correctness over cleverness.** A number the user can trust beats a beautiful dashboard they can't.
- **Predictability.** The product behaves the same way every time. Surprises — even pleasant-looking ones — cost trust.
- **Reversibility.** Let users undo. A product you can't undo in is a product people use timidly.
- **Honesty in metrics.** Report what actually happened. A vanity metric that misleads is worse than no metric.

---

## Build the right amount

- **Solve the user's job, not every imaginable job.** Scope to the outcome; resist speculative features that add surface area and bugs.
- **Every feature is a maintenance liability forever.** The cheapest feature is the one you didn't need to build.
- **Ship, observe, learn.** Instrument the outcome (`IMPLEMENTATION.md` stage 11) and let real usage — not opinion — drive the next iteration.

---

## Before you call a feature "product-ready"

- [ ] The domain model separates state, classification, and lifecycle.
- [ ] Each new screen answers a clear user question.
- [ ] Empty, error, and loading states are honest and actionable.
- [ ] The whole customer workflow completes, not just individual screens.
- [ ] AI (if any) recommends transparently; it doesn't silently mutate.
- [ ] Metrics reported are honest and the success metric is instrumented.

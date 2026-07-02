# BUGS.md — Root-Cause Methodology

> Read this before fixing anything. A patch that hides a symptom is a future incident with interest. Every bug is an opportunity to make its entire class impossible.

---

## The rules

1. **Never patch symptoms.** Find *why* the wrong value/behavior exists, not just where it shows up.
2. **Always find the canonical owner** (`ARCHITECTURE.md`). The fix belongs in the one place that owns the concept — not near the symptom.
3. **Audit before fixing** (`AUDIT.md`). Trace bottom-up: DB → logic → owner → API → UI. Fix at the origin layer, not the visible layer.
4. **Delete duplicate logic** you find along the way. The duplicate is often *why* the bug exists — two owners diverged.
5. **Never introduce a second owner** to fix a bug. That trades one bug for a whole future class of them.
6. **Every bug ends in a regression test** (`TESTING.md`) that fails before the fix and passes after.
7. **Make the class impossible where you can.** Prefer a fix that prevents the *kind* of bug — a constraint, a type, an invariant, a single owner — over one that fixes this instance only.

---

## The process

```
Reproduce → Isolate → Root cause → Fix at the owner → Regression test → Prevent the class → Verify in the real workflow
```

1. **Reproduce reliably.** If you can't reproduce it, you can't confirm you fixed it. Capture the exact inputs, tenant, and state.
2. **Isolate the layer.** Use the audit path to find where truth first goes wrong — DB? owner? API? UI? The symptom's layer is rarely the cause's layer.
3. **Find the root cause.** Ask "why" until you reach the actual defect, not a proximate one. "The number is wrong" → "because it's computed twice" → "because there are two owners" → root cause: duplicate ownership.
4. **Fix at the canonical owner.** One place. Remove the duplicate that caused the divergence.
5. **Write the regression test.** It must fail on the old code and pass on the new. Place it to cover the class, not just the instance.
6. **Prevent the class.** Can a constraint, type, single-owner refactor, or invariant make this impossible to reintroduce? Do that.
7. **Verify in the real workflow.** Confirm through the actual UI/customer path, not just the unit test (`AUDIT.md` layer 8).

---

## Anti-patterns (do not do these)

- **The band-aid:** clamping/formatting the symptom in the UI while the wrong value still lives in the DB.
- **The second owner:** adding a new place that "corrects" the value instead of fixing the one place that produces it.
- **The silent catch:** swallowing an error so the symptom disappears while the cause festers.
- **The special case:** an `if (thisOneCustomer)` branch instead of fixing the general rule.
- **The no-test fix:** "it works now" without a test — guaranteeing it breaks again later.

---

## After the fix

- Note the root cause and the class-prevention in the PR.
- If the bug revealed a gap in the process, **update this kit** so the whole class is prevented across every future product — not just patched here (`README.md`, feedback loop).

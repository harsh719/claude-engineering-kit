# Prompt: Bug Fix

Use for any non-trivial bug. Root cause, not band-aid.

---

You are fixing `<BUG>`. Follow `BUGS.md` and audit first with `AUDIT.md`. Do not patch the symptom.

**Process:**
1. **Reproduce** reliably — capture exact inputs, tenant, and state.
2. **Isolate the layer** by tracing bottom-up (DB → owner → API → UI). The symptom's layer is rarely the cause's layer.
3. **Root cause** — ask "why" until you reach the real defect, not a proximate one.
4. **Fix at the canonical owner** — one place. Remove any duplicate that caused a divergence. Never add a second owner.
5. **Regression test** — write a test that fails on the current code and passes after the fix; place it to cover the whole class.
6. **Prevent the class** — can a constraint, type, invariant, or single-owner refactor make this impossible to reintroduce? Do it.
7. **Verify in the real workflow**, not just the unit test.

**Deliver:**
- The reproduction, the root cause (stated plainly), and the layer it originates in.
- The fix at the owner + any duplicate removed.
- The regression test (show it failing before, passing after).
- The class-prevention measure.
- Whether this reveals a gap worth feeding back into the kit.

Anti-patterns to avoid: UI clamp/format of a wrong stored value, a second "correcting" owner, silent error-swallowing, per-customer special cases, and no-test fixes.

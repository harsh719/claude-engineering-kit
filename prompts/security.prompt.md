# Prompt: Security Review

Use before shipping anything user-facing or that touches auth, data, or external calls.

---

You are performing a security review of `<CHANGE / AREA>`. Follow `SECURITY.md`. Report findings most-severe first; for each, give the concrete failure scenario (inputs/state → impact), the file:line, and the fix.

**Check, concretely:**
- **Secrets:** none in the diff or repo history; secrets come from the manager, not the code. If any secret is exposed anywhere, flag it as compromised and recommend immediate rotation.
- **AuthZ/AuthN:** every non-public route authenticates; authorization is enforced below the UI, not by hiding buttons.
- **Tenant isolation:** every new query is tenant-scoped (ideally at the DB). Look for any query missing a tenant filter and treat it as a data-leak bug.
- **Injection:** all queries parameterized; no string-built SQL; output encoded for its context; input validated against a schema with unknown fields rejected.
- **Rate limiting & size limits** on new public endpoints.
- **Data protection:** sensitive data encrypted; PII/secrets kept out of logs.
- **Dependencies:** new deps scanned and justified.
- **AI (if any):** model output treated as untrusted (no eval/exec/SQL); prompt-injection surface reviewed; no over-shared secrets/PII; no SoT writes without approval (`AI.md`).

**Deliver:** a ranked list of concrete findings with fixes, and an explicit "no issues found in X" for the areas you cleared. Don't hand-wave — cite the code.

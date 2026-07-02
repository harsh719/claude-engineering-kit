# SECURITY.md — Security Checklist & Defaults

> Security is a default, not a phase. Most breaches are boring: a missing tenant scope, a leaked secret, an unvalidated input. Close the boring holes first.

---

## Secrets

- **Never commit secrets.** No API keys, tokens, passwords, or connection strings in the repo — not even "temporarily."
- Secrets live in a secret manager / environment, injected at runtime. The repo holds *names*, never values.
- **If a secret is ever exposed** (pasted in chat, committed, logged), treat it as compromised: **rotate it immediately**, then investigate. Rotation first, forensics second.
- `.gitignore` covers `.env`, credentials, key files. Add a secret-scanning pre-commit hook.

## AuthN & AuthZ

- Authenticate every request that isn't explicitly public.
- **Authorize at the lowest layer**, not just in the UI. Hiding a button is not access control.
- Enforce **tenant isolation on every query** — ideally at the database (row-level security) so a forgotten `WHERE tenant_id = ?` can't leak data (`ARCHITECTURE.md` §7).
- Principle of least privilege for users, services, and database roles.
- Sessions/tokens expire, rotate, and can be revoked.

## Input & output

- **Validate all input** at the API boundary against an explicit schema. Reject unknown fields.
- **Parameterize all queries.** Never build SQL by string concatenation (`DATABASE.md`).
- **Encode output** to the context (HTML, URL, shell, SQL) to prevent injection/XSS.
- Enforce size and rate limits on every public endpoint.

## Data protection

- Encrypt in transit (TLS everywhere) and at rest for sensitive data.
- Minimize what you store; you can't leak what you don't hold. Especially PII.
- Mask/redact secrets and PII in logs. Logs are a common leak path.
- Have a data-retention and deletion policy; honor deletion requests.

## Dependencies & supply chain

- Pin dependency versions; review lockfile changes.
- Run automated dependency vulnerability scanning in CI.
- Prefer fewer, well-maintained dependencies over many unmaintained ones.

## AI-specific (see `AI.md`)

- Treat model input/output as untrusted. Never `eval` model output or run it as code/SQL unsandboxed.
- Guard against prompt injection when model context includes user or third-party content.
- AI never writes to source-of-truth fields without an approval path.
- Don't send secrets or PII to third-party model providers beyond what's necessary and disclosed.

## Observability & response

- Log auth events, access-control denials, and admin actions (audit trail).
- Alert on anomalies: spikes in 401/403, unusual data-export volume, new-region logins.
- Have a written incident response: detect → contain → rotate → eradicate → recover → learn.

---

## The pre-ship security checklist

- [ ] No secret in the diff or repo history.
- [ ] Every new query is tenant-scoped and parameterized.
- [ ] Every new endpoint authenticates, authorizes, validates input, and rate-limits.
- [ ] Output is encoded for its context.
- [ ] New dependencies scanned and justified.
- [ ] Sensitive data encrypted and kept out of logs.
- [ ] AI writes (if any) go through an approval path.

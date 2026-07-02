# AI.md — AI Integration Standards

> Nearly every product now embeds AI. AI is powerful and non-deterministic — which makes discipline more important, not less. The governing rule: **AI recommends; it does not silently mutate source-of-truth state.**

---

## The prime directive

AI outputs are **suggestions** until a human or an explicitly-configured autonomous policy approves them. AI never writes directly to authoritative business fields (status, price, ownership, money) without an approval path. A model being confident is not the same as it being right.

---

## Structured, inspectable output

Every AI decision returns a structured object, not just prose, so it can be validated, logged, and audited:

```
{
  "intent":          "...",   // what the user/entity is trying to do
  "sentiment":       "...",   // if relevant
  "confidence":      0.0-1.0, // how sure the model is
  "reasoning":       "...",   // why — for audit and debugging
  "suggested_action":"..."    // what it proposes (never auto-applied to SoT)
}
```

- **Validate the shape** (schema) before trusting it. Reject/retry on malformed output.
- **Store the reasoning and confidence** with the suggestion for audit.
- **Confidence gates behavior:** low confidence → ask a human / do nothing; high confidence → suggest; autonomy only where explicitly configured with a safe, reversible action space.

---

## Separation of concerns (`PRODUCT.md`)

- **Separate AI classification from business state.** The model may say "this lead looks like enterprise"; that's a *suggestion field*, not a mutation of the lead's owned state.
- **Separate lifecycle from messaging.** AI can draft; the system records what was actually sent.
- The canonical owner still owns the write. AI proposes to the owner; the owner enforces the rules (`ARCHITECTURE.md`).

---

## Safety & security (`SECURITY.md`)

- **Treat model output as untrusted input.** Never `eval` it, run it as code, or execute it as SQL/shell unsandboxed.
- **Guard against prompt injection** whenever the prompt includes user or third-party content. Untrusted content cannot be allowed to override system instructions or trigger privileged actions.
- **Don't leak secrets/PII** to providers beyond what's necessary and disclosed. Minimize and redact context.
- **Tenant isolation applies to AI too:** one tenant's data never leaks into another's prompt, cache, or fine-tune.

---

## Reliability & cost

- **Handle non-determinism:** the same input may yield different output. Design flows that tolerate variation; don't assert on exact strings.
- **Timeouts, retries with backoff, and fallbacks** for provider calls (`SCALABILITY.md`). A provider outage must degrade gracefully, not take the product down.
- **Idempotency** for AI actions that mutate anything, so a retry doesn't double-apply.
- **Budget and observe cost/latency** per feature and per tenant. Log token usage. Cache stable results.
- **Pick the right model for the job** and keep the choice swappable behind an interface — providers and model versions change.

---

## Evaluation

- Maintain an **eval set** for AI features — representative inputs with expected properties — and run it when you change prompts or models. Prompt/model changes are code changes; they need regression coverage (`TESTING.md`).
- Track quality in production (thumbs, correction rates, override rates) and feed it back.

---

## Before you ship an AI feature

- [ ] Output is structured, schema-validated, and logged with reasoning + confidence.
- [ ] No write to source-of-truth state without an approval path.
- [ ] Prompt-injection surface reviewed; untrusted content can't escalate.
- [ ] No secrets/PII over-shared; tenant isolation preserved.
- [ ] Timeouts, retries, fallback, and idempotency in place.
- [ ] Cost/latency observable and budgeted.
- [ ] Eval set exists and passes.

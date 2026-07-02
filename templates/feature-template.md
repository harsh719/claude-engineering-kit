# Feature: <name>

> One feature = one doc. Fill it as the feature moves through `IMPLEMENTATION.md`. Delete nothing until the feature is live and monitored.

## 1. Requirement
- **User outcome:** <the job this enables, as a user outcome not a UI request>
- **Acceptance criteria:**
  - [ ] <criterion>
  - [ ] <criterion>
- **Success metric:** <the number that proves it worked, and where it's measured>
- **Out of scope:** <what this explicitly does not do>

## 2. Architecture
- **Canonical owner:** <existing owner, or "NEW — needs ADR + sign-off">
- **Layer(s) touched:** <UI / API / Services / Domain / Infrastructure / DB>
- **Seam / contract:** <inputs → outputs; the interface being added/changed>
- **Sync or event-driven:** <choice + why>
- **Data model change:** <additive migration sketch>
- **Feature flag:** <name + launch plan>

## 3. Audit (before building)
- **Existing path traced (DB→UI):** <notes>
- **Duplicates found:** <logic / SQL / second owners — with a plan for each>
- **Origin layer for any related bug:** <>

## 4. Implementation notes
- **Logic placed in:** <the canonical owner path>
- **Duplicates deleted/consolidated:** <what>
- **Observability added:** <logs/metrics>

## 5. Tests
- [ ] Unit (domain rules + edges)
- [ ] Integration (the seam)
- [ ] E2E (customer workflow)
- [ ] Regression test (if fixing a bug) — fails before, passes after
- [ ] Tenant-isolation test (if applicable)

## 6. QA (`CHECKLISTS/staging.md`)
- [ ] Whole workflow completes through the real UI
- [ ] Empty / error / loading states honest
- [ ] Performance within budget on prod-like data
- [ ] Sign-off: <who / when>

## 7. Release (`RELEASE.md`)
- **Rollback plan:** <command/steps>
- **Rollback triggers:** <thresholds>
- [ ] Deployed (tagged commit): <tag>
- [ ] Smoke test passed
- [ ] Monitored through rollback window
- [ ] Flag ramped to: <state>

## 8. Result
- **Did the success metric move?** <yes/no + data>
- **Lesson fed back into the kit?** <what, or "n/a">

# REVAMP.md

<!-- Task spec for the redesign. Delete this file (or archive it) when the revamp is merged. -->

## 1. Purpose and invariants
**Purpose (unchanged):** <what the app does, in 2-3 sentences>

**Must stay the same:**
- <public routes / API contracts>
- <data formats, database schema, stored user data>
- <core user-facing behavior>

## 2. Target design
<Describe the desired end state: architecture, module boundaries, main abstractions. A short diagram or file tree is fine.>

Key decisions and why:
- <decision>: <reason>
- <decision>: <reason>

## 3. Non-goals
- <things the agent must not change or invent>
- <features explicitly out of scope>

## 4. Changes
<!-- Ordered by dependency: foundations first, cosmetic last. Mark batchable ones. -->

### C01: <short title>
- **Depends on:** none
- **What:** <1-3 sentences describing the change>
- **Why:** <motivation, so the agent can make good judgment calls>
- **Touches:** <files or modules>
- **Acceptance criteria:**
  - [ ] <observable, checkable outcome>
  - [ ] <existing tests still pass / new test covers X>
- **Constraints:** <anything to avoid>

### C02: <short title>
- **Depends on:** C01
- **What:**
- **Why:**
- **Touches:**
- **Acceptance criteria:**
  - [ ]
- **Constraints:**

<!-- Copy the block for C03 ... C20. Low-risk mechanical changes (renames, moves) can be marked [batchable]. -->

## 5. Verification
- Run the app: `<command>`
- Run tests: `<command>`
- Manual smoke check: <the 3-5 things to click or call to confirm the app still works>

## 6. Status log
<!-- Update after each change. Record decisions so a fresh session has context. -->

| Change | Status | Commit | Notes |
|--------|--------|--------|-------|
| C01 | todo | | |
| C02 | todo | | |

**Decisions made along the way:**
- <date>: <decision and reason>

## 7. How to use this file (instructions for the agent)
- You are assigned one change (or batch) at a time. Do only that.
- Check its acceptance criteria before finishing; report which are met.
- Do not edit sections 1-4 yourself; propose changes and ask.
- After finishing, update the status log row and add any decisions to the list above.

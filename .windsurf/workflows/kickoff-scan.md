---
description: Initialize a new feature/system with requirements and a /scan-compatible roadmap
auto_execution_mode: 1
---

# /init-scan-system Workflow

Use this workflow when you are starting a **new system or feature** and you want:
- A clear **purpose and initial requirements** document.
- A **roadmap of small increments**, each one usable with `/scan`.
- To work incrementally during the week using `/scan`, `/design` and `/ship`.

---

## 1. Capture purpose and context

1. Ask the user:
   - What problem is this system or feature solving?
   - Who are the main actors (roles)?
   - What are the key outcomes or decisions they expect?
   - Are there any hard constraints? (tech, time, UX, security, integration, etc.)

2. Summarize in 3–7 bullet points:
   - **Objective** (one clear sentence).
   - **Actors**.
   - **Key flows** (very high level).
   - **Constraints**.

3. Confirm the summary with the user and adjust if needed.

Result: a short, shared understanding of *why* this system exists.

---

## 2. Create initial requirements document

1. Choose a name for the system/feature in **kebab-case**, e.g.:
   - `user-consent-sessions`
   - `team-notifications`
   - `payment-approvals`

2. Create (or help the user create) a requirements file, for example:
   - `docs/requirements/[system-name].md`

3. Populate it with sections like:

   ```markdown
   # [System Name] – Requirements

   ## 1. Overview
   - Objective
   - Context and constraints

   ## 2. Actors
   - Roles and their responsibilities

   ## 3. Main Flows
   - High-level description of the key flows (no implementation details)

   ## 4. States and Lifecycle (if applicable)
   - Core entities and their states (e.g. draft/open/closed)

   ## 5. Data model (Conceptual)
   - Key entities and their main fields (TypeScript interfaces or pseudo-code)

   ## 6. UI Requirements
   - Main screens/views
   - Components to use (e.g. shadcn/ui)

   ## 7. Non-Functional Requirements
   - Performance, security, constraints, etc.
   ```

4. Keep the first version **short and clear**. This is a living document that can grow.

---

## 3. Define an incremental roadmap (for /scan)

1. With the user, identify **small deliverable steps** (increments) that move the system forward.

2. For each increment, define:
   - A **Feature Name** in kebab-case for `/scan` (e.g. `system-core-setup`, `system-create-entity`).
   - A short **Goal** (1–2 sentences).
   - A minimal **Scope** (what is in, what is out).

3. Create a roadmap file, for example:
   - `docs/requirements/[system-name]-roadmap.md`

4. Fill it with sections like:

   ```markdown
   # [System Name] – Incremental Roadmap

   This roadmap is designed to work with the `/scan` workflow.

   For each increment:
   - Use `/scan [feature-name]` with the **Feature Name** below.
   - During `/scan`, focus only on that increment.

   ---

   ## Increment 1 – [Short title]

   **Feature Name (for /scan):** `[feature-name-1]`

   **Goal:**
   - [One-line goal]

   **Scope:**
   - [1–4 bullets of what is included]

   Suggested command:
   - `/scan [feature-name-1]`

   ---

   ## Increment 2 – [Short title]

   **Feature Name (for /scan):** `[feature-name-2]`
   ...
   ```

5. Aim for **5–9 increments**, each small enough to complete in a few focused sessions.

---

## 4. Explain how to use /scan with the roadmap

Add a "How to work with this roadmap" section in the roadmap file:

```markdown
## How to work with this roadmap

1. Pick one increment you want to work on.
2. Run `/scan [feature-name]` using the Feature Name above.
3. During `/scan`, focus on:
   - Current objective for that increment.
   - 3–5 key files that will be affected.
   - A simple UI sketch or architecture sketch.
4. After the scan:
   - If the increment is simple → go directly to `/ship` for implementation.
   - If it is more complex → run `/design` to explore options first.
5. Repeat for the next increment when you are ready.
```

Make sure the user understands that:
- `/scan` is for **quick analysis and scoping**.
- `/design` is for **exploring solutions and tradeoffs**.
- `/ship` is for **implementation and finishing touches**.

---

## 5. Optional: link requirements and roadmap

If helpful, update the main requirements document to include a pointer to the roadmap:

- Add a section like:

  ```markdown
  ## Roadmap

  See `[system-name]-roadmap.md` for the incremental implementation plan.
  ```

This keeps requirements (what the system should do) and roadmap (how we will deliver it) connected but separate.

---

## 6. When this workflow is done

After running `/init-scan-system` for a new system:

- You should have:
  - A clear **requirements file** for the system.
  - An **incremental roadmap** with `/scan`-ready feature names.
- You can then:
  - Use `/scan [feature-name]` to tackle increments one by one during the week.
  - Use `/design` and `/ship` on top of each increment as needed.

This workflow is mainly for **project kick-off**. Once the system is established and the roadmap is in place, you may not need `/init-scan-system` again for that project, but you can reuse it when starting new systems.
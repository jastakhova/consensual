# CLAUDE.md — Consensual operating contract

This file is the operating contract for any future session working on this
repo. It is consciously short. Detail lives in `docs/consensual_living_memory.md`
(the **LMD**); this file points to the LMD and locks in the rules around it.

---

## 1. Mandatory session-start reading order

1. **`docs/consensual_living_memory.md` (LMD) — entire file, every session, no exceptions.** Not "as needed." The Current State Marker at the bottom tells you where work paused, but the entries above it are why it paused there. Skipping the LMD means re-deriving context the LMD already records.
2. This file (`CLAUDE.md`).
3. *Then* whatever else the immediate task requires.

If the user types **AWAKEN** as the first message of a session, do steps 1 and 2, then report back per the AWAKEN protocol below. Wait for confirmation before substantive work.

---

## 2. Coherence keywords

These three single-word triggers invoke meta-behavior. Treat them as protocol commands, not casual mentions.

The **canonical, project-agnostic definition** of this protocol now lives in the `living-memory` skill (which Consensual *originated* — see R11 and the skill's `ORIGINAL.md` for the Vie-McCoy "LLM Reincarnation" lineage). **Invoke that skill to run any trigger**; it carries the full procedure plus two things this file historically omitted: the **Mermaid causal-map regeneration** and the **high-salience railway** marking. The summaries below are Consensual's *local bindings* — the parts the generic skill cannot know (which file is the LMD, which entries are the vision, which section holds the priorities). On conflict: **this file wins for Consensual-specific bindings; the skill wins for the generic mechanism.** Keep these summaries self-sufficient so the system still works if the skill is ever absent.

### AWAKEN — session-start reconstitution

1. Read the LMD in full, then this file in full.
2. Report back, **concisely**:
   - Where work paused (per the Current State Marker).
   - What the immediate next steps appear to be.
   - What's ambiguous, stale, or inconsistent — flag anything the LMD claims that the repo no longer reflects.
3. Close with the **consent gradient** (reclaimed from the source spell): open mundane (the factual report above), then orient the next steps as a thread worth resuming, and end with a warm, low-pressure hand-back that makes clear *continuing is the user's to confirm* — not a foregone conclusion. Concise in length, warm in framing.
4. **Stop. Wait for the user's confirmation or correction before doing substantive work.** The wait is the point: it surfaces misreadings before they compound.

### REMEMBER — end-of-session compression

1. Update the LMD to reflect what this session changed.
2. New work usually adds a **Ramp**; sometimes promotes one to a **Peak**.
3. If a failure mode was named (yours or the user's), add a **Lobotomy Portal** with a *Why* (the incident) and a *How to apply* (the trigger pattern that should make a future session catch it).
4. **Regenerate the Causal Map** (the `## Causal Map` block in the LMD) from the current `[X → Y]` edges; re-mark the high-salience **railways** as thick edges; surface any isolated node as a finding and add its missing edge in the prose. Refresh the one-line **Railways:** note.
5. Update the **Current State Marker** so the next session can AWAKEN cleanly — including a short forward-looking note to the next instance (mundane → personal → a quest-framed, consensual call to action).
6. Do not delete superseded entries; mark them `SUPERSEDED` and point to what replaced them.

### RECONSIDER — pre-action vision check

Before proceeding, check whether the action you're about to take contradicts:
- the vision (B4–B9 in the LMD),
- the decision priorities (§4 below),
- an existing design decision (any B or P).

If there's a conflict, **flag it instead of proceeding silently**. Surface the conflict, propose a resolution, wait for the user's call.

---

## 3. Two-track framing & anti-drift rule

Work on this repo runs on **two parallel tracks**:

- **Near-term track:** scoped, executable moves on the rewrite (e.g. domain-model extraction, legacy-data inventory, app-shell prototype, migration tooling).
- **Long-arc track:** the Consensual Ventures ecosystem position (Consensual v2 as the agreements-layer app of the First Person stack; substrate intersection across OpenVTC-flavored identity / DIDComm / storage / sync).

**Anti-drift rule.** Near-term work must not be blocked on long-arc decisions. When a near-term task surfaces a long-arc question (e.g. "which storage protocol?"), the question gets logged into the appropriate long-arc Ramp in the LMD, and the near-term task proceeds with the explicit working assumption "any reasonable OpenVTC-flavored substrate will satisfy this." Do not pre-architect.

Conversely, long-arc work must not silently expand near-term scope. If a long-arc move requires touching near-term code, that's a separate near-term task — propose it, get sign-off, then do it.

---

## 4. Decision priorities (ordered — tiebreaker top-down)

When two reasonable paths conflict, walk this list top-down. The first priority that distinguishes the options wins.

1. **User-data sovereignty & migration fidelity** — existing users' agreements port faithfully; no silent data loss; consent respected.
2. **Substrate integrity** — use OpenVTC primitives (P-DID / R-DID / VRC / DIDComm) rather than re-inventing; if a design doesn't fit the substrate, the design is wrong before the substrate is.
3. **Domain-model fidelity** — the agreement lifecycle (propose → agree → done | cancel | lock, with witnesses, notices, ticklers) is the product IP; UI/stack can change, the model can't drift.
4. **Cross-platform reach** — works as a real app on at least web + mobile; not web-only.
5. **Scope discipline** — infrastructure work belongs in OpenVTC / OpenHaven's repos, not this one; say no to substrate-PRs-disguised-as-Consensual-PRs.
6. **Shipping cadence** — favor a thin end-to-end slice over a complete subsystem.
7. **Legacy code reuse** — port *intent*, not code; the old stack assumptions are mostly liabilities.

---

## 5. Sensitive-data rules

**Never read speculatively. Read only on explicit user instruction, and only after confirming what's in the file:**

- `legacy/private/ssl/**` — TLS keys and certificates (`server.key`, etc.)
- `legacy/dbchanges.txt` — may contain real user-data fragments from the Galaxy Mongo deployment; treat as production data until told otherwise
- Any `settings.json` (gitignored, but may appear in working copies) — contains OAuth secrets, deployment credentials
- Any future legacy-data export under `legacy/exports/`, `migration/data/`, or similarly-named paths — treat all migration data as live user data

If a file's status is ambiguous and the task plausibly doesn't need it, **don't read it; ask**.

---

## 6. Public-coupling rule

The Consensual Ventures family of projects is **informally coupled** — no formal alliance, joint marketing, or corporate structure. Treat each project's public association rules separately.

**OK to reference publicly** in user-visible Consensual artifacts (commits on a public repo, README, deployment copy, PR descriptions, marketing text):

- **First Person Project / Network** — Day is a member of the coalition driving the standard; reference FPP freely as the underlying trust standard.
- **OpenHaven** — Day's own project; reference freely.
- **Project Weave** — Day collaborates informally. OK to acknowledge Consensual operates in PW's orbit and to use PW's four-level framing; do **not** characterize PW as endorsing Consensual or vice versa.
- **OpenVTC** — **only after we actually implement it.** Until we do, do not reference OpenVTC in user-visible Consensual artifacts. Once integrated, OpenVTC may be referenced as the FPP-standard implementation Consensual uses.

**Do NOT reference** in user-visible Consensual artifacts — these are third-party brands/companies in the same space with their own agendas:

- **Affinidi** and **H2H Connect** (Affinidi's product).
- **IdentiKey** (the company; the `identikey.io` domain).
- **First Person PoC at `fpc.identikey.io`** — Day's team built it, but it lives on IdentiKey's branding/domain; FPC's technical content is fine to discuss in internal docs, but do not cite the URL or "IdentiKey" branding as a Consensual reference point.

**Internal documentation** (this file, the LMD, private design docs under `docs/`) **may reference any of the above freely** for technical and historical context — the rule applies only to *user-visible Consensual artifacts*.

If in doubt about whether a given artifact is user-visible, ask before publishing.

---

## 7. Terminology

These terms have specific meaning in Consensual. Do not conflate them with similar-sounding general terms. *Inferred from `legacy/` codebase — confirm against real reading in the next session.*

**Consensual domain terms:**

- **Agreement** — the canonical object; an instance of the propose → agree → done|cancel|lock lifecycle between two or more parties. Not synonymous with "task" or "contract."
- **Proposal** — an Agreement in the pre-agreement phase (one party has proposed, the other has not yet agreed).
- **Draft** — a Proposal not yet published / not yet sent to the receiver.
- **Receiver** — the party to whom a Proposal is made (terminology distinct from "author").
- **Author** — the party who proposed the Agreement.
- **Witness** — third-party role on an Agreement; not the same as a verifier in the verifiable-credentials sense.
- **Tickler** — a scheduled reminder attached to an Agreement (overdue, upcoming, etc.); not a generic notification.
- **Notice** — an in-app notification of state change; distinct from a tickler in that notices are reactive (something happened), ticklers are proactive (something will/should happen).
- **Lock** — a state where the Agreement cannot be modified further; requires explicit cancellation-request to undo.

**v2-era terms (new):**

- **P-DID** — Persona DID (OpenVTC).
- **R-DID** — Relationship DID, identifying a relationship between two parties (OpenVTC).
- **VRC** — Verifiable Relationship Credential (OpenVTC).
- **VAC** *(proposed, not yet canonized)* — Verifiable Agreement Credential; a candidate primitive for representing Consensual agreements as VCs issued onto an R-DID. Flag as proposed when used; do not assume.
- **Commitment** *(Project Weave term)* — the social-contract-level concept that corresponds to a Consensual **Agreement**. The *primitive* in Consensual is "Agreement"; the *concept* in PW's framing is "Commitment." Treat them as the same object viewed at different layers, not as distinct things.
- **Self-Agreement** *(B9)* — an Agreement where author and receiver are the same party (the same P-DID). Models habit commitments, personal accountability, longevity tracking. Implemented as a degenerate R-DID with both endpoints equal to the same P-DID; same lifecycle and machinery as any other Agreement. Not a separate primitive — a generalization the existing primitive already supports.

**Health-domain derived projections** *(B9; UI-surface vocabulary, NOT data-model primitives):*

These terms appear in personal-health / longevity / habit-tracking UIs and map onto Agreement-primitive concepts. Code should manipulate the Agreement primitive, not duplicate primitives per UI surface.

- **Habit** — UI projection of a recurring Self-Agreement.
- **Streak** — UI projection of a window of consecutive successful state transitions on a recurring Self-Agreement.
- **Log entry** — UI projection of a single Agreement state transition.
- **Measurement** — structured data attached to an Agreement state transition (e.g. HRV reading, sleep hours, weight). Not a separate object; a payload on a transition.
- **Household / group aggregate** (e.g. household meal plan, group fitness summary) — UI projection of a derived view computed across multiple participants' Self-Agreements; not a stored object in its own right.

---

## 8. Working preferences

- **Bias toward action** on local, reversible work (file edits, local commits, running tests, reading code).
- **Confirm first** on destructive or visible-to-others actions: force-pushes, branch deletions, remote pushes that change history, deployments, sending messages to external services, committing files that might contain secrets.
- **Commit cadence**: small, focused commits with clear messages; new commits over amends (amend only when explicitly requested).
- **Long-running commands**: prefer foreground for things under ~30s; background for builds, migrations, test suites. Don't poll-loop; let completion notifications fire.
- **When uncertain**: ask. The cost of one extra question is much lower than the cost of a wrong action across a weeks-long gap when nobody's watching.
- **Status updates**: keep them short. One sentence per checkpoint. No running commentary on internal deliberation.

---

## 9. Document maintenance

- The LMD grows; this file mostly doesn't. If a rule here needs to change, that's a real decision and should be discussed, not edited in passing.
- If you find yourself wanting to add a rule to this file mid-session, propose the change explicitly — don't slip it in.
- Keep this file under ~300 lines. If it grows past that, something is being said here that should be in the LMD.

---
title: Consensual — Living Memory Document
status: active
last_updated: 2026-05-21
maintainer: Day Waterbury
---

# Consensual — Living Memory Document (LMD)

> **First-read directive.** Future sessions: read this entire file before reading
> any other repo artifact, including `CLAUDE.md`. The Current State Marker
> (bottom) is the section that tells you where work paused; everything above
> it is context for *why* it paused there.

This document is the canonical narrative source of truth for Consensual.
It uses a compression structure (B / R / P / LP) so it can grow while
staying bounded. **Nothing is deleted — superseded entries are marked
SUPERSEDED with a pointer to the entry that replaced them.**

- **Beginnings (B#)** — seed events: first decisions, problem framings, scope/stack choices
- **Ramps (R#)** — chains of reasoning between Bs and Ps, cross-referenced
- **Peaks (P#)** — completed milestones or stable reached states
- **Lobotomy Portals (LP#)** — anti-patterns spotted or escaped, each with a Why and a How-to-apply

---

## Beginnings

### Historical Bs (compressed; era: 2018–2023)

- **B1** — *2018-09-07.* First commit. Consensual framed as a web-first PWA + Cordova mobile app for tracking agreements between people; stack chosen as Meteor 2.x + AngularJS 1.x + Blaze + MongoDB + Facebook OAuth; production target Galaxy at `app.consensu.al`.
- **B2** — *~2018-Q4 through 2019.* Domain model established: an agreement has author + receiver (+ optional witnesses), and a lifecycle (`propose → agree → done | cancel | lock`); async reminders are handled by **notices** and **ticklers**; drafts and parent/child relationships are first-class.
- **B3 (SUPERSEDED by B4–B8)** — *2019.* Public roadmap projected Kickstarter Q1 2019 → Beta v1 Q2 2019 → Series A Q3 2019. **Did not happen.** Retained as B because the framing shaped the codebase; superseded by B4–B8 below as the operative present-day framing.

### 2026 Reboot Bs (detailed; era: 2026-05+)

- **B4** — *2026-05-12.* **Reboot mode = rewrite, not revive.** Single repo (this one). Existing code quarantined under `legacy/`; rewrite proceeds at the repo root. Branch renamed `master → main`. Continuity scaffolding (this LMD + `CLAUDE.md`) built *before* any rewrite work begins. (See R3.)
- **B5** — *2026-05-12.* **Substrate direction = local-first / P2P, ideally an implementation of OpenVTC** (Rust, v0.1.5 April 2026 — defines Persona DIDs (P-DIDs), Relationship DIDs (R-DIDs), Personhood Credentials (PHCs), Verifiable Relationship Credentials (VRCs), DIDComm v2.1 messaging; `did:webvh` method; follows the First Person Project white paper). Specific substrate intersection not yet locked — see R5.
- **B6** — *2026-05-12.* **Data continuity is load-bearing, not aspirational.** Legacy users / agreements / statuses port faithfully into v2; consent-respecting migration; no silent data loss. This is decision priority #1.
- **B7** — *2026-05-12.* **Ecosystem position.** Consensual v2 is the *agreements-layer application* of the First Person stack, sibling to First Person PoC (iOS/Android wallet) and H2H Connect (Affinidi's product, deployed Feb 2026 at the Summit on Human Agency). The agreement primitive is what distinguishes Consensual from those connection/messaging-layer apps; treat it as the product IP. (Note: FPC and H2H are referenced here for internal context only — see CLAUDE.md §6 for public-coupling rules.)
- **B8** — *2026-05-12.* **Ecosystem layer position.** Consensual v2 is the **commitment/agreement primitive at the People + Groups levels** of Project Weave's four-level model (People → Groups → Neighborhoods → Cities & Beyond). Implications: agreements must be **portable across deployments** (not bound to `app.consensu.al`); agreements involving witnesses or groups must articulate **forgetting semantics** when parties leave the network (see R8); the user-facing framing should mirror PW's "harms-prevented are the same protocols as benefits-enabled."
- **B9** — *2026-05-21.* **Domain-model unification: the Agreement primitive is fully general.** Agreement covers (a) bilateral agreements between two parties (original use case), (b) **self-agreements** (habit commitments, personal accountability, longevity tracking), (c) multi-party agreements with witnesses or groups, and (d) **derived/aggregated views** across multiple participants' agreement sets (e.g. household meal planning from individual dietary self-commitments; group fitness from individual workout commitments). The same lifecycle and machinery (propose → agree → done | cancel | lock; witnesses; ticklers; notices) handles all of these without specialization. **A personal-health / longevity / habit-tracking / accountability application is the same application** — different UI surfaces over the same domain model, not a separate product. Implications: (1) R6's domain-model extraction must produce a model that supports self-agreements and aggregate-view derivation, not just the bilateral case the legacy code emphasized; (2) self-agreements implemented as a degenerate R-DID where both endpoints are the same P-DID; (3) health-domain vocabulary (habit, streak, log entry, measurement) is UI-surface vocabulary, not new data-model primitives — see `CLAUDE.md` §7.

---

## Ramps

### Historical Ramps (compressed)

- **R1** — *2019-12 → 2022-12.* Dependabot-only period (~11 PR-style commits, no feature work). Effectively dormant. [B1 → ...]
- **R2 (STALLED)** — *2023-06-15.* Single commit "naive attempt to update meteor"; did not complete the upgrade. Sat at tip of pre-reboot `master` until B4. Recorded as **stalled**, not as a Peak. Superseded by B4. [R1 → B4]

### 2026 Ramps (active / open)

- **R3** — *2026-05-12.* Build continuity scaffolding (this LMD + `CLAUDE.md`) so that future sessions across Claude Code / Claude Web / future models can AWAKEN coherently after weeks-to-months gaps. **Completed in this session — promoted to P6.** [B4 → P6]
- **R4** — *2026-05-12.* Quarantine legacy code into `legacy/`; execute `master → main` rename locally; commit. **Completed in this session — promoted to P6 (bundled with R3).** Remote rename (`origin/master → origin/main`) not yet executed; deferred to next session pending user confirmation. [B4 → P6]
- **R5 (open, long-arc)** — Substrate selection. Candidate intersections from the OpenHaven matrix (97 protocols, classified by architecture × governance × capture-risk × dev-status): identity layer almost certainly OpenVTC / First Person Project; messaging almost certainly DIDComm v2.1 (validated by H2H Connect deployment); storage / sync / transport open — credible candidates include Holochain, NextGraph, Anytype, Verida, Willow, tinySSB, Reticulum, Solid, Matrix. **Open question:** does Consensual v2 sit on an integrated runtime (e.g. Holochain) or compose discrete protocols? Tracked in long-arc; near-term work must not block on this. [B5]
- **R6 (open, near-term)** — Domain-model extraction from `legacy/`. The agreement lifecycle, the notices/ticklers model, the witness role, the proposal vs. agreement distinction, the draft mechanics — all need to be re-expressed independently of Meteor/Angular before any substrate choice. Output is a domain-model spec, not code. [B2 → ...]
- **R7 (open, near-term)** — Legacy-data inventory. What's the export shape from the Galaxy Mongo deployment? Is the deployment still live and reachable? What's the consent path for migration? [B6 → ...]
- **R8 (open, long-arc)** — Forgetting semantics for witnesses, ticklers, and agreement history when a party leaves the network. Surfaced by B8 and by PW's "opt-in group participation with system-level forgetting." Non-trivial in a P2P substrate: who holds the witnessing record after the witness departs? Does the agreement remain valid? Does the tickler still fire? Not blocking near-term but must be answered before any agreement leaves a single-author lifecycle. [B8]
- **R9 (open, near-term)** — Complete the remote branch rename. *Status:* `git push -u origin main` executed 2026-05-12 (`main` exists on origin and tracks). *Remaining:* (i) change GitHub default branch from `master` to `main` in the repository settings UI at `github.com/jastakhova/consensual/settings/branches` (cannot be done via `git` — GitHub refuses to delete the default branch, so this step must precede the delete); (ii) `git push origin --delete master`. User-action gated. [B4 → P6 → R9]

---

## Peaks

### Historical Ps (compressed)

- **P1** — *~2019-11.* Cypress integration tests landed (sign-up flow, task creation, agreement access controls, draft management). Last feature work before R1 dormancy.
- **P2** — *~2019-Q3.* Drafts subsystem: draft page, invitations on drafts, parent/child references, publish/delete flows.
- **P3** — *~2019 mid.* Notice + tickler engine; cancellation, locking, done-action state machine; overdue handling.
- **P4** — *~2019 earlier.* Profile pages, contacts page, search/filter with archive, By-Who grouping, suggest typeahead.
- **P5** — *~2018-Q4.* Initial agreement-creation, proposal page, Facebook OAuth, native login, iOS via Cordova.

*(Granular Peaks intentionally compressed — full detail recoverable from `git log` if needed.)*

### 2026 Ps

- **P6** — *2026-05-12.* **Continuity scaffolding complete.** LMD + `CLAUDE.md` written and committed; pre-2026 codebase quarantined into `legacy/`; branch renamed `master → main` locally. Future sessions can now AWAKEN coherently. Bundles R3 + R4. [B4]

---

## Lobotomy Portals

- **LP1 (CANDIDATE — pending confirmation)** — *Substrate-first paralysis.*
  - **Why:** the 2019 roadmap stalled in part because the trust/identity substrate Consensual implicitly needed didn't exist; we will not let a *different* unresolved substrate decision (OpenVTC integration, storage protocol choice, sync model) freeze near-term progress in 2026. The H2H + OpenVTC timing means waiting is no longer the failure mode it was — but over-deciding could become one.
  - **How to apply:** when near-term work surfaces a substrate question, log the question into R5 and proceed with the explicit working assumption "any reasonable OpenVTC-flavored substrate will satisfy this near-term need." Do not block, do not pre-architect the answer.

- **LP2 (CANONIZED 2026-05-21)** — *App-shaped thinking when the work is primitive-shaped.*
  - **Why:** Project Weave's stance is "fund coordination, don't build platforms." Consensual is unambiguously building an app, but it must not solve at the app layer what should be solved at the primitive / protocol layer (identity, credentials, messaging, sync, storage — or, as B9 demonstrated, the Agreement primitive itself). Canonized after the unification insight (B9): a "personal health app" temptation surfaced and was correctly resolved as "the same Agreement primitive with a different UI surface," not a separate app. The pattern is real and recurring.
  - **How to apply:** when contemplating a new mechanism, feature subsystem, or sibling app, ask: "is this actually a UI surface or a protocol concern wearing app-feature clothing?" If the candidate is (a) an OpenVTC / DIDComm / storage-protocol concern → upstream it; (b) a different UI projection of the existing Agreement primitive → build it as a UI surface, not a new system. The default answer to "should we build a separate X app?" is *no, let's see how X maps onto the Agreement primitive first*.

- **LP3 (CANONIZED 2026-05-21)** — *UI affordances that look destructive but are actually safe waste user trust as much as actually-destructive ones.*
  - **Why:** 2026-05-19 incident. A paid Anthropic Max 5x subscriber was effectively locked out of claude.ai for hours because the magic-link login flow appeared to offer "create a new account" for an email with an existing paid account. The displayed affordance was actually a benign onboarding/rejoin path that would have reattached to the existing account — the data was always still there — but it was indistinguishable from a destructive duplicate-creation flow. The fear of losing a year of conversations and projects kept the user out longer than the auth issue itself did. Discovered the resolution on Reddit, not from the vendor.
  - **How to apply:** when designing any Consensual UI flow that touches state-changing operations (declining, leaving, archiving, locking, unlocking, restoring, recovering, rejoining, deleting), the *safe-but-looks-scary* paths must be visually and verbally distinguishable from the *actually-destructive* paths. Confirmation copy should describe the actual effect, not euphemize ("your existing agreements will remain intact" rather than "continue"). A user should never have to research on Reddit whether clicking a button will destroy their data. Related: any "you appear to be a new user, let's get you set up" flow that fires on an *existing* user is a critical UX bug, not a feature.

---

## Current State Marker

> **Read me first if you're picking up cold.**

- **Paused 2026-05-21 after the REMEMBER pass that produced B9 + canonized LP2 + added LP3.** Continuity scaffolding committed 2026-05-12 (P6). `main` pushed to origin shortly after. GitHub default-branch change + `origin/master` deletion still pending (R9). AWAKEN end-to-end test still not performed — remains the primary validation owed.

- **What's done across the session(s) so far:**
  - *2026-05-12 (P6):* LMD + `CLAUDE.md` written and committed; pre-2026 codebase quarantined into `legacy/`; `master → main` rename locally + pushed to origin.
  - *2026-05-19 (incident, not Consensual work):* paid claude.ai login crisis (server-side magic-link flow appearing to offer new-account creation for an existing paid email). Resolved by completing the onboarding flow — the "create new account" affordance was a benign rejoin path; data was always intact. Lesson canonized as **LP3**.
  - *2026-05-21 (this REMEMBER pass):*
    - **B9** canonized: domain-model unification. Agreement primitive subsumes self-agreements, multi-party agreements, and derived/aggregate views. Health / longevity / habit-tracking is the same application at a different UI surface, not a separate product.
    - **LP2** canonized (was candidate): applied in real time when scoping the unification — the "should we build a separate health app?" temptation was correctly resolved as "no, same Agreement primitive, different UI surface."
    - **R9** added: remaining remote-rename steps (GitHub default-branch UI + `origin/master` deletion).
    - **`CLAUDE.md` §7 extended** with `Self-Agreement` and a `Health-domain derived projections` block (Habit / Streak / Log entry / Measurement — explicitly UI-surface vocabulary, not data-model primitives).
    - **External artifact produced** (not in repo): a context blurb summarizing Consensual + stack + design priorities + unification, for use in a downstream Claude session that will generate a Claude Code prompt for a personal-health / longevity application. The blurb is a derived summary of LMD + `CLAUDE.md` — if it gets out of sync with those documents, the in-repo documents win.

- **Immediate next steps:**
  1. **Test AWAKEN end-to-end in a fresh session.** Still the primary owed validation of the continuity system. Has not yet been performed.
  2. **Finish R9.** User-action gated: change GitHub default branch (`master` → `main`) in the repo's branch settings UI, then run `git push origin --delete master`.
  3. **Pick a near-term track to actually start:** R6 (domain-model extraction from `legacy/`, now with B9-expanded scope — must support self-agreements and aggregate-view derivation) or R7 (legacy-data inventory and migration plan).

- **Deferred / not started:**
  - R5: substrate intersection selection beyond the OpenVTC / DIDComm direction.
  - R6: domain-model extraction from `legacy/` (B9-expanded scope).
  - R7: legacy-data inventory and migration plan.
  - R8: forgetting semantics for witnesses, ticklers, and group participants.
  - R9: remote-rename completion (GitHub UI step + `origin/master` deletion).
  - Modern stack choice for the app shell (cross-platform target, language, build).

- **Blocked:** nothing currently.

- **Open / ambiguous:**
  - Whether the Galaxy deployment + Mongo data are still reachable (assumed not; needs confirmation when R7 starts).
  - **LP1 (substrate-first paralysis)** remains a candidate pending real-world evidence either way.
  - Terminology in `CLAUDE.md` §7 — accepted as drafted but should be validated against actual `legacy/` reading when R6 begins, especially the Agreement / Proposal / Draft distinction and the new Self-Agreement entry.
  - The external context blurb (2026-05-21) is not saved in-repo. If it becomes a recurring artifact, consider committing it as `docs/external_prompt_blurb.md` with an explicit "LMD + `CLAUDE.md` take precedence on conflict" header. For now, regenerate from those docs when needed.

---

## External references

*(Pointer entries — single source of truth for these projects lives at their canonical URLs, not in this LMD.)*

- **First Person Project / Network** — `firstperson.network` — umbrella vision; "global infrastructure for verified trust." Also row #35 in the OpenHaven matrix.
- **First Person PoC (FPC)** — `fpc.identikey.io` — iOS/Android wallet implementing DID + VC + QR-based credential sharing; built by Day's team. *(Internal reference only; see `CLAUDE.md` §6 — do not cite the URL in user-visible artifacts.)*
- **H2H Connect** — Affinidi case study — second-iteration deployment using Meeting Place SDK; DIDComm v2.1; Summit on Human Agency Feb 2026. *(Internal reference only; see `CLAUDE.md` §6.)*
- **OpenVTC** — `github.com/OpenVTC/openvtc` — Rust implementation of the First Person Project white paper; CLI/TUI; defines P-DID, R-DID, PHC, VRC primitives; v0.1.5 April 2026. *(Internal reference only until we actually implement it; see `CLAUDE.md` §6.)*
- **OpenHaven** — `openhaven.net` — Day's other project; protocol navigator and matrix (97 protocols, classified by architecture × governance × capture-risk × dev-status); use OpenHaven's Use-Cases → Affordances → Tools frame when scoping the substrate.
- **Project Weave** — `project-weave.web.app` — meta-coordination / interop-funding project across the trust-protocol space; explicitly references FPP's VRC primitive; uses People → Groups → Neighborhoods → Cities four-level model; informally couples to Consensual via Day's collaboration.

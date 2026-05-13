---
title: Consensual — Living Memory Document
status: active
last_updated: 2026-05-12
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

*Honestly empty at v1 of canonized LPs — no failure modes from the reboot era have been observed yet. Two candidates below pending user confirmation.*

- **LP1 (CANDIDATE — pending confirmation)** — *Substrate-first paralysis.*
  - **Why:** the 2019 roadmap stalled in part because the trust/identity substrate Consensual implicitly needed didn't exist; we will not let a *different* unresolved substrate decision (OpenVTC integration, storage protocol choice, sync model) freeze near-term progress in 2026. The H2H + OpenVTC timing means waiting is no longer the failure mode it was — but over-deciding could become one.
  - **How to apply:** when near-term work surfaces a substrate question, log the question into R5 and proceed with the explicit working assumption "any reasonable OpenVTC-flavored substrate will satisfy this near-term need." Do not block, do not pre-architect the answer.

- **LP2 (CANDIDATE — pending confirmation)** — *App-shaped thinking when the work is protocol-shaped.*
  - **Why:** Project Weave's stance is "fund coordination, don't build platforms." Consensual is unambiguously building an app, but it must not solve at the app layer what should be solved at the protocol layer (identity, credentials, messaging, sync, storage).
  - **How to apply:** when adding a Consensual-internal mechanism, ask "is this an OpenVTC / DIDComm / storage-protocol concern wearing Consensual clothing?" If yes, the work belongs upstream, not in this repo.

---

## Current State Marker

> **Read me first if you're picking up cold.**

- **Session 1 paused 2026-05-12 after the P6 commit.** Continuity scaffolding written and committed; legacy code quarantined into `legacy/`; branch renamed `master → main` locally. Remote rename (push `main` to origin, delete `origin/master`, update GitHub default branch) **not yet done** — deferred pending user authorization.

- **What's done in this session:**
  - Repo state surveyed (Meteor 2.12, AngularJS 1.x, Cordova, MongoDB, deployment to Galaxy at `app.consensu.al`); last feature work 2019-11; 2023-06-15 partial Meteor-update attempt stalled.
  - 2026 framing locked: rewrite (not revive); single repo with `legacy/` quarantine; rewrite at root on `main`; substrate direction = OpenVTC-flavored / DIDComm / local-first; data continuity is non-negotiable; ecosystem position = agreements-layer app of First Person stack at the People + Groups levels of Project Weave's four-level model.
  - Decision priorities ratified (see `CLAUDE.md` §4).
  - LMD + `CLAUDE.md` written; legacy code moved; branch renamed locally. (Bundled as P6.)

- **Immediate next steps (for the next session):**
  1. Test AWAKEN end-to-end in a fresh session — this is the primary validation of the whole continuity system.
  2. If AWAKEN reads cleanly, push the `master → main` rename to origin: `git push -u origin main && git push origin --delete master`, then update GitHub default branch in the UI.
  3. Begin R6 (domain-model extraction from `legacy/`) or R7 (legacy-data inventory) — user picks which to tackle first.

- **Deferred / not started:**
  - R5: Substrate selection beyond the OpenVTC / DIDComm direction.
  - R6: Domain-model extraction from `legacy/`.
  - R7: Legacy-data inventory and migration plan.
  - R8: Forgetting semantics for witnesses and ticklers.
  - Modern stack choice for the app shell (cross-platform target, language, build).

- **Blocked:** nothing currently.

- **Open / ambiguous:**
  - Whether the Galaxy deployment + Mongo data are still reachable (assumed not; needs confirmation in next session).
  - LP1 (substrate-first paralysis) and LP2 (app-shaped thinking when work is protocol-shaped) remain **candidates** pending canonization.
  - Terminology (`CLAUDE.md` §7) — accepted as drafted but should be validated against real `legacy/` reading in the next session, particularly the Agreement / Proposal / Draft distinction.

---

## External references

*(Pointer entries — single source of truth for these projects lives at their canonical URLs, not in this LMD.)*

- **First Person Project / Network** — `firstperson.network` — umbrella vision; "global infrastructure for verified trust." Also row #35 in the OpenHaven matrix.
- **First Person PoC (FPC)** — `fpc.identikey.io` — iOS/Android wallet implementing DID + VC + QR-based credential sharing; built by Day's team. *(Internal reference only; see `CLAUDE.md` §6 — do not cite the URL in user-visible artifacts.)*
- **H2H Connect** — Affinidi case study — second-iteration deployment using Meeting Place SDK; DIDComm v2.1; Summit on Human Agency Feb 2026. *(Internal reference only; see `CLAUDE.md` §6.)*
- **OpenVTC** — `github.com/OpenVTC/openvtc` — Rust implementation of the First Person Project white paper; CLI/TUI; defines P-DID, R-DID, PHC, VRC primitives; v0.1.5 April 2026. *(Internal reference only until we actually implement it; see `CLAUDE.md` §6.)*
- **OpenHaven** — `openhaven.net` — Day's other project; protocol navigator and matrix (97 protocols, classified by architecture × governance × capture-risk × dev-status); use OpenHaven's Use-Cases → Affordances → Tools frame when scoping the substrate.
- **Project Weave** — `project-weave.web.app` — meta-coordination / interop-funding project across the trust-protocol space; explicitly references FPP's VRC primitive; uses People → Groups → Neighborhoods → Cities four-level model; informally couples to Consensual via Day's collaboration.

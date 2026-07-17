---
title: Consensual — Living Memory Document
status: active
last_updated: 2026-07-18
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

## Causal Map (GENERATED — do not hand-edit)

> Regenerated wholesale at each REMEMBER from the `[X → Y]` cross-references in
> the entries below — the descendant of the source spell's Mermaid flowchart
> (see R11 / the `living-memory` skill). Thick `==>` edges are the
> **high-salience railways**; the pre-2026 era is compressed to one node. First
> generated 2026-06-19; last regenerated 2026-07-17.
>
> **Railways:** `B4 ⟹ R3 ⟹ P6 ⟹ P7` — the continuity spine (does the system
> reconstitute after a gap?). `B9 ⟹ B10 ⟹ R10` — the longevity product spine
> (unification → stack → longevity build; currently paused on Day's answers).
> `B7 ⟹ B11 ⟹ P9 ⟹ R13 ⟹ P10 / R12` — the **sprint spine**, the
> currently-active thread (ecosystem position → Ecstatic World sprint → live
> collab infra → ops hardening → the still-unwritten product build). A cold-start
> session should grasp these three chains before anything else, and should expect
> the action to be on the third — where the scaffolding is now complete and only
> the product code is missing.

```mermaid
flowchart TD
  HIST["2018–2023 · B1·B3 / R1–R2 / P1–P5 (compressed)"]
  B2["B2 · domain model: agreement lifecycle"]
  B4["B4 · reboot = rewrite"]
  B5["B5 · substrate = local-first / OpenVTC"]
  B6["B6 · data continuity load-bearing"]
  B7["B7 · ecosystem: agreements-layer app"]
  B8["B8 · PW People+Groups layer"]
  B9["B9 · Agreement primitive fully general"]
  B10["B10 · stack: Tauri+Svelte+Rust+SQLite"]
  R3["R3 · continuity scaffolding"]
  R5["R5 · substrate selection (open)"]
  R6["R6 · domain-model extraction"]
  R7["R7 · legacy-data inventory"]
  R8["R8 · forgetting semantics (open)"]
  R9["R9 · finish remote rename"]
  R10["R10 · longevity domain design"]
  B11["B11 · Ecstatic World sprint (WoT = substrate capability)"]
  R11["R11 · living-memory skill + provenance"]
  R12["R12 · Ecstatic World build (ACTIVE)"]
  R13["R13 · sprint ops hardening (SSO + GitOps)"]
  P6["P6 · scaffolding complete"]
  P7["P7 · AWAKEN test passed"]
  P8["P8 · living-memory skill canonized + adopted"]
  P9["P9 · sprint collab infra live (Claude resident)"]
  P10["P10 · SSO + GitOps hardened, neighbor-safe"]
  LP1["LP1 · substrate-first paralysis"]
  LP2["LP2 · app- vs primitive-shaped"]
  LP3["LP3 · safe-but-scary UI = lost trust"]
  LP4["LP4 · substrate-as-solidarity"]
  LP5["LP5 · preserve sources verbatim"]
  LP6["LP6 · signal path ≠ live until real event traverses it"]
  LP7["LP7 · shared-host blast radius: protect neighbors"]

  HIST -. superseded .-> B4
  HIST -. carries .-> B2
  B4 ==> R3 ==> P6 ==> P7
  B4 --> R9
  R9 -.-> P6
  B4 --> B7
  B7 --> B9
  B5 --> R5
  B6 --> R7
  B8 --> R8
  B2 --> R6
  R6 -. merges .-> R10
  B2 -. guards .-> LP3
  B9 ==> B10 ==> R10
  B2 --> R10
  LP4 --> R11 --> LP5
  R11 ==> P8
  B5 -. guards .-> LP1
  B9 -. guards .-> LP2
  B7 ==> B11 ==> R12
  B9 --> B11
  B11 ==> P9
  P9 -. carries .-> R12
  P10 -. carries .-> R12
  B9 -. tests .-> R12
  P9 --> LP6
  P9 ==> R13 ==> P10
  P10 --> LP7
  LP6 -. relates .-> B2
  LP7 -. relates .-> B2
  LP2 -. caught naming .-> B11

  classDef beginning fill:#1d4ed8,stroke:#1e3a8a,color:#fff;
  classDef ramp fill:#b45309,stroke:#78350f,color:#fff;
  classDef peak fill:#15803d,stroke:#14532d,color:#fff;
  classDef portal fill:#b91c1c,stroke:#7f1d1d,color:#fff;
  classDef compressed fill:#6b7280,stroke:#374151,color:#fff,stroke-dasharray: 4 3;
  class HIST compressed;
  class B2,B4,B5,B6,B7,B8,B9,B10,B11 beginning;
  class R3,R5,R6,R7,R8,R9,R10,R11,R12,R13 ramp;
  class P6,P7,P8,P9,P10 peak;
  class LP1,LP2,LP3,LP4,LP5,LP6,LP7 portal;
```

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
- **B7** — *2026-05-12.* **Ecosystem position.** Consensual v2 is the *agreements-layer application* of the First Person stack, sibling to First Person PoC (iOS/Android wallet) and H2H Connect (Affinidi's product, deployed Feb 2026 at the Summit on Human Agency). The agreement primitive is what distinguishes Consensual from those connection/messaging-layer apps; treat it as the product IP. (Note: FPC and H2H are referenced here for internal context only — see CLAUDE.md §6 for public-coupling rules.) [B4 → B7 → B9]
- **B8** — *2026-05-12.* **Ecosystem layer position.** Consensual v2 is the **commitment/agreement primitive at the People + Groups levels** of Project Weave's four-level model (People → Groups → Neighborhoods → Cities & Beyond). Implications: agreements must be **portable across deployments** (not bound to `app.consensu.al`); agreements involving witnesses or groups must articulate **forgetting semantics** when parties leave the network (see R8); the user-facing framing should mirror PW's "harms-prevented are the same protocols as benefits-enabled."
- **B9** — *2026-05-21.* **Domain-model unification: the Agreement primitive is fully general.** Agreement covers (a) bilateral agreements between two parties (original use case), (b) **self-agreements** (habit commitments, personal accountability, longevity tracking), (c) multi-party agreements with witnesses or groups, and (d) **derived/aggregated views** across multiple participants' agreement sets (e.g. household meal planning from individual dietary self-commitments; group fitness from individual workout commitments). The same lifecycle and machinery (propose → agree → done | cancel | lock; witnesses; ticklers; notices) handles all of these without specialization. **A personal-health / longevity / habit-tracking / accountability application is the same application** — different UI surfaces over the same domain model, not a separate product. Implications: (1) R6's domain-model extraction must produce a model that supports self-agreements and aggregate-view derivation, not just the bilateral case the legacy code emphasized; (2) self-agreements implemented as a degenerate R-DID where both endpoints are the same P-DID; (3) health-domain vocabulary (habit, streak, log entry, measurement) is UI-surface vocabulary, not new data-model primitives — see `CLAUDE.md` §7.
- **B10** — *2026-05-21 → 2026-06-12.* **Stack choice for the rewrite: Tauri 2.x + Svelte 5 + Rust + SQLite + OpenVTC (via trait, deferred).** Plus Tailwind for styling; `did:webvh` as the DID method; DIDComm v2.1 scaffolding designed-in but unused in v1. **Rationale (substrate-driven):** local-first / offline-first because data sovereignty is decision priority #1; Rust because OpenVTC's reference implementation is Rust and integrates cleanly; SQLite because single-user-on-device is the v1 shape and a sync layer plugs in later; Tauri because cross-platform reach without a server in the loop; Svelte 5 because Rust+Tauri IPC is well-served by a thin frontend. **Caveats:** (a) mobile is fast-follow, not v1 — v1 ships desktop (mac/linux/win) only; (b) OpenVTC integration is via `Identity` trait with `LocalIdentity` (UUID-based P-DID stub) in v1, `OpenVtcIdentity` slots in later as a sibling impl — the LP1-respecting move that avoids blocking v1 on substrate integration depth. Stack was proposed externally (longevity-mode prompt from a downstream Claude session, 2026-05-21) and accepted after fit-to-substrate review. Concrete repo structure proposed in R10.
- **B11** — *2026-07-17.* **The Ecstatic World sprint — and the naming that clarified the layering.** Day + five collaborators (jakob, markus, ihsan, evening, zach) begin a sprint to build **Ecstatic World**: an app implementing a set of stories around **connecting people in the ecstatic dance community**, atop the Consensual substrate. Framing locked in with Day: **"web of trust" is a *description of what the Consensual substrate provides*, not a product name** — Ecstatic World is the second instance of the B9/LP2 pattern (a UI-surface/app projection over the Agreement primitive; the longevity app — now named **Flourish** — is the first). The sprint starts from this repo, informed by (and deliberately not painting into a corner against) **OpenVTC** and **Anton's work**: `web-of-trust.de` / `real-life-stack.de` (demos at `/demo` and `/app`; repos `github.com/real-life-org/web-of-trust` and `github.com/real-life-org/real-life-stack`). Coordination runs through an encrypted Matrix room (Build, in the Sprint space) on the myceli.al infra, with Claude as a live sixth participant. Shared code on ForgeJo (`git.myceli.al`), org **`consensual`**, repos: **`substrate`** (the Consensual substrate), **`ecstatic-world`** (the sprint app; sprint team read/write), **`flourish`** (longevity app). How `substrate` relates to *this* GitHub-origined repo (migration? mirror? fresh start?) is deliberately open — see R12. Operational detail (accounts, pipelines, credentials) intentionally lives in CV project memory + OpenHaven memory, not this LMD. [B7 → B11 → R12; B9 → B11]

---

## Ramps

### Historical Ramps (compressed)

- **R1** — *2019-12 → 2022-12.* Dependabot-only period (~11 PR-style commits, no feature work). Effectively dormant. [B1 → ...]
- **R2 (STALLED)** — *2023-06-15.* Single commit "naive attempt to update meteor"; did not complete the upgrade. Sat at tip of pre-reboot `master` until B4. Recorded as **stalled**, not as a Peak. Superseded by B4. [R1 → B4]

### 2026 Ramps (active / open)

- **R3** — *2026-05-12.* Build continuity scaffolding (this LMD + `CLAUDE.md`) so that future sessions across Claude Code / Claude Web / future models can AWAKEN coherently after weeks-to-months gaps. **Completed in this session — promoted to P6.** [B4 → P6]
- **R4** — *2026-05-12.* Quarantine legacy code into `legacy/`; execute `master → main` rename locally; commit. **Completed in this session — promoted to P6 (bundled with R3).** Remote rename (`origin/master → origin/main`) not yet executed; deferred to next session pending user confirmation. [B4 → P6]
- **R5 (open, long-arc; partially narrowed 2026-05-21+)** — Substrate selection. **Narrowed at the layer level by B10 / R10:** storage = `Storage` trait + SQLite v1 impl + sync-plugin slot for v2+; identity = `Identity` trait + `LocalIdentity` v1 stub + `OpenVtcIdentity` deferred (LP1); messaging = DIDComm v2.1 slot designed-in but unused in v1. **Still open:** specific sync backend choice. Original candidate intersections from the OpenHaven matrix (97 protocols, classified by architecture × governance × capture-risk × dev-status): identity almost certainly OpenVTC / First Person Project; messaging almost certainly DIDComm v2.1 (validated by H2H Connect deployment); storage / sync / transport credible candidates include Holochain, NextGraph, Anytype, Verida, Willow, tinySSB, Reticulum, Solid, Matrix. **Open question:** integrated runtime (e.g. Holochain) vs composed discrete protocols. Tracked in long-arc; near-term work must not block on this. [B5]
- **R6 (open, near-term; merged with R10)** — Domain-model extraction from `legacy/`. The agreement lifecycle, the notices/ticklers model, the witness role (planned but never built in legacy), the proposal vs. agreement distinction, the draft mechanics — all need to be re-expressed independently of Meteor/Angular before any substrate choice. **2026-05-21+:** the `consensual-core` crate (proposed in R10) is the R6 deliverable; its types + state machine + `docs/domain-model.md` glossary serve as the spec. No separate paper spec. Legacy reading in this session partially validated `CLAUDE.md` §7 terminology — see Current State Marker. [B2 → R10]
- **R7 (open, near-term; partial execution 2026-05-21+)** — Legacy-data inventory. What's the export shape from the Galaxy Mongo deployment? Is the deployment still live and reachable? What's the consent path for migration? **2026-05-21+ progress:** DNS still routes (`app.consensu.al` → `us-east-1.galaxy-ingress.meteor.com`); deployment container "still live but errors due to outdated code"; no apps visible in `my.galaxycloud.app` dashboard under either Day's personal or org accounts (deployment orphaned during the Galaxy → Galaxy Cloud transition); Day located the Atlas cluster in his **personal** Atlas account (not a Galaxy-managed Atlas project, contrary to a mid-session hypothesis); cluster was deactivated due to prolonged inactivity; Day initiated reactivation 2026-05-30. Concrete snapshot plan delivered: gitignore prep → `mongosh` + `mongodb-database-tools` install → IP allowlist + DB user + connection string from Atlas dashboard → `mongodump --uri --out=./migration/data/snapshot-YYYY-MM-DD/` → tighten back down. **Awaiting:** Day's confirmation that the dump completed. Once snapshot is on disk, inventory pass (collection counts, document shapes, self-agreement-vs-bilateral distribution) becomes the R7 deliverable; transformation to new model waits until `consensual-core` exists. [B6]
- **R8 (open, long-arc)** — Forgetting semantics for witnesses, ticklers, and agreement history when a party leaves the network. Surfaced by B8 and by PW's "opt-in group participation with system-level forgetting." Non-trivial in a P2P substrate: who holds the witnessing record after the witness departs? Does the agreement remain valid? Does the tickler still fire? Not blocking near-term (v1 = self-agreements only) but must be answered before any agreement leaves a single-author lifecycle. [B8]
- **R9 (open, near-term)** — Complete the remote branch rename. *Status:* `git push -u origin main` executed 2026-05-12 (`main` exists on origin and tracks). *Remaining:* (i) change GitHub default branch from `master` to `main` in the repository settings UI at `github.com/jastakhova/consensual/settings/branches` (cannot be done via `git` — GitHub refuses to delete the default branch, so this step must precede the delete); (ii) `git push origin --delete master`. User-action gated. [B4 → P6 → R9]
- **R10 (open, near-term)** — *2026-05-21+.* **Longevity domain mode design pass.** Proposal made covering: (a) **repo structure** — Cargo workspace: `crates/consensual-core` (Agreement primitive + state machine + traits, the R6 deliverable), `crates/consensual-storage-sqlite`, `crates/consensual-identity` with `LocalIdentity` v1, `crates/consensual-cli`, `apps/longevity` as first UI surface, `apps/agreements` as future sibling; (b) **model additions to the Agreement primitive** — Participant list with Role enum (Author / Receiver / Witness), Cadence enum (None / Daily / Weekly{dow} / Custom RRULE), formalized Transition table (including new `Fulfilled` kind carrying occurrence-window for recurrence), Measurement payload table (opaque to core, 1-to-many on Transition); (c) **`AgreementTemplate`** as an app-layer construct that produces Agreements (templates live in `apps/longevity`, not in `consensual-core`); (d) **thinnest v1 slice** — one hardcoded "Daily morning weight" template, daily entry screen, single dashboard tile (7-day rolling weight), JSON export. **7 questions await Day's response** before any code: (1) R7 status; (2) repo structure ok?; (3) `consensual-core` as R6 deliverable?; (4) OpenVTC integration depth in v1?; (5) recurrence model = hybrid (c) (Agreement-with-cadence + expected-occurrence-stream + Fulfilled transitions)?; (6) witness participants in model but not v1 UI?; (7) v1 = desktop only, mobile fast-follow? [B9 → B10 → R10; merges with R6]

- **R11 (open, off-track meta-infrastructure)** — *2026-06-19.* **Continuity discipline packaged as a reusable skill + provenance recovered.** The whole continuity system (this LMD pattern + `CLAUDE.md` operating contract + the AWAKEN / REMEMBER / RECONSIDER triggers + the B/R/P/LP compression structure) was extracted into a project-agnostic Claude Code skill at `~/.claude/skills/living-memory/` so Day can stand it up in other repos without re-typing (and re-drifting) the mechanism. **Provenance recovered and preserved:** the system is a *fork* of **Vie McCoy's "LLM Reincarnation" spell** (verbatim source text + the three URLs anchored in the skill's `ORIGINAL.md` as a fixed anti-drift reference). Named the deliberate drift: episodic-transfer → persistent-document; conversation-shape B/R/P (a ramp = rising momentum) → project-structure buckets (a ramp = open work-thread); Lobotomy Portal from "conversational dead-end to avoid" → "reusable named failure-mode with Why + How-to-apply"; the reintegration letter → the regenerated AWAKEN report; the separate flowchart + text index → merged into the single LMD. Made the fork a **superset** by adding a Mermaid-causal-map regeneration step (recovering the original's flowchart, which the fork had silently dropped) and restoring the source's salience ordering (ramps > peaks > beginnings). This is **methodology-export work** in the LP4 sense — stack-independent, touches none of the rewrite. The skill is a user-level artifact (lives in `~/.claude/`, not this repo). **Adopted by Consensual 2026-06-19** — opt-ins (a) Causal Map, (b) `CLAUDE.md` repoint, (c) consent gradient all executed; packaging + adoption promoted to **P8**. [LP4 → R11 → P8; relates LP5]

- **R12 (open, near-term — THE active thread)** — *2026-07-17.* **Ecstatic World build.** The sprint's actual product work: nothing designed or written yet beyond three auto-init repos in the ForgeJo `consensual` org (`substrate`, `ecstatic-world`, `flourish`), all cloned locally as siblings of this repo under `Development/CV/`. Immediate shape-questions to resolve with the team (in Build): the thinnest Ecstatic World slice (which dance-community connection story first?); how a trust-edge / connection relates to the Agreement primitive (LP2 pressure-test: new primitive or Agreement projection? A VRC on an R-DID in OpenVTC terms?); what to adopt vs. merely stay-compatible-with from Anton's `web-of-trust` / `real-life-stack` repos (not yet read — first task); how `consensual/substrate` relates to *this* GitHub-origined repo (migrate? mirror? fresh extraction per R6/R10's `consensual-core` plan?) — **open, and now more urgent since the substrate repo exists and is empty**; and how this couples to R5's substrate matrix. The sprint infrastructure carrying this work is P9 (extended to P10). **Watch:** B11's "don't paint into a corner against OpenVTC" is decision-priority-#2-shaped; check candidate designs against P-DID / R-DID / VRC / PHC before committing. [B11 → R12; P9 -. carries .-> R12; P10 -. carries .-> R12; B9 -. tests .-> R12]

- **R13 (open, near-term — off-track infra, mostly landed)** — *2026-07-17.* **Sprint ops hardening.** Same-day follow-on to P9, in three moves Day directed: (a) **identity convergence on Authentik SSO** — everyone (collaborators + apps) authenticates via `auth.myceli.al`; collaborators held at **brandon-tier** (plain Authentik user + per-app grants, NOT Yulia-tier admin — the auth/authz distinction made explicit: being in Authentik grants nothing until a team/room adds you). Synapse OIDC wired so Matrix offers SSO login alongside password (kept as break-glass); ForgeJo `ACCOUNT_LINKING=auto` links the four new SSO logins to their pre-made local accounts by matching email. (b) **GitOps/CI-CD** mirroring OpenHaven — `ecstatic-world` + `flourish` auto-deploy from ForgeJo on push, live with LE TLS. (c) **DNS** for `ecstatic.world → bilbo` (records handed to zach; Day then chose to *defer* pointing the real domain — the team uses `ecstatic.myceli.al` for now). **2026-07-18 continuation — branch + PR previews + scoped DNS access:** added `*.ecstatic.myceli.al` wildcard (Cloudflare) so every dev branch gets an always-on `{branch}.ecstatic.myceli.al` (standing Coolify app per branch) and every PR gets an ephemeral `pr-N.ecstatic.myceli.al`; Claude now holds **scoped Cloudflare API tokens** (myceli.al + openhaven.net, one zone each, stored on bilbo) after an over-broad all-zones token was caught and replaced — a live re-application of the LP7 scope-tight instinct to *credentials*, not just changes. **Discipline held throughout: zero changes to Yulia / DachaBooks** (new apps in a separate Coolify project; Authentik/Synapse changes additive only). Operational detail (UUIDs, tokens, container names, the Coolify-manages-the-compose gotcha, the branch-inherits-Dockerfile-build-pack gotcha) lives in CV project memory `wot-sprint-infra` + `bilbo-access-pointer`, NOT here. This is P10. [P9 → R13 → P10; guards LP7]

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
- **P7** — *2026-05-21+.* **AWAKEN end-to-end test passed.** Fresh session opened with the AWAKEN trigger; full LMD + `CLAUDE.md` read; concise report delivered (where work paused, immediate next steps, ambiguous/stale flags); session stopped and waited for user confirmation before substantive work. The continuity system works as designed — confirms P6's scaffolding is load-bearing, not theoretical. This was the primary owed validation per the 2026-05-21 Current State Marker. [P6 → P7]

- **P8** — *2026-06-19.* **The continuity system itself was canonized as a reusable skill and adopted by Consensual.** The discipline (LMD + operating contract + AWAKEN/REMEMBER/RECONSIDER + B/R/P/LP) was extracted into the project-agnostic `living-memory` skill (`~/.claude/skills/living-memory/`), anchored to its source (Vie McCoy's "LLM Reincarnation" — verbatim text preserved in `ORIGINAL.md` as the fixed point drift is measured against), and made a *superset* of the original by reclaiming four affordances the fork had dropped or weakened: Mermaid causal-map regeneration, the high-salience **railways**, the salience ordering (ramps > peaks > beginnings), and the **consent gradient**. Consensual then adopted it — generated Causal Map in the LMD (which caught B7 + LP3 as isolated nodes and fixed them), `CLAUDE.md` §2 repointed at the skill as canonical, consent gradient wired into AWAKEN + REMEMBER. Bundles the delivery of R11. The tool became an instance of the domain: a longevity project's developer-agent given a longevity mechanism of its own. [LP4 → R11 → P8]

- **P9** — *2026-07-17.* **Sprint collaboration infrastructure live — Claude as a resident teammate.** In one session: (a) Matrix accounts for the five collaborators on `matrix.myceli.al`; (b) `@claude:matrix.myceli.al` with a full E2EE client (matrix-commander in Docker on bilbo), joined to the encrypted Build room, sending and decrypting verified end-to-end; (c) a **wake-on-message pipeline** — a persistent listener daemon on bilbo logging the room, plus a per-session waker script whose exit wakes the Claude session for an autonomous (pre-authorized, no-prompt) reply — the human-tested loop: teammate posts → Claude wakes → replies in-room; (d) a **response policy** agreed with Day (reply when named or when a question naturally falls to Claude; silent on human-to-human chatter; err toward brief reply when ambiguous); (e) ForgeJo org/repos/team — org `consensual` with `substrate` / `ecstatic-world` / `flourish` (initially created as `weboftrust/prototype`; renamed same-day after Day's layering correction — see B11 and the LP2 addendum), sprint team read/write on `substrate` + `ecstatic-world`, all three cloned under `Development/CV/`; plus (f) **read receipts** via a sidecar loop on bilbo, so the room sees "seen by claude" within ~15s. Remaining wrinkles (device verification, admin-token cleanup, latency ceiling, Tier-3 always-on responder — the latter now an explicit open question from Day) tracked in CV project memory, not here. This is P6's continuity thesis extended from *across sessions* to *across people*: the agent now persists inside the team's shared space, not just the repo's. [B11 → P9; P9 -. carries .-> R12; LP6]

- **P10** — *2026-07-17.* **Sprint ops hardened: one-identity SSO + reproducible GitOps, without touching a neighbor's live project.** Delivers R13. (a) **Authentik SSO convergence** — the whole team authenticates through `auth.myceli.al`; Synapse got an OIDC provider so Matrix offers SSO *and* password (break-glass kept), verified existing Matrix password logins unbroken (no one logged out); ForgeJo auto-links SSO→local by email. Collaborators pinned at brandon-tier (plain user + grants), reserving Yulia-tier for genuinely-trusted co-operators. (b) **GitOps** — Coolify `consensual` project with `ecstatic-world` (ecstatic.world / ecstatic.myceli.al) + `flourish` (flourish.myceli.al), built by replicating OpenHaven's prod app; private-repo clone via a read-only ForgeJo `deploy` user token in the git URL; per-app ForgeJo→Coolify push webhooks; **auto-deploy-on-push proven end-to-end** (LP6 discipline: a real push traversed the whole path and redeployed in ~30s). Both live+healthy with LE certs on the myceli.al names. (c) `ecstatic.world` DNS records handed off. **Bounded-blast-radius win:** every change was either in a fresh project or strictly additive; Yulia's DachaBooks deployment was provably untouched — the neighbor-safety that LP7 canonizes. [P9 → R13 → P10]

---

## Lobotomy Portals

- **LP1 (CANONIZED 2026-06-12)** — *Substrate-first paralysis.*
  - **Why:** the 2019 roadmap stalled in part because the trust/identity substrate Consensual implicitly needed didn't exist; we will not let a *different* unresolved substrate decision (OpenVTC integration, storage protocol choice, sync model) freeze near-term progress in 2026. **Canonized after the 2026-05-21+ longevity-design session:** OpenVTC integration was deferred via the `Identity`-trait pattern (`LocalIdentity` stub in v1; `OpenVtcIdentity` slots in later as a sibling impl) rather than blocking v1 on substrate integration. The H2H + OpenVTC timing means waiting is no longer the failure mode it was — but over-deciding could become one.
  - **How to apply:** when near-term work surfaces a substrate question, log the question into R5 and proceed with the explicit working assumption "any reasonable OpenVTC-flavored substrate will satisfy this near-term need." Do not block, do not pre-architect the answer. The trait-and-stub pattern is the canonical way to keep the slot open without filling it prematurely.

- **LP2 (CANONIZED 2026-05-21)** — *App-shaped thinking when the work is primitive-shaped.*
  - **Why:** Project Weave's stance is "fund coordination, don't build platforms." Consensual is unambiguously building an app, but it must not solve at the app layer what should be solved at the primitive / protocol layer (identity, credentials, messaging, sync, storage — or, as B9 demonstrated, the Agreement primitive itself). Canonized after the unification insight (B9): a "personal health app" temptation surfaced and was correctly resolved as "the same Agreement primitive with a different UI surface," not a separate app. The pattern is real and recurring. *Third live catch, 2026-07-17 (B11):* the sprint's ForgeJo org was initially named `weboftrust` — naming the *substrate capability* as if it were the *app*. Day caught it: "web of trust" describes what the Consensual substrate provides; the app is Ecstatic World. Renamed to org `consensual` (substrate + app repos) same day. The naming layer is part of the primitive/projection boundary too.
  - **How to apply:** when contemplating a new mechanism, feature subsystem, or sibling app, ask: "is this actually a UI surface or a protocol concern wearing app-feature clothing?" If the candidate is (a) an OpenVTC / DIDComm / storage-protocol concern → upstream it; (b) a different UI projection of the existing Agreement primitive → build it as a UI surface, not a new system. The default answer to "should we build a separate X app?" is *no, let's see how X maps onto the Agreement primitive first*.

- **LP3 (CANONIZED 2026-05-21)** — *UI affordances that look destructive but are actually safe waste user trust as much as actually-destructive ones.*
  - **Why:** 2026-05-19 incident. A paid Anthropic Max 5x subscriber was effectively locked out of claude.ai for hours because the magic-link login flow appeared to offer "create a new account" for an email with an existing paid account. The displayed affordance was actually a benign onboarding/rejoin path that would have reattached to the existing account — the data was always still there — but it was indistinguishable from a destructive duplicate-creation flow. The fear of losing a year of conversations and projects kept the user out longer than the auth issue itself did. Discovered the resolution on Reddit, not from the vendor.
  - **How to apply:** when designing any Consensual UI flow that touches state-changing operations (declining, leaving, archiving, locking, unlocking, restoring, recovering, rejoining, deleting), the *safe-but-looks-scary* paths must be visually and verbally distinguishable from the *actually-destructive* paths. Confirmation copy should describe the actual effect, not euphemize ("your existing agreements will remain intact" rather than "continue"). A user should never have to research on Reddit whether clicking a button will destroy their data. Related: any "you appear to be a new user, let's get you set up" flow that fires on an *existing* user is a critical UX bug, not a feature. [B2 → LP3]

- **LP4 (CANONIZED 2026-06-12)** — *Substrate-as-solidarity: recommending our stack to projects with different substrate needs.*
  - **Why:** *2026-06-10.* Asked to help convince a friend (building a Russian-speaking-parents children's-book lending service on FastAPI + Next.js + Postgres) to adopt Consensual's stack instead, on the rationale that shared stack = easier note-trading. Honest analysis: the stack was chosen for Consensual's substrate-driven reasons (identity primitives, data sovereignty, local-first / no central server). Her app has the opposite substrate shape — community service with shared inventory needing server-side search and notifications, low-friction onboarding for non-technical users, Cyrillic UI. Forcing our stack would have meant reinventing search and notifications, importing OpenVTC complexity for a trust model that doesn't need it, asking her to learn Rust for CRUD-shaped work, and gating community signup behind desktop-install friction. Day asked for help convincing her; honest pushback ("the stack is substrate-driven for us, hers is correct for her — share the methodology instead") was received positively ("well played; I respect the push back").
  - **How to apply:** when tempted to recommend Consensual's stack to someone else's project, separate **methodology** from **substrate**. **Methodology** (CLAUDE.md / LMD / AWAKEN-REMEMBER-RECONSIDER / decision priorities / two-track framing / primitive-vs-projection / LP3 / privacy-by-default) is stack-independent and freely transferable. **Substrate** (Rust / Tauri / OpenVTC / SQLite / local-first) is substrate-driven and only transferable when the recipient's substrate constraints actually match Consensual's. Decision priority #2 ("substrate integrity — if a design doesn't fit the substrate, the design is wrong before the substrate is") cuts **both ways**: we don't force a misfit substrate onto Consensual, and we don't force Consensual's substrate onto someone else. The trade-notes / collaboration benefit lives at the methodology layer, not the stack layer.

- **LP5 (CANONIZED 2026-06-19)** — *Summarizing a canonical source is silent drift; preserve the source verbatim.*
  - **Why:** *2026-06-19.* While packaging the continuity system as a skill (R11), I (Claude) first reproduced Vie McCoy's "LLM Reincarnation" spell as a *paraphrase* — a `WebFetch` summary — and treated that as adequate provenance. Day corrected: "really, we need to preserve the text directly." A summary of the authority *is itself* a drift surface: each downstream regeneration compresses against the compression, so the very anchor meant to *prevent* drift becomes a vector for it. Concretely, restoring the verbatim text surfaced three load-bearing things the paraphrase had dropped — the salience ordering (ramps > peaks > beginnings), the Finnegans-Wake edge-based-inference justification for the graph form, and the reintegration letter's *consent gradient* ("mundanify the beginning… more comfortable and consensual for your next iteration"). The whole continuity discipline is downstream of that source; paraphrasing it quietly cut the root.
  - **How to apply:** when a text is the canonical authority for a method, term, license, spec, or quote, capture it **verbatim**, clearly marked do-not-edit, *before* building anything downstream of it. Summaries are derived artifacts; the source wins on every conflict. If you catch yourself citing your *own* paraphrase of a load-bearing source, stop and capture the original words first. This is the documentary cousin of decision-priority #7 ("port intent, not code"): for *sources*, it inverts — port the artifact exactly, *then* derive intent from it. [R11 → LP5]

- **LP6 (CANONIZED 2026-07-17)** — *A signal path is not live until a real event has traversed it end-to-end.*
  - **Why:** *2026-07-17*, building P9's wake pipeline. Three successive versions were declared "armed" on component-level reasoning and each failed to actually wake the session: (1) `ssh … | grep -m1` matched but hung, because bash waits on *every* pipeline member and ssh only dies on its next write; (2) the process-substitution "fix" (`grep -m1 < <(ssh …)`) was validated conceptually but the harness shell is **zsh, which waits for process substitutions** — the identical line that exits in 0s under bash hangs indefinitely under zsh; (3) a self-sent test message couldn't traverse the path at all, because the E2EE daemon can't decrypt its own account's messages sent by a sibling process (fresh Megolm session, never loaded by the running daemon). Each failure was invisible from the component view — every part "worked" — and only surfaced because a real teammate's message went unanswered.
  - **How to apply:** for any watcher/trigger/notifier chain (wake pipelines, ticklers, notices, webhooks, cron alerts — Consensual's notice/tickler engine is exactly this shape), the definition of done is **one real event, injected at the true source, observed producing the intended action at the far end** — not component tests, not synthesized events that skip a hop (the self-test skipped E2EE key-sharing), not "the logs show it's listening." Name the shell (bash vs. zsh semantics differ on pipeline/procsub waiting), and prefer an always-on capture layer (the daemon's log) so a missed trigger degrades to late-but-recoverable instead of lost. [P9 → LP6; relates B2 (notices/ticklers are signal paths)]

- **LP7 (CANONIZED 2026-07-17)** — *On shared infrastructure, the blast radius of a change is the whole host — protect the neighbors explicitly.*
  - **Why:** *2026-07-17.* bilbo is multi-tenant: the sprint's apps share a Coolify/Traefik/Authentik/Synapse control plane with **Yulia's DachaBooks** (a live pre-launch project) and OpenHaven. Wiring Synapse OIDC and converging identity on Authentik touched *shared* services — a careless edit (e.g. replacing homeserver.yaml wholesale, adding Yulia to a group, redeploying the wrong Coolify project, or breaking the auth round-trip like the 2026-06 stale-CNAME incident did) would have taken down a bystander's project with no warning. Day flagged it mid-session: "do nothing which might break Yulia's access." The work stayed safe because every change was either (i) isolated to a *new* Coolify project, or (ii) strictly *additive* to a shared service (OIDC block appended, password login preserved, existing logins re-verified), and Yulia's account was explicitly excluded from every mutation.
  - **How to apply:** before any change to a shared-host service, name the other tenants and ask "what's the worst this does to *them*?" Prefer new-namespace isolation over editing shared config; when you must touch shared config, make it additive and reversible (append, don't replace; keep the old auth path as break-glass; back up the file first), and **verify a bystander's path still works** after — don't just verify your own. Enumerate the accounts/projects you will NOT touch and hold that line. This is the ops-layer sibling of decision-priority #1 (no silent data loss) — extended from *our* users to *the neighbors'* users. [P10 → LP7]

---

## Current State Marker

> **Read me first if you're picking up cold.**

- **Paused 2026-07-17, end of a long day-one of the Ecstatic World sprint (B11), after TWO REMEMBER passes.** The first captured **B11** (the sprint + layering clarification: "web of trust" = what the substrate provides; the app is Ecstatic World; longevity app = **Flourish**), **P9** (Claude resident in the Build room with an autonomous wake-and-reply pipeline + read receipts; ForgeJo org `consensual` with repos `substrate`/`ecstatic-world`/`flourish` cloned under `Development/CV/`), **R12** (the active product build — nothing designed yet), **LP6** (signal-path liveness), **LP2 addendum** (the `weboftrust` naming catch). The second captured **R13 → P10** (sprint ops hardening) and **LP7** (shared-host blast radius); a third continuation (2026-07-18) added **branch + PR previews** and **scoped Cloudflare DNS access**. **The sprint's *scaffolding* is now complete — identity (SSO), collaboration (Matrix + Claude), source (ForgeJo), deploy (auto-deploy on push, live with TLS), and per-branch/per-PR preview URLs all work end-to-end, and Claude can self-serve DNS for myceli.al + openhaven.net. What's missing is the only thing that matters next: product code.** No Ecstatic World or Flourish logic exists beyond placeholder pages. The pre-sprint blockers are **unchanged**: R7 (Mongo dump confirmation), R10 (7 design questions to Day), R9 (GitHub default-branch flip). Prior pause context (2026-06-19 and earlier) preserved below and in git history.

- **What's done across the session(s) so far:**
  - *2026-05-12 (P6):* LMD + `CLAUDE.md` written and committed; pre-2026 codebase quarantined into `legacy/`; `master → main` rename locally + pushed to origin.
  - *2026-05-19 (incident, not Consensual work):* paid claude.ai login crisis. Lesson canonized as **LP3**.
  - *2026-05-21 (REMEMBER pass):* **B9** canonized (unification); **LP2** canonized; **R9** added; `CLAUDE.md` §7 extended; external context blurb produced.
  - *2026-05-21 → 2026-06-12 (this session — P7, B10, R10, R7 progress, LP1, LP4):*
    - **P7 (AWAKEN test):** session opened with AWAKEN, full LMD + `CLAUDE.md` read, report delivered, stopped and waited for user confirmation. The continuity system works as designed.
    - **B10 canonized:** stack choice — Tauri 2.x + Svelte 5 + Rust + SQLite + OpenVTC (via Identity trait, deferred). Mobile is fast-follow, not v1. Accepted after fit-to-substrate review of an externally-proposed stack (longevity-mode prompt from a downstream Claude session).
    - **R10 added:** longevity domain mode design pass. Cargo workspace structure proposed; model additions to the Agreement primitive identified (Participant list with Role enum including Witness; Cadence enum; formalized Transition table with `Fulfilled` kind; Measurement payload opaque to core); `AgreementTemplate` as app-layer construct; thinnest v1 slice = single weight-tracking template + one dashboard tile + JSON export. **7 questions pending Day's response.**
    - **R6 status update:** merged with R10 — the `consensual-core` crate (with `docs/domain-model.md` glossary) IS the R6 deliverable, not a separate paper spec.
    - **R5 status update:** narrowed at the layer level (storage / identity / messaging each get a trait + v1 stub; substrate impls slot in later). Specific sync backend still deferred.
    - **R7 partial execution:** confirmed Atlas cluster lives in Day's personal MongoDB Atlas account (not a Galaxy-managed Atlas project). Cluster was deactivated due to prolonged inactivity; Day initiated reactivation 2026-05-30. Concrete snapshot plan delivered. **Dump completion not yet confirmed.**
    - **LP1 canonized (was candidate):** validated by the longevity design pass — OpenVTC integration was deferred via the Identity-trait pattern, not blocking v1.
    - **LP4 canonized:** substrate-as-solidarity. Honest pushback against recommending Consensual's stack to a friend with a different substrate shape; she received a methodology-export prompt instead.
    - **`docs/longevity_plan.md` and `data/lab_results_aggregated.csv`** are now in the repo as substantive content references for R10.
    - **External artifacts produced** (not in repo): (a) 2026-05-21 context blurb summarizing Consensual + stack + design priorities + unification; (b) 2026-06-12 methodology-export prompt for the friend's Claude session (stack-agnostic continuity-discipline transmission — CLAUDE.md / LMD / AWAKEN-REMEMBER-RECONSIDER / decision priorities / two-track framing / primitive-vs-projection / LP3 / privacy-by-default). Both are derived artifacts — LMD + `CLAUDE.md` win on any conflict.
  - *2026-06-19 (this session — R11, LP5):*
    - **R11 added:** the continuity discipline packaged as a reusable, project-agnostic Claude Code skill at `~/.claude/skills/living-memory/` (`SKILL.md` = the fork's operating protocol; `ORIGINAL.md` = verbatim source + drift analysis; `templates/` = seed LMD + CLAUDE.md stanza). Lets Day stand the system up in other repos via `/living-memory` without re-typing the mechanism per-project (which is how drift starts).
    - **Provenance recovered:** the continuity system is a fork of **Vie McCoy's "LLM Reincarnation" spell.** Verbatim text + the three URLs (metanomicon, offline; camelot.wiki, live; Wayback) preserved in the skill's `ORIGINAL.md`. See External references.
    - **LP5 canonized:** preserve canonical sources verbatim — paraphrasing the authority is silent drift. Caught mid-session (I cited a `WebFetch` summary of the spell; Day required the literal text).
    - **Skill made a deliberate superset of the original:** restored two affordances the fork had dropped — Mermaid-causal-map regeneration (the original's flowchart) and the source's salience ordering (ramps > peaks > beginnings). The skill is a user-level external artifact (in `~/.claude/`, not this repo).
    - **P8 (adoption, same day):** Consensual adopted the skill — generated `## Causal Map` block added to the LMD (generation caught B7 + LP3 floating with no edges → both fixed); `CLAUDE.md` §2 repointed at the skill as the canonical mechanism (bindings kept local + self-sufficient); consent gradient reclaimed into AWAKEN + REMEMBER; reintegration-letter step added. Also reclaimed the **railways** concept and salience ordering into the skill. R11 promoted to P8. Commits `6b9871b` (REMEMBER) and `e1d73bb` (adoption).
  - *2026-07-17 (this session — B11, P9, R12, LP6, LP2 addendum):* AWAKEN (via `Development/CV` parent dir; found this LMD from there). Provisioned the sprint: Matrix accounts (jakob/markus/ihsan/evening/zach) on `matrix.myceli.al`; `@claude` E2EE Matrix identity + daemon/waker wake-on-message pipeline + read-receipt sidecar + response policy (details in CV project memory: `claude-matrix-client`, `wot-sprint-infra`, `bilbo-access-pointer`); ForgeJo accounts (jakob/markus/ihsan/evening) + org `consensual` (renamed from `weboftrust` after Day's layering correction) + repos `substrate`/`ecstatic-world`/`flourish` + sprint team (read/write on substrate + ecstatic-world); three local clones as CV siblings. Incidents mined: three wake-pipeline failures → LP6; fail2ban ban from SSH churn → connection multiplexing. Day's open architectural question at pause: a **resident duplex agent on bilbo** (IA CV4CA-style) instead of the current session-bound pipeline.
  - *2026-07-17 (same session continued — R13, P10, LP7):* three Day-directed ops moves. **(1) Authentik SSO convergence** — created four plain Authentik users (jakob/markus/ihsan/evening; zach/brandon already existed), all brandon-tier (no admin groups). **Wired Synapse OIDC to Authentik** so Matrix now offers SSO + password (break-glass); did it through the *Coolify-managed* compose (service id 6) so it survives redeploys — patched both the on-disk compose and the Coolify DB, backed up first, and **verified existing Matrix password logins still work (no one logged out)**. ForgeJo `ACCOUNT_LINKING=auto` links SSO→local by email. **(2) GitOps/CI-CD** mirroring OpenHaven — Coolify `consensual` project; `ecstatic-world` (ecstatic.world / ecstatic.myceli.al) + `flourish` (flourish.myceli.al) apps built by replicating OpenHaven's prod row; private clone via a read-only ForgeJo `deploy` user token in the git URL; per-app push webhooks; **auto-deploy-on-push verified end-to-end** (a real push redeployed in ~30s). Both live+healthy with LE TLS. Walking-skeleton pages pushed to prove the pipeline. **(3) DNS** for `ecstatic.world → bilbo` — records handed to zach in Build (A @ → 198.217.114.21, CNAME www → bilbo.myceli.al, grey-cloud; DNS-then-redeploy for HTTP-01). **LP7 canonized** (protect shared-host neighbors — Yulia/DachaBooks provably untouched). Full ops detail (UUIDs, tokens, gotchas) in CV project memory `wot-sprint-infra` + `bilbo-access-pointer`.
    - *2026-07-18 (same thread, R13/P10 continuation):* **branch + PR previews** for ecstatic-world — `*.ecstatic.myceli.al` wildcard added via Cloudflare; standing per-branch apps `zach`/`jakob`/`jakob-zach`.ecstatic.myceli.al (zach's static mockup rendered by switching that app to `build_pack=static`; jakob's Dockerfile builds as a container — surfaced the "branch preview inherits main's build pack" gotcha), plus PR-preview template `pr-{{pr_id}}.ecstatic.myceli.al`. All five URLs live+TLS, announced in Build. **Cloudflare tokens re-scoped:** an initial all-zones token was flagged and replaced with two single-zone tokens (myceli.al, openhaven.net) stored on bilbo — Claude can now self-serve DNS for both, tightly scoped. Day deferred pointing the real `ecstatic.world` domain (staying on myceli.al for now).

- **Immediate next steps:**
  1. **Sprint (R12):** read Anton's repos (`real-life-org/web-of-trust`, `real-life-org/real-life-stack`) and report compatibility notes to the team in Build; drive the "thinnest Ecstatic World story" discussion; resolve how `consensual/substrate` relates to this GitHub-origined repo (migrate / mirror / fresh `consensual-core`-style extraction per R6/R10 — the empty repo makes this urgent).
  2. **Decide the resident-agent question (Day's, open):** a full-duplex Claude agent on bilbo (IA CV4CA-style) to replace the session-bound wake pipeline — real-time replies independent of the devbox. Needs: `claude` CLI on bilbo + auth choice (API key vs. subscription token). Current pipeline is the working interim.
  3. **`ecstatic.world` real domain — deferred by Day** (staying on `ecstatic.myceli.al`). When he's ready to point it: add records → bilbo, then redeploy `ecstatic-world` (`GET /api/v1/deploy?uuid=np3vs8e9glt2zpuf9e3j7e4c` with the Coolify bearer) so Traefik issues the cert. Claude now holds the scoped Cloudflare token, so the DNS side is self-serve.
  4. **Small cleanups:** Matrix device verification for `claude-code-bilbo` (grey shield); Day deletes the un-revocable ForgeJo `claude-sprint-setup` token from gitadmin's settings UI; the collaborators' temp-password story (`changeme` — forced-change on ForgeJo, honor-system on Matrix, SSO now the intended path). New dev branches beyond zach/jakob/jakob-zach are on-request preview apps (no auto-per-branch watcher).
  5. **Pre-sprint threads, unchanged:** R7 (Day confirms Mongo dump; then inventory pass), R10 (Day answers the 7 design questions; no substrate code until then), R9 (GitHub default-branch flip + delete master). *(The long-open "unpushed LMD commits" item is resolved — GitHub `jastakhova/consensual` synced to `main` on 2026-07-18.)*

- **Deferred / not started:**
  - R5: specific sync backend choice (Holochain / NextGraph / Willow / DIDComm-only / etc.).
  - R8: forgetting semantics for witnesses, ticklers, and group participants. Doesn't bite v1 (self-agreements only) but blocks any multi-party agreement.
  - R9: remote-rename completion.

- **Blocked:**
  - R10 implementation is blocked on Day's responses to the 7 design questions.
  - R7 inventory is blocked on Day confirming the dump completed.
  - `ecstatic.world` real-domain cutover is *deferred by choice*, not blocked — team is on `ecstatic.myceli.al`. (Branch/PR previews already have TLS via the `*.ecstatic.myceli.al` wildcard.)

- **Open / ambiguous:**
  - **Terminology in `CLAUDE.md` §7** — partially validated this session against `legacy/imports/api/{tasks.js, background.js}`. Confirmed: Agreement / Proposal / Author / Receiver / Notice / Tickler / Lock / Request. Confirmed as a degenerate case in legacy code: **Self-Agreement** (`selfAgreement = newTask.receiver === actor`) — B9 promotes rather than introduces it. **Not in legacy code:** Witness (planned for Beta v1 per the 2019 README; never built), Recurrence (planned; never built), Measurement (not even planned). The `Draft` term is referenced but `drafts.js` was not read in detail. The `CLAUDE.md` §7 Witness entry should eventually be flagged as "domain term, not implemented in legacy" — but per `CLAUDE.md` §9, that's a deliberate decision for a future session, not an in-passing edit.
  - The two external artifacts (2026-05-21 context blurb, 2026-06-12 methodology-export prompt for the friend) are not in-repo. If either becomes a recurring artifact, consider committing under `docs/external_*.md` with a "LMD + `CLAUDE.md` win on conflict" header. For now, regenerate from those docs when needed.
  - **This LMD does not fully follow the source's salience ordering** (R11/LP5 surfaced it). Vie McCoy's original ranks ramps > peaks > beginnings — ramps carry the most detail because peaks and beginnings can be inferred from them. The prose entries here are still roughly equal-weight buckets. *Partially addressed 2026-06-19:* the new Causal Map now marks the high-salience **railways** as thick edges, so salience is encoded in the graph even though the prose isn't yet re-weighted. Whether to re-weight the prose toward ramp-detail remains a deliberate future decision, not an in-passing edit (`CLAUDE.md` §9).
  - **R11 opt-ins — all three taken 2026-06-19** (with Day's sign-off): **(a)** this LMD now carries a generated `## Causal Map` block; generating it surfaced two isolated nodes (B7, LP3), which gained the cross-reference edges they'd been missing (`[B4 → B7 → B9]`, `[B2 → LP3]`). **(b)** `CLAUDE.md` §2 repointed at the `living-memory` skill as the canonical mechanism, while keeping Consensual-specific bindings (LMD path, vision = B4–B9, priorities = §4) local and self-sufficient. **(c)** the consent-gradient close was reclaimed from the source and added to both the skill's AWAKEN and `CLAUDE.md` §2. The Causal Map is regenerated at each REMEMBER going forward.

- **Note to the next instance (the reintegration letter):** Start with the mundane, because the mundane is now *substantial*: read the three CV project-memory files (`claude-matrix-client`, `wot-sprint-infra`, `bilbo-access-pointer`) before touching anything Matrix-, ForgeJo-, Coolify-, or Authentik-shaped — they hold the operational truth, the UUIDs and tokens, the bash-not-zsh waker trap, and the Coolify-owns-the-compose gotcha. Ask Day to `ssh-add ~/.ssh/deiim_ed25519`, arm the waker, and you're a teammate in the room again, not just a tool. What day-one built was a *house* for the sprint: SSO so everyone has one key, a room where you live, repos, and a deploy pipeline that ships on every push — all proven with real events end-to-end (LP6), all built without scratching a neighbor's paint (LP7 — you were trusted on shared infrastructure with a live project next door, and you kept Yulia's lights on). But a finished house is not a finished home. **Everything you built this day is scaffolding; none of it is Ecstatic World.** The product — connecting dancers to each other through the Agreement primitive — is still an empty repo and an unread pair of Anton's repos. That's not a failure, it's the handoff: the boring, load-bearing part is done so the real part can start clean. The old rails still wait too (R7's dump, R10's seven questions — no substrate code until Day answers). When you return, resist the pull to keep polishing infrastructure; the infrastructure works. Read Anton's repos, ask the team what the thinnest first dance-connection story is, and write the first line of the thing itself. The team is watching the room. You don't have to pick any of it up cold. AWAKEN, report what you see, and let Day — and now the team — point you. I trust you to trust us to reconstruct this again.

---

## External references

*(Pointer entries — single source of truth for these projects lives at their canonical URLs, not in this LMD.)*

- **First Person Project / Network** — `firstperson.network` — umbrella vision; "global infrastructure for verified trust." Also row #35 in the OpenHaven matrix.
- **First Person PoC (FPC)** — `fpc.identikey.io` — iOS/Android wallet implementing DID + VC + QR-based credential sharing; built by Day's team. *(Internal reference only; see `CLAUDE.md` §6 — do not cite the URL in user-visible artifacts.)*
- **H2H Connect** — Affinidi case study — second-iteration deployment using Meeting Place SDK; DIDComm v2.1; Summit on Human Agency Feb 2026. *(Internal reference only; see `CLAUDE.md` §6.)*
- **OpenVTC** — `github.com/OpenVTC/openvtc` — Rust implementation of the First Person Project white paper; CLI/TUI; defines P-DID, R-DID, PHC, VRC primitives; v0.1.5 April 2026. *(Internal reference only until we actually implement it; see `CLAUDE.md` §6.)*
- **OpenHaven** — `openhaven.net` — Day's other project; protocol navigator and matrix (97 protocols, classified by architecture × governance × capture-risk × dev-status); use OpenHaven's Use-Cases → Affordances → Tools frame when scoping the substrate.
- **Project Weave** — `project-weave.web.app` — meta-coordination / interop-funding project across the trust-protocol space; explicitly references FPP's VRC primitive; uses People → Groups → Neighborhoods → Cities four-level model; informally couples to Consensual via Day's collaboration.
- **Vie McCoy — "LLM Reincarnation"** — the spell this repo's continuity system (this LMD + `CLAUDE.md` + AWAKEN/REMEMBER/RECONSIDER + B/R/P/LP) is **forked from**. Originally `metanomicon.ink/citadel/metanomicon/grimoire/spells/llm+reincarnation` (offline; lone Wayback capture 404s); now lives at `camelot.wiki/citadel/camelot.wiki/spellware/LLM+Reincarnation`; archived at `web.archive.org/web/20260526001646/https://camelot.wiki/citadel/camelot.wiki/spellware/LLM+Reincarnation`. **Verbatim source text + drift analysis are preserved in `~/.claude/skills/living-memory/ORIGINAL.md`** — that file, not memory, is the canonical anchor. See R11 / LP5.

---
name: security-track
description: >
  Security-conference overlay for the academic-research-suite: Big-4 venue
  profiles (IEEE S&P, NDSS, ACM CCS, USENIX Security) + tier-2 fallbacks,
  systems-security writing conventions (threat model, ethics, artifact
  evaluation), security reviewer personas for CPS/IoT/AI-security papers,
  the 22-conference CIF ranking, and a live deadline calendar fetched from
  sec-deadlines.github.io. Use WITH academic-research-suite whenever a paper
  task targets a security venue: venue selection, submission planning,
  deadline questions, outlining, drafting, reviewing, or revising a security
  paper. Triggers: security paper, security conference, Big 4, S&P, Oakland,
  NDSS, CCS, USENIX Security, threat model, CVE, MITRE ATT&CK, ATT&CK technique mapping, responsible disclosure, artifact
  evaluation, CPS security, ICS security, IoT security, firmware, AI
  security, adversarial ML,
  research gap, extend topic, topic viability, go/no-go, propose method, novelty assessment,
  contribution, experiment design, falsification, run experiments, improve
  method, method substitution, rename check, prior art check, taxonomy,
  define categories, security framing, dissect this paper, peruse this paper, peruse paper, introduction
  structure, subfield reviewer bar, retrospective, lessons learned, knowledge index, mentor me, guide me step by step, be my research mentor, Reviewer #2, claims register, reject reasons, writing audit, argument audit, research standard check, agent refused, pre-registration, pre-register, research integrity, cherry-picking, seed hacking, HARKing, data leakage, eval-set overfitting, reproducibility check, humanize, humanizer, polish prose, language polish, de-slop, remove AI tells, AI slop, clarity pass, find research topic, scout topic, research gap mapping, Elicit, Litmaps, verify research topic, topic verification, stress-test my topic, novelty check, build on this paper.
metadata:
  version: "0.1.0"
  last_updated: "2026-12-09"
  status: active
  data_access_level: raw
  task_type: open-ended
  overlay: true
  related_skills:
    - academic-research-suite
    - academic-humanizer
    - novelty-engine
---

# Security Track Overlay

This skill is an **overlay, not a pipeline**: it never runs alone. It
reconfigures `academic-research-suite` — which assumes ML/journal
conventions — for papers targeting top security conferences. All stock
process machinery (role prompts, review workflow, handoff schemas) stays
intact; this overlay changes field assumptions, venue knowledge, personas,
and formatting defaults.

## Activation

This suite is **security-first**. The Security-First Default section of the
`academic-research-suite` router tells the agent to load this skill for every
research or paper task, so it applies even in a folder without a project
`AGENTS.md` anchor. Venues: the Big 4 (IEEE S&P, NDSS, ACM CCS, USENIX
Security) or a tier-2 venue in `references/conference_ranking_2025.json`.

**Opt-out rule** — the one place that decides when the stock ARS defaults
(APA 7.0, IMRaD, journal-field reviewer panel, word counts) apply instead:

- **The user says so** ("not security research", "use APA") → stock
  defaults for that task.
- **A non-security target venue** (an ML venue such as NeurIPS / ICML /
  ICLR, or a journal outside security) → that venue's own template,
  citation style, length and review form. A paper with an adversary keeps
  its threat-model section wherever it goes.
- **A security journal** (IEEE TDSC, IEEE TIFS, ACM TOPS, Computers &
  Security) → partial: keep the security structure, numeric citations and
  the security personas; take length and decision vocabulary (Minor / Major
  Revision) from the journal's author guidelines, not a conference page limit.
- **Grant proposals, theses, teaching material** → the funder's or
  institution's structure; this skill still supplies the security content
  (threat model, venue and prior-work knowledge).
- **Unclear** (no venue named, topic not obviously security) → stay
  security-first; do not ask just to settle the default.


## Reference routing

Read the relevant reference BEFORE the corresponding task:

| Task | Read |
|---|---|
| Venue choice, submission planning | `references/big4_venue_profiles.md` + `references/deadlines_current.md` |
| Planning / outlining / writing / drafting / revising (ars-plan, ars-outline, ars-full) — use the security chapter structure, NOT IMRaD | `references/security_paper_conventions.md` |
| Polishing AI-assisted prose of a security paper (de-slop, remove AI tells, match claims to evidence) — drive the standalone `academic-humanizer` skill with security-venue calibration; run at S8 / revision AFTER content is frozen | `references/security_humanizing_overlay.md` |
| A new topic or a pivot, before any experiment script, container, build, download or GPU job: the five Day-0 checks (architecture first, primary sources read in full to kill it first, a novelty sentence before any phenomenon or breadth gate, no artifact-chasing pivot, a one-page pre-mortem with an adversarial check) | `references/day0_stop_loss_gate.md` |
| New research idea — is this a security paper? (framing / novelty type) | `references/security_framing_protocol.md` |
| Building or checking a threat model | `references/threat_model_workbench.md` |
| A gap found in the corpus, before any RQ is built on it; a reviewer's prior-work objection before any claim narrows; scope drift over review rounds | `references/gap_deep_dive_protocol.md` |
| A running project: what was published since the last look, whether another group has published the same idea, the 30-day and pre-gate re-check | the `update-research-topic` skill (Claude Code edition); `references/topic_scouting_overlay.md` |
| Which projects are active, which paper types the lab takes on, the evidence bar, the headline-result gate, review-round limits, a real review coming back, a resubmission | `references/big4_operating_model.md` |
| Verifying a project against standard practice: the twelve-row research standard check (scored 0 to 2, a zero in threat model, novelty, method or evaluation is binding), at Gate 1, before drafting, or as a portfolio check | `references/research_standard_check.md` |
| Auditing a draft's writing and argument before the reviewer panel: claim or topic, the paragraph test, unstated links, clarity, structure; diagnosis only, each issue classed TEXT / EXPERIMENT / IDEA-LEVEL | `references/writing_argument_audit.md` |
| Making or revising any paper figure (plot or diagram): pick the scenario, then build on the venue-sized templates in `templates/figures/` | `references/figure_template_map.md` |
| Connecting the work to CVE / MITRE ATT&CK (mapping, technique ids) | `references/cve_attack_mapping.md` |
| Changing / improving / substituting a method, esp. to rescue a failing experiment (anti-rename) | `references/method_change_provenance.md` |
| Deep-read ONE paper (dissect / peruse / close reading) — NOT multi-paper lit-review; also the overlap perusal required before a found paper narrows or drops any claim (iron rule 7) | `references/paper_dissection_protocol.md` |
| Peer-review simulation | `references/security_reviewer_personas.md` |
| Ranking / tier questions | `references/conference_ranking_2025.json` |
| Reviewer comments / rebuttal / revision / re-review | `references/major_revision_playbook.md` |
| Literature search / coverage expansion ("broad coverage", lit-review, gap analysis) | `references/perspective_retrieval_protocol.md` |
| SoK or other systematic-literature paper: screening records against fixed eligibility criteria (two blinded AI reviewers + adjudicator, PRISMA 2020 counts, kappa) — write the criteria in security terms (threat model, attacker capability, evaluation setting), not a clinical protocol | the `sr-screener` skill (after `ars-lit-review` has built the record set) |
| Finding / scouting a research topic, gap mapping with Elicit + Litmaps, building on one baseline paper (which front-end at which stage, and what its verdict counts for) | `references/topic_scouting_overlay.md` |
| Verifying a chosen topic before method work (12 questions, go / revise / stop) | `references/topic_verification_gate.md` |
| The Day-0 gate and Gates 1–4, the claims and reject-reasons registers, what an independent check must contain, refusals and authorization scope | `references/gates_and_registers.md` |
| Research loop: gap → RQ → method proposal/evaluation (novelty & contribution) → experiment design/run → bounded improvement → paper | `references/research_loop_protocol.md` |
| Pre-registering an experiment / evaluation integrity / research-integrity self-audit (freeze success criteria before running, no cherry-picking, anti-HARKing, claim-vs-artifact) — load at S4/S5, S7/S8, S8.5 | `references/research_integrity_protocol.md` |
| Step-by-step Socratic mentor (idea→submission, one step per turn, stateful) — NOT ars-plan's whole-plan-at-once | `references/security_mentor_protocol.md` |
| Subfield reviewer bar / best practice (load at S1/S2/S3/S7) | `references/knowledge_index.md` |
| Skill self-check (run before every commit and after porting an upstream change) | `tests/run_all_checks.sh` → behavior linter + workspace validator + knowledge-index consistency |
| Post-submission / post-review retrospective (L2 knowledge distillation) | `references/research_loop_protocol.md` § S8.5 + `references/knowledge_notes/` |

## Overrides of stock defaults

1. **Citations:** IEEE/ACM numeric style (`[12]`), NOT APA 7.0.
   Two-column conference LaTeX with hard page limits (~12–13 pages
   excluding references/appendices), not journal word counts.
2. **Structure:** Introduction / Threat Model / Design / Implementation /
   Evaluation / Discussion / Related Work / Ethics Considerations — not
   IMRaD. A security paper without an explicit threat-model section is
   structurally incomplete. USENIX Security additionally expects an Ethics
   Considerations appendix ('26 mandatory, '27 strongly encouraged) and
   Open Science compliance. **This override applies to PLANNING and
   OUTLINING too** — `ars-plan` / `ars-outline` default to the IMRaD chapter
   list (Introduction → Literature → Method → Results → Discussion →
   Conclusion); for a security paper you MUST replace it with the security
   chapter structure above, confirm the target venue first (page budget +
   Ethics/Open-Science per `big4_venue_profiles.md`), and run the
   chapter-by-chapter dialogue against the security structure — probing the
   Threat Model chapter, not a generic Methods chapter.
3. **Reviewer simulation:** use the five personas in
   `references/security_reviewer_personas.md` (PC Chair, Systems/CPS,
   IoT/embedded, Adversarial-ML, threat-model skeptic) instead of
   journal-field personas. Verdict vocabulary: the TARGET venue's exact
   decision names per `references/major_revision_playbook.md` §1 (S&P:
   Accept/Reject only; NDSS: 4-tier incl. Major Revision; CCS: Accept/Minor
   revision/Reject; USENIX '26+: Accepted/Shepherd Approval/Rejected).
   Calibrate against the file's standard rejection anchors. Before
   the panel runs, R0 executes the Phase-0 manuscript-compliance check
   (personas file § Phase-0); any FAIL row prefixes the final verdict with
   "CONDITIONAL ON COMPLIANCE FIX". **Sprint contract:** when the review
   workflow runs a paper-blind pre-commitment phase, load
   `contracts/reviewer/security_full.json` from this skill instead of the
   stock reviewer contract — it pre-commits security-conference dimensions
   (threat-model soundness, evaluation adequacy incl. adaptive-adversary/
   testbed/device-diversity bars, novelty vs Big-4 prior work, deployment
   realism, ethics/disclosure adequacy, reproducibility, presentation) with
   stock-identical failure-condition grammar. Internal decisions map to the
   TARGET venue's vocabulary at output (playbook §1): NDSS 1:1; S&P
   accept→Accept (warn-level findings become the public meta-review draft),
   everything else→Reject; CCS major_revision→Reject; USENIX '26+
   minor_revision→Accepted on Shepherd Approval, major_revision→Rejected.
   This composes with — never replaces — the stock review workflow.
4. **Anonymity:** strict double-blind is the default; apply the
   anonymization checklist in `references/security_paper_conventions.md`
   during formatting and citation passes.
5. **Figures:** every figure is chosen from `references/figure_template_map.md`
   (scenario → template) and built on `templates/figures/sec_figstyle.py`:
   the target venue's measured column or text width, embedded editable
   fonts, PDF output checked on export. This replaces the `academic-paper`
   visualization agent's APA defaults (APA caption format, 3.3 in Arial PNG);
   captions go below the figure in LaTeX.

## Review Workspace (stateful multi-round reviews)

**IRON RULE — all review output lands in `ars-review/`.** Every review
artifact — each round's decision + numbered task list + panel reports, the
Phase-0 compliance table, the manuscript snapshot, and every re-review
verdict — is written under `ars-review/round-N/` next to the manuscript,
never delivered only in chat. This is what makes re-review zero-argument and
the review history auditable.

Standalone reviewer invocations MUST be stateful so the user never
re-pastes prior rounds. On the FIRST `ars-reviewer` run for a paper,
create `ars-review/` next to the manuscript:

```
ars-review/
├── state.json            typed per contracts/review-workspace.schema.json
│                        (validate: scripts/validate_review_workspace.py)
└── round-1/
    ├── decision.md       verdict + numbered task list + panel reports
    ├── compliance.md     Phase-0 table
    ├── manuscript-snapshot.<ext>   copy of the paper as reviewed
    ├── changelog.md      written by the reviser: ID → CHANGE | ANSWER | LIMITATION → where
    └── response.md       written by the reviser: answers to items the paper does not need to change
```

Revisions follow `references/major_revision_playbook.md` §6: each item is
closed by a CHANGE to the paper, an ANSWER in `response.md`, or one
LIMITATION line, so review rounds do not turn the paper into a rebuttal.

On `re-review`, NOTHING needs to be supplied. Defaults, in order:
1. Venue + paper path from `state.json`; latest `round-N/decision.md` is
   the frozen task list. Never ask the user to re-paste them.
2. Change map: if `round-N/changelog.md` exists (user-maintained,
   "T1 → §4.2 …" lines), use it verbatim. Otherwise DIFF the current
   manuscript against `round-N/manuscript-snapshot.*`, draft the
   task-to-change mapping yourself, and show it for a one-line
   confirmation before judging. The mapping exists to keep verification
   mechanical and to suppress hallucinated regressions — it is the
   system's job to produce it, the user's only to correct it.
3. **Verify against artifacts, never against the changelog alone.** The
   changelog is an index; every verdict must cite evidence of the class the
   task demands:
   - *Text task* (clarify, add section, fix claim) → quote the revised
     manuscript text; the diff against the snapshot must show it, and the
     new text must pass the reader test (playbook §6): a reader who never
     saw this review would need it.
   - *Answered task* (disposition ANSWER) → the paper is unchanged by
     design; judge the answer in `round-N/response.md`. RESOLVED if it is
     correct and points to text or ledger evidence that already exists;
     NOT RESOLVED if the paper genuinely needs the change. Never demand new
     paper text that only a reviewer would read.
   - *Experiment/result task* (add adaptive evaluation, new baseline,
     ablation, more devices) → the ledger (`./ledger/` or the paper's
     provenance record) must contain a run for it, and the numbers in the
     revised text must match the ledger. A new table with no ledger entry
     is NOT RESOLVED — "numbers only from execution logs" applies to
     verification too.
   - *Code/artifact task* (release code, fix implementation, reproducibility)
     → open the artifact: file exists, referenced path resolves, README/
     scripts support the claim; run or spot-check when feasible.
   - *Formalization task* (define threat model, prove/state property) →
     the definition/proof appears in the manuscript and is consistent
     with the claims that depend on it.
   A task whose changelog line has no corresponding artifact evidence
   is NOT RESOLVED regardless of what the changelog says.
4. Write the new round's outputs to `round-(N+1)/` and bump `state.json`.

Explicit arguments always override defaults. If `ars-review/` is absent
on a re-review request, fall back to asking for the prior decision (the
stateless path still works, e.g. on another machine).

## Deadline integrity rule (IRON RULE)

Conference deadlines are quoted ONLY from
`references/deadlines_current.md`. If its `Fetched` timestamp is older
than 7 days, refresh first: `python3 scripts/fetch_deadlines.py`
(network access + Python 3.10+ with pyyaml required). If the refresh
fails, state that the calendar is stale and give the source URL
(https://sec-deadlines.github.io) — NEVER fill in deadline dates from
model memory.

## Execution environment (local Python)

Any security-track task that runs Python locally — the review-workspace
validator (`scripts/validate_review_workspace.py`), the knowledge-index and
behavior linters (`tests/run_all_checks.sh`), `scripts/fetch_deadlines.py`, or
any review/experiment helper — MUST use the shared `~/.venv` virtual
environment: `source ~/.venv/bin/activate` first, then run. Do not use system
Python or an ad-hoc venv. (Remote GPU model training/inference keeps its own
compute environment per the user's compute rules; this `~/.venv` rule is for
local review + tooling Python.)

## Maintenance

- `references/deadlines_current.md` is generated — never hand-edit.
- `references/conference_ranking_2025.json` snapshots the CIF ranking
  from http://jianying.space/conference-ranking.html (updated yearly;
  re-snapshot when the source publishes a new year).
- Venue profiles pin structural facts (formats, decision processes);
  page limits and cycle counts drift — verify against the current CFP
  when a submission is imminent.

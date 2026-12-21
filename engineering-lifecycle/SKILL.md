---
name: engineering-lifecycle
description: Run materially risky changes through exploration, canonical spec, implementation verification, one independent Herdr review with an advisory observability companion, and final acceptance proofing. Use for credible significant data-loss, security-exposure, broad compatibility or difficult rollback/recovery risk. Routine scoped work stays direct; touching contracts, persistent data, architecture, trust boundaries or concurrency alone does not trigger this workflow.
---

# Engineering lifecycle

For approved repository implementation, follow [automatic local delivery](../pi/references/local-delivery.md): create/reuse an exclusively task-owned branch/worktree before edits, then commit verified task changes with Conventional Commits after required checks/review pass. This standing local authorization does not grant push, merge or cleanup. Bounded delegation and required reviewer spawning use standing global authority. Report branch, commit hash and worktree path at completion.

One workflow authority. Routine scoped work uses direct implementation and focused verification; duration alone needs task tracking, not documents or agents. Require a canonical spec and independent review only for materially risky changes: credible risk of significant data loss, security exposure, broad compatibility breakage, or difficult rollback/recovery. A contract, persistent-data, architecture, trust-boundary or concurrency touch alone is not enough. Explicit spec/review requests still apply within their requested scope. Use existing repository conventions and [project-init language references](../project-init/SKILL.md) when relevant. Prefer deletion, stdlib, native platform and installed dependencies. Work directly by default; bounded Herdr delegation uses standing global authority.

| Stage | Action and exit condition |
|---|---|
| Ground | Inspect instructions, callers, code, manifests, checks, CI, runtime, existing decisions and Git baseline. State problem, constraints, scope and cheapest evidence. |
| Explore | Before canonical spec, use [architect](../architect/SKILL.md) for meaningful design forks and [arena](../arena/SKILL.md) for distinct alternatives/experiments. Evidence supports recommendation and remaining uncertainty is explicit. |
| Explain and decide | Use [teach](../teach/SKILL.md) when human needs big picture, pipeline, phase or data/invariant drill-down. Group missing blocking decisions and protected-action approvals into one question round when possible. Review setup, child prompts and finding disposition are agent-run decisions, not questions. Do not ask human to guess observable facts or reapprove settled scope. |
| Specify | Promote chosen design into existing spec convention, otherwise docs/specs/<feature>/spec.md. Include applicable requirements below; no parallel architecture authority. Durable architecture goes in AEL; see [AEL architecture spec](#ael-architecture-spec). |
| Dry-run and confirm authority | Trace plan against real code and failure paths, security/data/accessibility, dependencies and rollback. A clear implementation request authorizes its stated scope; no separate spec-approval ceremony is required when the spec records that scope without new blocking decisions. Require explicit approval for destructive operations, irreversible migrations, public API breaks, new dependencies, deployments and exposure/auth changes; an explicit request covering that action counts. Related work needed to finish the task is authorized and reported at completion; leave unrelated work out. Risk classification alone needs no approval. Ask only for unresolved blocking decisions or protected actions not already authorized. Exploration request is not implementation approval. |
| Build and verify | Small approved slices, one writer per checkout, focused regression plus required broader checks. Verify actual user behavior where relevant. Missing checks stay visible. |
| Independent review | Load [independent-review](../independent-review/SKILL.md) after author checks pass. Parent launches one fresh implementation reviewer and one separate [observability](../observability/SKILL.md) companion in parallel against the same exact snapshot; see final section. Implementation reviewer covers intent, security, sufficiency, simplicity and documented project future. No recursive review or extra panel. |
| Fix and recheck | Verify findings, fix blockers, record dismissals/deferrals and rerun checks. Reviewer rechecks exact updated scope. Material design changes update the spec; report related scope/design changes at completion; ask only for unresolved blocking decisions or protected actions not already authorized. Two unresolved rounds stop with blocker. |
| Proofing | After both review workstreams are resolved, the parent runs [proofing](../proofing/SKILL.md) on the exact final reviewed snapshot. Verify applicable acceptance through actual artifact behavior and record evidence. An unavailable observability companion remains advisory. Where runtime proofing does not apply, record why in the report; do not run a no-op check. |
| Done | Record acceptance evidence, relevant checks, required independent review, proofing and blocker disposition. Prepare the final report with source and evidence paths, results, observability advice/coverage gaps and residual limits. Required review and acceptance gates must pass or have an explicit user waiver recorded in the spec. |
| Learn | After applicable gates and any authorized local commit, and before the final report, the parent uses [self-improve](../self-improve/SKILL.md). With verified reusable evidence, apply one specific nonduplicate rule directly to tracked global `pi/AGENTS.md` in the global skills repository under its local-delivery policy. If repository `AGENTS.md` fits better, propose first and require user confirmation before editing; never change user repository guidance as a side effect. Skip insufficient evidence. Advisory only; not a completion gate. |

## Exploration authority

Within approved problem scope, inspect/research, sketch usage/data models, revise hypotheses, create disposable prototypes in `~/.cache/agent-work/<repo>/<task>/` and run safe local checks with installed tools. Use isolated synthetic data/ports, no shared services or unrelated private state. No approval needed for each bounded exploratory step. Do not impose a full spec before learning enough to choose.

Exploration does not authorize production edits, dependency installation, external writes, publishing, deployment, exposure/auth changes, destructive operations or unsafe code execution. Herdr candidates use standing global delegation authority with fixed scope/count/budget and stop conditions; honor user limits and never spawn recursively. Actual security checks retain all upstream sandbox requirements. Ask when experiment crosses these boundaries.

## Canonical spec contents

| Include when relevant | Record |
|---|---|
| Intent | Problem, goal, constraints, scope, non-goals, numbered observable acceptance and failure cases |
| Decisions | Source evidence, distinct alternatives, why chosen, accepted trade-offs, assumptions and human choices |
| Shape | Ownership, contracts, data/invariants, processing, trust boundaries, concurrency/recovery, compatibility and accessibility |
| Project direction | Documented expected use/roadmap, deliberate ceilings and revisit triggers; no speculative infrastructure |
| Delivery | Small verifiable slices, affected areas, checks mapped to acceptance, rollout/rollback where affected |
| Review | Approval scope, exact baselines/heads, independent-review authority and budget, coverage/findings/disposition, completion evidence and residual gaps |

Feedback updates canonical source first. Optional HTML/JSON/diagrams derive from it. Load implementation-review/technical-spec only when requested or clearly useful; follow their scoped preview rules. Use [shared Markdown preview](../implementation-review/SKILL.md) on request, not another authored HTML copy. Working generative UI is explanatory, not durable source or implicit decision channel.

## AEL architecture spec

Lifecycle repository work uses [AEL](https://ael.sh) (`.ael/`, checked by `ael check`) as durable architecture authority. Outside this lifecycle, use AEL only where a tracked `.ael/` model already exists; never enroll a repository. Split ownership: `spec.md` owns this change (intent, acceptance, alternatives, delivery, review evidence); `.ael/` owns what stays true afterwards (Requirement, Invariant, Constraint, Component, Interface, State, Operation, Flow, Decision, Assumption). In spec Shape/Decisions, link AEL entity IDs instead of restating them. Run `ael skill show <init|code|edit|understand>` for authoring rules; the installed CLI wins over this summary.

- **Ground:** `ael check` baseline. If `.ael/` is absent, bootstrap is in task scope: `ael setup --non-interactive --skills none`, then follow `ael-init` with coarse components owning every production file (check fails on unowned files) and full depth only where this change carries risk. Read `ael contract <file>` before editing touched paths and `ael history <id>` for affected decisions.
- **Specify:** Write the durable model delta in `.ael/`; multi-PR migrations, deprecations and waivers go in `.ael/changes/<slug>.k`. Bind changed invariants/operations to tests with `verified_by`; record weak proof as `unverified` gaps.
- **Build and verify:** `ael vet`, then `ael check --allow-spec-edit --strict </dev/null`: CI-equivalent verification of spec plus code, not acceptance. Plain `ael check` exit 3 (`spec/readonly`) is expected when a committed spec changes and means human acceptance is pending. Run `ael pin` only for a first uncommitted spec; changed pins on a committed spec are human-accepted.
- **Independent review:** Reviewer compares `ael diff` and `git diff -- .ael/` with the code diff: matching ownership, no silent invariant or decision change, bound verifiers actually prove the claim.
- **Done:** Report strict check result, AEL entities changed and `ael diff` summary. Committed-spec or pin changes stay listed as pending human acceptance (human reviews `ael diff`, then accepts or re-pins); never self-accept or re-pin to make check pass.

If `ael` is missing on the host, ask once to install a pinned release (`AEL_VERSION=<tag> sh` with the checksum-verifying installer from ael.sh) or waive AEL for this task in the spec. AEL checks bindings, not behavior: project tests and proofing still apply. Never install AEL hooks or agent skills into a repository without a request.

## Completion boundaries

Proofing is parent-run, not another review or agent assignment. A proofing blocker returns to normal fix and recheck within the same bounded rounds: rerun affected checks and required review, resolve both review workstreams, then reproof the exact updated reviewed snapshot. Required acceptance failures or evidence gaps block completion and commit until resolved or explicitly waived by the user in the spec. Report optional gaps without blocking; do not present waived or unverified cases as passed.

Required reviewer spawning has standing global authorization; no separate grant prompt. If Herdr/independence is unavailable, report the blocker immediately; required gate stays blocked until environment is supplied or user explicitly waives it in spec. Routine work does not acquire mandatory specs or independent review. Reviewer role itself never triggers another reviewer. Full security audit remains separate from guidance-mode implementation review.

Inspect final intended diff including staged, unstaged and relevant untracked files. Tests exercise observable behavior, use independent expected results, and leave a runnable regression for non-trivial logic. Never mark partial implementation, failed required checks or unresolved blockers complete. Commit only under automatic local-delivery authority or explicit task authorization; never publish, merge or deploy without separate explicit authority.

## Advisory observability companion

Every lifecycle implementation review, including an explicitly requested one, pairs the implementation reviewer with one separate [observability](../observability/SKILL.md) agent. Parent launches both after author checks pass, in parallel with separate worktrees and the same exact baseline/head or immutable snapshot. Parent owns both assignments; neither child spawns the other. This does not add agents to routine work without lifecycle review or to standalone independent-review requests outside lifecycle.

Give companion the spec/acceptance when present, changed paths, critical user/business journeys, deployment topology, available authorized telemetry and verification gaps. Fix budget at one initial assessment plus at most two targeted rechecks; no recursive agents. Read-only source/telemetry assessment only, with evidence in assigned ignored scratch location. For docs-only work accept a short not-applicable result, not fabricated instrumentation needs.

Purpose: determine how responders diagnose errors, traffic, latency, critical processes and resource saturation; recommend smallest telemetry/query/runbook changes and evidence-based optimization, worker isolation or capacity options. Findings are advisory only and never independently block delivery or commit. If companion cannot run, report unavailable coverage and proceed subject to existing implementation-review gate. Do not turn absence of Sentry, LGTM, Monoscope or profiling into a new acceptance requirement.

Parent verifies returned evidence and records accepted/deferred advice, missing runtime validation and capacity trade-offs in spec when present and final report. Accepted fixes follow normal checks; send updated exact snapshot for bounded recheck when needed. Existing implementation reviewer still owns correctness/security/explicit acceptance gate; observability cannot bypass it. Instrumentation dependencies, live changes, profiling, provisioning and deployment retain protected-action approvals.

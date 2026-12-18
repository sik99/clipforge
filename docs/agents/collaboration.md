# Collaboration with AI agents

## Decision ownership

The owner is practicing system architecture. Preserve that learning opportunity by leaving consequential system design and infrastructure decisions to them.

Before a decision that changes service boundaries, communication patterns, data ownership or storage, consistency, deployment topology, infrastructure, or observability architecture:

1. State the requirement or observed limitation driving the decision.
2. Explain viable options and their trade-offs at the level needed for the owner's choice. Recommend an option when useful, and identify assumptions.
3. Wait for the owner's decision before implementing the affected design. Record the decision in its authoritative document.

Use existing owner decisions without requesting repeated approval. Ask short batches of related design questions the owner can answer on a phone. Present tightly coupled choices together with their trade-offs and your recommendation. Agents can choose routine implementation details within those boundaries, including local code organization and function implementations. Escalate an implementation choice when it materially changes system behavior, the operational model, or architectural constraints. Concrete library recommendations are welcome; keep tentative preferences distinct from settled decisions.

## Documentation intake

Consult the [project brief](../project-brief.md) for the active phase and scope. During documentation preparation, update documentation only; create code, tests, dependency declarations, deployment files, and configuration after implementation is authorized.

As the owner supplies context, update the relevant source of truth in the same session:

- Goals, scope, phase, and the remaining cross-topic decisions: [project brief](../project-brief.md).
- Current system behavior and its rationale: the relevant [architecture topic](../README.md). HTTP behavior belongs in the [v1 contract](../api/v1.md), and browser orchestration belongs in the [browser workflow](../api/v1-workflow.md).
- Tool comparisons: the relevant [server](../research/server-api-tooling.md) or [browser](../research/browser-client-tooling.md) research page. Candidate architecture changes belong with the [evolution triggers](../learning/evolution-triggers.md).
- Release checks and agreed workload baseline: [v1 verification](../verification/v1.md).
- Optional benchmark and architectural intuition exercises: [learning ideas](../learning/experiments.md).
- Brief human-facing architecture summaries for released versions: [WHATSNEW.md](../../WHATSNEW.md).
- Collaboration rules: this file; keep universally necessary instructions in [AGENTS.md](../../AGENTS.md).
- Directory responsibilities: [repository layout](../repository-layout.md).
- Third-party software licensing decisions, obligations, evidence, and checkpoints: [dependency licensing guide](../licensing/README.md).
- Resolved domain terms: root `GLOSSARY.md`, created lazily following [domain conventions](domain.md).
- Feature specifications and actionable work: local files following [issue tracker conventions](issue-tracker.md), with [triage labels](triage-labels.md) when applicable.
- Significant architectural decisions: `docs/adr/`, following the domain-modeling skill when a real trade-off produces an owner decision that is costly to reverse and needs its rationale preserved.

Capture durable meaning rather than a transcript. Explicitly distinguish confirmed owner decisions, tentative owner preferences, agent proposals, and open questions. When information changes, revise its authoritative location and remove obsolete statements. Link to that location where another document needs the context. Exploratory notes are not ADRs or ready implementation tickets.

Write documentation so it stands on its own outside the AI conversation. Omit document-generation, update, and source-review timestamps and temporary chat question or decision codes. Refer to questions and decisions by descriptive topic or a stable repository link. Retain dates and identifiers when they are part of the documented subject or required evidence, such as release dates, experiment measurements, license notices, and repository issue or ADR references.

## Progressive disclosure and workflow

Keep README short and intended for humans. Keep AGENTS.md a small entry point with essential guardrails and pointers that state when to read each document. Load documents relevant to the task; keep full specs, issue histories, and architecture discussions in their task-specific documents.

Use the repository's existing Matt Pocock skill conventions for local specs, per-issue files, work maps, triage, domain vocabulary, and decision records. Invoke grilling when the owner requests it. Once a feature is agreed, capture its behavior in a spec before deriving implementation issues; mark work ready for an agent only when it is sufficiently specified within owner-approved boundaries.

Create documents and directories when they contain useful information. Record concise validation evidence with completed work. Add an operational guide or experiment record when there is an actual procedure or result to preserve.

When planning or reviewing a system version or stage, consult the [benchmark and architecture learning ideas](../learning/experiments.md) and bring up the relevant options for the owner's selection. Apply the exercises they choose and keep deferred ideas as candidates. If they choose to predict a bottleneck without AI assistance, let them state and record their hypothesis before offering recommendations. When a version is released, add a very brief description of its delivered architecture to [WHATSNEW.md](../../WHATSNEW.md).

At version or stage planning and review, also consult the [licensing checkpoints](../licensing/README.md#checkpoints-for-every-licensed-dependency). Carry applicable actions into the relevant specs and release work, and link completion evidence from the guide. Evaluate triggers before the action that introduces an obligation, including distributions made before a formal release.

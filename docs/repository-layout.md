# Repository layout

Create directories alongside meaningful files. Use the [documentation index](README.md) to find a topic.

## Current documentation

| Location | Responsibility |
| --- | --- |
| [Root README](../README.md), [glossary](../GLOSSARY.md), and [release notes](../WHATSNEW.md) | Human introduction, resolved terminology, and delivered architecture by release. |
| [AGENTS.md](../AGENTS.md) and [CLAUDE.md](../CLAUDE.md) | Shared agent guardrails and Claude Code entry point. |
| [Documentation index](README.md) and [project brief](project-brief.md) | Task-based navigation, goals, v1 scope, and current phase. |
| [Architecture](architecture/overview.md) | System behavior and diagrams. Keep a diagram or matrix alongside the rules it describes. |
| [API](api/v1.md) | Versioned HTTP behavior, browser workflow, and problem types. |
| [Verification](verification/v1.md) | Agreed release checks and performance baseline. |
| [Licensing](licensing/README.md) | Dependency decisions, obligations, evidence, and checkpoints. |
| [Learning](learning/experiments.md) and [research](research/server-api-tooling.md) | Optional experiments, candidate evolution, and tooling evaluations. |
| [Agent guidance](agents/collaboration.md) | Collaboration, local issue tracker, triage, and domain documentation conventions. |

## Add when needed

These are placement conventions for later work. They do not authorize implementation or require creating any directory now.

| Location | Create when |
| --- | --- |
| `docs/adr/` | An owner-approved architectural trade-off needs a durable decision record. Examples in the domain conventions are illustrative filenames, not decisions. |
| `.scratch/<feature-or-effort>/` | An agreed feature needs a spec, or an exploration needs a work map and per-issue files; follow the [issue tracker conventions](agents/issue-tracker.md). Durable project decisions belong in the documentation above. |
| `src/` | Application implementation is authorized. Keep server/client code here, naming projects after approved responsibilities. A project or folder does not imply an independently deployed service. |
| `tests/` | Authorized automated tests have actual scenarios to verify. Organize by test purpose and the approved application boundaries. |
| `experiments/` | A benchmark scenario or record exists. Keep scenario scripts here, with an optional suite runner, setup, results, machine descriptions, hypotheses, and retrospective evaluation. See the [record ideas](learning/experiments.md#possible-experiment-records). |
| `deploy/` | An approved deployment needs assets, such as Compose files. |
| `docs/operations/` | There is an actual deployment, recovery, observability, or debugging procedure to document. |
| `.local/` | Local development or experiment runtime data is needed, such as database files, uploaded/generated media, worker scratch, or large raw diagnostic and benchmark outputs. This directory is ignored by Git; versioned setup and useful experiment conclusions belong with their source or experiment record. |

Keep supporting material beside the feature or experiment it explains. Choose further subdivisions from real content; avoid speculative service directories and placeholder files.

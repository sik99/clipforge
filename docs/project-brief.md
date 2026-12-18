# ClipForge project brief

## Confirmed goals and constraints

ClipForge is a video-conversion server with a minimalist web client. Its primary purpose is practical experience with distributed system architecture, horizontal scaling, deployment, infrastructure, operations, observability, and debugging, supporting progression toward a Software Architect role. Application coding is secondary and can be delegated to agents.

V1 is a production-relevant local baseline for architecture learning. One modular monolith converts an uploaded local video to MP4 or WebM, and a minimal browser client downloads the result. Use synthetic load. Keep the media scope small. Agents can select routine playback and encoding defaults within the agreed profiles. Bring material changes in user-visible behavior to the owner. Evolve the system through requirements, operational needs, hypotheses, measurements, owner decisions, and verification.

- Publish original ClipForge code under MIT in a public GitHub repository. Actual publication and future Docker/image distribution procedures remain deferred; public source and build instructions do not by themselves require publishing a prebuilt image. See the [licensing guide](licensing/distribution.md#public-source-repositories-build-recipes-and-private-images).
- Finish the v1 system design before designing the modular-monolith backend code. Begin implementation after the backend code design is complete and implementation is authorized.

- Consequential system design and infrastructure decisions belong to the owner. See [collaboration rules](agents/collaboration.md) for the decision workflow.

## Active phase

The v1 system design review is complete. Backend code design comes next. Application code, tests, additional tooling and configuration, dependency setup, and deployment assets require implementation authorization. The root `.editorconfig` and `.gitattributes` are already authorized for formatting and Git line endings. Revisit remaining agent setup when the application project is created.

Design the API and user workflow independently of the frontend framework. Authorized backend implementation can begin while the frontend framework and final client API integration are open. Compare React and Vue prototypes against the same workflow and verify representative HTTP calls before choosing the production client. The manual API GUI and OpenAPI export workflow are decisions for just before backend implementation.

## Next design decisions

- **Backend structure and state.** Outline internal module boundaries, endpoint organization, readiness and public state representation, attempt ownership, and how to uphold the agreed cancellation and publication rules. [Job lifecycle](architecture/job-lifecycle.md) · [HTTP contract](api/v1.md)
- **Persistence and operations.** Design the schema, filesystem durability and deletion mechanisms, remaining operational failure mappings, and recovery coordination. Choose runtime patch, provider, logging technology, and resource budgets when their criteria are known. Local operating procedures and quantitative latency, completion, and error targets remain open. [Storage and recovery](architecture/storage-and-recovery.md) · [Local operation](architecture/local-operation.md)
- **Media and tooling.** Choose routine encoder defaults and the actual build, fixture and development script interfaces, frontend framework, development hosting, and API tooling at their respective stages. [Media processing](architecture/media-processing.md) · [Server API research](research/server-api-tooling.md) · [Browser client research](research/browser-client-tooling.md)
- **Verification.** Use the agreed v1 scenarios to decide test design and placement after outlining the backend. [V1 verification](verification/v1.md)
- **Evolution.** Future service boundaries, physical topology, observability metrics and tooling, and any separate database, object store, or broker depend on requirements and evidence. [Evolution triggers](learning/evolution-triggers.md)

## Benchmark and learning ideas

The [benchmark and architecture learning ideas](learning/experiments.md) collect options for comparable measurements, video workloads, failure experiments, debugging, and the owner's own bottleneck predictions and retrospective evaluation. During version or stage planning and review, the owner chooses which ideas to use, defer, or skip. Their inclusion does not approve an experiment plan or implementation. Persisting detailed benchmark results, machine descriptions, and predictions remains an option to decide when useful.

[WHATSNEW.md](../WHATSNEW.md) is the human-facing place for very brief architecture summaries of released versions; it does not establish a versioning scheme or release schedule.

See the [documentation index](README.md) for task-specific entry points.

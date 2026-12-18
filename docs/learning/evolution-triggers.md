# Architecture evolution

## Evolution triggers to evaluate

| Requirement or observed limit | Candidate response for an owner decision |
| --- | --- |
| Large uploads must resume or bypass application compute | Established resumable upload support or direct object-storage uploads; the application may remain a monolith. |
| Processing must execute or recover on other hosts | Independently accessible durable inputs/outputs and explicit artifact references. |
| Conversion resource use, restarts, or deployment disrupts the API | Independently deployed processing with explicit ownership and reliable hand-off. |
| Queue age or completion time misses agreed targets | Compare concurrency, encoder settings, and per-instance capacity before adding worker replicas. |
| Job-state contention, durability, or access requirements exceed the initial database's limits | Reassess persistence and migration; a replacement database is not preselected. |
| Several client-facing APIs need unified routing or shared edge policies | Evaluate a dedicated API gateway. A controller is an application API, not automatically a gateway. |
| Reporting/status queries have distinct load, ownership, or lifecycle needs | Evaluate separating those capabilities; they may remain in the application API. |
| Broader API access is planned or many clients show synchronized retries | Review whether jitter is needed to spread simultaneous creation retries. |

Requirements can justify infrastructure before a throughput bottleneck appears. Worker extraction alone does not mandate a gateway or reporting service. This table is a set of discussion triggers, not a service roadmap.

## Storage and independent workers

Host-local paths are not an artifact-access contract for workers on other hosts. Storage migration has costs and may change upload routing and recovery behavior.
Candidate for a later distributed phase: keep media in durable, independently accessible storage and job state/references in a database. The API can issue scoped, time-limited upload/download authorization; clients then transfer directly to storage. This is an option, not a selected upload path or storage product. When evaluating storage separation, consider whether independently provisioned capacity would keep job information writable when media storage fills.

If a queue is introduced, messages can carry job identifiers, media references, and conversion parameters rather than video bytes. Workers need durable inputs accessible for retries on another host. Private local scratch is disposable staging; publish output durably before reporting success. Duplicate attempts and retries must not expose partial or conflicting results. Work ownership and hand-off semantics remain open.

Object APIs use independently addressable objects; path-like keys do not imply filesystem semantics. Remote streaming versus local staging depends on format seekability and workload. Per-host caches or pre-staging add coordination and locality concerns and are optional optimizations.

Future worker extraction is a separate evolution candidate: heavy job processing could run in separately started workers, potentially with multiple instances, while the combined frontend/API host continues accepting requests and reporting stored information. This does not require moving frontend hosting to another process or selecting a distinct API gateway product. It does not change the confirmed single-conversion v1 policy. Worker extraction timing, communication/queue technology, ownership, and future resource/concurrency policies remain open.

## Deferred proposals

- **Asset placement proposal.** Use the frontend toolchain's default location for built assets, such as `/assets`, and evaluate keeping runtime source videos and converted results out of the frontend build. Keeping them separate would let the build assets and runtime media follow their own access and retention rules. Both choices await owner decisions. Concrete asset paths, media directories, and retrieval routes remain open. [Confirmed host placement](../architecture/local-operation.md#host-placement-and-api-reachability)
- Evaluate mechanisms for bounded background processing of conversions.
- Evaluate object storage and independently deployed workers when requirements justify them. A broker, gateway, reporting service, and telemetry stack have not been selected.

HTTP `multipart/form-data` is not S3 multipart upload. The latter coordinates separately uploaded parts, completion, and retries/resumption. The owner accepts restarting interrupted uploads from the beginning in v1; resumability is not required. If a future requirement calls for resumability, evaluate established implementations rather than inventing a protocol.
The owner confirmed a fixed delay for local v1. Before broadening API access, revisit jitter to spread retries when many clients encounter a shared interruption. A one-second delay gives a brief interruption time to clear while keeping the pause before the second attempt short. [Retry jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).
For a later remote API, re-evaluate browser-to-API tail latency, hosting and proxy limits, and the duration of recoverable failures before choosing timeout and retry values. Fit any delays and jitter within the user-facing budget. Remote worker execution has its own deadlines and recovery policy because the HTTP submission acknowledges durable readiness. A remote dependency called while serving an HTTP request uses the remaining server budget, including any safe retry. [Guidance on latency and retry budgets](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).

## Server-directed retry delays

V1 uses fixed browser retry policies. Revisit `Retry-After` if throttling, explicit temporary unavailability, or an intermediary calls for server-directed delays. For example, HTTP 503 with `Retry-After: 15` could defer the next request while a reachable server reports an outage. [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.6.4)

## Deployment experiments

Docker remains an option for a packaging or multi-instance exercise. A brief internet-accessible hosted trial is optional. Its provider, execution country, service scope, and timing are open. Local and private operation remains viable if a hosted trial is unsuitable. [Local operation](../architecture/local-operation.md) · [Travel and hosting licensing](../licensing/codec-patents.md#travel-and-foreign-hosting)

## Experiment boundaries

- Use synthetic load; real users are not needed for the learning goals.
- Supported behavior should be production-relevant within its stated limits. A single-node version is acceptable to consider; local resources must not be presented as independent machines.
- Adding replicas with additional per-instance resource budgets is an intentional way to model added nodes, within actual host capacity. Container count alone does not establish added physical capacity or availability.

See [measurement and topology limits](experiments.md#measurement-and-topology-limits) when comparing deployments.

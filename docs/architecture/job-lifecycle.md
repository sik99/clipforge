# V1 job lifecycle

## Job lifecycle

The state names describe the workflow. The public status shape is open.

```mermaid
stateDiagram-v2
    state "Waiting for upload" as Waiting
    state "Uploading" as Upload
    state "Ready" as Ready
    state "Processing" as Processing
    state "Cancelled<br/>Work may still be stopping" as Cancelled
    state "Abandoned" as Abandoned
    state "Failed" as Failed
    state "Succeeded" as Succeeded

    [*] --> Waiting : Job created
    Waiting --> Upload : Upload starts before deadline
    Upload --> Waiting : Attempt stopped before deadline
    Upload --> Ready : Complete source accepted
    Ready --> Processing : Worker picks up job
    Processing --> Succeeded : Success
    Processing --> Failed : Failure
    Waiting --> Abandoned : Deadline reached
    Upload --> Abandoned : Deadline reached after<br/>empty upload or server restart
    Waiting --> Cancelled : Cancel before deadline
    Upload --> Cancelled : Cancel wins over source acceptance
    Ready --> Cancelled : Cancel
    Processing --> Cancelled : Cancel wins over result publication

    classDef phase fill:#edf5ff,stroke:#527da7,color:#142d46
    classDef terminal fill:#f3f4f6,stroke:#737b89,color:#202835
    classDef success fill:#e9f6ec,stroke:#56876a,color:#183825
    class Waiting,Upload,Ready,Processing phase
    class Abandoned,Cancelled,Failed terminal
    class Succeeded success
```

The return arrow uses the deadline for the next upload attempt. A reservation made before the deadline allows the upload to continue past it. See [stage-duration and transfer limits](deadlines-and-retention.md#stage-duration-and-transfer-limits) for the deadline checks after an empty upload or server restart.

SQLite commit order decides the cancellation races. Acceptance first still permits upload HTTP 204 and leaves the job cancellable until a terminal outcome is recorded. Publication first preserves success and cancellation returns HTTP 409. A recorded cancellation is terminal even while active work is stopping.

Result expiration ends availability for new downloads. During recovery, a confirmed missing source that an unfinished job still requires yields `source_missing`. The point at which recovery records that failure remains open.

## Submission and upload eligibility

- The workflow must support adding output formats and conversion options. Conversion requires the user to commit the required options. Upload completion alone does not authorize conversion.
- V1 submission uses two ordered requests: first create a job with the required conversion options in the request body, committing those options; the server generates and returns the job identifier. Then upload the source video against that existing job using the returned identifier. Upload does not create a job. This replaces the earlier before-or-during-upload commitment flexibility with options-first submission.

- Committed conversion options cannot be changed in v1. Reconsider this capability later if it provides useful system-design learning.
- After upload completion, accepted conversion work continues even if the client disconnects.
- Interrupted uploads may restart from the beginning against the same job, preserving its identifier and committed options. Resumable uploads are not required. A transfer interruption does not by itself end the job. Retries are allowed only while no complete source has been accepted and the job remains eligible for upload. A retry can upload changed file contents under the original filename, using the job's committed conversion options. After a server restart, including after a power outage, return a nonterminal job with an interrupted upload and no accepted source to waiting for a retry if its [applicable deadline](deadlines-and-retention.md#stage-duration-and-transfer-limits) has yet to pass. Recover surviving job records and media after power loss using the existing restart rules. If a recovered job still requires its accepted source and the file is confirmed absent, record `source_missing`.
- Allow only one active upload per job; an earlier attempt must stop before a retry begins. Partial data and cleanup from different attempts must not interfere. Reject replacing an accepted source, and do not reopen a cancelled or abandoned job through a retry. After an uncertain upload response, the client checks job status before retransmitting. See the [HTTP contract](../api/v1.md#upload-only-request-encoding) for admission errors. Coordination mechanisms and attempt diagnostics remain open. See [upload waiting and abandonment](deadlines-and-retention.md#stage-duration-and-transfer-limits) for the cutoff.
- Once an interrupted upload attempt has stopped, an eligible retry can begin while its partial file awaits periodic cleanup. The owner accepts the risk that those retained bytes can cause the retry to run out of disk space. Apply the [disk exhaustion policy](storage-and-recovery.md#disk-exhaustion). Partial files follow the [hourly media cleanup policy](deadlines-and-retention.md#converted-result-retention). The safe deletion mechanism remains open.

Retries stay with the same job so each conversion intent has one status and cancellation target. A new job and idempotency key represent a genuinely new submission. Prevent an old attempt’s completion or cleanup from overwriting the current outcome. A retry can send different bytes. Cleanup must protect active uploads and accepted sources after restart. See the [browser workflow](../api/v1-workflow.md#retries-and-polling) for recovery when the response was lost.

The alternative of creating a new job for each interrupted transfer gives every job a simpler upload lifecycle and preserves separate failed-attempt records, but changes the identifier, repeats creation, and means one conversion intent can appear as multiple jobs. Existing-job retries need attempt-level diagnostic information if individual transfer failures must remain observable. Attempt diagnostics and the complete allowed-state model remain open. Abandonment timing is specified under [stage-duration limits](deadlines-and-retention.md#stage-duration-and-transfer-limits).

## Client connection and conversion lifetime

- Source acceptance and cancellation are ordered by their SQLite commits. If cancellation commits first, stop the upload attempt and keep its bytes private for safe cleanup. The attempt cannot make the job ready or return HTTP 204. If source acceptance commits first, HTTP 204 still confirms that acceptance, and the job remains eligible for cancellation until a different terminal outcome commits.
- The v1 API will expose manual job cancellation, covering upload and conversion. The current minimal client will not use this capability. Commit the terminal Cancelled status in SQLite and return HTTP 204 No Content, even if active work is still stopping. Cancellation and result publication are ordered by their SQLite commits. If cancellation commits first, keep the output private and exclude the job from conversion retry across server process restarts. If publication commits first, preserve the successful outcome and return HTTP 409.
- Repeating cancellation for a Cancelled job returns HTTP 204 No Content without changing the recorded decision. Return HTTP 409 for a different terminal outcome and HTTP 404 for an unknown job, using Problem Details. The server handles stopping and cleanup internally, including after restart. See the [cancellation operation](../api/v1.md#cancellation) and [restart behavior](storage-and-recovery.md#crash-and-recovery-matrix).

- Worker pickup commits the job's processing state only while the job is ready and cancellation has not been accepted. After pickup, check for cancellation before starting inspection and again before starting conversion. Stop active work promptly after observing cancellation. A media process whose launch races with the cancellation decision may start briefly and then be stopped.

The [cancellation contract](../api/v1.md#cancellation) gives callers control over work that would otherwise continue independently. Committing the decision before acknowledging gives the caller certainty about publication without making the response depend on how quickly active work stops. FFmpeg may finish writing before ClipForge records success. Until that commit, the file is private and cancellation can still win. The process-restart guarantee depends on the recorded decision. Power-loss durability belongs to storage and recovery design.

Treat committed pickup as the start of active processing. The owner accepts a brief process launch during a race with cancellation to keep the launch path simple. Cancellation checks before each phase avoid starting unnecessary work in the usual case, and the publication rule still applies.

A repeated request can confirm the recorded cancellation after a lost response, including after a server process restart. The owner rejected returning HTTP 202 and exposing a public Cancellation pending state while active work stops. That design would help callers who need to wait for resource release or can intervene in a stuck stop. ClipForge callers can submit a replacement as soon as cancellation commits. The server retains ownership of stopping work, releasing the conversion slot, and deciding when files are safe to delete. Job-ID diagnostics can help the operator investigate a slow or stuck stop. [HTTP 202 semantics](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.3). [HTTP 204 semantics](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.5).

## Scheduling and progress

- V1 must accept additional jobs while an earlier conversion is unfinished, but execute only one conversion at a time. Uploads and downloads can proceed independently of sequential conversion execution. Start ready conversion work when the conversion slot is available; do not keep it idle awaiting an earlier-created job that is not ready. Among eligible ready jobs, select the job whose complete upload was accepted and recorded as ready earliest. A conversion recovered after restart keeps its original place in this order. Ready jobs with equal recorded acceptance times may run in any relative order. V1 imposes no application-defined limit on the number of waiting conversions. V1 has no application-defined count limit on simultaneous uploads and downloads across jobs; the existing one-active-upload-per-job rule still applies. If output storage fills during conversion, fail the affected job, log the cause when possible, and continue with the next eligible job after recording the failure. Apply the outcome-write recovery policy if saving the failure also fails.
- When the worker is free, select one eligible ready job from SQLite. Query as soon as it is free after a conversion. If a query finds no ready work, wait one second before polling again. V1 uses idle polling alone. Revisit a wake-up signal if the delay when the worker is idle proves noticeable.

- Intentionally allow backlog growth to support later learning about an arrival rate that exceeds conversion capacity. The observability feature, including backlog metrics, dashboards, and alerts, is deferred beyond v1. V1 retains its confirmed job-status, stored failure-information, and diagnostic-logging requirements. Specific future measurements and observability tooling remain unselected; an unlimited application backlog does not imply unlimited memory or storage. Queued jobs do not expire because of time spent waiting.
- Prioritize using available conversion capacity and throughput over preserving submission order. The owner expects to explore multiple workers and parallel conversion in future versions; worker count, extraction/deployment topology, scheduling mechanisms, and the concrete parallelization plan remain unselected. V1 still executes one conversion at a time.

- Update the server's recorded job state as soon as feasible after the preceding stage finishes, within the constraints of the chosen technology and architecture. This internal update goal does not drive technology selection; no quantitative internal-update latency target is selected.

The owner selected upload-acceptance order for all eligible ready jobs, including conversions recovered after restart. Choose the job whose complete upload was accepted and recorded as ready earliest. This gives priority to jobs that have been ready the longest. Jobs with the same recorded acceptance time may run in any relative order, including after restart. Upload-start order was considered and would prioritize earlier transfer starts and require defining which start counts after a retry. Job-creation order was considered and could advance a newly ready job ahead of a job already waiting. The owner hypothesizes that a user who has already waited for a long upload may accept a longer wait for conversion. The rule uses time spent ready and does not measure individual wait tolerance. Upload duration depends on transfer throughput as well as file size. Conversion time depends on the video and encoder settings.

For tied acceptance times, the owner considered favoring the later upload start if the start time is already available in durable job data. The current requirements specify job-creation time and complete-source acceptance time. Upload-start timestamps remain unspecified. Creation time can express submission priority. The interval from creation to acceptance includes time before the upload starts and can include retry delays, so it is a weak proxy for upload duration or user wait tolerance. The agent recommends keeping the confirmed rule for ties because it needs only one ordering field and avoids defining an upload-start timestamp across retries.

A recovered job keeps its original upload-acceptance order. The recorded processing state identifies jobs that had entered background processing before restart. The durable readiness update and the complete-source acceptance time already required by job status can be persisted together before acknowledging the upload. Preserve the original ordering information when returning a recovered conversion to eligibility. The existing processing-state commit remains before inspection and conversion. Exact database representation and recovery coordination remain open.

The owner evaluated dispatch options by user experience, current simplicity, and extensibility to future independently deployed workers.

- **Periodic batches of ready jobs.** Reading a batch can reduce selection queries. Define the batch order and check each job's current eligibility before starting it. A fixed wait after each batch can leave a conversion slot idle even when new jobs became ready during the batch.
- **Select one ready job from SQLite when the worker is free.** The owner selected this dispatch mechanism for v1. Query immediately when the worker becomes free and wait before polling again when the query finds no ready work. Each selection uses current durable readiness and the ordering rule once selected.
- **SQLite with an in-process wake-up signal.** A signal after durable upload acceptance can prompt the idle worker to query early. Keep at most one pending signal, combine notifications from overlapping uploads, and wait for a signal, the polling deadline, or shutdown. Periodic polling and startup queries recover work if a notification is lost. SQLite supplies the ready jobs. The signal carries no job data. The owner selected idle polling alone for v1. The signal improves only the transition from idle to the first ready job and can be revisited if the measured delay or idle polling cost matters. [Bounded channels in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/channels#bounded-channels) illustrate a possible implementation.
- **Queue ready job IDs.** An in-memory queue can notify the local worker immediately. With durable readiness in SQLite, the queue also needs restart reconstruction and eligibility checks. An external broker is a future candidate for delivering work to independent workers. Publishing to a broker alongside updating a job in the database introduces a handoff that needs reliable coordination. [Microsoft's transactional outbox example](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos).

The owner confirmed a one-second idle polling interval. For one continuously idle worker, this schedules up to about 3,600 readiness checks per hour and adds roughly 500 ms on average to detection if upload acceptance is uniformly distributed between healthy polls. A 250 ms interval quadruples the read rate and reduces the modeled average detection delay to 125 ms. The worker checks immediately when it becomes free after a conversion.

Polling cost scales with the rate and work per check. A simple in-memory check generally adds a timer wake-up and a state read. A local SQLite lookup adds query and cache work, so evaluate the query plan against retained history as it grows. A status request adds HTTP handling and serialization and can include a SQLite read. For fixed-delay client polling, estimate request rate as the number of actively tracked jobs divided by the configured delay plus average request duration. Count status reads in database load, and account for each of them once when estimating total CPU. [SQLite query planning](https://www.sqlite.org/queryplanner.html).

For illustration, a readiness query that uses 0.2 ms of CPU would use about 0.02% of one core at one poll per second and about 0.2% at ten polls per second. These are modeled examples. Check the actual query cost and the time from upload acceptance to background processing once implementation is available.

The owner prioritizes throughput and expects to explore multiple workers for parallel conversion in future versions. This is an evolution direction, not selection of a worker service topology or a parallel-conversion implementation for v1. Concrete scheduling, capacity/resource budgets, worker count, extraction timing, and experiment plans remain open. The confirmed single-conversion v1 limit is unchanged.

The owner considers stage reporting sufficient for v1; the API need not provide numeric conversion progress. A small delay in client awareness of a stage change is acceptable. This is separate from updating the server's recorded job state, which should happen as soon as feasible after the preceding stage finishes, within the chosen technology and architecture's actual constraints. The owner explicitly does not want that internal update goal to drive technology selection. The exact stage/status model remains open; no quantitative internal-update latency target is selected.

## Related policies

Consult [deadlines and retention](deadlines-and-retention.md) for waiting, expiration, and retention. Consult [storage and recovery](storage-and-recovery.md) for restarted attempts and [client-visible failure information](../api/v1.md#client-visible-failure-information) for conversion outcomes.

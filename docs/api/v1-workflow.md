# V1 browser workflow

## Browser-to-result sequence

Successful path from one Start action to a saved download. API and Worker are roles inside the same ClipForge application process.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    participant B as Browser
    participant A as API
    participant D as SQLite
    participant W as Worker

    B->>B: User selects Start
    B->>A: POST /api/v1/jobs<br/>sourceFilename and outputFormat in JSON<br/>Idempotency-Key header
    A->>D: Record job and conversion options
    A-->>B: 201 Created with jobId

    B->>A: POST /api/v1/jobs/{jobId}/source<br/>Raw video bytes (application/octet-stream)
    A->>A: Reserve upload slot, then stream to file
    A->>D: Record source acceptance and readiness
    Note over A,D: Upload accepted
    A-->>B: 204 No Content

    par Browser polling can overlap with conversion
        loop Until a terminal outcome is observed
            B->>A: GET /api/v1/jobs/{jobId}
            A->>D: Read job status
            A-->>B: 200 OK with status and result availability
        end
    and Worker processes the job
        W->>D: Select ready job and record processing
        W->>W: Inspect source with FFprobe
        W->>W: Convert with FFmpeg
        W->>D: Record success after storing complete output
        Note over D,W: Result available
    end

    B->>A: GET /api/v1/jobs/{jobId}/result
    A-->>B: 200 OK, stream as attachment
    Note over B: Download complete
```

Each job has one upload slot. In the parallel (`par`) block, browser polling and worker processing can overlap. Upload acceptance and result availability are server-side events. Download completion is when the browser finishes receiving and saving the file.

The browser manages the attachment transfer. Automatic download versus a Download button remains open. See [API contract and compatibility](v1.md#api-contract-and-compatibility) for the routes and [V1 verification](../verification/v1.md#v1-verification) for the timing baseline.

## Browser HTTP integration

Use generated TypeScript calls for JSON operations and raw binary uploads, subject to compatibility checks against representative backend endpoints. Use the browser's built-in download handling for the result URL and keep the result endpoint in the OpenAPI contract. The generator and frontend framework remain open. [Client candidates and compatibility checks](../research/browser-client-tooling.md#openapi-compatibility-findings)

## Timing of user commitment

- Design the server API with the future minimal client interaction in mind, including how a user request becomes API calls. Specify the browser workflow and API contract independently of the frontend framework. Detailed client UI design and application implementation remain deferred.
- The user selects a local video file through the client, starts the process, and ultimately downloads the converted video to their computer.
- The minimal client has one Start button: after file and option selection, it creates the job and then uploads the video automatically. Once upload completes, conversion proceeds without another user action, subject to the single-conversion scheduling constraint.
- Upload begins only after the job has been created with committed options. Defer automatic download versus a user-operated Download button to detailed client design; this interaction choice is not a prerequisite for technology selection. Detailed payload schemas remain open. The selected request sequence does not determine the detailed client layout.
- The first minimal client may require the user to keep the page open. Restoring a previous conversion after refreshing or reopening the page is not a required first-client capability.

The intended user benefit is avoiding a mandatory return after a potentially long upload solely to authorize an already chosen conversion. The interaction should make the current stage and any remaining need for user action clear. The owner separately decided that committed options cannot be changed in v1; this capability may be reconsidered later if it provides useful system-design learning.

## Retries and polling

- While the page is open, the first browser client offers a user-initiated upload retry on the same eligible job. After an uncertain upload response, it checks job status automatically. It continues tracking if the server accepted the complete source and offers retry when the job is eligible for another upload.
- The first browser client makes at most one automatic job-creation retry for a potentially transient failure, including a lost response before it receives the job ID. Wait one second after the browser detects the failure before retrying. Reuse the same idempotency key and creation data. Surface definitive rejections immediately. If creation is still uncertain after the retry, report that creation could not be confirmed and let the user retry the same submission. The owner prefers a short browser deadline for job creation with the server and SQLite provider defaults. Each creation attempt has a three-second browser timeout through receipt of the job ID. Two full attempts and the one-second pause give a nominal seven-second wait. Creation and individual job-status reads share the potentially transient set of network failures, browser timeouts, and HTTP 408, 429, 500, 502, 503, and 504. Other HTTP errors, unusable response bodies, and deliberate client cancellation stop automatic attempts. Any manual retry of an uncertain creation uses the original key and data.

- The API must report a job's current stage in v1; numeric conversion progress is not required. The client learns stage changes by polling job status over HTTP. A small delay before the client learns of a stage change is acceptable. Give each browser status read three seconds to receive the full response. Use the server and SQLite provider defaults for these reads. Use a configurable two-second delay after each polling request completes or fails, with at most one request in flight per tracked job. Retry potentially transient read failures at that normal cadence while tracking continues, without immediate retry bursts, exponential backoff, or a transient-failure count cutoff. Keep the last confirmed information as potentially stale; a polling failure does not change the server-side job outcome. Stop polling after a successful read of a terminal outcome or a non-retryable request/contract error. Exact state representation, error mapping, and configuration placement remain for specification. V1 omits server production and client handling of `Retry-After`; revisit when throttling or an explicit server-directed delay is needed.

The owner confirmed a shared list of potentially transient failures for creation and individual status reads: network failures, browser timeouts, and HTTP 408, 429, 500, 502, 503, and 504. Apply the confirmed behavior for each operation. Repeat creation once with the same key and data after one second. For status reads, wait for the next regular poll. Other HTTP errors, unusable response bodies, and deliberate client cancellation stop automatic attempts. If creation returned an unusable success response, creation may have committed. Preserve the same key and data for any manual retry of that submission. [HTTP errors](https://www.rfc-editor.org/rfc/rfc9110.html#section-15). [HTTP 429](https://www.rfc-editor.org/rfc/rfc6585.html#section-4).

A second automatic retry could recover an outage that persists through the first retry and clears before the next. A single later retry covers more downtime and delays recovery from isolated connection failures. Failures during a restart or resource stall can be correlated across attempts, so the value of a third attempt depends on the time between attempts and observed recovery times. ClipForge has no measured retry success rates. For a bounded user wait, decide request timeouts as well as the attempt count and delay. [HTTP idempotency guidance](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2). [Transient failures and retry timing](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).

A candidate for the browser workflow is to show feedback while creation is pending and during the retry. Refer to the timeout policy inventory for the confirmed attempt deadline. [Response-time guidance](https://www.nngroup.com/articles/response-times-3-important-limits/).

Review the creation budget together with the other [timeout policies](../architecture/deadlines-and-retention.md#timeout-policy-inventory).

The owner confirmed a fixed delay for local v1. Before broadening API access, revisit jitter to spread retries when many clients encounter a shared interruption. A one-second delay gives a brief interruption time to clear while keeping the pause before the second attempt short. [Retry jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).

The current two-request design can instead recover a lost upload response through the known job ID and its recorded source-acceptance state. If accepted, continue status polling rather than resend; if the previous attempt is still active, wait for it to end; if no complete source was accepted and the job is eligible again, restart upload from the beginning. The upload operation must recheck eligibility when acting, because a status response does not reserve the right to retry and can become stale. Source-acceptance representation, recovery coordination, and exact responses remain open.

After an unsuccessful poll, show a retrieval or compatibility error when appropriate. A polling failure never starts or uploads another job. Generated-client and query-library retries must follow the same workflow policy.

Use the [HTTP contract](v1.md) for errors and schemas and the [timing reference](../architecture/deadlines-and-retention.md) for deadlines. Frontend and generated-client candidates are in [browser client tooling](../research/browser-client-tooling.md).

# HTTP problem details

ClipForge reports request errors as [Problem Details](https://www.rfc-editor.org/rfc/rfc9457.html) with the media type `application/problem+json`. Use the HTTP status to handle the broad error category. Resolve an application-specific `type` against the response document's base URI before comparing it. Use `detail` to explain the particular rejection to a person. API versions can share a `/problems/` identifier while the condition and expected caller action stay the same.

## Upload conflicts

The following types apply to `POST /api/v1/jobs/{jobId}/source`. Each returns HTTP `409 Conflict` and identifies the reason the upload was refused. If the upload response is lost, check job status before retransmitting.

### Upload in progress

- **Type** `/problems/upload-in-progress`
- **HTTP status** `409 Conflict`
- **When it occurs** Another upload attempt for the same job is active.
- **Caller action** Wait for the active attempt to stop. Offer another upload only if the job is then eligible.

### Source already accepted

- **Type** `/problems/source-already-accepted`
- **HTTP status** `409 Conflict`
- **When it occurs** The job is still active and its complete source has already been accepted.
- **Caller action** Continue tracking the job through `GET /api/v1/jobs/{jobId}`.

### Job ended

- **Type** `/problems/job-ended`
- **HTTP status** `409 Conflict`
- **When it occurs** The job succeeded, failed, was cancelled, or was abandoned. This includes a waiting job whose deadline has been reached at the [upload admission decision](../architecture/deadlines-and-retention.md#stage-duration-and-transfer-limits). This type takes precedence if an ended job also has an accepted source.
- **Caller action** Stop attempting to upload to this job.

## Generic request errors

Send `type: about:blank` explicitly when the response has no application-specific problem type. Use the standard HTTP status phrase as the title and add a useful detail for the occurrence. For example, when a result is pending, the download operation returns `409 Conflict` and directs the caller to the job status endpoint. A caller that encounters an unknown type can fall back to the HTTP status. An operation that encounters identified temporary SQLite unavailability returns `503 Service Unavailable` when a response can be sent. The API also returns `503` for new jobs and upload attempts while the conversion worker is stopped after exhausting its outcome-write retries. Unexpected failures use `500 Internal Server Error`.

A successful job read reports the recorded conversion failure code and message in the job representation. See the [client-visible failure information](v1.md#client-visible-failure-information).

## Documentation in local v1

This repository page documents the type URIs for local v1. Before exposing the API on a public web route, review whether the type URIs should resolve to HTML documentation and how changes to those identifiers would affect existing callers.

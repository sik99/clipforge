# V1 local operation

## Host placement and API reachability

Run the combined ASP.NET Core host directly on the owner's computer in the Czech Republic with independently installed FFmpeg. One application launch serves the built browser frontend and the API from the same origin. The browser can use relative API URLs. The build, publish, and packaging integration remains open. See the [territorial patent guidance](../licensing/codec-patents.md) before changing the country of execution.

Bind to IPv4 and IPv6 loopback where available. Use `AllowedHosts` with `localhost` as the sole allowed name. Loopback limits which connections can reach ClipForge. Host filtering rejects unexpected HTTP host names on requests that reach the listener. The browser and local API tools use `localhost` on the configured port. Numeric loopback aliases would add browser origins to verify. [Kestrel binding](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/endpoints?view=aspnetcore-11.0#url-formats) · [ASP.NET Core host filtering](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/host-filtering?view=aspnetcore-11.0)

Trusted callers share jobs and results without credentials or per-user isolation. Broader network exposure is deferred until a requirement calls for it. Revisit addresses, listener and firewall settings, caller access, and transport protection before opening access. The deployment can evolve independently of the conversion API. Browser cross-origin behavior depends on where the frontend and API are served.

Leave cross-origin browser API access disabled. The owner deferred strict `Origin` enforcement and a custom write header. The two bodyless POSTs target existing jobs by UUID. The owner accepts that another page with a known job ID can cause a browser to send one of these requests. Reassess browser write protection when access or authentication changes. [Browser cross-origin requests](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy#cross-origin_network_access)

Application API routes on the combined host use the lowercase `/api/v1` prefix. This distinguishes API requests from browser-page and frontend-file URLs. The [HTTP contract](../api/v1.md#api-contract-and-compatibility) lists the confirmed routes and the [versioning notes](../api/v1.md#api-versioning) explain the path convention.

Frontend asset placement and separation from runtime media await owner decisions. [Deferred asset proposals](../learning/evolution-triggers.md#deferred-proposals)

Development-server arrangements, proxy and origin configuration, and build integration remain open. [Browser tooling candidates](../research/browser-client-tooling.md#minimal-client-technology-candidates)

## Initial conversion and transfer model

The [single-machine architecture](overview.md#single-machine-architecture) handles job creation, transfers, conversion, and result access in one deployment. See [job lifecycle](job-lifecycle.md) for scheduling and [storage and recovery](storage-and-recovery.md) for local ownership and publication.

Asynchronous HTTP streaming can handle concurrent uploads and downloads while conversion runs. Dedicated transfer background services are not required merely for concurrency. The upload request stays open until receipt finishes; its response need not wait for conversion. Reading a live request body must remain within the request lifetime. A background service is a lifecycle abstraction, not necessarily a dedicated thread.
Streaming avoids holding the entire file in application memory, but active transfers still consume connections, buffers, bandwidth, disk I/O, and CPU. Conversion competes for the same host resources.

## Diagnostics

Log each server startup and relevant job recovery outcomes, including the job ID when an accepted source is missing. For an unexpected system restart, correlate the application log with the operating-system log. On Windows, Kernel-Power Event ID 41 can identify an unclean system shutdown. Establish the cause separately. [Windows unexpected-restart events](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/event-id-41-restart).

See [log retention and stored failure information](deadlines-and-retention.md#log-retention-and-stored-failure-information) for logs and failure history. See [disk exhaustion](storage-and-recovery.md#disk-exhaustion) for operator recovery.

## Local setup decisions

Decide operating environment details, runtime and FFmpeg patch selection, resource budgets, and local procedures at setup. Consult the [licensing checkpoints](../licensing/README.md#checkpoints-for-every-licensed-dependency) before installation or changes. Revisit permissions, transport, and territorial licensing before a hosted trial.

See [deployment experiments](../learning/evolution-triggers.md#deployment-experiments) for the optional Docker and hosted trials. Defer deeper hosting analysis until the owner chooses a trial.

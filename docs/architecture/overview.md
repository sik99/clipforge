# V1 architecture overview

ClipForge v1 runs as one modular monolith on the owner’s computer. Use this overview to find the system’s main responsibilities and the documents that define their behavior.

## Single-machine architecture

Normal local execution on the owner's computer.

```mermaid
---
config:
  theme: base
  themeVariables:
    edgeLabelBackground: "#f8fafc"
  flowchart:
    rankSpacing: 32
    nodeSpacing: 30
---
flowchart TB
    subgraph Machine["Owner's computer"]
        direction TB
        Browser["Browser<br/>Runs frontend"]

        subgraph App["ClipForge · One ASP.NET Core process"]
            direction LR
            Frontend["Built frontend files"]
            Api["Minimal API"]
            Worker["Background worker"]
            Frontend ~~~ Api ~~~ Worker
        end

        subgraph Tools["Media child processes"]
            direction LR
            Probe["FFprobe<br/>Inspects source"]
            Convert["FFmpeg<br/>Converts video"]
            Probe ~~~ Convert
        end

        subgraph Storage["Local storage · may share a volume"]
            direction LR
            Database[("SQLite database file<br/>Job records")]
            Media["Local media files<br/>Sources and results"]
            Database ~~~ Media
        end

        Browser <-->|"Same-origin HTTP<br/>localhost over loopback"| App
        App -->|"Worker launches"| Tools
        App <-->|"Reads and writes local files"| Storage
    end

    style Machine fill:#f8fafc,stroke:#8293a8,color:#17283a
    style App fill:#eaf3ff,stroke:#6585ab,color:#183550
    style Tools fill:#f1eef8,stroke:#8c80a6,color:#29243c
    style Storage fill:#eef5f1,stroke:#78978a,color:#203b34
    classDef item fill:#ffffff,stroke:#8293a8,color:#17283a
    class Browser,Frontend,Api,Worker,Probe,Convert,Database,Media item
```

The host binds to IPv4 and IPv6 loopback where available and accepts only `localhost` as the HTTP host. ASP.NET Core serves the built frontend. The browser runs it and calls the same-origin API. The background worker launches FFprobe and FFmpeg directly and runs one conversion at a time in normal operation.

The SQLite database and media are local files that may share volume capacity. See [local storage and ownership](storage-and-recovery.md#local-storage-and-ownership).

## Technology baseline

- The server uses organized plain ASP.NET Core Minimal APIs. The owner confirmed this after comparing endpoint frameworks: v1 has few endpoints, so FastEndpoints' additional conventions and integrated conveniences are not expected to provide enough benefit to justify adopting it. FastEndpoints, Carter, and controllers are outside the selected v1 approach. Exact handler organization remains for later design; this does not select the monolith's internal modules. See [endpoint implementation options and rationale](../research/server-api-tooling.md#endpoint-implementation-options).
- Target .NET 11 for v1. Select the exact SDK and runtime patch at setup, verify toolchain compatibility and termination on parent exit, and apply the [dependency licensing checkpoints](../licensing/README.md#checkpoints-for-every-licensed-dependency).
- FFmpeg is the selected conversion engine. Invoke an independently installed executable for local v1; a redistributable GPL-enabled CLI build is permitted. The concrete build/version and installation method remain deferred to environment setup. Encoder directions and all third-party software obligations are maintained in the [dependency licensing guide](../licensing/README.md).

## Design references

- [Local operation](local-operation.md) covers hosting, access, and diagnostics.
- [Job lifecycle](job-lifecycle.md) covers state, scheduling, and cancellation.
- [Browser-to-result workflow](../api/v1-workflow.md) covers the client and worker sequence.
- [Storage and recovery](storage-and-recovery.md) covers durable state, publication, and recovery.
- [Media processing](media-processing.md) covers supported inputs, output profiles, and tools.
- [V1 verification](../verification/v1.md) covers evidence for readiness.

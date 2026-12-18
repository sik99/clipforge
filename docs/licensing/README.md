# Dependency licensing

This page is the entry point for third-party obligations, recorded evidence, and review triggers. Apply the relevant checkpoint to the concrete artifact and action. Upstream license texts govern.

- [FFmpeg](ffmpeg.md) covers the independent CLI integration, encoder direction, and build evidence.
- [Codec patents](codec-patents.md) covers codec families and execution territory.
- [Distribution](distribution.md) covers publishing source, sharing artifacts, and the procedures for each phase.

## Checkpoints for every licensed dependency

Read this guide when any row becomes relevant. Apply obligations to the actual action, even during unpublished v1 development; distributing a CI artifact can precede a formal release.

| Trigger | Required action before proceeding |
| --- | --- |
| First installation; dependency or build upgrade | Record the exact artifact and license evidence. Recheck changed components and confirm the approved license target and required features. |
| Wrapper, plugin, linking, copied code, or fork | Inspect transitive/native dependencies and how code is combined. Document the applicable obligations and resolve changes to owner-approved licensing boundaries. |
| Sharing or committing third-party source | Preserve its license and notices; assess modifications and the resulting combined work. A dependency reference alone differs from vendored code. |
| First or changed distribution of binaries | Complete the [distribution checks](distribution.md#distribution-completion-checks) before sharing repository binaries, downloadable CI artifacts, archives, containers, installers, or customer deployments containing copies. |
| Publishing a service without transferring copies | Check the actual licenses. Ordinary GPL distinguishes network interaction from conveying copies; modified AGPL-covered network software has a source-offer requirement. Reassess if an artifact is also distributed. |
| Public/commercial product or new codecs | Reassess intended use and any relevant codec-patent, trademark, or other third-party terms separately from copyright licensing. Resolve applicable obligations for the actual scope. |

The network distinction is described in [GPLv3, section 0](https://opensource.org/license/gpl-3.0) and [AGPLv3, section 13](https://opensource.org/license/agpl-3-0). FFmpeg's legal page separately discusses patents; an LGPL/GPL choice alone does not settle that question.

For each triggered checkpoint, document evidence and completed actions here, or link from here to the actual installation/release record when one exists. State which obligations apply, which do not apply and why, and what remains unresolved. Routine checks within approved boundaries can proceed; escalate consequential changes under the [collaboration rules](../agents/collaboration.md). Resolve missing license or source coverage before distributing the affected artifact. This is a documentation workflow today, not an implemented automated compliance check.

## Current decisions and pending evidence

| Item | Status |
| --- | --- |
| Original ClipForge code | The owner selected MIT licensing for original ClipForge code and intends to publish the repository publicly. Verify the actual license file and copyright attribution before publication. |
| Conversion engine | FFmpeg is selected. |
| Job-information database | SQLite is selected for v1. Its deliverable engine code is public domain; the .NET provider, native bundle, optional ORM, and exact versions remain unselected and require their own checks. |
| FFmpeg license target | The owner permits a redistributable GPL-enabled CLI build, replacing the initial LGPL-only target. The encoder direction is `libx264`, native `aac`, `libvpx-vp9`, and `libopus`. The exact GPL version and concrete binary remain unselected; exclude `--enable-nonfree` builds from the redistribution plan. |
| Integration | Invoke FFmpeg as a genuinely independent CLI executable. Exact process integration remains for implementation design; review any library linking, wrapper, or copied code before adopting it. |
| Installation and version | Deferred until environment setup; see [FFmpeg build and installation options](ffmpeg.md#installation-options-and-distribution). No binary provider, release, build, installation method, or redistribution package is approved yet. |
| Distribution | Use an independently installed FFmpeg for local v1. Later private/local Docker use is acceptable, with actual recipients reviewed before sharing an image. Before binary/image redistribution, supply required notices, licenses, and complete corresponding source/build material through a method permitted by the selected licenses. Registry visibility alone does not decide redistribution. Concrete installation, packaging, and release procedures remain deferred. |


## SQLite selection and pending integration evidence

The owner selected SQLite as the v1 job-information database. The upstream [copyright statement](https://www.sqlite.org/copyright.html) dedicates SQLite's deliverable engine code and documentation to the public domain. This statement does not establish the terms of a future .NET provider, native package bundle, optional ORM, or other dependencies.

This decision records the engine choice only. No package installation, wrapper or provider integration, copied source, or distribution is performed by this documentation change. At provider selection and setup, record the exact managed and native artifacts, versions, provenance, license evidence, and transitive dependencies under the [licensing checkpoints](#checkpoints-for-every-licensed-dependency). Before redistribution, apply the artifact-specific distribution checks. The current checkpoint is engine selection; installation, integration, and distribution evidence remains pending until those actions are concrete.

## Browser API explorer license candidates

The owner requested a comparison of browser API explorers alongside the confirmed IDE `.http` fallback. No explorer, integration package, version, installation, or paid service is selected. The following upstream licenses permit running the open-source UI locally or self-hosting it without a license fee, including commercial use; commercial services under the same brands have separate pricing and terms.

| Open-source UI | Upstream license evidence | Consequence for ClipForge's proposed use |
| --- | --- | --- |
| Swagger UI | [Apache-2.0](https://github.com/swagger-api/swagger-ui/blob/main/LICENSE) | No subscription required for the self-hosted request UI. |
| Scalar API Reference | [MIT](https://github.com/scalar/scalar/blob/main/LICENSE); the [API Reference package declaration](https://github.com/scalar/scalar/blob/main/packages/api-reference/package.json) and [Scalar.AspNetCore package listing](https://www.nuget.org/packages/Scalar.AspNetCore) also identify MIT | No subscription required for the embedded reference and its request client. Paid Scalar services are separate from this library use. |
| Stoplight Elements | [Apache-2.0](https://github.com/stoplightio/elements/blob/main/LICENSE.md) | No Stoplight platform subscription required to embed the open-source components. |
| RapiDoc | [MIT](https://github.com/rapi-doc/RapiDoc/blob/master/LICENSE.txt) | No subscription required for the self-hosted request UI. |
| Redoc Community Edition | [MIT](https://github.com/Redocly/redoc/blob/main/LICENSE) | No subscription required for the documentation viewer. The [upstream comparison](https://github.com/Redocly/redoc#redoc-vs-hosted-redoc) lists the Try-it panel (Replay) as a feature of the additional hosted offering, not Community Edition. |

The paid products sell additional services and tooling, rather than permission to run these open-source renderers. [Scalar](https://scalar.com/solutions/openapi-documentation) explicitly describes its MIT renderer as free, usable offline without an account; its [paid plans](https://scalar.com/pricing) add hosted documentation, custom domains, Git synchronization, SDK/MCP/AI and team features. Its SDK generator is a separate, non-open-source product. [Swagger](https://swagger.io/open-source/swagger-ui/) separates open-source Swagger UI from commercial Swagger Studio's hosted design, collaboration, and governance tooling. [Stoplight](https://stoplight.io/pricing) charges for its API design/collaboration/hosting platform. [Redocly](https://redocly.com/pricing) sells hosted developer-portal functionality, including request testing absent from Community Edition. No separate paid RapiDoc subscription is identified in its [upstream project](https://github.com/rapi-doc/RapiDoc). ClipForge's proposed local explorer does not require these paid platforms; recheck current prices and plan contents before any future purchase.

Both license families are permissive and do not require relicensing original ClipForge code under copyleft or publishing its source merely because these UIs are used. MIT requires preserving copyright and permission notices in copies or substantial portions. Apache-2.0 requires the license, applicable notices including upstream NOTICE material where present, and notices of changed files when distributing modified files. Apache-2.0 also includes an explicit contributor patent grant with defined scope and termination conditions; MIT's text does not contain an equivalent explicit patent clause. These distinctions do not introduce a subscription or per-request royalty under either license. [MIT example](https://github.com/scalar/scalar/blob/main/LICENSE), [Apache-2.0 sections 2–4](https://github.com/swagger-api/swagger-ui/blob/main/LICENSE).

At concrete integration and distribution, verify the selected release, .NET wrapper if used, bundled assets, and transitive dependencies under the existing checkpoints. Browser-served JavaScript includes copies delivered to the browser, so preserve required notices in shipped assets/materials. This candidate-level comparison does not complete an artifact inventory or authorize installation.


## Component coverage

| Component | Direction and required handling |
| --- | --- |
| .NET and ASP.NET Core | The upstream runtime and ASP.NET Core code are MIT-licensed. Select the exact supported .NET 11 SDK/runtime and packages at setup, retain their licenses and third-party notices when supplying copies, and inventory native/transitive components. A self-contained publication or runtime-containing image supplies more components than a framework-dependent application whose runtime is obtained separately. The top-level MIT license is not a license inventory for the complete runtime/image. [Runtime license](https://github.com/dotnet/runtime/blob/main/LICENSE.TXT), [ASP.NET Core license](https://github.com/dotnet/aspnetcore/blob/main/LICENSE.txt), [runtime third-party notices](https://github.com/dotnet/runtime/blob/main/THIRD-PARTY-NOTICES.TXT). |
| FFmpeg and encoders | Install independently for local v1. Verify the actual build contains `libx264`, native `aac`, `libvpx-vp9`, and `libopus`; record its GPL variant and complete enabled-component inventory. Preserve its original license materials. For redistribution, apply the [FFmpeg distribution provisions](distribution.md#ffmpeg-obligations-by-use) to the executable, included libraries, and matching source/build material. The selected encoders do not describe every component compiled into an arbitrary build. |
| SQLite integration | SQLite's deliverable engine is public domain. Select and separately assess the .NET provider, native bundle, optional ORM, and their transitive packages. Do not infer their licenses from SQLite's public-domain status. [SQLite statement](https://www.sqlite.org/copyright.html). |
| TypeScript and client build tools | TypeScript is Apache-2.0-licensed. Distinguish tools used only to build from code or runtime helpers copied into the shipped client. For supplied Apache-covered material, preserve the license and applicable notices, include relevant upstream NOTICE material if present, and identify modifications as required. Package manager, JavaScript runtime, bundler, and plugins remain unselected; assess each selected artifact separately. [TypeScript license, section 4](https://github.com/microsoft/TypeScript/blob/main/LICENSE.txt). |
| React or Vue | Both current upstream projects are MIT-licensed; neither has been selected. Retain the selected framework's required copyright and license notices with distributed browser bundles. Check additional UI packages separately. [React license](https://github.com/facebook/react/blob/main/LICENSE), [Vue license](https://github.com/vuejs/core/blob/main/LICENSE). |
| OpenAPI and client generation | Generators remain unselected. Review the generator executable/package, templates, copied runtime helpers, and generated output separately. A tool's own license does not automatically define every generated file's license. Preserve applicable generated-file notices and assess whether the generated client adds runtime dependencies. |
| Docker tooling, images, and OS packages | Docker Desktop has separate subscription terms; the documented personal-use category is free, subject to the agreement. Recheck eligibility if the context changes. Docker Engine/Moby and Compose are distinct artifacts with their own licenses; a base image contains still more software. Inventory the exact chosen tools and image contents rather than treating everything as covered by a single Docker license. [Desktop terms](https://docs.docker.com/subscription-billing/desktop-license/), [Moby license](https://github.com/moby/moby/blob/master/LICENSE). |
| Other development, test, CI, and hosting components | Providers and packages remain unselected. Apply the same checks to testing tools, GitHub Actions, assets, sample media, runtime dependencies, OS packages, and hosted-service terms. A development-only package normally is not shipped merely because it appears in a dependency manifest, but copied output, bundled helpers, artifacts, or an SDK-containing image can change that. |


## Primary sources

Recheck against the selected release and build at installation and each relevant change.

- [FFmpeg official website](https://ffmpeg.org/).
- [SQLite copyright and public-domain statement](https://www.sqlite.org/copyright.html), reviewed for the v1 engine selection; exact provider and package evidence remains pending.
- [FFmpeg license and legal considerations](https://ffmpeg.org/legal.html), including its library-linking checklist and patent discussion; also available in the [official website source](https://github.com/FFmpeg/web/blob/master/src/legal).
- [FFmpeg GitHub repository](https://github.com/FFmpeg/FFmpeg) and [LICENSE.md](https://github.com/FFmpeg/FFmpeg/blob/master/LICENSE.md), describing build-dependent licensing and external libraries.
- [FFmpeg's LGPL v2.1 text](https://github.com/FFmpeg/FFmpeg/blob/master/COPYING.LGPLv2.1).
- [FFmpeg downloads](https://ffmpeg.org/download.html) and [official website source](https://github.com/FFmpeg/web/blob/master/src/download), describing source releases and third-party binary-provider links.
- [Docker image layers](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/), explaining how installed software becomes part of an image.
- [GNU GPL FAQ: aggregation and program boundaries](https://www.gnu.org/licenses/gpl-faq.en.html#MereAggregation).
- [GPLv2](https://opensource.org/license/gpl-2.0), [GPLv3](https://opensource.org/license/gpl-3.0), and [AGPLv3](https://opensource.org/license/agpl-3-0), as published by the Open Source Initiative.

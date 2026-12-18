# Source publication and artifact distribution

## Public source repositories, build recipes, and private images

Publishing original ClipForge source, Dockerfiles, and Compose files distributes those files; it does not by itself distribute FFmpeg. Original build instructions can obtain FFmpeg from an independent supplier during a recipient's local build. The supplier then provides that FFmpeg copy, and the recipient can build and run privately without ClipForge supplying a prebuilt image. There is no need to prevent repository cloners from running the project. A Dockerfile is a recipe, whereas an image contains the resulting filesystem layers. [Dockerfile documentation](https://docs.docker.com/build/concepts/dockerfile/).

This is an ordinary permitted way to use an independently supplied GPL program, not a special exemption from GPL compliance. It assumes the recipe and ClipForge code are independently authored or otherwise properly licensed, the download source is authorized to supply its copies, and ClipForge does not also supply covered code or artifacts through another channel. It does not establish patent clearance. Redistributing FFmpeg is also permitted when its applicable distribution conditions are fulfilled. [GPLv2, sections 0–3](https://opensource.org/license/gpl-2.0).

Copying FFmpeg source into the repository is source distribution and requires its applicable licenses and notices, even without binaries. Supplying FFmpeg binaries through the repository, releases, downloadable CI artifacts, images, or shared build caches triggers the corresponding binary-distribution checks. Merely referring to an upstream dependency is different from supplying its files. Assess all included third-party code, not only FFmpeg. [GPLv2, sections 1–3](https://opensource.org/license/gpl-2.0).

A public GitHub repository can coexist with a private container image. GitHub Container Registry supports package visibility and access independent of repository visibility. Linked packages can inherit repository access permissions, so remove inheritance and configure recipients explicitly when independent private access is intended. Private delivery to external recipients still requires the applicable distribution obligations. Image hosting and publication procedures remain unselected. [GitHub package access and visibility](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility), [Container Registry permissions](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).


## Dependency use and deployment instructions by phase

These are the licensing procedures to apply when each phase is implemented, not executable installation instructions for artifacts that have not been selected. No dependency has been installed or release approved by this guide. Keep the selected artifact evidence here or link to its actual setup/release record; replace upstream branch links with version-specific evidence when selecting artifacts.


### Local v1 on the owner's computer

1. Select the runtime, SQLite integration, client framework/tooling, generators, and exact artifacts within the owner-approved boundaries. Record version, provenance, license, transitive/native dependencies, use at build/runtime, and whether any files will be supplied to others.
2. Obtain FFmpeg from the selected authorized provider, independently of the ClipForge application package. Retain its supplied notices and record provider URL, version, checksum, source availability, and build configuration. Inspect `ffmpeg -version`, `ffmpeg -buildconf`, `ffmpeg -L`, `ffmpeg -encoders`, and `ffmpeg -muxers`; these outputs support feature checks but do not replace the full component/license inventory.
3. Configure ClipForge to locate that independent executable through the implementation's eventual configuration mechanism. Keep the ordinary CLI boundary; assess any proposed native linking, wrapper, or copied code before introducing it.
4. Keep dependency license files intact and use personal or properly licensed test media. Local private use does not require publishing FFmpeg source merely because the GPL executable runs. Apply the [Czech noncommercial-use assessment](codec-patents.md#local-noncommercial-use-in-the-czech-republic) to the actual activity, and revisit it if the purpose or execution country changes.
5. Record the actual setup evidence and sample-conversion checks once implementation is authorized. Do not describe an unselected build as installed, verified, or patent-cleared.

### Public GitHub source and build instructions

1. Before publication, add and verify the MIT license/copyright for original ClipForge material. Retain third-party licenses separately for any incorporated code or assets; a root MIT file does not relicense those components.
2. Publish source, dependency manifests/lockfiles, and original installation/build instructions. Explain that local v1 requires independently installed FFmpeg and document its verified requirements. Do not commit installed dependency trees, FFmpeg binaries, copied dependency source, or prebuilt image archives without applying their respective distribution checks.
3. When Docker is introduced, a public recipe may download FFmpeg from an authorized upstream/package supplier during the cloner's local build. Document how to build locally. A Compose `build` recipe can support this without making an image available from ClipForge; a reference to an independently supplied image also differs from ClipForge supplying a repackaged image. Verify actual image ownership and contents rather than relying on YAML field names.
4. Review CI outputs before upload: GitHub Releases, downloadable workflow artifacts, browser build bundles, container pushes, and externally accessible build caches can supply third-party copies. Authentication or an artifact's short retention is not a distribution exemption. Building/testing without offering the resulting copies to recipients is a different action. [GitHub artifact access](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts).
5. For a private GHCR image beside the public repository, configure package visibility and access independently, remove unwanted repository-permission inheritance, and verify the actual allowed recipients before the first push/pull arrangement. Record the registry/provider role as well as access settings. Do not assume a public repository forces a public image or that a private image removes external-recipient obligations.

### Future Docker: local build or image redistribution

1. Select the tooling and check its usage terms. Record the base-image version/digest, OS release, installed package versions, application publication mode, and exact FFmpeg build. A digest identifies contents; it does not establish licensing compliance.
2. For a solely local image, retain notices and the build/component record. A package manager can install FFmpeg during the local build; this alone does not mean ClipForge has supplied that image to someone else.
3. Before sharing any built image or transferable cache containing third-party files, inventory all supplied layers, including the base OS, .NET runtime, FFmpeg dependencies, and anything retained from build stages. A multi-stage build can omit builder files from the final image, but those files still matter if builder images or caches are separately shared.
4. Prepare required licenses/notices and complete corresponding source for applicable GPL/LGPL components, matched to the supplied binaries. Include necessary component sources, patches, and compilation/installation scripts under the selected license's scope. For the proposed online source-delivery method, provide equivalent access alongside the binary/image download and identify which source package matches each image version/digest. Verify this meets the exact GPL/LGPL variants; a Dockerfile that merely installs a binary package or a generic upstream URL is not the corresponding source.
5. Preserve recipients' component-license rights, including applicable rights to copy, modify, and redistribute GPL material. Private-registry authentication does not permit imposing conflicting confidentiality or no-redistribution restrictions on covered material. Original independent ClipForge code can remain MIT; describe the image as containing components under multiple licenses.
6. Verify access to notices and matching source from a recipient's perspective, record the delivery method and any continuing availability/offer obligations, then share the image. If required source or rights cannot be supplied, keep the image local or publish build instructions instead. That fallback addresses copy distribution, not unresolved patent or other rights.

### Optional future hosted trial

1. Decide the actual execution region/country, provider, operator, intended users, and whether the trial is private or public. Review the [territorial patent guidance](codec-patents.md#travel-and-foreign-hosting) before deployment. Choosing a Czech region reduces a change in execution territory but does not automatically extend a personal noncommercial-use assessment to a public service. No country or provider is selected here.
2. Distinguish installing independently on the server from transferring a prepared image to the provider. Assess provider/contractor roles, selected GPL version, and any supplied copies; apply image-distribution procedures where applicable rather than assuming every cloud arrangement is identical.
3. Ordinary GPL FFmpeg does not require supplying its source to service users solely because they submit videos remotely. Reassess this for any future AGPL dependency, direct software delivery, or other integration changes.
4. Treat JavaScript, framework code, fonts, and other client assets sent to browsers as distributed copies and include their required license/notice materials. Private server code does not make downloaded frontend libraries private.
5. Document applicable provider terms and patent coverage/exceptions for the concrete service. Free access and a short trial do not by themselves resolve these questions. If the additional obligations make the trial unsuitable, omit public hosting and retain the local/private project as the owner permits.

## FFmpeg obligations by use

### Local use

Ordinary private execution does not require publishing ClipForge or FFmpeg source. Preserve the artifact's notices and establish its provenance at installation so later packaging can be evaluated. Private execution does not approve a future distribution method. See [LGPL v2.1, section 0](https://github.com/FFmpeg/FFmpeg/blob/master/COPYING.LGPLv2.1).

### Supplying an FFmpeg executable to others

If supplying an LGPL variant, prepare the following before distributing any artifact containing FFmpeg:

- Include its applicable license texts, copyright notices, and third-party acknowledgments. Clearly identify which components have which licenses; ClipForge's MIT designation applies to its original code.
- Supply complete corresponding source matching the shipped executable, including applicable linked-component sources, modifications, and compilation/installation material. With an online binary download, equivalent source access from the same place is a permitted LGPL v2.1 route. A generic upstream homepage or unrelated latest source does not establish a match.
- Preserve recipients' rights under the component licenses in installer terms and other accompanying material.
- For modified covered code, retain its applicable license and identify changes and dates as required. Include those changes in the matching source.

See [LGPL v2.1, sections 1, 2, and 4](https://github.com/FFmpeg/FFmpeg/blob/master/COPYING.LGPLv2.1). Confirm all included dependencies' terms, not just FFmpeg's top-level license.

### If a GPL FFmpeg executable is later redistributed

Apply the same artifact inventory and notice discipline, then satisfy the selected GPL's binary-distribution provisions. For an online downloadable artifact, the proposed simplest procedure is to provide complete corresponding source through the same download location, including the matching FFmpeg and linked-library source, relevant modifications, and build/configuration scripts. Preserve GPL notices and recipients' rights; do not label the entire mixed-license package MIT-only. Written offers and third-party hosting have license/version-specific conditions and must not be assumed interchangeable with this procedure. [GPLv2, sections 1–3 and 6–7](https://opensource.org/license/gpl-2.0), [GPLv3, sections 4–6](https://opensource.org/license/gpl-3.0).

Both LGPL and GPL executable redistribution can require corresponding source even when the binaries are unmodified. Keeping FFmpeg outside the ClipForge package avoids that FFmpeg-copy distribution step; if we later distribute the copies ourselves, the obligation returns. GPL normally requires source access for recipients through an allowed method, not a public announcement or publication of unrelated application code. Private-registry delivery to external recipients is still delivery; satisfy their rights before sharing.

### Linking or incorporating code

An independent executable invoked through normal CLI arguments and media files generally permits ClipForge to retain MIT. Bundling genuinely independent programs in one installer can be an aggregate; common packaging alone does not extend GPL to the other programs. Independence depends on actual coupling, not merely separate filenames or processes. [GNU FAQ](https://www.gnu.org/licenses/gpl-faq.en.html#MereAggregation), [GPLv3, section 5](https://opensource.org/license/gpl-3.0).

Linking LGPL libraries requires a separate section-6 compliance assessment, including notices, permitted modification/debugging, and the recipient's ability to use modified libraries through the applicable replacement or relinking mechanism. Static versus dynamic linking affects that assessment. FFmpeg's website checklist specifically addresses library linking, not every CLI integration. [LGPL v2.1, sections 5–6](https://github.com/FFmpeg/FFmpeg/blob/master/COPYING.LGPLv2.1), [FFmpeg legal guidance](https://ffmpeg.org/legal.html).

Distributing a fork or combined application incorporating GPL code generally requires GPL terms for the covered whole. An unrelated MIT application is not automatically covered. Review exact licenses, exceptions, communication, and distribution before changing integration. [GPLv2, section 2](https://opensource.org/license/gpl-2.0).

## Distribution completion checks

Before an artifact is shared, the responsible agent or maintainer verifies:

1. Every included direct, transitive, native, and runtime component is accounted for, with the exact version/build and its license identified.
2. The actual integration and artifact are compatible with the recorded license decisions; required owner decisions are settled.
3. Required notices, licenses, attribution, and modification notices are present in the artifact and relevant download documentation. ClipForge's MIT license does not claim third-party code.
4. Matching source and build material are included or accessible through a delivery method allowed by each applicable license. Verify the delivered archive/download, including correspondence to the shipped binaries. Recheck source availability when changing or retiring downloads.
5. Packaging terms preserve component-license rights; extra linking or network-source obligations are fulfilled when applicable.
6. The release record links to this guide and records the shipped component inventory, compliance materials and source locations, checks performed, and any continuing source-delivery commitments. Release completion requires no unresolved applicable obligation.

Create real notices, source bundles, release records, and tooling when the corresponding work is authorized; keep useful evidence linked here. Review the concrete artifact, not only its design or an upstream provider's label.

See the [dependency licensing checkpoints](README.md#checkpoints-for-every-licensed-dependency) and [component coverage](README.md#component-coverage) for artifact selection and inventory.

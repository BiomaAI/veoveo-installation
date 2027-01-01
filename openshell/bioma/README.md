# Bioma's selections

This repository follows [veoveo-template-installation](https://github.com/VeoveoAI/veoveo-template-installation)
at `3c35c5216209708dda8ed7d53600698e45bc7095`. The shared files carry Bioma's values in
place of the template's placeholders, [DESIGN.md](../../DESIGN.md) is the template's,
verbatim, and the installer (`installer/`) is the template's but for its repository test
(below). This page lists what Bioma selected and every other place where a file differs
from the template. The deployed component lock is updated only after the installer
applies the reviewed change.

Bioma takes the Computer's OpenCode 2.7 package selection and model catalog
from [template commit c3cbc2a](https://github.com/VeoveoAI/veoveo-template-installation/commit/c3cbc2a30be96bf92c991caec08035f0350fc777).
The installation retains its existing provider bindings and default model.

Bioma also adopts [template commit 0169301](https://github.com/VeoveoAI/veoveo-template-installation/commit/01693017f2099e3088751ff816fdf81cf78b1a48)
to recover a declared sandbox after OpenShell confirms that cleanup of
the same timed-out startup attempt is complete.

Bioma uses the gateway readiness checks and explicit start of stopped
platform sandboxes from [template commit 81f747d](https://github.com/VeoveoAI/veoveo-template-installation/commit/81f747d9289c9636af0155c57f4e11fc54547a77).
The `hub` and `platform-servers` steps cover installation sandboxes.
Factory instances are separate and retain the revisions assigned by Hub.

Bioma adopts the Computer startup check for the Hub URL and credential reference
from template commit [6923653](https://github.com/VeoveoAI/veoveo-template-installation/commit/69236535cabc99ae59436b2949e61b16c94accd7).

The Factory MCP endpoint and caller-bound native read policy follow
[template commit a5de67f](https://github.com/VeoveoAI/veoveo-template-installation/commit/a5de67f735f80e4fb995241e40a167afe0edbc29).
The deployed component lock remains tied to the installed releases.

## Placement

- One Linux amd64 node (Ubuntu 24.04.5) running K3s `v1.36.5+k3s1`.
- [cilium-node.values.yaml](kubernetes/cilium-node.values.yaml) holds the node's API
  address. It is the template's private Cilium node override (`[helm.cilium]` in
  `private.toml`, in the
  [foundation steps](../../kubernetes/README.md#cluster-and-controllers)), which
  Bioma keeps here and `installation.toml` names.
- The operator's private directory on the node is
  `~/.config/veoveo/k3s/private/bioma`, mode `0700`, the installer's `--private`.
  It holds `private.toml` and the private inputs the guides name; it is a path, not a
  secret, and nothing in it enters this repository.
- The OpenShell gateway ID is `openshell`. The workspaces are `vv-control` (Hub),
  `vv-services` (MCP servers), `vv-factory` (factory sandboxes) and `installation`
  (the Computer and factory templates). Their managed namespaces are
  `openshell-openshell-<workspace>`, the names the builder's and log store's network
  policies use.
- The embedding runtime uses the node's GPU through the NVIDIA device plugin.
- The gateway Service's cluster IP is `10.43.227.28`, the address Kubernetes gave it
  when it was created. `openshell.values.yaml` declares it as `service.clusterIP`, and
  `lore.yaml`'s host alias names it so that Lore reaches Hub's service route for
  repository listings.

## Public host and tunnel

- Hub's public origin is `https://veoveo.bioma.ai`. Signed objects are served under
  `/artifacts/` on that host.
- The tunnel is Bioma's existing remotely managed Cloudflare tunnel. Its routes live
  in Cloudflare. [tunnel-routes.yaml](../../kubernetes/tunnel-routes.yaml) records
  them for the Bioma host at version 13. `/artifacts/` precedes Hub's public
  host route, and the two wildcard routes reach Hub's `apps` service.
- The content domain is `veoveo-bioma.space`, another registrable domain from Hub's, so
  a browser sends none of Hub's or an App's cookies there. Its wildcard route goes to
  Hub's `apps` service, set through the API, and its zone bypasses the edge cache and
  rewrites nothing. `installation.toml` sets it as Hub's `VEOVEO_CONTENT_ORIGIN`.
- `/docs/` on the same host is served at Cloudflare's edge by the veoveo-docs Worker,
  public by the owner's choice; [edge-routes.yaml](../../kubernetes/edge-routes.yaml)
  records its Workers route. It never reaches the tunnel or Hub.

## Identity

| Identity | Value |
|---|---|
| Entra tenant | `e0ee3c6a-4f58-4f66-8de4-253226eeed5f` |
| Hub's Entra broker application (confidential Web app, `/oauth/callback`), the `entra` client | `853550a7-5fd4-421c-abd2-bea0216fa579` |
| OpenShell gateway resource application (gateway OIDC audience) | `8a6d434f-8c4c-4e2c-9756-9b2d94118d17` |
| Gateway app roles, in the `roles` claim | `openshell-admin`, `openshell-user` |
| Hub access-token signing key ID | `Kr8dpXgEaGYEiufmUd5epKRzeC9xyfTj4-SZnDFxk-A` |
| Hub installation names | the template's: tenant `reference`, policy revision `reference-policy` |

Principal object IDs, grants, groups, repository registrations and assignments are
per-person data. They are not in this repository.
[entra.example.json](../../identity/entra.example.json) keeps the template's
example principals.

The Hub control-plane declaration defines the `earth-viewer` role for the
`reference` tenant's signed-in users. The role allows read with billed risk for
`earth.globe.view` alone. Earth's map and place reads use this permission.
Scene mutations and live reroutes each use their own permission and ownership
checks. Existing named principal and group grants retain their normal scope.

A fresh seed grants `earth-viewer` through the ordinary tenant users subject.
For an existing installation, the installer reconciles the role definition
and preserves the active grants. Publish the one tenant-scoped role grant
through the normal Hub control-plane update using the active revision and
preserve all other grants. If the exact grant already exists, keep it once.

## Services

- Hub, plus Artifact, Media, Embedding and console in `vv-services`.
- Media runs against WaveSpeed: its API key is the `vv-media-generation` provider's credential, bound to `api.wavespeed.ai`, and its webhook
  secret is in Media's `provider.env`. `MEDIA_COMPLETION=webhook` sends WaveSpeed's
  signed callbacks through Hub and each run bills the account. The template keeps
  its synthetic fixture. Hub routes callbacks to the registered Media deployment
  through its public base. Media uses its built-in registration key directory.
- Time is not an installed service.
- USD is not an installed service. It runs as a factory instance from its own Lore repository,
  `veoveo-mcp-usd`, whose image opts in to the GPU, and the Lore repository `usd-demo` holds its scenes.
- Thumb and Repo are not installed services either. Each runs as a factory instance from its own Lore repository: `veoveo-mcp-thumb`,
  whose image opts in to the GPU, and `veoveo-mcp-repo`.
- The control-plane seed sets a 16 GiB memory limit for the Sim Factory's `main`
  branch for its cold Bevy/Nexus build. All Factory sandboxes use `factory-v1`,
  with a four-CPU limit and zero CPU and memory requests. Unmatched branches and
  linked runners use the shared template's 8 GiB memory limit.
- Computers use the template's DeepInfra model provider.
- Hub's `computers.skills` are the template's
  [computer/skills/](../../computer/skills/).
- The Computer takes its OpenCode package and release note from [template commit 93cd7d0](https://github.com/VeoveoAI/veoveo-template-installation/commit/93cd7d0c9a667c739d05901567393d2b6c25b574). The first tool list after reconnect replaces the previous connection’s tools.

## Sharing n8n workflows

Bioma uses two top-level Lore links on the n8n server’s main branch to show how people
can choose what to share. Open [n8n Overview](https://veoveo.bioma.ai/apps/n8n/overview)
to see the repositories you can access.

| Example link | What to try |
|---|---|
| `workflow-lab` | Edit `hello-run` in your Computer and push an experiment to this repository. |
| `shared-library` | Open the reusable `hello-run` example here. It has its own history and stays unchanged when someone pushes to the lab. |

The two workflows have the same name. A caller chooses a copy with
`n8n__workflow-lab__run` or `n8n__shared-library__run`. The repositories can have
different readers, writers and provider grants. The names describe this example.
To organize work differently, change the links on the parent branch in Lore.
Renaming a link changes its tool names and resource addresses. Check callers and
published webhook URLs when changing a name. The native Lore catalog keeps each
repository’s original name. The installed registry has no repository rename operation.
A link can have a different name without changing the repository ID or its grants.

## Cryptography

Bioma runs the template's cryptography profile:

- The installer makes ML-DSA-87 Hub keys, runs on AWS-LC with the platform's TLS profile
  and is built with OpenShell `76b521a0677b33e5e4c362ed947d3a0d6fde3276`, the Hub SDK
  `32f1ed3ec21b04f3d90528c85e6e712515937c59` and core
  `559157ce1223890edf94b581446b611431d9b0a1`.
- [k3s.yaml](../../kubernetes/k3s.yaml) has K3s serve only TLS 1.3. Bioma's K3s predates
  the guide's custom authorities, so its authorities were rotated in place with K3s's
  `rotate-default-ca-certs.sh` from the pinned release, edited the same way: P-384
  root and intermediates signed with SHA-384, and an RSA-3072 service-account key added
  to the old one. The rotation cross-signs, so the API server's chain still carries the
  earlier P-256 intermediate until a rotation without cross-signing.
- [postgres.yaml](../../kubernetes/postgres.yaml) has PostgreSQL serve only TLS 1.3 with
  `TLS_AES_256_GCM_SHA384`, ML-KEM-1024 first. The installation CA and the PostgreSQL,
  Lore and SeaweedFS leaves are P-384, made with the guide's recipe.
- OpenShell's chart made the gateway's P-384 CA and leaves.
- [tunnel.yaml](../../kubernetes/tunnel.yaml) runs `cloudflared` with `--post-quantum`.

## Native gateway configuration

The Kubernetes values explicitly select native gateway service routing for the
platform's existing authenticated service routes. OpenShell's independent
default stays off. They also enable OpenShell's updates of stopped sandboxes,
through which the Hub gives a factory sandbox its start command and pushed revision
while keeping its disk; that flag's default also stays off. Computer `/sandbox` remains an automatic private per-sandbox
PVC; no fixed shared claim or change to retained-home ownership is introduced.
The Mac fixture instructions use trusted native Docker `persist_workspace`
configuration for same-ID lifecycle only. These configuration selections do not
change the deployed revision/image evidence below.

## Deployed revisions

[component-lock.json](../../component-lock.json) names each Veoveo component's revision
and every image Bioma built, by the digest the cluster runs, updated at each
deployment. Core's component-lock format holds one revision per Veoveo repository and no
other repository, so these provenances are here:

| Image | Built from |
|---|---|
| `openshell-gateway` | OpenShell 0.1.12-dev.92, source `76b521a0677b33e5e4c362ed947d3a0d6fde3276`, immutable image `registry.veoveo-system.svc.cluster.local:5000/veoveo/openshell/gateway@sha256:84271eff9223c190dc6a3438fb1186d48b7d9f95cf28d8dbbef748160b9abea2` |
| `openshell-supervisor` | OpenShell 0.1.12-dev.92, source `76b521a0677b33e5e4c362ed947d3a0d6fde3276`, immutable image `registry.veoveo-system.svc.cluster.local:5000/veoveo/openshell/supervisor@sha256:0438935d3ee46452f06797525443f1861d3bab8168bdc39d1e3cfeb4b2863060` |
| `openshell-sandbox` | OpenShell 0.1.12-dev.92, source `76b521a0677b33e5e4c362ed947d3a0d6fde3276`, immutable image `registry.veoveo-system.svc.cluster.local:5000/veoveo/openshell/sandbox@sha256:bc9d0ba3a088b2952f7a1c6efc2f5881e6136fb02777692c00ac8aa954bd92c6` |
| `lore` | Lore 0.15.0-45, source `0dd05f515dca206f8b034dd3c02a8f5c1347243a`, immutable image `registry.veoveo-system.svc.cluster.local:5000/veoveo/lore@sha256:15b33a13caf89df7b5280c7feeceaf9615132952b22c028f259a441a5e3d0157`; it serves and verifies on the platform's TLS profile and verifies the Hub's ML-DSA-87 tokens, and explicit repository-ID discovery uses the requested partition for supplied access-only credentials |
| `lore-server` | Lore 0.15.0-45, source `0dd05f515dca206f8b034dd3c02a8f5c1347243a`, immutable image `registry.veoveo-system.svc.cluster.local:5000/veoveo/lore@sha256:15b33a13caf89df7b5280c7feeceaf9615132952b22c028f259a441a5e3d0157`; it serves and verifies on the platform's TLS profile and verifies the Hub's ML-DSA-87 tokens, and explicit repository-ID discovery uses the requested partition for supplied access-only credentials |
| `file-viewer` | `@file-viewer/web-full` 3.3.3 and its assets, unmodified, with [FileViewer.Dockerfile](../../factory/FileViewer.Dockerfile). Only Hub mounts it. Its own source is Apache-2.0, its DWG, DWF and DWFx engine AGPL-3.0-only and its LibreDWG bindings GPL-3.0-only; their notices and source link stay in the image |
| `computer` | The Computer uses the installation at `493a2fec6485617a595e6cf123efd1a6c38d4bad` (`computer/Dockerfile` and `computer/opencode.json`) over factory `sha256:3c38acc263f0fefdc8d0ccfb14ca3655bedd0a25e5a5912c633846ef600b2ab4`. OpenCode comes from the maintained fork’s `main` at `db700247f88a9e4ad4026b346e6fc5598b9e54af` and reports `v2.7.0-veoveo.7`. Its ELF SHA-256 is `a1a9fa4c9e1ea5d8fccf0b24b1662db810edba2a849d397124449586dbf96816`. The n8n-computer layer `sha256:0df017e0d21f25f7bb58c4b7910c2b5ad5f59255310aae5473b22f0538174192` comes from veoveo-mcp-n8n `0dcdebeef4b0872f997734993eaa3c778265c379` and includes n8n 3.4.4 on Node.js 26.13.1 and npm 11.21.3, from fork revision `4132d3daa20fd7a5abf73d33058b793f56e8b45b`. Full Computer manifest `sha256:9a10a2c8c51d1e7a1eef407e0a917ea6435d0627fcc4222a71ba41ef8182a08d`. The image links `/usr/local/bin/veoveo` to the separately mounted CLI executable. |
| `factory` | The installation at `74d66b8`, on Rust 1.100.0, trusting the installation's P-384 Lore and storage roots; the base of the `computer` image; no workload runs it directly |
| `postgres` | The template at `d5f5a26e78c602037fab9eaf792f06d061bd8c75`: PostgreSQL 19.0 with pgvector 0.8.7 and PostGIS 3.7.0 |
| `hub-sdk-cli` | The SDK at `8f9669afdcf1d95731a2c8d3efc13005f4001f8f`, on rmcp 3.12.1 and Rust 1.100.0, target `cli`. The Computer template mounts the `veoveo` executable with embedded Lore from image manifest `sha256:ba2e5647608da44151b6e475fcc6b26101f9753bf1fdcdf5a62458daee5da55a`. Running Computers keep their recorded version until their owners restart them. |

The lock's revisions are Bioma's own, not the template's. Its `veoveo-template-installation`
revision identifies the template source these files follow. Its `veoveo-hub-sdk` revision
is the SDK that the deployed Hub links. Console declares its own SDK dependency
in its [workspace manifest](https://github.com/VeoveoAI/veoveo-mcp-console/blob/main/Cargo.toml).
The mounted CLI has its own source revision
in the table above. The `veoveo-mcp-n8n` revision records the source of
the Computer layer. Workflow runners follow the n8n parent branch and each Lore link's tracked branch.

## Differences from the template

Besides placeholder values, these files differ from the template:

| File | Difference | Reason |
|---|---|---|
| `installation.toml`, `kubernetes/policies/media.yaml`, `openshell/providers/media-generation.yaml`, `component-lock.json` | Media runs against WaveSpeed, with no `media-provider` sandbox, policy, claim or image | Bioma generates real media |
| `component-lock.json` | Names Bioma's deployed revisions and images, the template's own revision, and no Time | The lock is what Bioma runs. Time is not installed |
| `installation.toml` | The Computer version's release note describes the mounted CLI diagnostics, deadlines and exact Lore push receipts | Owners can see what the version adds before they restart their Computer |
| `installation.toml` | Cilium's values add `openshell/bioma/kubernetes/cilium-node.values.yaml` | Bioma keeps its node override in this repository |
| `component-lock.json`, `kubernetes/lore.yaml`, `installer/tests/repository.rs` | The Lore server runs its own image, `@image:lore-server@`, which the installer's test lock names too | `lore` is mounted in Computers and factories, so a new digest there would change their templates. The server's change is to its HTTP files only, and gRPC is the same |
| `installation.toml`, `openshell/providers/factory-model.yaml`, `factory-strict-probe.yaml`, `kubernetes/hub.example.json` | The `profiles` step also imports `vv-factory-model` (DeepInfra's chat completions), `vv-factory-strict-probe` (a dummy credential strictly bound to an echo route) and the template's `vv-factory-map-tiles`, and the seed's `factory.providers` grants each to repositories by ID | The grantable providers Bioma's factory servers use: a server that calls a model, the strict-binding probe of the provider probe repository, and the Earth server's Map Tiles. The template names `vv-factory-model` in its design but ships no profile for it |
| `kubernetes/hub.example.json` | The existing `vv-factory-map-tiles` profile is granted to the deployed Earth repository and the previously granted repository | Earth can open billable map sessions and use place search through the installation's existing credential. Factory picks up the grant with the repository's next push |
| `identity/entra.example.json` | Defines the exact billed read role `earth-viewer` and seeds its tenant users grant | Signed-in users in the reference tenant can open Earth and use map and place reads |
| `kubernetes/policies/media.yaml` | Follows the template's exact Media Artifact and Embedding MCP allowlist on both profiles, with Bioma's Hub origin | Media's Task-bound index preparation and caller-bound knowledge queries require `embedding__embed` |
| `installer/tests/repository.rs` | Leaves out the two tests that read the Keycloak alternative's seed, Hub policy and native-control profile | Those files are left out of this repository (below) |
| `installation.toml`, `kubernetes/openshell.values.yaml`, `tunnel-routes.yaml`, `identity/README.md` | The Keycloak alternative's comments, commented step and route, and the identity guide's section on it, are left out; links to it point to the template at `5eb92cd` | Bioma uses Entra. [DESIGN.md](../../DESIGN.md), verbatim, still links to the Keycloak realm example and that section, which resolve in the template |
| `kubernetes/openshell.values.yaml` | Its header names the OpenShell source of the images the lock names | The template's header names its own earlier revisions |
| `kubernetes/tunnel-routes.yaml`, `edge-routes.yaml` | Record Bioma's routes as Cloudflare holds them, including the docs' Workers route with no Access application | `/artifacts/` precedes Hub's host route. Provider callbacks reach Hub's registered public routes, with no separate Media exposure |
| `kubernetes/hub-config-pvc.yaml`, `postgres-client-ca.yaml`, `seed-service-configs.yaml` | The copy-image markers name the pinned `debian:trixie-slim` copy utility | These values are rendered here; the utility is third-party, pinned at its upstream registry, so the lock does not name it |
| Comments and sentences that say to render the host, image or gateway ID (`kubernetes/README.md`, `WORKLOADS.md`, `lore.toml`, `openshell.values.yaml`, `embedding-storage.yaml`, `postgres.yaml`, `seed-service-configs.yaml`, `tunnel-routes.yaml`, `policies/console.yaml`, `policies/factory-base.yaml`, `openshell/providers/factory-lore.yaml`, `factory-registration.yaml`, `lore.yaml`) | Reworded | These values are already rendered here |
| `README.md`, `AGENTS.md` | Describe this repository | Bioma's repository, not the template |
| Links to template files left out of this repository | Point to the template at `5eb92cd` | These files are the template's Mac and Docker fixtures, its Docker-era reference documents and the Keycloak alternative |

`lore.yaml`, `postgres.yaml` and the Hub, Computer and factory driver configurations
keep the template's `@image:<name>@` placeholders, which the installer fills from the
lock, as the template's
[naming each image once](../../kubernetes/README.md#naming-each-image-once) says.

The template files left out are its Mac and Docker development fixtures: Compose,
local Keycloak and Envoy, the Docker gateway configuration, policies and mounts, the
Docker Lore configuration, the Docker variants of the Computer files, and the
Docker-era `openshell/` documents. Time's registration profile,
`openshell/providers/time-registration.yaml`, is left out too, because Time is not
installed, and so are the Media fixture provider's files, because Media runs against
WaveSpeed. The Keycloak alternative's files are left out because Bioma uses Entra:
`kubernetes/keycloak.yaml`, `postgres-keycloak.sql`,
`policies/hub-computer-keycloak.example.yaml`,
`openshell/providers/keycloak-hub-native-control.example.yaml` and the Keycloak
examples in `identity/`.

The installer is the template's at `01612d654bc8ad95580cea38658a001a7f265aca`, with the repository-test differences
above. Its compiled clients select no deployed image.

## Native verified skill configuration

The Computer enables native `experimental.mcp_skills` in its immutable
`/etc/computer/opencode.json`. The `skills.approved = ["skill://"]` policy applies
only to the configured Hub server. OpenCode verifies skills and requires
version-bound source approval and per-command approval for unapproved sources.

## Personal SQLite startup

The selected n8n wrapper prepares a mode 0700 `sqlite-tmp` directory under its
private user folder before invoking n8n and supplies SQLite's native
`SQLITE_TMPDIR`. Workflow file-access restrictions retain their separate folder;
no filesystem policy grant or native migration is replaced. The final Computer
is built from the exact source and binary inputs recorded above.

## Coordinated native substrate selection

Hub's image is the lock's `hub`. The operator uses OpenShell CLI source `76b521a0677b33e5e4c362ed947d3a0d6fde3276`, binary SHA-256 `a7d534198580b4010332d3f614e0dfe2a4cdb2d1e156075d7592171255cbe26d`, and a detached chart from that same source. The installer's compiled OpenShell SDK/policy/providers source is the template's, `76b521a0677b33e5e4c362ed947d3a0d6fde3276`; service-image and compiled-client identities are recorded separately. Native gateway service routing is enabled by the installation; private Helm overrides must preserve that value in the rendered gateway configuration.

The native OpenShell chart explicitly selects image repositories
`openshell/gateway`, `openshell/supervisor` and `openshell/sandbox` under the
existing registry prefix ending in `/veoveo`. These installation-owned names
match the immutable locked images rather than the upstream chart defaults.

## n8n 3.4.4 Computer

The Computer uses the native DHI Node executable and self-contained npm tree from
its n8n layer. At startup, `veoveo-n8n-computer` turns off web search through the
owner's Assistant settings endpoint in n8n 3.4.4. This satisfies the web search step
of Assistant setup. Native migrations use the private writable SQLite temporary
directory. n8n handles filesystem storage renaming during startup.

# Bioma's selections

This repository follows [veoveo-template-installation](https://github.com/VeoveoAI/veoveo-template-installation)
at `51f2c7bd51e9d708a91b56e6f36ca56073302fa4`, the template's `cleanup` branch over its
main `67b7032e988a71d80938c4e4e79897f78c3a8152`. The shared files carry Bioma's
values in place of the template's placeholders, and [DESIGN.md](../../DESIGN.md) is the
template's, verbatim. Its installer (`installer/`) and its declaration (`installation.toml`)
follow the template's `template-release-note` branch at
`87cb6bf597a0404cc89079220244b8d16c722ecd`; [DESIGN.md](../../DESIGN.md), Lore's
settings and Deployment (`kubernetes/lore.toml`, `lore.yaml`), `openshell.values.yaml`'s
chart revision and `service.clusterIP`, and the Lore paragraphs of `WORKLOADS.md` and
the chart paragraph of `kubernetes/README.md` follow its `lore-catalog` branch at
`ce9e4bc9eda890a9b872d6a5ea5b1e93decfcdd6`, which includes that revision. This page lists
what Bioma selected and every other place where a file differs from the template.

The factory base policy and its design also carry the template's focused native
mount-read addition, `GET /lore/repositories/*/links/*/**`, and Lore read rules that name
no profile, as Hub's `/lore` routes name none.
They are the same rules in both repositories, with Bioma's existing public host; they add
no write access or transitive repository grant. The deployed component lock is updated only after
the installer applies the reviewed change.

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
  them for the Bioma host. The routes held in Cloudflare were read back for this
  revision, at the tunnel's version 12.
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
| Hub access-token signing key ID | `nr-CyVKgU-7yqss1O9KW-8gr4WMw8a1JWOupDeCieFc` |
| Hub installation names | the template's: tenant `reference`, policy revision `reference-policy` |

Principal object IDs, grants, groups, repository registrations and assignments are
per-person data. They are not in this repository.
[entra.example.json](../../identity/entra.example.json) keeps the template's
example principals.

## Services

- Hub, plus Artifact, Media, Embedding and console in `vv-services`.
- Media runs against WaveSpeed: its API key is the `vv-media-generation` provider's credential, bound to `api.wavespeed.ai`, and its webhook
  secret is in Media's `provider.env`. Runs complete by WaveSpeed's signed webhooks, through the tunnel's one Media route, and each one bills
  the account. The template keeps its synthetic fixture.
- Time is not an installed service.
- USD is not an installed service. It runs as a factory instance from its own Lore repository,
  `veoveo-mcp-usd`, whose image opts in to the GPU, and the Lore repository `usd-demo` holds its scenes.
- Thumb and Repo are not installed services either. Each runs as a factory instance from its own Lore repository: `veoveo-mcp-thumb`,
  whose image opts in to the GPU, and `veoveo-mcp-repo`.
- Computers use the template's DeepInfra model provider.
- Hub's `computers.skills` are the template's
  [computer/skills/](../../computer/skills/).
- `computer-v1`'s `release_note` in `installation.toml` describes the n8n 3.4.4
  Computer update; `factory-v1` carries none. The Computer includes OpenCode 2.4.4
  and the mounted Hub command-line client built with rmcp 3.12.1.

## Not yet deployed

The running Lore server's `lore-settings` is [lore.toml](../../kubernetes/lore.toml) as
`main` holds it, byte for byte, with no hook (SHA-256 `c2da31c4…`, read on 2026-10-26
UTC).

On the `lore-catalog` branch, `lore.toml`, `lore.yaml` and `openshell.values.yaml` are
ahead as well. Lore's repository listing asks Hub, which answers
`UrcAuthApi.LookupUserPermissions` from Hub's `lore-catalog` branch at `2faa2d2`: apply
Lore's files after Hub runs that revision; before it, `lore repository list` fails while
every other Lore request works. The `openshell` step needs the chart's checkout at
OpenShell `ebd6a1c` (identical to `c80bda201` there), which reads `service.clusterIP`; the declared address is the
Service's own, so the upgrade changes no live address.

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
| `openshell-gateway` | OpenShell 0.1.11, source `e7326bd05028427eef69758358b3cbb8ce9906da`, immutable image `registry.veoveo-system.svc.cluster.local:5000/veoveo/openshell/gateway@sha256:d7b773c1b6557e5608da56730b6c7dffa2e3dc76869f30ead408464fadfdcb95` |
| `openshell-supervisor` | OpenShell 0.1.11, source `e7326bd05028427eef69758358b3cbb8ce9906da`, immutable image `registry.veoveo-system.svc.cluster.local:5000/veoveo/openshell/supervisor@sha256:4c3f1d2a27a51cbab00ce902f57765151b23ceac314dd6c1a32a7dd8cff54c77` |
| `openshell-sandbox` | OpenShell 0.1.11, source `e7326bd05028427eef69758358b3cbb8ce9906da`, immutable image `registry.veoveo-system.svc.cluster.local:5000/veoveo/openshell/sandbox@sha256:8930286210f1c4c899ea2f050e00db02072d033f7167f5abc8865eb6413ca821` |
| `lore` | Lore 0.15.0, source `f8f4e2bd6dc9c1e4985bf51361a763bcab209d71`, immutable image `registry.veoveo-system.svc.cluster.local:5000/veoveo/lore@sha256:7d8776afec7ec585cbd32a2115b25a5ebf6f2ebc6e49f73f6b44270d7e748658`; explicit repository-ID discovery uses the requested partition for supplied access-only credentials |
| `lore-server` | Lore 0.15.0, source `f8f4e2bd6dc9c1e4985bf51361a763bcab209d71`, immutable image `registry.veoveo-system.svc.cluster.local:5000/veoveo/lore@sha256:7d8776afec7ec585cbd32a2115b25a5ebf6f2ebc6e49f73f6b44270d7e748658`; explicit repository-ID discovery uses the requested partition for supplied access-only credentials |
| `file-viewer` | `@file-viewer/web-full` 3.3.3 and its assets, unmodified, with [FileViewer.Dockerfile](../../factory/FileViewer.Dockerfile). Only Hub mounts it. Its own source is Apache-2.0, its DWG, DWF and DWFx engine AGPL-3.0-only and its LibreDWG bindings GPL-3.0-only; their notices and source link stay in the image |
| `computer` | The installation at `22804f504eecccddda7a251741b1bc80b5f3450b` (`computer/Dockerfile`) over factory `01c84a7dcb446f530488096ab0b696cdfc3ce457c0e42b7627796b6a3fbe4a7c`, with OpenCode `1520202e332538a28fc93a4d88a54a5a1c13fcc2` (v2.4.4, ELF SHA-256 `f495abc328206cd902b4ee234dfcd62a55748639c79a01be1c3857a23ee499dc`). The n8n-computer layer is `60c43557cd2757494324cede467562af2c7317e5394d1d26b86422e9e03afe9b`, built from veoveo-mcp-n8n `82fc9bac978876cbd081ef1cef951de366df9356` (n8n 3.4.4 on Node.js 26.13.1 and npm 11.21.3, fork `4132d3daa20fd7a5abf73d33058b793f56e8b45b`). Full Computer manifest: `sha256:f4d71449efd7a64bf182bf945c698967acf3d5d920f25fcb4ec2e28cd6de7a6e` |
| `factory` | The template at `d5f5a26`, on Rust 1.100.0, the base of the `computer` image; no workload runs it directly |
| `postgres` | The template at `d5f5a26e78c602037fab9eaf792f06d061bd8c75`: PostgreSQL 19.0 with pgvector 0.8.7 and PostGIS 3.7.0 |
| `hub-sdk-cli` | The SDK at `c4e6bb5bd6c76c7dc0d61712d45756051ecb643c`, on rmcp 3.12.1 and Rust 1.100.0, target `cli`; ELF SHA-256 `b54a44616cce0d9afe908200b6e041e3eaf7b94e762fb356171f287153ec2b39`, image manifest `sha256:f6ff3bf71523c6ea2fe90ad0e60877ac0bf8319f8cd8e9c1f0a126f80db5239b`. This mounts the new CLI without selecting a new Hub image |

The lock's revisions are Bioma's own, not the template's. Its `veoveo-template-installation`
revision is the template's main that these files last took, and the images above name
their own template revision. Its `veoveo-hub-sdk` revision is the one the deployed Hub
pins; other servers pin their own.

## Differences from the template

Besides placeholder values, these files differ from the template:

| File | Difference | Reason |
|---|---|---|
| `installation.toml`, `kubernetes/policies/media.yaml`, `openshell/providers/media-generation.yaml`, `component-lock.json` | Media runs against WaveSpeed, with no `media-provider` sandbox, policy, claim or image | Bioma generates real media |
| `component-lock.json` | Names Bioma's deployed revisions and images, the template's own revision, and no Time | The lock is what Bioma runs. Time is not installed |
| `component-lock.json` | `openshell-supervisor` is built from OpenShell `38628d8a8`, the template's `5f630f42` with upstream's refresh of expired policy DNS mappings on connect (`4b433e6e3`); the gateway, the sandbox runtime and the chart stay at `5f630f42` | A Computer's OpenCode reuses an address for 30 seconds, and a connection opened just after its mapping expired failed with `EACCES` (record `veoveo-docs/records/2026-11-28-media-inline-outputs-and-policy-dns-refresh.md`) |
| `installation.toml` | Cilium's values add `openshell/bioma/kubernetes/cilium-node.values.yaml` | Bioma keeps its node override in this repository |
| `component-lock.json`, `kubernetes/lore.yaml`, `installer/tests/repository.rs` | The Lore server runs its own image, `@image:lore-server@`, which the installer's test lock names too | `lore` is mounted in Computers and factories, so a new digest there would change their templates. The server's change is to its HTTP files only, and gRPC is the same |
| `kubernetes/hub-config-pvc.yaml`, `postgres-client-ca.yaml`, `seed-service-configs.yaml` | The copy-image markers name the pinned `debian:trixie-slim` copy utility | These values are rendered here; the utility is third-party, pinned at its upstream registry, so the lock does not name it |
| Comments and sentences that say to render the host, image or gateway ID (`kubernetes/README.md`, `WORKLOADS.md`, `lore.toml`, `openshell.values.yaml`, `embedding-storage.yaml`, `postgres.yaml`, `seed-service-configs.yaml`, `tunnel-routes.yaml`, `policies/console.yaml`, `policies/factory-base.yaml`, `openshell/providers/factory-lore.yaml`, `factory-registration.yaml`, `lore.yaml`) | Reworded | These values are already rendered here |
| `README.md`, `AGENTS.md` | Describe this repository | Bioma's repository, not the template |
| Links to template files left out of this repository | Point to the template at `51f2c7b` | These files are the template's Mac and Docker fixtures and its Docker-era reference documents |

`lore.yaml`, `postgres.yaml` and the Hub, Computer and factory driver configurations
keep the template's `@image:<name>@` placeholders, which the installer fills from the
lock, as the template's
[naming each image once](../../kubernetes/README.md#naming-each-image-once) says.

The template files left out are its Mac and Docker development fixtures: Compose,
local Keycloak and Envoy, the Docker gateway configuration, policies and mounts, the
Docker Lore configuration, the Docker variants of the Computer files, and the
Docker-era `openshell/` documents. Time's registration profile,
`openshell/providers/time-registration.yaml`, is left out too, because Time is not
installed.

The installer client source follows the template's Hub SDK and CLI-library pin
`c4e6bb5bd6c76c7dc0d61712d45756051ecb643c` (rmcp 3.12.1). This changes the
operator binary's Hub dependency graph. The installer also adopts the matching
OpenShell SDK, policy and provider-profile source at `e2ec99ebfee05d711f115d6a2f58fde620bcfbe8`
for the coordinated native release. These source changes select no deployed image;
that release's digests remain qualification inputs.

## Native verified skill configuration

The selected OpenCode 2.4.4 Computer build enables the native
`experimental.mcp_skills` flag in immutable `/etc/computer/opencode.json`. The
existing Hub-only `skills.approved = ["skill://"]` policy remains scoped to that
configured server; it gives no approval to another server. Native verification,
version-bound source approval and unapproved-source per-command gates remain
active. This Computer selection preserves the existing n8n, factory and
OpenShell images. The separate SDK CLI image selection updates its mounted
client; Hub's image is unchanged for caller interoperability qualification.

## Personal SQLite startup

The selected n8n wrapper prepares a mode 0700 `sqlite-tmp` directory under its
private user folder before invoking n8n and supplies SQLite's native
`SQLITE_TMPDIR`. Workflow file-access restrictions retain their separate folder;
no filesystem policy grant or native migration is replaced. The final Computer
is built from the exact source and binary inputs recorded above.

## Coordinated native substrate selection

Hub image `registry.veoveo-system.svc.cluster.local:5000/veoveo/hub@sha256:5b21b37dfe26ea6a1f45be47c67c707dcf4488352e7a1350151a4bc13a74ec93` is built from `890a9e6bd1b80b21a48c94ba4649ce64d84f6b19`. The operator uses OpenShell CLI source `e7326bd05028427eef69758358b3cbb8ce9906da`, binary SHA-256 `70130b2eddeec7b6461fe3d3bb55516e36300175b2c80ea048e9d7f5168cc1e4`, and a detached chart from that same source. The installer's compiled OpenShell SDK/policy/providers source is `ec198dbab74488bc010870a0240fba42c56c2994`; service-image and compiled-client identities are recorded separately. The qualified Computer and mounted Hub SDK CLI selections remain unchanged. Native gateway service routing is enabled by the installation; private Helm overrides must preserve that value in the rendered gateway configuration.

The native OpenShell chart explicitly selects image repositories
`openshell/gateway`, `openshell/supervisor` and `openshell/sandbox` under the
existing registry prefix ending in `/veoveo`. These installation-owned names
match the immutable locked images rather than the upstream chart defaults.

## n8n 3.4.4 Computer

The measured full Computer above uses the native DHI Node executable and the
self-contained npm tree from its n8n layer, exported at the existing Computer
paths. The recipe preserves the factory, OpenCode package and mounted Hub CLI
inputs. Its n8n uses the private writable SQLite temporary directory during native
migrations; filesystem storage renaming follows n8n's own 3.x startup behavior.

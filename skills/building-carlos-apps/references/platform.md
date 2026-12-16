# 🤖 Platform topic index

Read this index, then **only the topic needed for the current task**. Do not
read the command map or every reference as onboarding. A local first build
needs no platform topic, except the design decisions below: settle those
with the operator before building the feature, even locally.

## Decide before designing

When the app will do one of these, agree the first column's decisions with
the operator before building, then open only that row's page.

| Workload | Platform service | Who can use it | First choice you can't undo | Limits to design for | The app still must |
|---|---|---|---|---|---|
| Take files from people | `carlos store`, `store uploads` | A plan with storage, or an approved account | Store versioning on rules out browser uploads and conversion | No per-object cap; 5 GB per presigned `PUT` | Agree, state and enforce a maximum size, before and after upload ([uploads](platform/uploads.md)) |
| Play video or audio | Media conversion | Deployments with it on (Carloku has it), in the store's region | None | Video up to 40 GiB; 3 hours only in the long class at or below 1080p (HDR 75 minutes, above 1080p 30); monthly media minutes | Refuse what can't convert; delete outputs with the source ([media](platform/media.md)) |
| Send email | `carlos email enable` | Any app | A custom domain's MAIL FROM region, fixed in the customer's zone (the env prefix can change, but `undeclare` stops sending until re-enabled) | Hourly and daily caps shared by the account | Keep within the caps; handle bounces ([email](platform/email.md)) |
| Make PDFs | The PDF service | Deployments with an engine | None | 32 MiB in, 64 MiB out, 60 seconds | Queue and wait for `Retry-After` ([PDFs](platform/pdf.md)) |
| Work on a clock or with no request | `carlos schedule`, `carlos sidecars` | Any app; a console can pause sidecars for an account (`403 sidecars-paused`) | None (spread or `--aligned` can be switched back) | 1 minute to 720 hours; a sidecar runs at most an hour by default | Make handlers safe to run twice ([schedules](platform/schedule.md)) |
| Stay up when a server dies | High availability, regional domains, replicas, stateless copies | Accounts and regions with HA; owned fleets for copies | `--ha` at `carlos apps create` | Failover up to 15 minutes | Retry `503` with `Retry-After` ([availability](platform/availability.md)) |
| One instance per customer | The instances API, path maps | Any app; path maps are owner-only | What one instance is | One page origin per hostname | Keep its own tenant records ([instances](platform/instances.md)) |
| Move bulk data in or out | `carlos run --file`, `carlos db`, `--seed-file`, `instances import` | Account members; a host-claim console refuses every run | None | 64 MB per run, 2 GB per regional copy, 4 GiB per seed | Send large imports through the store ([runtime](platform/runtime.md)) |
| Call a language model | The [inference gateway](https://carlosframework.com/docs/inference) (OpenAI chat completions; `carlos inference enable` delivers `CARLOS_INFERENCE` for any OpenAI SDK) | Where your operator has enabled it: it ships switched off | None | 4 MiB per request; first byte within 60 seconds, gaps up to 120, streams up to 20 minutes | Set SDK retries deliberately (every retry is a new charge); give untrusted code a task token, never the app key |

The design checklist of platform limits: [limits](platform/limits.md).

Use the console API and `carlos` CLI, with no infrastructure access. Before
an operation, run `carlos auth whoami` and inspect project `.carlos/config`.
For exact flags, use `carlos <verb> --help`. An installed CLI may be newer
than its console; a feature in source does not prove it is enabled there.

Capability coverage checked against platform source `a2e23ba0` on 2026-10-31,
with later additions checked against v0.34.1 (2026-11-04), v0.57.0
(2026-12-10, media conversion and live streams) and v0.62.0 (2026-12-16,
the limits page; round 2: uploads, availability).
Existing release dates describe historical rollouts, not a guarantee about
a particular deployment. Check the console response and the app's own channels.

| Current task | Open |
|---|---|
| Design a feature that moves files, media, email, PDFs or bulk data; find a hard limit | [Limits](platform/limits.md); agree the app's own limits with the user first |
| Take uploads of any kind, from a browser or an app | [Uploads](platform/uploads.md) |
| Keep an app up through a server failure, restore data, or choose high availability | [Availability and recovery](platform/availability.md) |
| Authenticate, select a destination or describe a mutation | [Access](platform/access.md) |
| Understand accounts, channels, environments or service credentials | [Concepts](platform/concepts.md) |
| Find the command when its name is unknown | [Command map](platform/commands.md); search it for the capability |
| Provision tenants or route one hostname by path | [Instances and path routes](platform/instances.md) |
| Deploy, canary, roll back or diagnose rollout | [Releases](platform/release.md) |
| Investigate errors, downtime, logs or analytics | [Observability](platform/observe.md) |
| Store uploaded objects, rotate store credentials or request malware scans/callbacks | [Storage and scanning](platform/storage.md) |
| Send mail or configure a sending domain | [Email](platform/email.md) |
| Render a PDF from HTML, convert an Office file, or merge PDFs | [PDFs](platform/pdf.md) |
| Convert uploaded video or audio for playback, take uploads from the browser, or run a live stream | [Media and live streams](platform/media.md) |
| Run recurring or one-off scheduled work | [Schedules](platform/schedule.md) |
| Ship a root filesystem or a non-Go runtime on an owned fleet | [Rootfs apps](platform/rootfs.md) |
| Share a temporary static site, set response headers or cache public assets at edges | [Static delivery and assets](platform/delivery.md) |
| Attach domains, use regional placements or choose a default region | [Domains and regions](platform/domains.md) |
| Run an app command, query data, scope team credentials or tune request limits | [Runtime and authority](platform/runtime.md) |
| Place apps on an account-owned fleet or configure its secret key | [Fleets](platform/fleets.md) |
| Share a local server or folder privately on a devbox | [Devbox](platform/devbox.md), not a public deployment |
| Use visitor location | [Location](platform/location.md) |
| Operate or self-host the platform | [Operator boundary](platform/operator.md); only when operating the deployment is in scope |

## Existing section links

These headings retain earlier links. Follow only the one your task needs.

## Start with `carlos auth whoami`

Read [this topic](platform/access.md#start-with-carlos-auth-whoami) when needed.

## Describe changes in Activity

Read [this topic](platform/access.md#describe-changes-in-activity) when needed.

## What the platform owns (never hand-roll these)

Read [this topic](platform/concepts.md#what-the-platform-owns-never-hand-roll-these) when needed.

## Concepts

Read [this topic](platform/concepts.md#concepts) when needed.

## The member CLI

Read [this topic](platform/commands.md#the-member-cli) when needed.

## Provisioning instances from your own app

Read [this topic](platform/instances.md#provisioning-instances-from-your-own-app) when needed.

## One hostname, many instances

Read [this topic](platform/instances.md#one-hostname-many-instances) when needed.

## Deploying a static site

Read [this topic](platform/release.md#deploying-a-static-site) when needed.

## Standing a canary beside production

Read [this topic](platform/release.md#standing-a-canary-beside-production) when needed.

## Two builds at once

Read [this topic](platform/release.md#two-builds-at-once) when needed.

## Deploy truths (each paid for at least once)

Read [this topic](platform/release.md#deploy-truths-each-paid-for-at-least-once) when needed.

## Watching an app: errors, availability and analytics

Read [this topic](platform/observe.md#watching-an-app-errors-availability-and-analytics) when needed.

## Sending email

Read [this topic](platform/email.md#sending-email) when needed.

## Scheduled work

Read [this topic](platform/schedule.md#scheduled-work) when needed.

## Visitor location headers

Read [this topic](platform/location.md#visitor-location-headers) when needed.

## Switched off, or not released

Read [this topic](platform/operator.md#switched-off-or-not-released) when needed.

## Self-hosting the platform

Read [this topic](platform/operator.md#self-hosting-the-platform) when needed.

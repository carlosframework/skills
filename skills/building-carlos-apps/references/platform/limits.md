# 🤖 Platform limits

Read before designing a feature that moves files, media, email, PDFs or
bulk data. It is a design checklist, not every number the platform has.
Each line is a hard limit, what it means for the app, and where
it is explained. Where the platform sets no limit, the app must set its
own: agree it with the user, state it, and enforce it on the server.

These are the defaults in the platform's own docs. A deployment's operator
can change many of them, and plan limits apply only where the deployment
runs plans. Read the deployment's docs and the account's Billing page
rather than promising a number.

## Uploads and object storage

- **No per-object or per-upload size limit.** The app chooses a maximum,
  tells the user, and checks it before and after every upload, single or
  multipart. [Uploads](uploads.md#the-platform-sets-no-upload-size-limit-your-app-must)
- **One presigned `PUT` carries up to 5 GB.** Larger files must be
  multipart. [Uploads](uploads.md#uploads-from-the-browser)
- **Multipart parts are at least 5 MiB, except the last.** Pick one part
  size per upload. AWS S3 adds its own limits: 10,000 parts, each 5 MiB
  to 5 GiB, and 48.8 TiB per object. [Uploads](uploads.md#the-platform-sets-no-upload-size-limit-your-app-must)
- **Browser uploads: unfinished multipart uploads are removed after a
  day**, so a resumable browser upload has a day to finish.
  [Uploads](uploads.md#uploads-from-the-browser)
- **Browser uploads allow up to 8 origins**, each `https://` with no
  wildcard, or `http://localhost:<port>` while developing, and don't
  follow hostname changes. An app on more hostnames than that serves its
  upload page from one of them. [Uploads](uploads.md#uploads-from-the-browser)
- **A store that ever had versioning on can't use browser uploads or media
  conversion**, and versioning can't be turned off. Decide before turning
  it on. [Storage](storage.md#versioning)
- **The plan's storage allowance is account-wide and measured once a
  day.** Over it, new uploads are refused after 7 days' grace and 3 days'
  notice, or straight away at twice the limit. Downloads, listing and
  deletes keep working. It never stops one large file.
  [Plans docs](https://carlosframework.com/docs/plans#warnings-and-grace)
- **A store's size is a daily figure.** Don't use `carlos store status` as
  a live quota; an app with per-user quotas counts its own bytes.
  [Storage](storage.md)
- **Scanning skips objects over 25 MiB by default** and doesn't hold up
  uploads or conversion. A skipped object has no verdict. The scan API
  allows about 120 requests a minute per app.
  [Uploads](uploads.md#scanning-is-separate)
- **At most 1,000 environment stores per app by default**, approval or
  not. That caps one store per instance. [Storage](storage.md#scope-storage)

Source: platform `docs/site/media-conversion.md`, `docs/site/plans.md`,
`docs/site/scan-callbacks.md`, `docs/site/cli.md` (`carlos store`,
`carlos store scan`); AWS's "Amazon S3 multipart upload limits" page for the S3 limits.

## Media conversion

- **Short class** (picked for video up to 1 GiB, audio up to 256 MiB):
  video up to 10 minutes at or below 1080p, audio up to 2 hours. Video
  above 1080p is refused `needs_long_class`. [Media](media.md#limits)
- **Long class** (`"class": "long"`): video up to 3 hours at or below
  1080p, 75 minutes for HDR, 30 minutes above 1080p; audio up to 8 hours.
  [Media](media.md#limits)
- **Sources up to 40 GiB (video) and 10 GiB (audio)**, pictures up to
  3840x2160 at 60 frames a second. Refuse bigger files before upload.
  [Media](media.md#limits)
- **Each output is at most 5 GB** (`output_too_large`).
  [Media](media.md#limits)
- **Jobs stop after 15 minutes (short video), 10 minutes (short audio) or
  50 minutes (long).** [Media](media.md#limits)
- **Fair use per account:** 20 jobs waiting or running, 30 requests a
  minute with bursts of 10, 2 short and 1 long job running at once; 200
  waiting across the deployment. Queue in the app and wait for
  `Retry-After`. [Media](media.md#limits)
- **Sources:** MP4, MOV, 3GP, WebM and MKV; for audio also MP3, WAV, FLAC
  and Ogg. No encrypted media. Refuse other types at upload.
  [Media](media.md#what-you-get)
- **Conversion runs only in the store's region** (`no_engine_in_region`
  where there is no engine).
  [Media docs](https://carlosframework.com/docs/media-conversion#where-conversion-runs)
- **Monthly media minutes** (plan): new conversions refused `402` at twice
  the allowance; a job can fail `allowance_exceeded`.
  [Media](media.md#the-media-allowance)

Source: platform `docs/site/media-conversion.md`, `docs/site/plans.md`.

## PDFs

- **Request body up to 32 MiB** (`413`); a response over 64 MiB is cut
  off; the engine has 60 seconds to answer (`504`). Split big documents
  and merge them. [PDFs](pdf.md#limits)
- **4 renders at once per app, 8 per account, 60 a minute per account
  with bursts of 20, 16 across the deployment.** Rendering is synchronous:
  queue in the app and wait for `Retry-After`. [PDFs](pdf.md#limits)
- **Monthly PDF allowance** (plan): new requests refused `402` at twice
  the allowance. [PDFs](pdf.md#limits)

Source: platform `docs/site/pdfs.md`, `docs/site/plans.md`.

## Email

- **Hourly cap** (plan, `email_per_hour`): once reached, every sender of
  every app in the account is held until the next UTC hour, with no
  grace. Spread bulk sends.
  [Plans docs](https://carlosframework.com/docs/plans#warnings-and-grace)
- **Daily cap:** at twice the account's daily limit, every sender of every
  app is paused until midnight UTC, without notice. One app's bulk mail
  can stop another app's password resets.
  [Plans docs](https://carlosframework.com/docs/plans#warnings-and-grace)
- **Each sender has its own daily cap and pause**; `carlos email status`
  shows today's count against it.
  [CLI docs](https://carlosframework.com/docs/cli#carlos-email)

Source: platform `docs/site/plans.md`, `docs/site/cli.md`
(`carlos email`).

## Runs, database copies and seeds

- **`carlos run` files total at most 64 MB** (`files_too_large`). Bigger
  imports go through the store. [Runtime](runtime.md)
- **`carlos run` lasts 30 minutes by default, 6 hours at most**, one run
  per instance; output is kept 24 hours at most. Interactive sessions end
  after 30 minutes without a keystroke or at 6 hours.
  [Runtime](runtime.md)
- **`carlos db query` on data in another region than the console's:** the
  restored copy at most 2 GB, the query at most 5 minutes, the rows at
  most 64 MB. **`carlos db pull`** from there fetches at most 2 GB. Reports
  and exports beyond that belong in the app.
  [Runtime](runtime.md#read-database-copies-across-regions)
- **Only instances that can sleep have a database copy `carlos db` can
  read**, and a busy one can be ahead of it; fleet and pool instances
  can't be read this way. [Runtime](runtime.md#read-database-copies-across-regions)
- **`carlos instances create --seed-file` takes a SQLite file up to 4
  GiB.** On an owned fleet, only with exactly one active box that keeps
  each instance in its own directory, and not for an app with process
  sizes. [CLI docs](https://carlosframework.com/docs/cli#carlos-instances)
- **One secret read from stdin is at most 64 KiB**, trailing newline
  included. [CLI docs](https://carlosframework.com/docs/cli#carlos-secrets)
- **One config change carries at most 1 MiB**, all its keys together.
  [Runtime](runtime.md#config-from-scripts)

Source: platform `docs/site/cli.md` (`carlos run`, `carlos db`,
`carlos instances`, `carlos secrets`).

## Requests and instances

- **Rate limits per instance:** busy at 64 requests in flight; while busy,
  16 in flight per address; a backstop of 300 requests a second per
  address with bursts of 1,000. Up to 8 path prefixes get their own
  numbers, and a plan can cap how far they are raised. A box refuses only
  once its operator sets `enforce` (the default only counts); then a
  refusal is `429` with `Retry-After`. A server calling the app from one
  address can hit the share.
  [Runtime](runtime.md#set-per-instance-request-limits)
- **Instance memory**, set by a system operator (`carlos apps show` reads
  it): `small` 256 MiB, `standard` 512 MiB, `large` 1 GiB,
  `xlarge` 2 GiB; above `standard` is refused when it is more than a
  quarter of the smallest box's memory. On an owned fleet, `4g` to `192g`
  leave the box the larger of 1 GiB or an eighth of its memory, and with
  more than one copy a size may use at most half the box's room. Work done
  in the instance, such as resizing images, must fit.
  [CLI docs](https://carlosframework.com/docs/cli#carlos-apps)
- **Edge page cache keeps bodies up to 8 MiB**, uncompressed.
  [CLI docs](https://carlosframework.com/docs/cli#caching-pages-at-the-edge)
- **Request bodies forwarded between boxes:** when the edge must read a
  body in full before passing it to another box, it has a configured size
  limit (`413`) and a 10-second deadline (`408` for non-login requests),
  before the app sees anything. Send large files to the store. A client
  that asks before sending a large HTTP/1 upload (curl does) can wait up
  to a second more for an early refusal such as `401` or `413`.
- **Event streams held while an instance sleeps:** up to 1,000 per host,
  opened with `carlos_hold=1` and resumed with `Last-Event-ID`. A box's
  total follows its memory (about 1,000 on a 1 or 2 GiB box, 8,000 at
  16 GiB), and streams arriving through a fleet or linked deployment's
  channel are capped at 64 in all.
  [Hosting](../hosting.md#what-carlos-platform-does-for-you)
- **High availability apps:** during a release or maintenance, requests
  with a body over 64 KiB or of unknown length can get `503` with
  `Retry-After: 10`, and WebSockets open over 60 seconds close. Send
  uploads to the store and retry. [Availability](availability.md#ways-to-stay-up)
- **Logs and errors are kept 7 days or 50 MiB per app on each server**,
  whichever runs out first.
  [CLI docs](https://carlosframework.com/docs/cli#carlos-logs)

Source: platform `docs/site/rate-limits.md`, `docs/site/cli.md`
(`carlos apps`, `carlos instances`, `carlos logs`),
`docs/site/high-availability.md`, `docs/site/stateless-replicas.md`;
release notes v0.44.0 (forwarded bodies), v0.41.0 (held streams and the
channel cap) and v0.57.1 (early upload refusals).

## Ship, deploy and static sites

- **Release manifest at most 1 MiB; a static site at most 100,000
  entries**, files and directories counted. No limit on the artifact's
  bytes is documented: don't promise one either way.
- **Asset folders:** up to 8 per release, each path at most 128 bytes.
  [Delivery](delivery.md#public-asset-copies-for-process-apps)
- **Image resizing isn't available.** `--image-sizes` and `carlos images`
  exist as groundwork, but no v0.62 server resizes images; resize in the
  app or at upload.
- **Ten new apps a day per account** (owners of the deployment's ops
  account are exempt); `carlos share` links draw on the same allowance.
- **`_redirects` up to 2,000 rules; `_headers` up to 100 paths.**
  [Delivery](delivery.md#static-redirects)
- **Temporary apps:** at most 20 per account, living 1 hour to 30 days.
  [Delivery](delivery.md#disposable-static-sites)
- **Schedules:** `--every` in whole minutes, from 1 minute to 720 hours. A
  plan can set a longer shortest period. [Schedules](schedule.md)

Source: platform `docs/site/cli.md` (`carlos ship`, `carlos deploy`,
`carlos schedule`, `carlos share`), `docs/site/plans.md`; release notes
v0.30.1 (manifest), v0.44.0 (static entries), v0.33.5 (daily apps) and
v0.62.0 (image resizing).

## Plan caps

Plans are off unless the deployment has a plan catalog; with none there
are no plan limits. Where they are on, a plan can cap: apps running (each
extra instance counts as one more app), how soon apps sleep, memory tier,
disk, object storage, emails a day and an hour, bandwidth a month, awake
hours a month, PDFs a month, media minutes a month, custom domains, owned
fleets, workers per app, the shortest schedule, and how far rate limits
can be raised. Packs raise counts and sizes only. `carlos share` links
count as running apps, 3 at once per account.

Owners are warned at 80%. Going over starts grace: 7 days for apps and
storage, the rest of the UTC day for email, the rest of the UTC month for
bandwidth, awake hours, PDFs and media minutes. At twice the limit, some
stop without waiting for notice: email pauses until midnight UTC, PDFs and
conversions answer `402`, storage refuses uploads, and bandwidth is slowed
to 5 requests a second with bursts of 30 across the account's instances.
At twice the awake hours, after 3 days' notice, the apps are slowed the
same way, live connections close, new ones are refused, and instances
sleep after 15 minutes awake.

When a paid plan or pack falls (a downgrade, a lapsed subscription),
whatever the smaller plan doesn't cover is turned off after 7 days'
grace and 3 days' notice: apps and instances beyond the count, newest
first, extra workers, and custom domains on a plan without them. Data is
kept, and owners choose what stays on the account's keep page. Read the
account's own figures; don't promise a plan's numbers.
[Plans docs](https://carlosframework.com/docs/plans#when-a-plan-lapses)

Source: platform `docs/site/plans.md`, `docs/site/cli.md`
(`carlos share`).

Checked against the platform docs on 2026-12-16 (v0.62.0).

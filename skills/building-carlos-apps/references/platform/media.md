# 🤖 Media conversion and live streams

Read only when an app takes video or audio from people and has to play it
back in a browser, or runs a live stream. For any upload, read
[uploads](uploads.md) first.

## When to use it

A phone hands the app a file that won't play everywhere: HEVC in a `.mov`,
4K at 60 frames a second, turned on its side. Media conversion turns a
store object into files every browser plays, on the platform's own
engine. Use it for uploaded video and audio, and for recordings of live
streams. Don't run ffmpeg inside the app's instance, and don't send media
to an outside transcoder: the instance sleeps and has a small CPU share,
and conversion already writes its results into the app's own store.

It is one rendition, not an adaptive ladder. It does no live transcoding,
no edits and no DRM. It can't read encrypted media: an app that encrypts
on the device converts on the device first.

## What you get

- `video-720p` (the default): H.264 with AAC sound, at most 1280x720 in
  either orientation and 30 frames a second, rotation applied, HDR mapped
  to standard range, never scaled up. Outputs `video.mp4` (fragmented MP4,
  plays progressively with `Range` requests), `video.m3u8` (a byte-range
  HLS playlist over that same file) and `poster.jpg`.
- `audio-aac`: the audio, or a video's first audio track, as AAC with the
  loudness evened out. Outputs `audio.mp4`, `audio.m3u8` and `peaks.json`
  (1,000 peaks from 0 to 255, plus `duration_ms`) for drawing a waveform.

Both drop the source's metadata, location included. Sources: MP4, MOV,
3GP, WebM and MKV; for audio also MP3, WAV, FLAC and Ogg. The outputs land
under `derived/<source key>/...` in the same store. The app learns their
keys only from the finished job, so save them with the upload.

## Before the first conversion

- An object store for the app (`carlos store create`, see
  [storage](storage.md)). The console checks the bucket the first time:
  a store made by `carlos store create` and left alone passes. A store
  that ever had versioning on can't be used.
- A deployment with conversion turned on. Carloku has it on. Elsewhere,
  every request is refused `503 not_configured` until the operator sets
  up the engine and `store_conversion`. Don't build around a refusal.
- For the app's server, a Service credential:

```sh
carlos services create --role service --app shop media
carlos secrets set --app shop CARLOS_SERVICE_TOKEN=<secret>
```

  An existing Service credential for PDFs or scanning works too.

## Uploads

Read [uploads](uploads.md) before building the upload: the app sets and
enforces its own maximum size, browser uploads need
`carlos store uploads enable`, and scanning doesn't hold up conversion.
Refuse files the app can never convert (below) before they are uploaded.
Only once the upload is complete and its size checked does the server
ask for the conversion.

## Converting

From a terminal, with the person's own sign-in, to try a file:

```sh
carlos media convert uploads/a1b2.mov --app shop --wait
carlos media convert uploads/talk.mp3 --app shop --preset audio-aac
carlos media status <job id> --app shop
```

From the app's server, with the Service credential:

```http
POST <console>/api/cli/apps/{account}/{app}/media/conversions
Authorization: Bearer <service token>
{"key": "uploads/a1b2.mov"}

GET  <console>/api/cli/apps/{account}/{app}/media/conversions/{id}
```

Add `"preset": "audio-aac"` for audio and `"class": "long"` for long
sources. A new job answers `202`; poll the `GET` every few seconds until
`state` is `done` or `failed`. The same key, preset and class again
returns the same job (`200`), so retries are safe. A failed job stays
failed: upload the file under a new key to try again. On
`needs_long_class`, send the same request with `"class": "long"`.

Retry only what says to. A busy account or queue answers `429`
(`too_many_jobs`, `rate_limited`) or `503 queue_full` with
`Retry-After`; wait that long. A `503` for configuration
(`not_configured`, `claims_console` on a host-claim console,
`engine_misconfigured`) won't clear by retrying: tell the operator.

## Limits

Defaults for the whole deployment, the same on every plan; its operator
can change them, and the deployment's own docs are the source. With no
`class` in the request, the source's size picks it. A short job longer
than the short limit fails `needs_long_class`; send it again as long. A
long job past the long limit fails `source_too_long`.

| | Short class (picked for video up to 1 GiB, audio up to 256 MiB) | Long class |
|---|---|---|
| Video up to 1080p | 10 minutes | 3 hours (HDR: 75 minutes) |
| Video above 1080p | refused (`needs_long_class`) | 30 minutes |
| Audio | 2 hours | 8 hours |

Sources up to 40 GiB for video and 10 GiB for audio, pictures up to
3840x2160 at 60 frames a second. Each output is at most 5 GB. A short job
is stopped after 15 minutes (audio 10), a long one after 50. Fair use per
account: 20 jobs waiting or running, 30 requests a minute with bursts of
10, 2 short and 1 long job running at once.

### Refuse what can't convert, before the upload

- Size: over 40 GiB (video) or 10 GiB (audio) is refused, and so is an
  empty object.
- Length: where the browser can read the duration (a `<video>` element's
  metadata), refuse past the long-class limit for that kind of file.
- Container: MP4, MOV, 3GP, WebM or MKV; for audio also MP3, WAV, FLAC or
  Ogg. Codecs are checked when the engine reads the file: video H.264,
  HEVC, VP8, VP9 or AV1; audio AAC, Opus, Vorbis, MP3, FLAC or PCM. Tell
  the person when a job fails on one.
- Key: at most 512 bytes, no control characters, no `.` or `..` segment,
  and not under `derived/`.

## The media allowance

Where the deployment runs plans, each account has a monthly allowance of
media minutes, shared by its apps (`media_minutes_month`). A minute of
video up to 1080p counts 1, above 1080p 2, and a minute of audio 0.1. A
finished job is charged for its source's length. While a job runs, the
most it could cost is held against the allowance (a long video job at 2
a minute). A failed job is charged the engine time it used, and a job
whose task record the engine lost is charged the full time it was
allowed; a job that never starts costs nothing. Owners are warned at 80%.
At twice the allowance, new conversions are refused `402 plan_limit` until
the 1st of the UTC month, a media pack or a bigger plan; a job can also
fail `allowance_exceeded` when what is left won't cover the file.

On Carloku (catalog `2026-12-10-v1`): Free 10 media minutes a month,
Personal 150, Teams 300, Business 3,000, and a media pack adds 1,000 a
month on any paid plan. Read the account's Billing page for its current
figure rather than promising one. A deployment without plans can still
set one allowance for every account.

## Playback

The playlist names the video by the relative URL `video.mp4`, so serve
the playlist and the MP4 side by side from the app's own origin, for
example `/media/<id>/video.m3u8` and `/media/<id>/video.mp4`, and never
redirect the playlist. The MP4 and the poster can be proxied (pass the
`Range` header through) or redirected to a short-lived presigned `GET`.
The app checks the viewer may see the file before either.

For most pages the MP4 alone is enough:

```html
<video controls playsinline preload="metadata"
       poster="/media/a1b2/poster.jpg" src="/media/a1b2/video.mp4"></video>
```

Hand the `.m3u8` to a player that wants HLS. Audio works the same way,
with `audio.mp4`, `audio.m3u8` and the peaks for the waveform.

When the app deletes a source, it deletes everything under
`derived/<source key>/` too. The platform doesn't, and the outputs count
toward the account's storage.

## Live streams on the app's own LiveKit Cloud

The platform does not host a live-streaming server. An app that streams
uses its own LiveKit Cloud project, and LiveKit bills that project's
owner. Follow the platform guide,
[Live streams with your own LiveKit](https://carlosframework.com/docs/live-streams-bring-your-own-livekit),
which was proven end to end on a CARLOS deployment. In short:

- `LIVEKIT_URL` with `carlos env set`; the API key and secret with
  `carlos secrets set` (read the secret from a file with `-`).
- The server mints a LiveKit token per person: publish for the streamer
  only, chat (`CanPublishData`) for everyone. Browsers talk to LiveKit
  directly. LiveKit keeps no chat history; store it in the app if wanted.
- The server starts an Egress that records into the app's store: the
  store's region set, no tags, one folder per recording, never under
  `derived/`.
- A public webhook route on the app's own hostname (not behind
  `carlos gate`) receives `egress_ended`. It verifies the event's signed
  `Authorization` with the LiveKit SDK and refuses one that doesn't
  verify, and it must be safe to run twice. Check `backup_storage_used`
  first: when it is set the upload to the store failed and the recording
  is at LiveKit, whatever the status says. Convert only on
  `EGRESS_COMPLETE` or `EGRESS_LIMIT_REACHED`; `EGRESS_FAILED` has no
  file to convert. Check each file's duration against the conversion
  limits first (long class at most 3 hours up to 1080p, 75 minutes HDR,
  30 minutes above 1080p): longer files can't be converted. Then send the
  key, with `"class": "long"` for anything over 10 minutes, and play the
  result as above.
- LiveKit Cloud stops a room recording at 3 hours and a track recording
  at 12 (`EGRESS_LIMIT_REACHED`; the file up to then is in the store).
  A 12-hour track recording is longer than any conversion class takes, so
  keep recordings meant for playback within the conversion limits. Don't
  run `carlos store rotate --finish` while a recording runs: its upload
  fails.

**Write-only store credentials are coming, not usable yet.**
`carlos store credential --write` is merged but switched off on every
deployment, and its routes answer `503`. Until it is on, the Egress uses
the store's own credential from the app's environment, which can read,
list and delete everything in the store. Whether LiveKit may hold that is
the app owner's decision; say so to them. LiveKit Cloud is a third party
in the media path: video, audio and chat pass through it.

Source: platform `docs/site/media-conversion.md`,
`docs/site/live-streams-bring-your-own-livekit.md`, `docs/site/plans.md`
and `docs/site/cli.md` (`carlos media`, `carlos store uploads`,
`carlos store credential`) at v0.57.0; Carloku catalog `2026-12-10-v1`.
Limits, retries, charges and live recording rechecked at v0.62.0.

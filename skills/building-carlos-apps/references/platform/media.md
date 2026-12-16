# 🤖 Media conversion and live streams

Read only when an app takes video or audio from people and has to play it
back in a browser, or runs a live stream.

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

## Uploads from the browser

Large files go straight from the browser to the store, never through the
app's instance:

```sh
carlos store uploads enable --app shop --origin https://shop.example.com
carlos store uploads status --app shop
```

Up to 8 origins, each `https://` with a plain host, or
`http://localhost:<port>` while developing. With no `--origin` it uses
the app's platform hostnames as they are now; run it again when they
change. It also removes unfinished multipart uploads after a day. Native
apps don't need it.

The app's server presigns with its S3 library and the store variables in
its environment (`CARLOS_STORE_BUCKET`, `CARLOS_STORE_REGION`,
`CARLOS_STORE_ACCESS_KEY`, `CARLOS_STORE_SECRET_KEY`). One presigned `PUT`
carries up to 5 GB. For anything over a few hundred megabytes from a
phone, use multipart: the server starts the upload and presigns one URL
per part (each at least 5 MiB but the last), the browser `PUT`s the parts
and reads each `ETag`, and the server completes the upload and checks
its size (below). Only then does the server ask for the conversion.

### The platform sets no upload size limit; your app must

Nothing on the platform caps one object or one upload. A browser holding
presigned part URLs can keep going to S3's own ceiling of 10,000 parts
and 5 TiB. The only storage limit is the account's plan allowance:
account-wide, measured by a daily sweep, and it refuses uploads only
after grace and notice, or at twice the limit. It will not stop one
oversized file. A bucket policy can't cap a multipart object's size
either, so the app's presigning server is the only place a limit can
live. Never present "no size limit" to the user as a feature.

Before building uploads, agree the maximum file size with the user. Check
it against what the app will do with the file: a video it can never
convert (see [Limits](#limits)) should be refused before it is uploaded.
Put the maximum in one named constant, such as `MAX_UPLOAD_BYTES`, and
tell the user the number, in the plan and in the upload form.

Then enforce it on the server, in three places:

1. **Before the upload starts.** The browser sends the file's size and
   type. Refuse a size over the maximum, or a type the app can't use,
   before creating the multipart upload or presigning anything. Keep the
   declared size with the upload's id.
2. **When presigning.** Choose one part size, at least 5 MiB and at least
   the declared size divided by 10,000. Presign only as many `UploadPart`
   URLs as that size needs, each with its exact `Content-Length` signed
   in, and refuse any other part number. A single presigned `PUT` signs
   the declared `Content-Length` the same way.
3. **After completing.** Once `CompleteMultipartUpload` returns,
   `HeadObject` the key. If the object is over the maximum, or not the
   size declared, delete it and refuse the upload. Don't convert it.

Abort the multipart upload when the browser gives up rather than leaving
it for the day-old cleanup.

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
`needs_long_class`, send the same request with `"class": "long"`. On a
`429` or `503`, wait for `Retry-After`.

## Limits

Defaults for the whole deployment, the same on every plan; its operator
can change them, and the deployment's own docs are the source. With no
`class` in the request, the source's size picks it. A source longer than
its limit fails `source_too_long`.

| | Short class (picked for video up to 1 GiB, audio up to 256 MiB) | Long class |
|---|---|---|
| Video up to 1080p | 10 minutes | 3 hours (HDR: 75 minutes) |
| Video above 1080p | refused (`needs_long_class`) | 30 minutes |
| Audio | 2 hours | 8 hours |

Sources up to 40 GiB for video and 10 GiB for audio, pictures up to
3840x2160 at 60 frames a second. Each output is at most 5 GB. Fair use per
account: 20 jobs waiting or running, 30 requests a minute, 2 short and 1
long job running at once.

## The media allowance

Where the deployment runs plans, each account has a monthly allowance of
media minutes, shared by its apps (`media_minutes_month`). A minute of
video up to 1080p counts 1, above 1080p 2, and a minute of audio 0.1. A
finished job is charged for its source's length. Owners are warned at 80%.
At twice the allowance, new conversions are refused `402 plan_limit` until
the 1st of the UTC month, a media pack or a bigger plan; a job can also
fail `allowance_exceeded` when what is left won't cover the file.

On Carloku (catalog `2026-12-10-v1`): Free 10 media minutes a month,
Personal 150, Teams 300, Business 3,000, and a media pack adds 1,000 a
month on any paid plan. Read the account's Billing page for its current
figure rather than promising one.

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
  `carlos gate`) receives `egress_ended`; the handler must be safe to run
  twice. It sends the recording's key to media conversion, with
  `"class": "long"` for anything over 10 minutes, and plays the result as
  above.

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
The upload size section rechecked against `docs/site/media-conversion.md`
and `docs/site/plans.md` at v0.62.0.

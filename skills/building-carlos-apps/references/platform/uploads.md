# 🤖 Uploads

Read before building anything that takes files from people: images,
documents, imports, video or audio. The store itself is in
[storage](storage.md); converting video and audio is in [media](media.md).

## Decide the app's limits first

Before building, agree these with the user and write them down:

- the largest file the app accepts, in one named constant such as
  `MAX_UPLOAD_BYTES`;
- the file types it accepts;
- what happens next: served as is, scanned, converted;
- any total per person or per tenant, if storage cost matters.

Tell the user the numbers, in the plan and in the upload form. A file the
app can never use (a video too long to convert, a type nothing reads)
should be refused before it is uploaded.

## The platform sets no upload size limit; your app must

What the platform does and doesn't do:

- Nothing on the platform caps one object or one upload.
- The only storage limit is the account's plan allowance. It is
  account-wide, measured by a daily sweep, and refuses uploads only after
  grace and notice, or at twice the limit
  ([plans docs](https://carlosframework.com/docs/plans#warnings-and-grace)).
  It will not stop one oversized file.
- One presigned `PUT` carries up to 5 GB. Multipart parts are at least
  5 MiB, except the last.

AWS S3's own documented multipart limits, not platform guarantees: at
most 10,000 parts per upload, each part 5 MiB to 5 GiB (the last part has
no minimum), and at most 48.8 TiB per object
([Amazon S3 multipart upload limits](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html),
checked 2026-12-16). A browser holding presigned part URLs can upload up
to those.

So the app's server enforces its own maximum. Never present "no size
limit" to the user as a feature. Enforce it in three places:

1. **Before the upload starts.** The browser sends the file's size and
   type. Refuse a size over the maximum, or a type the app can't use,
   before creating a multipart upload or presigning anything. Keep the
   declared size with the upload's id.
2. **When presigning.** For a single `PUT`, sign the declared
   `Content-Length` into the URL. For multipart, choose one part size: at
   least 5 MiB, at least the declared size divided by 10,000, and at most
   5 GiB (so refuse a declared size that would need more). Presign
   only as many `UploadPart` URLs as that size needs, each with its exact
   `Content-Length` signed in, and refuse any other part number.
3. **After the upload, single or multipart.** `HeadObject` the key. If the
   object is over the maximum, or not the size declared, delete it and
   refuse the upload. Don't serve, scan or convert it.

Abort a multipart upload when the browser gives up rather than leaving it
for the bucket's day-old cleanup.

## Uploads from the browser

Large files go straight from the browser to the store, never through the
app's instance:

```sh
carlos store uploads enable --app shop --origin https://shop.example.com
carlos store uploads status --app shop
```

This writes the bucket's CORS rule (`GET`, `HEAD` and `PUT`, with each
part's `ETag` readable) and a rule that removes multipart uploads left
unfinished for a day. Up to 8 origins, each `https://` with a host and no
wildcard, or `http://localhost:<port>` while developing. With no
`--origin` it uses the app's platform hostnames as they are now; run it
again when they change. `disable` removes the rules, and a hand edit to
them is overwritten by the next `enable` or `disable`. Native apps don't
need it.

The first use checks the bucket. A store made by `carlos store create` and
left alone passes; a store that ever had versioning on is refused, and
versioning can't be turned off. A console in host-claim mode refuses
browser uploads (`claims_console`).

The app's server presigns with its S3 library and the store variables in
its environment (`CARLOS_STORE_BUCKET`, `CARLOS_STORE_REGION`,
`CARLOS_STORE_ACCESS_KEY`, `CARLOS_STORE_SECRET_KEY`). Above 5 GB the
upload must be multipart, and for anything over a few hundred megabytes
from a phone it should be: the server starts the upload and presigns the
part URLs, the browser `PUT`s each part and reads its `ETag`, and the
server completes the upload and checks its size.

## Scanning is separate

Uploads and conversion don't wait for a virus scan. Conversion refuses an
infected object only while the store enforces scanning. If the app must
use only clean files:

- request a scan of the key and use the file only on `clean` with the
  matching ETag ([storage](storage.md#scan-one-object-asynchronously)).
  `infected` is the other verdict; `skipped`, `failed`, `pending` and the
  rest are not verdicts and don't pass the gate;
- decide what happens above the scanner's size limit, 25 MiB unless the
  operator changed it: those objects come back `skipped`;
- the scan API covers the app's default store only;
- the scan `POST` and `GET` share about 120 requests a minute per app, and
  an open long poll costs two of those a minute.

Source: platform `docs/site/media-conversion.md` ("Uploads from a
browser", refusals), `docs/site/plans.md` ("Warnings and grace"),
`docs/site/scan-callbacks.md`, `docs/site/live-streams-bring-your-own-livekit.md`
("Virus scanning") and `docs/site/cli.md` (`carlos store`) at v0.62.0.
S3 part and object limits: AWS's "Amazon S3 multipart upload limits" page.

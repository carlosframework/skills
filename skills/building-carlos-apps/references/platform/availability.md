# 🤖 Availability and recovery

Read when someone wants the app to keep working if a server dies, asks
about backups, restores or regions, or before `carlos apps create` on an
app that must stay up. **High availability is chosen at creation and
can't be added later**, so ask first.

## What every app already has

- **Database copies off the box.** A hibernating route with a database is
  copied about once a second by default. An operator can set such a route
  to every five minutes or once a day, and a box that dies loses up to
  that much; `carlos routes` shows each route's replication rung. Other
  routes on a box are covered by the box's own replicator at its own
  interval. A sleeping
  instance wakes from its copy; a busy one can be ahead of it.
- **Backup facts.** `carlos instances backups --app <a> --instance <h>`
  shows when the last change was saved, how far history reaches, and the
  last nightly restore check. It shows no contents.
- **Deploys beside the old build.** On an awake instance the new build
  starts beside the old one and takes over when it serves. High
  availability apps behave differently (below).

None of this keeps an app serving while its one server is down.

## Ways to stay up

| Shape | What it does | Who can use it | First choice you can't undo | What it doesn't cover |
|---|---|---|---|---|
| High availability: `carlos apps create --app <a> --region <r> --ha` | One active server, a standby in the same region; the database is copied as it is written | Accounts that have it, in regions that offer it (on Carloku, the US today) | Creating the app with `--ha`; an existing app can't switch, and the region can't change afterwards | A whole region failing |
| Regional domain: `carlos domains placements` | Each region's own instance, with its own data, answers that region | A new hostname; no path prefixes, static sites or fleet placements | `--wildcard` and `--catchall` at creation | Failover: a region whose instance is down answers `503` |
| Replica near buyers: `instances create --role replica --region <r>` | A one-way mirror of the live instance, so a sale needn't wait on the home region | Where the live instance's create named the regions with `--replicas` | The placement set on the live instance | It is never authoritative, and holds order data in its region until it drains home |
| Stateless copies: `carlos apps set <a> --copies 2` | Each instance runs on two or more boxes of an owned fleet | Apps shipped `--stateless` (data kept elsewhere, operated by you), always-on, on v0.35.0 or later | Shipping stateless; the app runs its own database | Losing the hub that traffic enters through |

High availability, in numbers: failover can take up to 15 minutes; a
sudden server loss can lose about the last second of writes, and losing
storage while writing up to about a minute. During a release or
maintenance most requests wait a few seconds, but these can get `503`
with `Retry-After: 10`: bodies over 64 KiB or of unknown length, requests
another server forwarded (most from another region), tunnel requests, and
requests arriving as the server closes connections. WebSockets open over
60 seconds close and always-on workers pause for a few minutes. Clients
should retry, and large uploads should go to the store.

Stateless copies: deploy each instance once before raising copies, and go
back to one copy to add an instance. The release command runs once per
instance and must be safe to repeat; every copy runs every worker;
`carlos restart --app` is refused, so deploy instead. When a copy
switches, a response still streaming from the old build is cut and its
WebSockets disconnect, so clients must reconnect. A deploy that stops
partway leaves copies on different builds until you retry, deploy a fix
or roll back. Deploy apps one at a time. An app that writes its own
`instance.key` or `report.token` file must take the value from its config
or environment, or run one copy: the platform can't stop each copy
writing a different one.

Before choosing high availability for an app you'll move onto the
platform: an active high availability region refuses non-hibernating
binary socket creates and imports (`400`; a hibernating import gets
`409`), and moves in or out of it.

## Getting things back

- **A deleted instance:** create it again on the same host with
  `--restore`. It works for plain instances (no seed, import, pool, fleet
  placement or high availability) that the same app created and deleted
  after the deployment gained restore, from the console in the region it
  lived in.
- **A copy of an instance:** `instances create --from <host>` copies its
  database in the same region, with a fresh environment and an empty
  private store; `--at` picks an earlier transaction.
- **A database at an earlier time:** `carlos db pull --at <time>`.
- **An app in the Trash:** `carlos apps restore` within 30 days (3 for a
  temporary app). It brings back releases and channels but no routes, not
  even the platform address: add them again. A temporary app's routes
  come back on their own.
- **An app moving onto the platform:** stop the old process and take a
  consistent snapshot of its database (`VACUUM INTO` works) before
  `carlos instances import ... --verify /up`. Until it commits, the host
  answers only requests carrying the verify token; it commits only when
  the verify path answers 2xx, and can be aborted until then.
- **Deleted or overwritten objects:** only with store versioning on
  ([storage](storage.md#versioning)): where the operator enabled it, on
  AWS S3 only, permanent, and ruling out browser uploads and media
  conversion.
- **Moving an instance to another region:** an operator workflow with
  planned downtime, off unless the console turns it on, and refused in or
  out of an active high availability region. Plan it with the operator.
- **A fleet box lost or removed:** see
  [fleets](fleets.md#boxes-saved-copies-and-recovery).

Source: platform `docs/site/high-availability.md`,
`docs/site/stateless-replicas.md`, `docs/site/cli.md` (`carlos apps`,
`carlos instances`, `carlos domains placements`, `carlos route`,
`carlos move`) and the release notes for `instances backups` (v0.34.47,
v0.35.0), at v0.62.0.

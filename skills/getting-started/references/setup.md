# 🤖 Console access and app setup

This is the path once the operator has chosen a CARLOS console: Carloku,
the hosted one, or their own self-hosted CARLOS Platform (the same
steps with their console's URL in place of `https://console.carloku.com`).
For their own boxes or a plain server, read
[Hosting](../../building-carlos-apps/references/hosting.md) instead.

## What the person does, once

An agent can do everything below except these. Ask for them up front, in
one message, rather than discovering them one at a time:

1. **An email address they can access.** Carloku supports email signup and
   does not require Keymail.
2. **Sign in to the console** (`https://console.carloku.com` for Carloku).
   That first sign-in is the account.
3. **Approve the `carlos auth login` code** in that browser (Step 0).
4. **On amadan:** sign in on the web and claim a namespace, log the CLI
   in (`amadan auth login -hub https://amadan.net`), then create the
   agent's account, give it the namespace and mint its token: `amadan
   agent create <name>`, `amadan agent grant <name> <ns>`, `amadan agent
   token create <name>` (amadan.net/docs/agents). The token is shown
   once; the operator configures it into the agent's own amadan home
   (`AMADAN_HOME`). amadan's docs don't yet say how that file is laid
   out, so if `AMADAN_HOME=<dir> amadan auth whoami` doesn't answer with
   the agent's `<name>~<keymail>` identity, stop and ask rather than
   working as the operator.
5. **Run an amadan CI runner** for the repo (amadan runs none itself).
   A bare `amadan runner` serves every repo its identity can reach and
   runs each job **as that user with no sandbox**, so recommend a
   dedicated machine or OS account with its own runner identity (an
   agent account granted only the runner role: `amadan agent grant
   <runner> <ns> -role runner`, with its own `AMADAN_HOME`), scoped and
   isolated: `amadan runner -repo <ns>/myapp -isolate bwrap` (Linux,
   bubblewrap installed). Start it once the repo exists (Step 2), since a
   `-repo` runner only learns names at start. Anyone who can push to the repo can run code there; never
   point a runner at a repo whose writers you wouldn't hand a shell. The
   machine needs Go and network access: the scaffold's `make ci` fetches
   its pinned tools with `go run` (amadan.net/docs/ci).
6. **DNS**, only for a custom domain: the record `carlos domains attach`
   prints.
7. **Approve anything billable.** Carloku publishes its plans and prices
   at [carloku.com/pricing](https://carloku.com/pricing/), and the
   account's Billing page shows its plan, packs and seats. An app and its
   first instance take one app slot; each extra instance takes one more.
   Don't quote numbers from memory; check with the person before object
   storage, email sending, or a schedule that keeps an instance awake.

If the first interview did not settle them, ask in the same message the
questions that change the build:

- **One place, or a product many sign up to?** One gym, one club, one
  team is this recipe. A product where each customer gets their own
  space is building-carlos-apps' tenancy chapter first.
- **How do people sign in?** The default is a magic link by email,
  which needs email sending on a live app (Step 2). Email and password
  is the alternative that needs no email.
- **Does anything happen on a clock** (reminders, a nightly job)? That
  is `carlos schedule` (building-carlos-apps, platform.md).
- **Does it take money?** Payments are not in this recipe; stop and
  read building-carlos-apps.
- **Names:** the app name, the amadan namespace and repo, and any
  custom domain.


## Step 0 — install and sign in

Go **1.26 or newer** (rastrillo's `go.mod` says `go 1.26.0`). Then the
three CLIs:

```sh
brew install carlosframework/tap/carlos
# no brew (Linux): one pinned release, installed only if its sum checks out
V=$(curl -fsSLI -o /dev/null -w '%{url_effective}' \
      https://github.com/carlosframework/releases/releases/latest | sed 's#.*/##')
B=carlos-linux-amd64   # or carlos-linux-arm64; macOS: carlos-darwin-<arch>
U=https://github.com/carlosframework/releases/releases/download/$V
curl -fsSLO "$U/$B" && curl -fsSLO "$U/SHA256SUMS.txt" \
  && sha256sum --ignore-missing -c SHA256SUMS.txt \
  && install -m 0755 "$B" ~/.local/bin/carlos     # any dir on PATH; no sudo

go install amadan.net/rastrillo/rastrillo/cmd/rastrillo@latest
go install amadan.net/amadan/amadan/cmd/amadan@latest
```

Keep `carlos` fresh with `carlos update` (it needs a terminal; otherwise
repeat the download).

On Carloku, sign up with email at
[https://console.carloku.com](https://console.carloku.com) (on a
self-hosted platform, its operator grants the account). Non-Keymail
addresses receive a link and code by email; Keymail addresses sign in
through Keymail. Then connect the terminal:

```sh
carlos auth login --console https://console.carloku.com
```

If your tool shows a command's output only when it ends, run
`carlos auth login --console https://console.carloku.com --no-wait`
instead: it prints the link and code and exits. Show them to the person,
and once they approve, run `carlos auth login --wait`. A code lasts ten
minutes.


Flags are written `--flag` (`-a`, `-c`, `-e`, `-v` are the short forms);
the single-dash spellings still parse. The CLI prints a short code;
approve it in the signed-in browser. Skip
this and nothing breaks — the first command that needs a login offers to
run it right there. `carlos auth whoami` shows who you are and your
account's **sqid** (a short public id like `bdf` — it appears in your
app's hostname; it is not a secret).


## Step 1 — claim the app

**First ask whether the app must stay up if a server dies.** High
availability is chosen here and can't be added to an existing app. If
the account has it (on Carloku, in the US today):

```sh
carlos apps create --app myapp --region us --ha
```

It keeps a standby server in the same region; failover can take up to
15 minutes, and a whole region failing isn't covered
([availability](../../building-carlos-apps/references/platform/availability.md)).
Otherwise:

```sh
carlos apps create --app myapp
```

Without `--region` the console picks the region nearest you from your
timezone and says which. If it asks you to try again in a minute (it
does just after a restart), wait and retry.

App names are unique per account, not globally. With exactly one app in
the account, later commands infer `--app`; passing it explicitly is never
wrong.

**Static site?** You are nearly done — read [the static path](deploy.md#the-static-path).

# 🤖 Sending email

Read only when the app needs to send email.

## Sending email

The platform issues SMTP credentials. An app declares that it sends, the
console provisions an SES identity for a domain, publishes the DNS records
where it controls the zone, and delivers working credentials as config. The
app never holds a cloud key and nobody runs an MTA.

One command does the whole walk — declare, provision the domain, wait for
verification, deliver:

```
carlos email enable --app <app>
```

The identity defaults to the app's **own host**
(`<app>.<sqid>.<apps domain>`, `oncarlos.com` on Carloku), even when a
custom domain is attached. Attaching a domain changes neither the sender
nor the app's links: name the sender with `--from noreply@www.example.com`
and set the app's own origin setting (`carlos env set`) separately, or
mail goes out from the platform host with platform links. Credentials arrive as env:
`CARLOS_SMTP_HOST`, `_PORT`, `_USER`, `_PASS`, `_FROM`. Transport is
submission on 587 with STARTTLS. `--env-prefix MAILER_SMTP` renames the whole set
to `MAILER_SMTP_HOST`, `MAILER_SMTP_PORT`, and so on. A prefix must end in
`_SMTP` (since v0.58.0; older prefixes keep working). It is fixed once
email is enabled: to change it, `carlos email undeclare` (which checks for
blockers first, removes the mail variables and credentials, and stops
sending until you enable again), then `enable --env-prefix <NEW>_SMTP` and
restart the instances.

For a customer's own domain:

```
carlos email enable --app <app> --domain mail.example.com
```

On the platform domain CARLOS publishes the records itself and verification
is usually seconds. On a custom domain it prints the record set for the
zone's owner to publish, then polls until SES confirms it (`--timeout`,
default 10m; a gave-up wait exits non-zero and names what SES is still
waiting for). `carlos email domains add` is the same provisioning step on
its own, for adding a second sending domain to an app that already sends.

The record set a customer has to publish is always these five, for
`<domain>` and the region the identity was first verified in:

| Name | Type | Value |
|---|---|---|
| `<token>._domainkey.<domain>` × 3 | CNAME | `<token>.dkim.amazonses.com` |
| `mail-<region>.<domain>` | MX | `10 feedback-smtp.<region>.amazonses.com` |
| `mail-<region>.<domain>` | TXT | `v=spf1 include:amazonses.com ~all` |
| `_dmarc.<domain>` | TXT | `v=DMARC1; p=none; adkim=s; aspf=s` (plus `rua=` if the deployment sets one) |

The SPF record sits on the MAIL FROM subdomain rather than the identity
domain because that is the domain SPF is checked against.

**The published DMARC policy is `p=none`**, deliberately: a tenant whose
very first send is rejected by its own DMARC record learns nothing useful
from the failure. There is no `carlos email` verb that changes it. On a
custom domain the zone is the customer's, so they can tighten it themselves
whenever they choose — read the DKIM note below first.

Then:

| Verb | What it does |
|---|---|
| `carlos email status --app <app>` | What is declared, which domains verified, what was delivered |
| `carlos email test --app <app> --to me@example.com` | Sends a REAL message through a throwaway credential, then revokes it |
| `carlos email credentials create\|list\|revoke` | Standalone credentials for something not running on CARLOS; the password is shown **once** |
| `carlos email rotate --app <app> [--finish]` | Two-phase key rotation — new key delivered, then the old one retired |

### Three things that will bite

- **A freshly minted credential does not work for the first minute or
  two.** SES's SMTP endpoint does not see a new IAM access key
  immediately, and the symptom is `535 Authentication Credentials Invalid`
  — which reads exactly like a wrong password and is not one. Wait and
  retry. An app's first sends straight after `enable` hit this too, so do
  not diagnose a broken credential from the first minute of logs.
  **A 535 that outlasts a few minutes is a different problem** and is worth
  treating as real: check the key is still `Active` and not paused
  (`carlos email status`), and that the password was derived for the same
  region as the SMTP host — the derivation is region-scoped, so a
  credential minted for one region never authenticates against another's
  endpoint.
- **DMARC alignment rests on DKIM alone.** Records are published with
  `adkim=s; aspf=s`, and that strictness is what stops one tenant's
  signature authenticating another tenant's From address on a shared
  domain. SPF authenticates but does **not** align: the envelope sender is
  a region-qualified subdomain (`mail-<region>.<domain>`), which strict
  alignment treats as a different domain. DMARC therefore passes on the
  DKIM rail only. That is normal for SES — but it means DKIM is the single
  rail, so never turn off DKIM signing on a sending identity. If a customer
  tightens their own zone to `p=reject`, that is safe but unforgiving: a
  DKIM CNAME later dropped from their zone stops being a downgrade and
  becomes total delivery failure.
- **The MAIL FROM subdomain carries its region forever.** It is fixed at
  the first verification (`mail-eu-west-1.<domain>`). On a custom domain
  that record lives in the customer's zone — the one record CARLOS cannot
  republish for them — so moving regions later means going back to the
  customer for a DNS change.

## Bounces, sender caps and submission

- **Events.** `carlos email events` shows what became of each message for
  30 days. `carlos email events push --app <a> --path /mail/events` posts
  each delivery, bounce, complaint and delay to that path on the app's
  platform host, signed. Restart to pick up `CARLOS_MAIL_EVENTS_KEY`, then
  refuse a signature that doesn't verify, a `t` more than five minutes
  off, or a body whose `account` and `app` don't name the host it arrived
  on; deduplicate on the body's `id`. Serve the path directly: redirects
  aren't followed and an app behind `carlos gate` can't receive them. A
  day of failures suspends the push.
- **Caps.** Each sender has a daily cap and a pause; the account's plan
  can also cap sends an hour and a day across all its apps
  ([limits](limits.md#email)). `carlos email status` shows today's count.
- **Submission through the box.** `carlos email submission on` makes
  instances post mail to their control socket instead of holding an SMTP
  credential. It refuses until every instance runs a build shipped with
  `--mail submit`, every channel they follow heads one, every box hosting
  the app has its mailer armed, and the deployment counts sends through
  SES events. Check `carlos instances --app <a>` first: once it is on, a
  route with no instance record can't send and its app refuses to start.
  While it is on, promoting, rolling back or pinning a build without
  `--mail submit` is refused, canaries included. Switching on or off
  restarts the app's instances. A rootfs release can't declare it yet.
- **One sender per instance.** With submission on, `carlos email instance
  create --app <a> --host <h>` gives an instance its own sender, cap and
  pause; `carlos email addresses add` lets it send as one exact address, on a
  sending domain that is the app's alone;
  `carlos email per-instance on` makes every instance send only as its
  own; it needs the app's old SMTP credential retired first, about a week
  after submission went on. After that an instance with no sender can't
  send, and `off` is refused while any instance sender exists. Remove an
  instance's sender before deleting the instance.

Source: platform `docs/site/cli.md` (`carlos email`, "Links and mail on a
custom domain") and release notes v0.58.0, at v0.62.0.

# 🤖 Private workstation links

Read only when sharing a local server or static folder from a configured
CARLOS devbox. This is a workstation feature, not a deployment or public
hosting recipe. If the installed devbox skill is available, use it
for the complete workstation workflow.

```sh
carlos devbox list
carlos devbox share --port 5173 preview
carlos devbox share --dir ./public mockup
carlos devbox share --port 5173 --allow alice@github preview   # Linux devboxes
carlos devbox unshare preview
```

A devbox may be Linux or macOS. On Linux, `--socket <path>` shares a Unix
socket inside the devbox's sockets folder instead of a port, and
`--allow <logins>` limits a link to named tailnet logins (`carlos devbox
list` shows each link's access, `--allowed` lists who). Every link's
upstream receives `Carlos-Visitor-Login`, `-Name` and `-Node` headers the
devbox sets itself and strips from visitors, so a tool behind the link can
trust them.

This is not `carlos share`, which gives a local server a **public**
link for up to 8 hours: the platform ends TLS and can read the traffic, a
share counts as a running app (3 at once per account) and draws on the
daily app-creation allowance. Use a devbox link for private review. To
publish chosen apps of a one-box home deployment to the internet while
the app and its data stay home, its operator can use a
[linked deployment](https://carlosframework.com/docs/linked-deployments)
(`carlos link create`, `carlos link publish`).

Run the development server on `127.0.0.1:5173`, never a public or LAN bind.
The returned HTTPS link is tailnet-only and owned by the account that created
it. Share that exact returned link. Do not guess the devbox domain, use a
public tunnel, or change production DNS. Folder links are copied snapshots;
re-share after edits. Remove links and stop task-owned servers when done,
unless the user explicitly asked to keep them running.

The dev server and share command need the host network namespace, outside
an isolated agent sandbox, using the environment's permitted execution path.
If sandbox policy blocks that path, request access instead of bypassing it.

If the devbox service is unavailable, check the local setup; an installed CLI
alone does not make the machine a devbox. Respect the sandbox and machine
network policy.

Source: platform `devbox_cli.go`, `docs/site/cli.md`, the devbox install
runbook (v0.34.1); CARLOS plugin `skills/devbox/SKILL.md`.

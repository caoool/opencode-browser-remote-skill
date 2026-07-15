---
name: browser-remote
description: >-
  Sets up and drives a browser from this headless server for the user, choosing
  the right connection mode and guiding the SSH tunnel. Use whenever a task needs
  a browser the user must see or interact with — developing or verifying a web
  app, watching a flow, driving the user's own desktop browser, or a login that
  needs the user (2FA/OAuth/CAPTCHA). Also use to attach to a running or remote
  Chrome. Not needed for unattended automation, performance traces, or Lighthouse
  audits, which use the always-on chrome-devtools MCP directly.
---

# Remote browser automation

This host is a headless, GUI-less server reached over SSH from the user's
desktop. A browser launched here is never visible to the user. Use this skill to
pick the connection mode, fire the daemon, and give the user the exact SSH tunnel
command. Helper scripts live in `~/.config/opencode/scripts/`.

Chrome's sandbox cannot initialize here, so every launch needs `--no-sandbox`.
That is already wired into `opencode.json` (MCP) and the helper scripts (CLI).

## Choose the mode

DESKTOP-DRIVE is this user's default; assume it unless they say otherwise. This
skill only covers what the MCP cannot do — connecting to a browser that is not a
fresh headless one on this server.

- DESKTOP-DRIVE (default): drive the user's own desktop browser over an `-R`
  reverse tunnel so they see it natively (feels like a built-in browser), with
  their logins/extensions. Use for interactive dev/verify, watching a flow, and
  logins. When the user asks for a browser without specifying, use this.
- ATTACH mode: attach to an already-running or remote Chrome (e.g. a container,
  CI box, or another machine's debug session).
- Unattended / headless-on-this-server work (traces, Lighthouse, headless
  automation the user does not watch): do NOT use this skill. Use the
  `chrome-devtools` MCP tools directly — a fresh headless server browser is
  exactly what the MCP provides.

## DESKTOP-DRIVE mode (user's own Chrome, agent drives via -R)

The user must run a dedicated debuggable Chrome and a reverse tunnel on their
desktop. Give them the commands, wait, then attach here.

1. Desktop — launch a dedicated Chrome (separate profile, not their main one):

- macOS: `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --remote-debugging-port=9333 --user-data-dir="$HOME/cdp-profile"`
- Linux: `google-chrome --remote-debugging-port=9333 --user-data-dir="$HOME/cdp-profile"`
- Windows: `"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9333 --user-data-dir="%TEMP%\cdp-profile"`

2. Desktop — reverse tunnel so the server can reach it (separate window):

```bash
ssh -N -R 9333:127.0.0.1:9333 you@server
```

3. Here — verify it arrived, then attach and drive:

```bash
curl -s http://127.0.0.1:9333/json/version   # expect the user's OS in User-Agent
~/.config/opencode/scripts/cdt-cli attach http://127.0.0.1:9333
chrome-devtools navigate_page --url "https://example.com"
```

Because this controls the user's real browser, use the dedicated `--user-data-dir`
above, never their main profile. Confirm before destructive actions or real
purchases.

## ATTACH mode (running or remote Chrome)

```bash
~/.config/opencode/scripts/cdt-cli attach http://127.0.0.1:<port>
```

For a remote Chrome on another machine, have the user tunnel its debug port to
`127.0.0.1:<port>` here first (`-L` if the browser is reachable from the user's
side, `-R` if it must be pushed from the user's side), then attach.

## Tunnel guidance rules

- Always give SSH tunnels with `-N` (forwarding only) in a separate window from
  the shell running OpenCode. Same command shape on macOS, Linux, and Windows
  (PowerShell/CMD ship OpenSSH). PuTTY: Connection → SSH → Tunnels; for `-L` set
  Source/Destination Local, for `-R` set Remote.
- Bind to `127.0.0.1` (helpers do). Never expose a debug port publicly — anyone
  reaching it controls the browser.
- If a local port is taken, change the left number (e.g. `9223:127.0.0.1:9222`)
  and adjust the URL.

## Teardown

When finished, stop the daemon here:

```bash
chrome-devtools stop
```

Tell the user they can close their tunnel window and the dedicated desktop Chrome.
Attach mode does not launch a browser on this server, so nothing else to clean up.

## Notes and limits

- Verified working: CLI attach over `-R` (desktop-drive) and `-L`. The CLI daemon
  drops `--chromeArg`, so when it must launch a browser the `--no-sandbox` flag is
  injected via `--executablePath` (`scripts/chrome-no-sandbox`); attach mode does
  not launch anything here.
- Headless-on-server browsing is the MCP's job, not this skill's; the two would
  otherwise overlap.
- Not solved: visual "click an element and the agent learns the choice" over this
  remote split. Screenshots save to disk here but are not fed to the model as
  vision. For discrete decisions, ask the user directly in the session.

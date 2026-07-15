# OpenCode Browser Remote Skill

Drive a real browser from a **headless, GUI-less server** for
[OpenCode](https://opencode.ai/), the way Cursor/Claude/Codex expose a built-in
browser — except the browser runs on **your own desktop** and the agent reaches
it backwards over your SSH connection.

Designed for the common remote setup: OpenCode runs on a server (e.g. an Ubuntu
Server VM) that you SSH into from a desktop that has a real Chrome. A browser
launched on the server is never visible to you, so interactive work drives a
Chrome on your desktop over a reverse SSH tunnel.

## Modes

- **DESKTOP-DRIVE (default)** — the agent drives your own desktop Chrome over an
  `ssh -R` reverse tunnel, so pages render natively in your browser with your
  logins and extensions. Best for developing/verifying a web app, watching a
  flow, and logins that need you (2FA/OAuth/CAPTCHA).
- **ATTACH** — attach to an already-running or remote Chrome (a container, CI
  box, or another machine's debug session).

Headless, unattended browsing (performance traces, Lighthouse, checks you don't
watch) is intentionally **out of scope** — use the
[`chrome-devtools` MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)
directly for that. This skill only covers what the MCP cannot do: connecting to a
browser that is not a fresh headless one on the server.

## Requirements

- OpenCode on a Linux server, reached over SSH from a desktop with Google Chrome.
- `chrome-devtools-mcp` CLI on the server (provides the `chrome-devtools`
  command):

  ```bash
  npm install --global chrome-devtools-mcp@latest
  ```

- Google Chrome on the server (used by the helper scripts for attach/testing).
  Chrome's sandbox often cannot initialize on a server, so the helpers pass
  `--no-sandbox`.

## Install

Copy the skill and helper scripts into your OpenCode config:

```bash
git clone https://github.com/caoool/opencode-browser-remote-skill.git
cd opencode-browser-remote-skill
mkdir -p ~/.config/opencode/skills ~/.config/opencode/scripts
cp -r skills/browser-remote ~/.config/opencode/skills/
cp scripts/* ~/.config/opencode/scripts/
chmod +x ~/.config/opencode/scripts/chrome-no-sandbox \
         ~/.config/opencode/scripts/chrome-debug \
         ~/.config/opencode/scripts/cdt-cli
```

Restart OpenCode so the skill is discovered (`opencode debug skill` should list
`browser-remote`). If Chrome is not at `/opt/google/chrome/chrome`, set
`CHROME_BIN` before calling the helpers.

## Usage

Ask the agent for anything that needs a browser you can see — "open my app and
click through the signup flow," "log me in and continue," "verify this layout."
The agent loads the skill, walks you through launching a dedicated desktop Chrome
plus the reverse tunnel, then attaches and drives it.

Desktop-drive, in short:

```bash
# 1. Desktop: dedicated debuggable Chrome (throwaway profile)
google-chrome --remote-debugging-port=9333 --user-data-dir="$HOME/cdp-profile"   # Linux
# macOS:  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --remote-debugging-port=9333 --user-data-dir="$HOME/cdp-profile"
# Windows: "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9333 --user-data-dir="%TEMP%\cdp-profile"

# 2. Desktop: reverse tunnel (separate window; -N = forwarding only)
ssh -N -R 9333:127.0.0.1:9333 you@server

# 3. Server: attach and drive
~/.config/opencode/scripts/cdt-cli attach http://127.0.0.1:9333
chrome-devtools navigate_page --url "https://example.com"
```

Because this controls your real browser, use a **dedicated** `--user-data-dir`
(not your main profile), and bind debug ports to `127.0.0.1` only.

## Helper scripts

- `scripts/chrome-no-sandbox` — Chrome wrapper that injects `--no-sandbox`. Used
  when the CLI daemon must launch a browser, because the daemon silently drops
  `--chromeArg` values, so it is passed via `--executablePath` instead.
- `scripts/chrome-debug [PORT] [URL]` — launch a headless, debuggable Chrome on
  the server (`--no-sandbox`, `--remote-debugging-port`, bound to `127.0.0.1`)
  for local attach or testing.
- `scripts/cdt-cli attach [URL]` — start the `chrome-devtools` daemon attached to
  a Chrome (`--browserUrl`, default `http://127.0.0.1:9222`). Drive with
  `chrome-devtools <tool>`; stop with `chrome-devtools stop`.

## Limits

Visual "click an element and the agent learns the choice" over the remote split
is not solved here: screenshots save to disk on the server but are not fed to the
model as vision. For discrete decisions, the agent asks you directly in the
session.

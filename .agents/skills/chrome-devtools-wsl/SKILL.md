---
name: chrome-devtools-wsl
description: How to run and attach the chrome-devtools CLI to a real Windows Chrome from WSL2 (NAT networking) - launching a debug Chrome with a separate profile, the one-time admin portproxy/firewall setup, connecting with --browserUrl, and common failures. Use when chrome-devtools says it cannot find Chrome, when you are in WSL, or when you need the user's logged-in browser session.
---

Load `chrome-devtools-cli` for the command reference. This skill only covers getting the CLI attached to Chrome from WSL.

## Why this is needed

In WSL2 there is no Chrome (`Could not find Google Chrome executable ... /opt/google/chrome/chrome`). You must drive the Windows Chrome. WSL runs in NAT mode, so WSL `localhost` is NOT Windows `localhost`, and Chrome only binds its debug port to Windows loopback (`127.0.0.1` / `::1`). It needs a bridge.

## One-time setup (needs an elevated Windows PowerShell - agents cannot do this, ask the user)

```powershell
netsh interface portproxy add v4tov4 listenport=9223 listenaddress=0.0.0.0 connectport=9222 connectaddress=127.0.0.1
New-NetFirewallRule -DisplayName "WSL chrome debug" -Direction Inbound -LocalPort 9223 -Protocol TCP -Action Allow
```

Check first, it may already exist: `powershell.exe -NoProfile -Command "netsh interface portproxy show all"` (run via `/mnt/c/Windows/System32/WindowsPowerShell/v1.0/powershell.exe`; `powershell.exe` is not on PATH).
Without the firewall rule, connections from WSL to `<host>:9223` just time out.

## Each session

1. **Windows host IP from WSL:** `HOST=$(ip route | awk '/default/{print $3}')` (e.g. `172.21.32.1`).
2. **Check whether a debug Chrome is already up:** `curl -s -m4 http://$HOST:9223/json/version`. If JSON comes back, skip to step 4.
3. **Launch Chrome from WSL** (needs interop; chrome is at `/mnt/c/Program Files/Google/Chrome/Application/chrome.exe`):
   ```bash
   cd /tmp; nohup "/mnt/c/Program Files/Google/Chrome/Application/chrome.exe" \
     --remote-debugging-port=9222 --user-data-dir='C:\temp\chrome-debug' <url> >/tmp/chrome.log 2>&1 &
   sleep 6; curl -s -m4 http://$HOST:9223/json/version | head -4
   ```
4. **Attach:** `chrome-devtools start --browserUrl http://$HOST:9223`, then `chrome-devtools list_pages`.
5. **Login:** the debug profile is empty. The user must sign in in that window (SSO etc.). Ask them, then continue. Cookies persist in `C:\temp\chrome-debug` for later sessions.

## Gotchas

- **`--user-data-dir` must be a non-default directory.** Recent Chrome refuses remote debugging on the default profile: the port opens but every `/json/*` returns an empty `404` (`Content-Length:0`).
- **Chrome is single-instance.** If a normal Chrome is already running, a new launch just opens a tab in it and silently ignores the debug flags. Also, an existing Chrome may already hold `127.0.0.1:9222`, so the new one only binds `[::1]:9222` (unreachable via the portproxy). Check with `powershell.exe -NoProfile -Command "netstat -ano | findstr 9222"`. Ask the user to close all Chrome windows (also tray/background processes) rather than killing their browser yourself.
- **Always pass the pageId** as the first positional arg, e.g. `chrome-devtools get_network_request 1 --reqid 278`, not `--pageId`. Required parameters are positional.
- **Response bodies may be `<not available anymore>`** for aborted or evicted requests (`net::ERR_ABORTED`). Re-issue the request from the page to see the body:
  `chrome-devtools evaluate_script "async () => { const r = await fetch('/api/x'); return {status: r.status, body: await r.text()}; }" --pageId 1`
- Relay scripts without admin do not work: Windows Firewall blocks inbound from WSL. Do not waste time on that, use the one-time setup above.
- `--remote-debugging-address=0.0.0.0` is ignored by modern Chrome; do not rely on it.
- Using a fresh `--user-data-dir` triggers Chrome first-run, which may create a desktop/Start-menu shortcut. Mention this to the user if they ask.

## Cleanup (when finished, if the user wants)

- Close the debug Chrome and `chrome-devtools stop`.
- Optional, delete `C:\temp\chrome-debug` (this also deletes the saved login).
- Optional, remove the bridge (elevated): `netsh interface portproxy delete v4tov4 listenport=9223 listenaddress=0.0.0.0` and `Remove-NetFirewallRule -DisplayName "WSL chrome debug"`.

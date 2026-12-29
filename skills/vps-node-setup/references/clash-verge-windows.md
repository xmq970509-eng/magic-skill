# Windows Clash Verge Rev (Service Mode) Automation & TUN Loop Prevention

Load when: switching/importing profiles in Clash Verge Rev on Windows, controlling mihomo via external controller, running non-disruptive node tests, or debugging traffic looping through TUN.

`<CV_DIR>` below means `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev` (`C:\Users\<user>\AppData\Roaming\io.github.clash-verge-rev.clash-verge-rev`). Install dir is usually `C:\Program Files\Clash Verge\` (`clash-verge.exe`, `verge-mihomo.exe`).

## 1. Talking to mihomo external controller (Named Pipe in service mode)

When `verge.yaml` has `enable_external_controller: false`, TCP `9097` is closed. Use the real Windows named pipe:

```python
import os, json
bs = chr(92)
pipe_root = bs*2 + '.' + bs + 'pipe' + bs   # \\.\pipe\
pipe_name = [p for p in os.listdir(pipe_root) if p.startswith('verge-mihomo-production-')][0]
# read `secret` from <CV_DIR>/config.yaml (line `secret: ...`)
# open(os.path.join(pipe_root, pipe_name), 'r+b', buffering=0)
# send: "GET /configs HTTP/1.1\r\nHost: localhost\r\nAuthorization: Bearer <secret>\r\nConnection: close\r\n\r\n"
# read until EOF; decode chunked Transfer-Encoding if header present
```
- Build backslashes via `chr(92)` to avoid Python/PowerShell double-escaping bugs turning pipe path into quadruple backslashes.
- Useful endpoints: `GET /configs` (live `mode`, `tun.enable`, `tun.stack`, `ipv6`), `GET /proxies/PROXY` (`now`, `all`), `PUT /proxies/PROXY` with JSON `{"name": "<node>"}` (204 = switched), `GET /proxies/<node>/delay?timeout=8000&url=https://www.google.com/generate_204`, `GET /dns/query?name=<domain>&type=A`.
- **`PUT /configs` body path limitation**: in service mode mihomo rejects loading config files outside its protected `SAFE_PATHS` (`C:\ProgramData\clash-verge-service\...` which user ACL cannot write). Do not try to force-load user-dir YAML via `/configs`; use the `profiles.yaml` + restart method below.

## 2. Importing & activating profiles reliably

1. **Deep-link import**: invoke `clash://install-config?url=<URL>` via `cmd.exe /c start "" "clash://install-config?url=..."`.
   - `file://` URLs fail (`URL scheme is not allowed`) — only `http(s)://` URLs are accepted.
   - Import creates a card in `profiles.yaml` (plus merge/script extension uids) but **does NOT activate it**. It also **persists the subscription URL** in the card — for real remote subscriptions pass the **real VPS subscription URL** (e.g. `subClashPath` URL), never a temporary `127.0.0.1` test server URL that will die later. For local YAML tests, a short-lived `127.0.0.1` HTTP server works for import, after which set `option.allow_auto_update: false` and replace `url` or use a real remote URL.
2. **Programmatic switch (reliable sequence)**:
   - `taskkill /IM clash-verge.exe /F` — **`/F` is mandatory** (without `/F` it only minimizes to tray and keeps running).
   - Edit `profiles.yaml`: set top-level `current: <uid>`, update that item's `url`, `allow_auto_update: true`, `update_interval: 720` as intended. Optionally write cached `<CV_DIR>/profiles/<uid>.yaml` content (must match subscription content).
   - Relaunch detached: `subprocess.Popen([clash_exe], creationflags=subprocess.DETACHED_PROCESS | subprocess.CREATE_NEW_PROCESS_GROUP, close_fds=True)`, then sleep **~15s**.
   - **Acceptance check**: `profiles.yaml` `current` == uid; active `clash-verge.yaml` `proxies` `server:` == expected VPS IP; pipe `GET /proxies/PROXY` `now` is expected node; `curl -x http://127.0.0.1:7897 https://api.ipify.org` returns expected IP. Never claim switched just because `profiles.yaml` changed.

## 3. Non-disruptive standalone testing with `verge-mihomo.exe`

Never edit user's active profile or switch their `current` just to test a candidate subscription/node. Run a temporary mihomo process instead:

```python
subprocess.Popen([mihomo_bin, '-f', str(cfg_path), '-d', str(unique_dir)], creationflags=subprocess.CREATE_NO_WINDOW)
```
Rules for valid measurements:
- Give **every single run its own fresh empty `-d` directory** — reusing a `-d` dir leaves a locked `cache.db` causing subsequent runs to fail or return bogus `0 Mbps` results.
- Use an unused `mixed-port` (e.g. `17893`+).
- If PC TUN is ON, a second mihomo's outbound connections to the VPS get **captured by main TUN and tunneled through main Clash** (nested proxy / UDP-over-TCP)! To measure **true native link quality** bypassing TUN, set `interface-name: "<物理网卡名>"` in temp mihomo YAML (bind outbound to physical adapter).
- Get physical interface name **without encoding corruption**: ask PowerShell to output Base64 of UTF-8 bytes and decode in Python (`[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes(...))`), not raw GBK/UTF-8 stdout mix.
- Always `p.terminate()` + `p.wait()` in `finally`, then delete the temp dir (it contains node UUIDs, passwords, public keys, short-ids).

## 4. TUN self-capture loop (`route-exclude-address`) — critical on Windows

### Symptom fingerprint
When Clash TUN is ON and VPS IP is not excluded from TUN:
- Running `ssh root@<VPS_IP>` on PC gets routed **through TUN into the proxy and back to the VPS** — on server `echo $SSH_CLIENT` prints the **VPS's own IP** instead of home WAN IP. Restarting `x-ui` drops SSH ("closed by remote host").
- Connections to non-proxy ports on VPS IP can time out due to hairpin NAT issues.
- Any test/secondary tunnel to VPS IP gets nested inside main proxy.

### Fix (verified)
In global Merge file (`profiles.yaml` item `uid: Merge` with `file: Merge.yaml` → resolved under `<CV_DIR>/profiles/Merge.yaml`), add:
```yaml
tun:
  route-exclude-address:
    - <VPS_IP>/32
```
Then perform the full `taskkill /F` + relaunch GUI sequence.

### Verification after restart
1. Runtime `<CV_DIR>/clash-verge.yaml` `tun:` block contains `route-exclude-address` with `<VPS_IP>/32` and `enable: true` (if TUN enabled).
2. PowerShell `Find-NetRoute -RemoteIPAddress <VPS_IP>` shows InterfaceAlias of physical NIC (`以太网`) / NextHop physical gateway (`192.168.x.1`), not `Meta`.
3. Fresh direct SSH `echo $SSH_CLIENT` prints home WAN IP (`<HOME_IP>`), and survives `x-ui` restart.

**Maintenance rule**: if VPS IP changes or user switches active proxy server to another IP while keeping TUN ON, update `route-exclude-address` accordingly.

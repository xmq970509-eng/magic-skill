# Windows Clash Verge Rev (Service Mode) Automation & TUN Loop Prevention

Load when: switching/importing profiles in Clash Verge Rev on Windows, controlling mihomo via external controller, running non-disruptive node tests, or debugging traffic looping through TUN.

`<CV_DIR>` below means `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev` (`C:\Users\<user>\AppData\Roaming\io.github.clash-verge-rev.clash-verge-rev`). Install dir is usually `C:\Program Files\Clash Verge\` (`clash-verge.exe`, `verge-mihomo.exe`).

## 1. Talking to mihomo external controller (Named Pipe in service mode)

When `verge.yaml` has `enable_external_controller: false`, TCP `9097` is closed. Use the real Windows named pipe. Complete tested client (supports `GET`/`PUT`/`POST`, chunked responses, and URL-encoding of group names):

```python
import os, json
from pathlib import Path
from urllib.parse import quote, urlencode

CV_DIR = Path.home() / 'AppData' / 'Roaming' / 'io.github.clash-verge-rev.clash-verge-rev'

def get_pipe_secret(cv_dir=CV_DIR):
    for line in (Path(cv_dir) / 'config.yaml').read_text(encoding='utf-8').splitlines():
        if line.startswith('secret:'):
            s = line.split(':', 1)[1].strip().strip('\'"')
            assert '...' not in s, 'secret looks redacted (...); read the real file locally, never paste masked tool output'
            return s
    return ''  # pipe auth disabled when secret is empty

def pipe_request(method, path, body=None, secret=None, timeout=15):
    # Note: `timeout` is a reserved parameter — raw synchronous named-pipe reads rely on mihomo responding promptly (sub-second in practice).
    # path MUST already have path segments encoded with quote(name, safe='') and queries built with urlencode().
    assert path.startswith('/') and ' ' not in path.split('?', 1)[0], f'path must start with / and have no raw spaces: {path!r}'
    bs = chr(92)   # build backslashes via chr(92) to avoid quadruple-backslash escaping bugs
    pipe_root = bs*2 + '.' + bs + 'pipe' + bs   # \\.\pipe\
    names = [p for p in os.listdir(pipe_root) if p.startswith('verge-mihomo')]
    if not names:
        raise RuntimeError('verge-mihomo named pipe not found (is Clash Verge running?)')
    if secret is None:
        secret = get_pipe_secret()
    if isinstance(body, (dict, list)):
        body_b = json.dumps(body, ensure_ascii=False).encode('utf-8')
        ctype = 'Content-Type: application/json'
    elif isinstance(body, str):
        body_b = body.encode('utf-8')
        ctype = 'Content-Type: text/plain; charset=utf-8'
    else:
        body_b = body or b''
        ctype = 'Content-Type: application/json'
    hdrs = [
        f'{method} {path} HTTP/1.1',
        'Host: localhost',
        f'Authorization: Bearer {secret}',
        'Connection: close',
        ctype,
        f'Content-Length: {len(body_b)}',
    ]
    req = ('\r\n'.join(hdrs) + '\r\n\r\n').encode('utf-8') + body_b

    # Frame response body by Content-Length / chunked (never blind read-until-EOF: keep-alive never closes).
    with open(pipe_root + names[0], 'r+b', buffering=0) as f:
        def read_exact(n):
            buf = bytearray()
            while len(buf) < n:
                chunk = f.read(n - len(buf))
                if not chunk:
                    raise ConnectionError('unexpected EOF on named pipe body')
                buf.extend(chunk)
            return bytes(buf)

        def read_line():
            line = bytearray()
            while True:
                c = f.read(1)
                if not c:
                    raise ConnectionError('unexpected EOF in HTTP headers')
                line.extend(c)
                if len(line) >= 2 and line[-2:] == b'\r\n':
                    return bytes(line[:-2])

        f.write(req)
        status_line = read_line().decode('latin1')
        status_code = int(status_line.split(' ')[1])
        headers = {}
        while True:
            h = read_line()
            if not h:
                break
            if b':' in h:
                k, v = h.split(b':', 1)
                headers[k.decode('latin1').strip().lower()] = v.decode('latin1').strip()
        if status_code in (204, 304):
            return status_code, b''
        if 'content-length' in headers:
            resp_body = read_exact(int(headers['content-length']))
        elif 'chunked' in headers.get('transfer-encoding', '').lower():
            out = bytearray()
            while True:
                sz = int(read_line().split(b';', 1)[0].strip(), 16)
                if sz == 0:
                    while read_line():
                        pass  # consume optional trailer headers until blank CRLF
                    break
                out.extend(read_exact(sz))
                read_exact(2)  # trailing CRLF of each chunk
            resp_body = bytes(out)
        else:
            parts = []
            while True:
                b = f.read(65536)
                if not b:
                    break
                parts.append(b)
            resp_body = b''.join(parts)
    return status_code, resp_body

# Examples (always URL-encode group/proxy names with quote(..., safe='') and build queries with urlencode!):
# code, body = pipe_request('GET', '/proxies/' + quote('PROXY', safe=''))  # in Global mode group is 'GLOBAL'; check GET /configs 'mode'
# now = json.loads(body)['now']
# code, _ = pipe_request('PUT', '/proxies/' + quote(group_name, safe=''), {'name': target_node})  # 204 = switched
# qs = urlencode({'timeout': 8000, 'url': 'https://www.google.com/generate_204'})
# code, body = pipe_request('GET', f"/proxies/{quote(node_name, safe='')}/delay?{qs}")
```
- **Why `quote(..., safe='')` is mandatory**: unencoded group names containing a space break the HTTP request line (`GET /proxies/Test Group HTTP/1.1` → **`400 Bad Request`**, verified live); encoded `%20` reaches router cleanly. Also URL-encode query params (`quote(domain, safe='')`).
- Useful endpoints: `GET /configs` (live `mode`, `tun.enable`, `tun.stack`, `ipv6`), `GET /proxies/<enc_group>` (`now`, `all`), `PUT /proxies/<enc_group>` with JSON `{"name": "<node>"}` (204 = switched), `GET /proxies/<enc_node>/delay?` + `urlencode({'timeout': 8000, 'url': 'https://www.google.com/generate_204'})`, `GET /dns/query?` + `urlencode({'name': domain, 'type': 'A'})`.
- **Never hardcode group `PROXY` or mixed-port `7897` blindly**: in Global mode the group is `GLOBAL` (check `GET /configs` `mode` and active config `proxy-groups`); read proxy port from live `<CV_DIR>/config.yaml` `mixed-port` (fallback `verge_mixed_port` in `verge.yaml`). Never paste any `...`-containing masked string from tool output into code.
- **`PUT /configs` body path limitation**: in service mode mihomo rejects loading config files outside its protected `SAFE_PATHS` (`C:\ProgramData\clash-verge-service\...` which user ACL cannot write). Do not try to force-load user-dir YAML via `/configs`; use the `profiles.yaml` + restart method below.

## 2. Importing & activating profiles reliably

1. **Deep-link import**: invoke via `os.startfile('clash://install-config?url=' + quote(REAL_SUB_URL, safe=''))` (Python `os.startfile` calls the OS protocol handler directly, bypassing `cmd.exe` which expands `%VAR%` inside double quotes and mangles `%E4%B8%` percent-escapes; encoding inner URL also protects `&` from splitting outer params).
   - `file://` URLs fail (`URL scheme is not allowed`) — only `http(s)://` URLs are accepted.
   - Import creates a card in `profiles.yaml` (plus merge/script extension uids) but **does NOT activate it**. It also **persists the subscription URL** in the card — for real remote subscriptions pass the **real VPS subscription URL** (e.g. `subClashPath` URL), never a temporary `127.0.0.1` test server URL that will die later. For local YAML tests, a short-lived `127.0.0.1` HTTP server works for import, after which set `option.allow_auto_update: false` and replace `url` or use a real remote URL.
2. **Programmatic switch (race-free sequence: fetch & verify first, stop GUI, atomic writes, poll readiness)**:
   - **Fetch & validate subscription BEFORE touching GUI**: fetch the real public `<SUB_CLASH_URL>` (timeout ~15s), verify with `hermes_yaml.safe_load` that `proxies` is non-empty and `server:` values equal the expected VPS IP (never `127.0.0.1`/`localhost` unless deliberately local). Why before: side effects last — never kill user's running network on an unreachable or wrong subscription.
   - **Stop GUI and WAIT for real exit**: `taskkill /IM clash-verge.exe /F` (**`/F` mandatory** — without it Verge only minimizes to tray), then poll `tasklist /FI "IMAGENAME eq clash-verge.exe"` until output contains no `clash-verge.exe` process line (up to ~15s; raise if still alive). Writing `profiles.yaml` before process exit risks Verge flushing its in-memory `profiles.yaml` over your edits on shutdown.
   - **Edit `profiles.yaml` + local cache atomically (using `hermes_yaml`, NOT `import yaml`)**:
     - `allow_auto_update` and `update_interval` live inside **`item['option']`** (nested dict), NOT on the top-level item; preserve sibling `option` subkeys (`merge`, `script`, `rules`, `proxies`, `groups`) — never overwrite `item['option']` wholesale.
     - Profile `type` matters: for `type: remote` keep `url` set to real public subscription URL. To pin a purely local file, set `item['type'] = 'local'`, remove `url`, and write the validated YAML into `item['file']` cache.
     - **Sync local cache `<CV_DIR>/profiles/<item['file']>`**: Verge renders startup config from local cache file (`item['file']` — normally `<uid>.yaml` but always read `item['file']` from the card) immediately and refreshes remote `url` asynchronously. Writing validated fetched YAML atomically to that cache file (plus `option.allow_auto_update = False` when pinning `127.0.0.1` temporary imports — otherwise Verge overwrites your cache with dead `127.0.0.1` URL later) ensures the new profile is active right away instead of running stale cache.
   - Complete verified switch + cache-sync + live-port helpers (pure function definitions — call explicitly):
     ```python
     import io, os, shutil, time
     from pathlib import Path
     from hermes_yaml import YAML

     def switch_profile(cv_dir, uid, remote_sub_url=None, cache_content_text=None):
         cv_dir = Path(cv_dir)
         pf = cv_dir / 'profiles.yaml'
         ts = time.strftime('%Y%m%d-%H%M%S') + f'-{time.time_ns() % 1_000_000:06d}'
         shutil.copy2(pf, str(pf) + f'.bak-{ts}')
         y = YAML(typ='rt')
         y.allow_unicode = True
         with open(pf, encoding='utf-8') as f:
             data = y.load(f)
         matches = [it for it in (data.get('items') or []) if it.get('uid') == uid]
         if not matches:
             raise RuntimeError(f'profile uid {uid} not found in profiles.yaml')
         it = matches[0]
         opt = it.setdefault('option', {})
         if remote_sub_url:
             it['type'] = 'remote'
             it['url'] = remote_sub_url
             opt['allow_auto_update'] = True
             opt['update_interval'] = 720  # minutes
         else:
             it['type'] = 'local'
             it.pop('url', None)
             opt['allow_auto_update'] = False
         if cache_content_text is not None:
             cache_rel = it.get('file') or f'{uid}.yaml'
             profiles_dir = (cv_dir / 'profiles').resolve()
             cache_path = (profiles_dir / Path(str(cache_rel)).name).resolve()
             assert cache_path.parent == profiles_dir, 'item file must be a plain filename inside <CV_DIR>/profiles'
             if cache_path.exists():
                 shutil.copy2(cache_path, str(cache_path) + f'.bak-{ts}')
             tmp_c = str(cache_path) + f'.tmp-{ts}'
             Path(tmp_c).write_text(cache_content_text, encoding='utf-8', newline='\n')
             os.replace(tmp_c, cache_path)  # atomic replace after fully written
         data['current'] = uid
         buf = io.StringIO()
         y.dump(data, buf)
         tmp_p = str(pf) + f'.tmp-{ts}'
         Path(tmp_p).write_text(buf.getvalue(), encoding='utf-8', newline='\n')
         os.replace(tmp_p, pf)

     def read_live_mixed_port(cv_dir):
         cv_dir = Path(cv_dir)
         for line in (cv_dir / 'config.yaml').read_text(encoding='utf-8').splitlines():
             if line.startswith('mixed-port:'):
                 return int(line.split(':', 1)[1].strip())
         for line in (cv_dir / 'verge.yaml').read_text(encoding='utf-8').splitlines():
             if line.strip().startswith('verge_mixed_port:'):
                 return int(line.split(':', 1)[1].strip())
         raise RuntimeError('mixed-port not found in config.yaml or verge.yaml')
     ```
   - Relaunch detached: `subprocess.Popen([clash_exe], cwd=str(Path(clash_exe).parent), creationflags=getattr(subprocess, 'DETACHED_PROCESS', 0) | getattr(subprocess, 'CREATE_NEW_PROCESS_GROUP', 0), close_fds=True)` — **do not rely on a fixed sleep**; poll readiness up to ~45s (1s interval).
   - **Acceptance check** (poll until all pass or timeout): `profiles.yaml` `current` == uid; runtime `<CV_DIR>/clash-verge.yaml` `proxies` `server:` == expected VPS IP(s); pipe `GET /proxies/<enc_group>` `now` == expected node (group from active `proxy-groups` or `GLOBAL` in global mode — remember `store-selected` cache may select `DIRECT`; switch via `PUT /proxies/<enc_group>` if needed); `curl -x http://127.0.0.1:<live_mixed_port> --max-time 15 https://api.ipify.org` returns `<VPS_IP>` where `live_mixed_port = read_live_mixed_port(cv_dir)`. Never claim switched just because `profiles.yaml` changed.

## 3. Non-disruptive standalone testing with `verge-mihomo.exe`

Never edit user's active profile or switch their `current` just to test a candidate subscription/node. Always preflight-test an **isolated copy** with `verge-mihomo.exe -t` (parse/lint only, exits without binding ports) and launch on loopback-only random ports with TUN OFF.

**Why forced isolation overrides are mandatory** (never feed raw subscription/merged YAML straight to a second mihomo):
- Raw YAML (especially copied merged configs) may carry `tun.enable: true` → **a second TUN device hijacks system routes**; `allow-lan: true` / `bind-address: '*'` exposes an unauthenticated proxy to LAN; `dns.listen: :53` collides with main mihomo's UDP/TCP 53; `external-controller` collides with main API port.
- `Popen` without `stdout`/`stderr` file redirection (leaving child inheriting console or filling an unread pipe) either pollutes caller console or deadlocks once Windows' small pipe buffer (~4KB) fills with logs. Redirect to a **log file** inside the temp dir.
- Every run needs its **own fresh empty `-d` directory** (`cache.db` lock in reused dir causes bogus failures/`0 Mbps`).

Complete tested helpers (`candidate_cfg` is a parsed dict from `hermes_yaml.safe_load` — helper deep-copies so caller's dict is untouched):
```python
import os, shutil, socket, subprocess, tempfile, time
from pathlib import Path
from hermes_yaml import safe_dump

def _pick_free_port():
    s = socket.socket()
    s.bind(('127.0.0.1', 0))
    port = s.getsockname()[1]
    s.close()
    return port

def preflight_and_launch_mihomo(mihomo_bin, candidate_cfg, interface_name=None):
    # Builds isolated config, runs -t preflight on that exact file, starts process logging to file,
    # waits until loopback mixed-port accepts TCP. Returns (proc, log_f, mixed_port, unique_dir).
    # Caller MUST call stop_temp_mihomo(p, log_f, unique_dir) in finally.
    import copy
    cfg = copy.deepcopy(candidate_cfg)
    unique_dir = Path(tempfile.mkdtemp(prefix='mihomo-test-'))
    log_path = unique_dir / 'mihomo.log'
    cfg['tun'] = {'enable': False}
    cfg['allow-lan'] = False
    cfg['bind-address'] = '127.0.0.1'
    mixed_port = _pick_free_port()
    cfg['mixed-port'] = mixed_port
    cfg['external-controller'] = ''  # disable API on temp instance (test via HTTP proxy 127.0.0.1:mixed_port directly)
    dns = dict(cfg.get('dns') or {})
    if dns.get('enable'):
        dns['listen'] = f'127.0.0.1:{_pick_free_port()}'  # never :53 for a temp instance
    cfg['dns'] = dns
    if interface_name:
        if not interface_name.strip():
            raise RuntimeError('interface_name empty — refuse silent fallback to TUN hairpin when bypass was intended')
        cfg['interface-name'] = interface_name
    cfg_path = unique_dir / 'config.yaml'
    try:
        cfg_path.write_text(safe_dump(cfg), encoding='utf-8', newline='\n')
        subprocess.run(
            [mihomo_bin, '-t', '-f', str(cfg_path), '-d', str(unique_dir)],
            check=True, capture_output=True, timeout=20,
        )
    except Exception:
        shutil.rmtree(unique_dir, ignore_errors=True)  # never leave secret-bearing config behind on preflight failure
        raise
    log_f = open(log_path, 'wb')
    p = subprocess.Popen(
        [mihomo_bin, '-f', str(cfg_path), '-d', str(unique_dir)],
        stdout=log_f, stderr=subprocess.STDOUT,
        creationflags=getattr(subprocess, 'CREATE_NO_WINDOW', 0),
    )
    deadline = time.time() + 10
    while time.time() < deadline:
        if p.poll() is not None:
            log_f.close()
            tail = log_path.read_text(encoding='utf-8', errors='replace')[-300:]
            stop_temp_mihomo(p, log_f, unique_dir)
            raise RuntimeError(f'temp mihomo exited early rc={p.returncode}: {tail}')
        try:
            with socket.create_connection(('127.0.0.1', mixed_port), timeout=0.5):
                return p, log_f, mixed_port, unique_dir
        except OSError:
            time.sleep(0.2)
    stop_temp_mihomo(p, log_f, unique_dir)
    raise RuntimeError('temp mihomo did not become ready within 10s (timed out)')

def stop_temp_mihomo(p, log_f, unique_dir):
    try:
        if p.poll() is None:
            p.terminate()
        try:
            p.wait(timeout=10)
        except subprocess.TimeoutExpired:
            p.kill()
            p.wait(timeout=5)
    finally:
        if not log_f.closed:
            log_f.close()  # close file handle BEFORE removing directory on Windows
    for attempt in range(5):
        try:
            shutil.rmtree(unique_dir, ignore_errors=False)
            break
        except PermissionError:
            time.sleep(0.5)
```
Rules for valid measurements:
- Use the returned `mixed_port` for all test `curl -x http://127.0.0.1:<mixed_port> ...` calls (never production `7897`), and always wrap tests in `try: ... finally: stop_temp_mihomo(p, log_f, unique_dir)` so secret-bearing temp dirs (containing node UUIDs/passwords/short-ids) are deleted.
- **Bypassing main TUN for true native-link speed tests**: if PC TUN is ON, a second mihomo's outbound connections to the VPS get **captured by main TUN and tunneled through main Clash** (nested proxy / UDP-over-TCP). Pass `interface_name="<物理网卡名>"` to bind outbound sockets to the physical adapter so tests measure the direct link. Never measure speed through nested TUN and call it direct-link speed.
- Get physical interface name **without encoding corruption**: ask PowerShell to output Base64 of UTF-8 bytes and decode in Python (`[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes(...))`), not raw GBK/UTF-8 stdout mix. Verify `interface_name` matches an active physical NIC from `Get-NetAdapter -Physical` before passing it.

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

**2027-01 caveat — Merge tun keys are overridden by `config.yaml`:** `route-exclude-address` (Merge-only key) survived, but `strict-route` / `dns-hijack` written in Merge were reverted to `<CV_DIR>/config.yaml` values after a GUI relaunch. To make those TUN fields effective, patch `<CV_DIR>/config.yaml` `tun` (backup first) and verify runtime `<CV_DIR>/clash-verge.yaml` `tun` — see `native-hysteria2-and-tun-dns.md` §3 (and never `DisableSmartNameResolution`).

### Verification after restart
1. Runtime `<CV_DIR>/clash-verge.yaml` `tun:` block contains `route-exclude-address` with `<VPS_IP>/32` and `enable: true` (if TUN enabled).
2. PowerShell `Find-NetRoute -RemoteIPAddress <VPS_IP>` shows InterfaceAlias of physical NIC (`以太网`) / NextHop physical gateway (`192.168.x.1`), not `Meta`.
3. Fresh direct SSH `echo $SSH_CLIENT` prints home WAN IP (`<HOME_IP>`), and survives `x-ui` restart.

**Maintenance rule**: if VPS IP changes or user switches active proxy server to another IP while keeping TUN ON, update `route-exclude-address` accordingly.

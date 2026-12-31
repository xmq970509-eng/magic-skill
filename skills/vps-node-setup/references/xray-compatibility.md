# Xray REALITY MLKEM Compatibility & Safe Core Replacement

Load when: clients report `REALITY authentication failed`, phone imports subscription fine but gets zero traffic, or when replacing xray-core binary under 3x-ui.

## 1. Root cause matrix (verified)

- **Xray `v26.10+`** (official releases jump `v26.3.27` → `v26.10.21` → `v26.10.31` → `v26.11.9` → `v26.12.22`; tag `v26.9.8` **does not exist** on `XTLS/Xray-core` releases) requires REALITY **`X25519MLKEM768`** key exchange on handshake.
  - New mihomo clients work **only** with `support-x25519mlkem768: true`; with `false` they fail with `REALITY Authentication: false` / `REALITY authentication failed`.
  - Older phone Clash cores / clients that do not know MLKEM ignore `support-x25519mlkem768` in subscription and attempt classic X25519 → **server rejects handshake** → "subscription added successfully, internet completely broken". PC working via HTTP proxy can mask this phone failure.
- **`tunnel` config protocol constraint**: 3x-ui 3.13 writes `"protocol": "tunnel"` for its loopback `api` inbound (`tunnel` alias of `dokodemo-door` was introduced in Xray **`v25.8.3`**). Downgrading to Xray `v25.3.6` fails config load with `unknown config id: tunnel` (rc=23). Always run `<candidate_xray> run -test -c <config>` before swapping.
- **Verified sweet-spot version: Xray `v26.3.27`** — supports `tunnel` protocol AND accepts **both** classic X25519 (`support-x25519mlkem768: false` or omitted) and MLKEM (`true`) simultaneously, giving universal compatibility across old and new clients (same behavior as older VPS setups).

### Client parameter sources
- Take client `public-key` from subscription `vless://` URL query param **`pbk`** (base64url, ~43 chars), plus `sid`, `sni`, `uuid` from the link.
- Do **NOT** use server DB `realitySettings.settings.password` as client `public-key` — mihomo fails config parse with `invalid REALITY public key`.

## 2. Safe core replacement procedure (pre-test before any side effect)

Default paths on 3x-ui 3.13: binary `/usr/local/x-ui/bin/xray-linux-amd64`, config `/usr/local/x-ui/bin/config.json` (process runs with cwd `/usr/local/x-ui` and args `bin/xray-linux-amd64 -c bin/config.json`). Better: resolve the **live** binary path via `os.readlink('/proc/<xray_pid>/exe')` and config via `cmdline` `-c` (joined to `/proc/<pid>/cwd` if relative) instead of guessing.

1. **Download & unpack into a temp dir** (`tempfile.mkdtemp(prefix='.xray-cand-', dir='/tmp')`) on VPS: official `https://github.com/XTLS/Xray-core/releases/download/v26.3.27/Xray-linux-64.zip`, `chmod 755 xray`, run `xray version`. Clean up the temp dir in `finally` (or after install).
2. **Config parse check**: `<cand> run -test -c <prod_config>` must exit `rc=0`. Abort without touching production if non-zero.
3. **Isolated pre-run on separate ports (do NOT just change the VLESS port!)**:
   - **Hidden port-collision trap (reproduced live)**: production `config.json` also binds `metrics.listen` (`127.0.0.1:<metrics_port>`) and a loopback `api` inbound (`127.0.0.1:<api_port>`). If you only change VLESS `port`, the temporary xray **starts and immediately exits** with `Failed to start: listen tcp 127.0.0.1:<metrics_port>: bind: address already in use` (verified by actual process execution). `run -test` alone does **not** catch port conflicts because it only parses config without binding sockets.
   - **Correct transform**: shift every inbound to a fresh free port, keep loopback `api` inbound on `127.0.0.1` (preserving `tag`/`routing`/`policy`/`stats` references without any rule surgery), and rewrite `metrics.listen` to a fresh free loopback port. Then verify `-test` **AND** that the process stays alive for ≥2.5 seconds:
   ```python
   import json, os, shutil, socket, subprocess, tempfile, time

   def free_port():
       s = socket.socket()
       s.bind(('127.0.0.1', 0))
       p = s.getsockname()[1]
       s.close()
       return p

   def make_isolated_config(src_cfg, dst_cfg):
       # Returns target vless test port (first VLESS inbound's new port, else first inbound port).
       c = json.loads(json.dumps(src_cfg))
       test_vless_port = None
       for ib in c.get('inbounds', []):
           new_p = free_port()
           ib['port'] = new_p
           if ib.get('tag') == 'api' or ib.get('protocol') in ('tunnel', 'dokodemo-door'):
               ib['listen'] = '127.0.0.1'
           elif ib.get('protocol') == 'vless' and test_vless_port is None:
               test_vless_port = new_p
       if test_vless_port is None and c.get('inbounds'):
           test_vless_port = c['inbounds'][0]['port']
       m = c.get('metrics')
       if isinstance(m, dict) and m.get('listen'):
           host = m['listen'].rsplit(':', 1)[0]
           m['listen'] = f'{host}:{free_port()}'
       if isinstance(c.get('api'), dict) and c['api'].get('listen'):
           host = str(c['api']['listen']).rsplit(':', 1)[0] or '127.0.0.1'
           c['api']['listen'] = f'{host}:{free_port()}'
       with open(dst_cfg, 'w') as f:
           json.dump(c, f)
       return test_vless_port

   def run_isolated_xray_preflight(cand_bin, prod_cfg_path, prod_workdir='/usr/local/x-ui'):
       # Runs on VPS. Creates self-contained temp dir, runs -test on MODIFIED config, starts xray with cwd matching
       # production (so relative geoip/geosite/cert paths resolve identically), verifies process alive >=2.5s.
       # Returns (proc, log_f, workdir, test_vless_port). Always call cleanup_isolated_xray(...) in finally!
       workdir = tempfile.mkdtemp(prefix='.xray-cand-', dir='/tmp')
       os.chmod(workdir, 0o700)
       cfg_path = os.path.join(workdir, 'config.json')
       p, log_f = None, None
       try:
           port = make_isolated_config(json.load(open(prod_cfg_path, encoding='utf-8')), cfg_path)
           subprocess.run([cand_bin, 'run', '-test', '-c', cfg_path], check=True, capture_output=True, timeout=20)
           log_f = open(os.path.join(workdir, 'xray.log'), 'wb')
           p = subprocess.Popen([cand_bin, 'run', '-c', cfg_path], cwd=prod_workdir,
                                stdout=log_f, stderr=subprocess.STDOUT)
           time.sleep(2.5)
           if p.poll() is not None:
               log_f.close()
               log_f = None
               tail = open(os.path.join(workdir, 'xray.log'), 'rb').read()[-300:].decode('utf-8', 'replace')
               raise RuntimeError(f'isolated xray exited early rc={p.returncode}: {tail}')
           return p, log_f, workdir, port
       except Exception:
           cleanup_isolated_xray(p, log_f, workdir)
           raise

   def cleanup_isolated_xray(p, log_f, workdir):
       if p is not None and p.poll() is None:
           p.terminate()
           try:
               p.wait(timeout=5)
           except subprocess.TimeoutExpired:
               p.kill()
               p.wait(timeout=5)
       if log_f is not None and not log_f.closed:
           log_f.close()
       if workdir and os.path.isdir(workdir):
           shutil.rmtree(workdir, ignore_errors=True)
   ```
   - Note: isolated VLESS on a high random port also works with REALITY (only produces harmless log warning about non-443 ports).
   - From PC run standalone `verge-mihomo.exe` with `interface-name` bound to physical NIC (`tun.enable: false`, per `clash-verge-windows.md` §3) to test candidate core. **Must override the test node's `port` in the temp mihomo YAML from 8443 to `test_vless_port`** — otherwise your client connects to production 8443 and never exercises the candidate! Parse real `pbk`/`sid`/`uuid`/`sni` from `vless://` link (never substitute DB `realitySettings.settings.password` for `pbk`).
   - If testing `<test_vless_port>` from PC across public internet, temporarily allow `<test_vless_port>/tcp` in BOTH provider cloud security group and server firewall (`ufw`/`nftables`) for the test duration and **remove both temporary rules in cleanup**. Never touch production 8443 rules.
   - Clean up temp processes via `cleanup_isolated_xray(...)` — never unbracketed `pkill -f <path>` inside `bash -c` (matches its own bash command line and self-kills SSH shell).
4. **Backup (never overwrite existing pristine backup) & atomic swap**:
   - Detect real current version dynamically (`old_ver = subprocess.run([prod, 'version'], capture_output=True, text=True, check=True).stdout.split()[1]` — fall back to sha256 prefix if version parse fails). Never hardcode `.bak-26.12.22` as a fixed filename and never `cp -f` over an existing backup (re-running on an already-swapped host would overwrite your only rollback binary with the candidate binary).
   - Store pristine backups outside package dir in `/root/xray-backups/xray-linux-amd64.<old_version>.bak` (`mkdir -p`, `chmod 700` dir; create file with exclusive `os.open(dst, os.O_CREAT | os.O_EXCL | os.O_WRONLY, 0o600)` + copy bytes + `fsync`, then `chmod 0755`). If backup path already exists, verify its sha256 matches current `prod` sha256 — if it differs, pick a distinct name (`...-<sha256[:8]>.bak`) instead of overwriting.
   - Stage candidate at a unique path in the same directory as `prod` (`f'{prod}.new-{os.getpid()}'`) so `os.replace` is guaranteed same-filesystem atomic; `chmod 0755` staged file, run staged file `run -test -c` once more, then `os.replace(staged, prod)`. Record swapped binary sha256 in local non-secret handbook.
5. **Restart `x-ui` detached** via `systemd-run --no-block --unit="xui-restart-xray-$(date +%s)" systemctl restart x-ui` (unique unit name avoids `Unit ... already exists` from stale failed units); wait **28s on PC** before reconnecting fresh SSH. Confirm `x-ui` active, port 8443 listening, running process exe points to replaced binary.
6. **3x-ui upgrade / core-switch caveat (verified in official `update.sh` source)**: 3x-ui's official `update.sh` explicitly runs `rm -f` on `bin/xray-linux-$(arch)` and unpacks the release archive (including its bundled Xray) over `/usr/local/x-ui` — panel Web Updater and panel core-version switching also replace `xray-linux-amd64`. Therefore **any 3x-ui upgrade or panel core-version switch silently reverts your swapped core** to bundled MLKEM-mandatory version and breaks older phones again. After any such action, re-check `/usr/local/x-ui/bin/xray-linux-amd64 version` against your recorded sha256 and re-run the pre-test + swap procedure from pristine backup if reverted.

## 3. Mandatory dual-mode acceptance test on real production port 8443

Fetch the **public** Clash subscription URL (`subClashPath` + `subId`) via HTTP from PC and run it through a standalone temp mihomo (fresh `-d` dir, clean DNS) **twice**:
- **Mode A (modern client)**: subscription YAML unchanged (contains `support-x25519mlkem768: true`).
- **Mode B (old phone client ignoring MLKEM)**: strip MLKEM keys from a copy of subscription YAML with this verified helper (handles CRLF, LF, final line without trailing newline, and falls back to YAML parse for inline flow-map style so MLKEM is never silently left on):

```python
import io, re
from hermes_yaml import YAML

def strip_mlkem_support(yaml_text):
    cleaned = re.sub(r'^[ \t]*support-x25519mlkem768:[^\r\n]*(?:\r?\n|\Z)', '', yaml_text, flags=re.M)
    if 'support-x25519mlkem768' not in cleaned:
        return cleaned  # fast path (block-style YAML)
    # fallback for inline flow-map reality-opts: parse YAML, delete key explicitly, re-dump
    y = YAML(typ='rt')
    y.allow_unicode = True
    doc = y.load(io.StringIO(cleaned))
    for p in doc.get('proxies') or []:
        if isinstance(p, dict):
            p.pop('support-x25519mlkem768', None)
            ro = p.get('reality-opts')
            if isinstance(ro, dict):
                ro.pop('support-x25519mlkem768', None)
    doc.pop('support-x25519mlkem768', None)
    buf = io.StringIO()
    y.dump(doc, buf)
    out = buf.getvalue()
    # Structural verification (immune to unrelated comments mentioning the field name)
    chk = YAML(typ='rt').load(io.StringIO(out))
    assert 'support-x25519mlkem768' not in chk
    for p in chk.get('proxies') or []:
        if isinstance(p, dict):
            assert 'support-x25519mlkem768' not in p
            assert 'support-x25519mlkem768' not in (p.get('reality-opts') or {})
    return out
```

Give each Mode A / Mode B run its own fresh temp dir via `clash-verge-windows.md` §3 helpers so `cache.db` and `store-selected` state never leak between runs.

Both runs must pass:
- `curl -x http://127.0.0.1:<temp_port> https://api.ipify.org` → returns `<VPS_IP>` with HTTP 200;
- ChatGPT `https://chatgpt.com/cdn-cgi/trace` and Claude `https://claude.ai/cdn-cgi/trace` → `loc=US` (or expected country), Google `https://www.google.com/generate_204` → 204.

Only after both modes pass, report that both old and new phone clients are supported. Note: 3x-ui subscription YAML may still write `support-x25519mlkem768: true`; with `v26.3.27` that is fine because clients that support MLKEM use it and clients ignoring it fall back to classic X25519 — both accepted by server.

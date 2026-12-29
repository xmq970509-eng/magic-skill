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

Server paths on 3x-ui 3.13: binary `/usr/local/x-ui/bin/xray-linux-amd64`, config `/usr/local/x-ui/bin/config.json` (working dir `/usr/local/x-ui`, process arg `bin/xray-linux-amd64 -c bin/config.json`). Do not guess `/usr/local/x-ui/bin/xray` (does not exist there).

1. **Download & unpack to `/tmp/xray-cand/`** on VPS (VPS direct GitHub access is fast): official `https://github.com/XTLS/Xray-core/releases/download/v26.3.27/Xray-linux-64.zip`, `chmod 755 xray`, run `xray version`.
2. **Config compatibility check**: `<cand> run -test -c /usr/local/x-ui/bin/config.json` must exit `rc=0`. Abort without touching production if non-zero.
3. **Isolated live test on separate port (optional but recommended)**:
   - Copy `config.json`, keep only VLESS inbound with `port` changed to e.g. `18443` (drop `api` inbound and api routing rule), run candidate detached.
   - From PC run standalone `verge-mihomo.exe` with `interface-name` bound to physical NIC (bypassing PC TUN) and test node on port 18443. Parse real `pbk`/`sid`/`uuid` from `vless://` link.
   - Clean up temp processes by matching `os.readlink('/proc/<pid>/exe')` prefix (`/tmp/xray-cand/`) and `os.kill(pid, 9)` — never unbracketed `pkill -f /tmp/xray-cand` inside bash `-c` (self-kill).
4. **Backup & atomic swap**:
   - Backup original once to `/usr/local/x-ui/bin/xray-linux-amd64.bak-26.12.22` (or `<old_version>`).
   - Copy candidate to `prod + '.new'`, `chmod 0755`, `os.replace(prod + '.new', prod)` (atomic rename).
5. **Restart `x-ui` detached** via `systemd-run --no-block --unit=xui-restart-xray systemctl restart x-ui`; wait **28s on PC** before reconnecting fresh SSH. Confirm `x-ui` active, port 8443 listening, running process exe points to `/usr/local/x-ui/bin/xray-linux-amd64`.

## 3. Mandatory dual-mode acceptance test on real production port 8443

Fetch the **public** Clash subscription URL (`subClashPath` + `subId`) via HTTP from PC and run it through a standalone temp mihomo (fresh `-d` dir, clean DNS) **twice**:
- **Mode A (modern client)**: subscription YAML unchanged (contains `support-x25519mlkem768: true`).
- **Mode B (old phone client ignoring MLKEM)**: remove every MLKEM line via `re.sub(r'^\s*support-x25519mlkem768:.*\n', '', yaml, flags=re.M)` (forces classic X25519).

Both runs must pass:
- `curl -x http://127.0.0.1:<temp_port> https://api.ipify.org` → returns `<VPS_IP>` with HTTP 200;
- ChatGPT `https://chatgpt.com/cdn-cgi/trace` and Claude `https://claude.ai/cdn-cgi/trace` → `loc=US` (or expected country), Google `https://www.google.com/generate_204` → 204.

Only after both modes pass, report that both old and new phone clients are supported. Note: 3x-ui subscription YAML may still write `support-x25519mlkem768: true`; with `v26.3.27` that is fine because clients that support MLKEM use it and clients ignoring it fall back to classic X25519 — both accepted by server.

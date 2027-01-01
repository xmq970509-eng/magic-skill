# Native Hysteria2 Inbound in 3x-ui 3.13 (Xray 26.3.27) & Windows TUN DNS Leak Fix

Load when: delivering Hysteria2 through the 3x-ui panel, making a Clash/Shadowrocket subscription that carries both Hysteria2 and VLESS, or fixing "TUN on but DNS leak test still lists CN resolvers". All values are placeholders (`<VPS_IP>`, `<CV_DIR>`, `<CLIENT_EMAIL>`); conventional ports: VLESS TCP `8443`, Hysteria2 UDP `8444`, subscription HTTP `2096`.

## 1. Xray-native hysteria inbound (preferred over standalone hy2-server)

- Xray `26.3.27` serves Hysteria2 natively. Protocol and network are both **`hysteria`** (NOT `hysteria2`), with `hysteriaSettings: {version: 2, udpIdleTimeout: <sec>}`. Quick capability check on the server binary: `xray -test` passes and the binary contains `proxy/hysteria/server`.
- Server auth is read from **`settings.clients[].auth`** (verified by positive/negative password loopback test). Obfuscation goes in `streamSettings.finalmask.udp: [{"type": "salamander", "password": "<OBFS_PW>"}]`; TLS cert/key in `tlsSettings`; `alpn: ["h3"]`.
- 3x-ui 3.13 API (Bearer `XUI_API_TOKEN` from install env; base `http://127.0.0.1:<panel_port>/<webBasePath>`):
  - `POST /panel/api/inbounds/add`: `protocol='hysteria'`, `network='hysteria'`, `security='tls'`, `hysteriaSettings:{version:2}`, salamander finalmask, cert paths.
  - Inbound add/update hot-reloads Xray — the main Xray PID does not change and the VLESS TCP inbound stays up.
  - `POST /panel/api/clients/<CLIENT_EMAIL>/attach` `{"inboundIds":[<hy2_inbound_id>]}` to attach the existing client to the hy2 inbound too (uuid unchanged). Set the hy2 password with **flat JSON** `POST /panel/api/clients/update/<CLIENT_EMAIL>` — a nested `{"client": {...}}` body silently no-ops.
  - `POST /panel/api/hosts/add`: fields are `hosts: ["<VPS_IP>"]` (array), `alpn: ["h3"]` (`[]string`), `groupId` string; `allowInsecure: true`. This hosts row is what makes the native Clash subscription emit `skip-cert-verify: true` for the self-signed cert. Do NOT delete that row, and do NOT delete `/usr/local/hy2-server/` (the cert files there are still referenced).
- **Do not use externalLinks for this**: both `kind: link` and `kind: subscription` drop `skip-cert-verify` for self-signed hy2 (mihomo times out); subscription kind also injects `server: localhost` and a duplicate VLESS node. Cleared via `POST /panel/api/clients/<CLIENT_EMAIL>/externalLinks {"externalLinks": []}` → 0 rows.
- **Cutover from standalone hy2 binary to Xray on UDP 8444** (scripted, with auto-rollback):
  - Back up DB + config first (`/root/backups/before-cutover-*`).
  - Do NOT match `ss -lunp` output by the full process name — `ss` truncates names to 15 chars (`xray-linux-amd64` → `xray-linux-amd6`), which caused a false "xray not listening" verdict and a spurious rollback. Match prefix `xray` and wait for the old UDP socket to be released.
  - After success: `systemctl disable --now hy2-server` (keep files + unit for rollback); the legacy combined subscription helper on another TCP port (e.g. 2097) can stay active — its `hy2://` links still work against the Xray hysteria server (verified).
- **Acceptance**: an isolated `verge-mihomo.exe` instance loading the untouched native Clash subscription returns `-t` rc=0; per node `PUT /proxies/PROXY {"name": "<node>"}` + real HTTPS via the mixed port → exit `<VPS_IP>`. Both `hy2` and `vless` nodes pass.

## 2. Panel self-service subscriptions (3x-ui 3.13 UI labels, verified from embedded frontend JS)

- Inbound row menu: **「导出链接」 exports single-node share links** (`vless://`, `hysteria2://`) — NOT an HTTP subscription URL. **「订阅设置」** is the global Settings page (subscription service config), not a copy-link dialog. 「导出订阅链接」 returns the per-client general subscription URL (`subURI + subId`).
- **Clients page** is the self-service place:
  - Client detail/edit modal top info section lists link rows with badges: standard / `JSON` / **`CLASH` (`Clash / Mihomo`)**; each row has copy / download / QR buttons.
  - Bulk-select a client → top menu **「订阅链接」** modal → **「订阅 URL」** column = general subscription URL (+ copy).
  - Client QR modal (`二维码 — <email>`) lists tabs: subscription (+ JSON if enabled) and each node link (`vless`, `hysteria2`) with its own QR/link.
  - The edit modal's 「链接」 tab is only third-party external links — empty is normal, not the subscription entry.
- **Per-client bundle**: if the client is attached to both inbounds, EVERY subscription link includes BOTH nodes (`PROXY` = `[vless-node, hy2-node, DIRECT]`). Native order puts VLESS first — a newly imported Clash profile defaults to VLESS, so tell the user to click `hy2-node` in `PROXY` once (`store-selected` remembers).
- **Clash** → `subClashPath + subId` (always Clash YAML for any UA) or the general URL (Clash/mihomo UA auto-YAML). **Shadowrocket** → general **`subPath + subId`** only (base64 node links; verified `Shadowrocket/...` UA returns `vless://` + `hysteria2://...obfs=salamander&insecure=1`). Never send Shadowrocket the `CLASH` row / `subClashPath` link — it returns Clash YAML for every UA and Shadowrocket cannot parse it.

## 3. Windows TUN DNS leak — fix is in `<CV_DIR>/config.yaml`, never `DisableSmartNameResolution`

- Symptom: TUN is on and mihomo `nameserver` has only overseas DoH, yet the `bash.ws` leak test lists CN ISP resolvers next to US ones (answers actually used by Windows stay clean US IPv4).
- Root cause (verified 2027-01): Clash Verge Rev rebuilds the runtime `tun` block from **`<CV_DIR>/config.yaml`** (`tun.strict-route`, `tun.dns-hijack`), overriding the tun keys in `profiles/Merge.yaml` (only Merge-only keys like `route-exclude-address` survive). After a GUI relaunch the runtime can silently become `strict-route: false`, `dns-hijack: ['any:53']` — then DNS sent to the LAN router (`192.168.1.1` / `fe80::1`) is on-link via the physical NIC, bypasses TUN, and reaches CN resolvers.
- **Verified fix**:
  1. Backup `<CV_DIR>/config.yaml` (e.g. `config.yaml.bak-before-strictroute`).
  2. Set `tun.strict-route: true` and `tun.dns-hijack: ['any:53', 'tcp://any:53']` in `<CV_DIR>/config.yaml` (keep Merge `route-exclude-address: [<VPS_IP>/32]`).
  3. `taskkill /F /IM clash-verge.exe` then relaunch `clash-verge.exe` (the service restarts mihomo and rebuilds runtime).
  4. Confirm `<CV_DIR>/clash-verge.yaml` `tun` shows `strict-route: True` and both hijack entries → `bash.ws` leak test → **CN=0, all US** (verified two runs: 14 and 13 resolvers).
- **NEVER apply the `DisableSmartNameResolution=1` registry policy** (`HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient`): tried, failed, reverted. After the required reboot the leak still showed CN resolvers, AND Windows' single-adapter DNS choice sent AAAA via router/CN DNS (`chatgpt.com` AAAA poisoned to Facebook range `2a03:2880:...`; `api.ip.sb` got a real Cloudflare AAAA) → browsers switched to native IPv6 out China Telecom and bypassed TUN (Clash `ipv6: false` only means "Clash does not handle IPv6", NOT "IPv6 is blocked"; the VPS had no IPv6 egress). `Dnscache` cannot be stopped online (`net stop dnscache` → "service cannot accept stop"); rollback = delete the registry value, takes effect immediately.
- **Residual holes (do not change without explicit approval + rollback plan)**:
  - IPv6 default route still exists on the physical NIC — forcing `curl -6` can exit direct via China Telecom. System resolver normally returns no AAAA because mihomo `dns.ipv6: false` — keep that property intact.
  - Native/legacy subscriptions carry only `rules: ['MATCH,PROXY']`, so in "system proxy only, TUN off" mode CN traffic still traverses the proxy.

## 4. Verification snippets (bash.ws controlled pair)

- Generate a random `<id>`; run PowerShell from bash with single-quoted `-Command '...'` (double quotes let bash expand `$_`/`$var`).
- TUN-only probe: `Resolve-DnsName -Name 1.<id>.bash.ws -Type A -DnsOnly -Server 198.18.0.2` (mihomo TUN DNS) → should be US-only.
- Default probe: loop i=1..6 `Resolve-DnsName -Name i.<id>.bash.ws -Type A -DnsOnly`, then fetch `https://bash.ws/dnsleak/test/<id>?json` via `curl -x http://127.0.0.1:7897` and inspect `type=="dns"` entries' `country`. Post-fix expectation: CN=0, all US.
- Other checks: `chatgpt.com/cdn-cgi/trace` → `loc=US`; `api.ip.sb/ip` → `<VPS_IP>`; `test-ipv6.com` → "No IPv6 address detected" (No IPv6); `Resolve-DnsName chatgpt.com -Type A` → Cloudflare US IPs; `-Type AAAA` → empty.

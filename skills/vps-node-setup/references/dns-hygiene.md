# Non-Fake-IP, Unpolluted DNS & Detection-Page Diagnosis

Load when: user requests no fake-ip, reports empty/poisoned DNS, "DNS 未检出" on detection pages, or when switching between proxy nodes/protocols.

## 1. Recommended mihomo DNS block (`redir-host`, unpolluted)

Set in `<CV_DIR>/dns_config.yaml` and set `enable_dns_settings: true` in `verge.yaml` so Clash Verge applies it consistently. Keep `dns:` overrides in **one place** (global DNS settings) — do not stack conflicting `dns:` blocks in per-profile Merge files, which apply unexpectedly across profiles.

```yaml
dns:
  enable: true
  ipv6: false
  enhanced-mode: redir-host
  listen: 127.0.0.1:53
  prefer-h3: false
  respect-rules: true
  use-hosts: true
  use-system-hosts: true
  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  nameserver:
    - https://1.1.1.1/dns-query
    - https://dns.google/dns-query
    - https://8.8.8.8/dns-query
  proxy-server-nameserver:
    - 223.5.5.5
    - 119.29.29.29
```
- **`listen: 127.0.0.1:53` vs `:53`**: binding `:53` (`0.0.0.0` + `::`) exposes an unauthenticated DNS resolver on all LAN interfaces (and can collide with Internet Connection Sharing / other local DNS daemons on UDP 53). Prefer `127.0.0.1:53` (verified passing `verge-mihomo -t`); when TUN is enabled, mihomo's TUN `dns-hijack` still redirects system DNS queries into mihomo's internal DNS engine even with loopback listen. If startup logs show UDP 53 bind conflict, check `netstat -ano -p udp` for PID holding `:53` or omit `listen` to use TUN DNS hijack only.
- **Why `respect-rules: true` is mandatory here**: with `MATCH,PROXY` rules, DoH requests to `nameserver` go through `PROXY` and exit from VPS to public resolvers, returning clean unpolluted IPs. Setting `respect-rules: false` while keeping domestic DoH (`doh.pub`, `alidns`) in `nameserver` causes **DNS poisoning** on domains like `chatgpt.com` (resolves to Meta range e.g. `31.13.75.x` instead of Cloudflare `104.18.x.x`).
- **Why protocol switch keeps DNS behavior**: DNS resolution belongs to mihomo's `dns` module, independent of whether `PROXY` selects VLESS TCP or Hysteria2. DoH follows `PROXY` via `respect-rules: true` — switching `PROXY` group also switches which tunnel carries DNS. If Hysteria2 (UDP) is completely blocked on a network, DoH stalls too; switching back to VLESS TCP backup restores both node and DNS together.
- **DNS & detection validation**:
  - Active `<CV_DIR>/clash-verge.yaml` `dns.enhanced-mode` == `redir-host` (no `fake-ip`) and `dns.respect-rules` == `true`.
  - **Test mihomo's resolver explicitly** (works in both TUN on and system-proxy-only / TUN-off modes):
    - PowerShell `Resolve-DnsName chatgpt.com -Type A -Server 127.0.0.1` (requires `dns.listen` on `127.0.0.1:53` or `:53`). Specifying `-Server 127.0.0.1` forces the query to mihomo's local listener.
    - **Trap of bare `Resolve-DnsName chatgpt.com` (without `-Server`)**: Windows queries NIC-configured DNS. When **TUN is OFF** (and NIC DNS is router `192.168.x.1`), that queries router/ISP DNS directly and **never touches mihomo's `dns:` module** — so misconfigured mihomo DNS can falsely pass (or ISP poisoning falsely blame mihomo). Only treat bare `Resolve-DnsName` as mihomo's check when TUN is ON with active `dns-hijack` (or NIC DNS explicitly `127.0.0.1`).
    - mihomo pipe `GET /dns/query?` + `urlencode({'name': domain, 'type': 'A'})` via `pipe_request` (returns `Answer` type 1 records).
  - Expected result check: IPs are real public addresses — **not** `198.18.0.0/15` fake-ip and **not** known poisoned answers like Meta `31.13.x.x`. Do not hardcode only `104.18.x.x`/`172.64.x.x` — Cloudflare and other CDNs have many legitimate ranges; cross-check with DoH JSON answers for the same domain if unsure.

## 2. Diagnosing "DNS 未检出" (e.g. ping0 `/env`) with evidence

Never assert blindly either "your DNS is broken" or "the site is broken" — measure both.

1. **How ping0 `/env` DNS probe works**:
   - Browser issues concurrent `fetch`es to ~10 unique random subdomains `https://r-<random>.d.ping0.cc/probe?...` (random subdomains bypass DNS caches).
   - ping0's backend lists resolver IPs that reached its authoritative DNS; empty list renders `<div class="ed-row-fail-text">未检出</div>`.
   - Card itself still gets green ✓ and overall score `100 / 安全 / 异常 0` unless cross-checks `xc.dns_blackhole` or `xc.dns_ip_country` fail.
2. **Prove site-side vs client-side fault using DoH JSON `Status` codes**:
   - Query `https://cloudflare-dns.com/dns-query?name=d.ping0.cc&type=A`, `https://dns.google/resolve?name=d.ping0.cc&type=A` and domestic `https://doh.pub/dns-query?name=...&type=A` with header `accept: application/dns-json` (Cloudflare JSON API hostname `cloudflare-dns.com` verified returning HTTP 200 JSON with full TLS cert verification ON).
   - **NEVER pass `-k` (`--insecure`) or fall back to plaintext `http://` for DNS-pollution verification**: skipping TLS verification lets the exact on-path poisoner you are testing for forge `Status: 0` + fake `Answer` responses and pass your check! If direct DoH TLS fails (`curl --noproxy '*' ...` fails), record "direct DoH TLS unreachable" as the finding and run the DoH query **through the verified proxy** (`curl -x http://127.0.0.1:<mixed_port> ...`) instead of downgrading TLS security.
   - `Status`: `0` = NOERROR, `2` = SERVFAIL, `3` = NXDOMAIN. Test both direct (`--noproxy '*'`) and via proxy (`-x http://127.0.0.1:<mixed_port>`), and compare with main `ping0.cc` (`Status=0`). If `d.ping0.cc` (or its random probe subdomains) returns `Status=2` consistently across independent public resolvers while main domain and all client domains resolve fine, report evidence plainly (site-side authoritative DNS fault) and explain it does not affect real connectivity. Note `d.ping0.cc`'s root `A` record itself can legitimately change over time (`Status=0` vs `Status=2`) — rely on live cross-resolver comparison, never a hardcoded expected `Status` value.
3. **Headless browser trap (`browser_exec` uses HeadlessChrome)**:
   - ping0's IPv4/IPv6 cards depend on Cloudflare Turnstile captcha widget which stalls in headless mode → **both IPv4 and DNS cards show `未检出`** while MultiGeo and WebRTC show the real IP and score stays 100.
   - Never use headless `IPv4 未检出` as evidence that connection or system DNS is broken. Also note `TUN` or local mihomo listener makes `nslookup` show `Server: UnKnown Address: 198.18.0.2` (normal when mihomo listens on 53).
4. **Independent ground-truth DNS leak check (`bash.ws`)**:
   - Pick random 13-char `<id>`, resolve `1.<id>.bash.ws` … `6.<id>.bash.ws` (through system DNS or via mihomo `/dns/query?name=...&type=A`), then fetch `https://bash.ws/dnsleak/test/<id>?json` through proxy `7897`.
   - Check the **countries (`country`) of returned resolver `ip` entries**: all `us` (matching VPS country) means no domestic DNS leak. Note `bash.ws`'s generic conclusion string `"DNS may be leaking."` can trigger simply because resolvers span multiple ASNs (Cloudflare + Google + VPS) even when **all are US** — read resolver IPs/countries rather than the single warning label.
5. **Shadowrocket on iPhone**: uses remote resolution by default (no fake-ip unless user explicitly enables Fake-IP in Shadowrocket DNS settings). Tell user to keep Fake-IP off if they want clean real-IP checks.


## 3. Windows TUN DNS leak — runtime `strict-route` + `tcp://any:53` must live in `<CV_DIR>/config.yaml`; never `DisableSmartNameResolution`

- Symptom: TUN is on and mihomo `nameserver` has only overseas DoH, yet the `bash.ws` leak test lists CN ISP resolvers (~13) next to US ones, while answers Windows actually uses stay clean US IPv4.
- Root cause (verified 2027-01): Clash Verge Rev rebuilds runtime `tun` from **`<CV_DIR>/config.yaml`** (`tun.strict-route`, `tun.dns-hijack`) and overrides `profiles/Merge.yaml` tun keys (only Merge-only keys like `route-exclude-address` carry over). After a GUI relaunch runtime can silently be `strict-route: false`, `dns-hijack: ['any:53']` — DNS sent to the LAN router (`192.168.x.1` / `fe80::1`) is on-link via the physical NIC, bypasses TUN, and reaches CN resolvers.
- **Verified fix**: backup `<CV_DIR>/config.yaml` (`config.yaml.bak-before-strictroute`) → set `tun.strict-route: true`, `tun.dns-hijack: ['any:53', 'tcp://any:53']` → `taskkill /F /IM clash-verge.exe` + relaunch → confirm `<CV_DIR>/clash-verge.yaml` `tun` shows `strict-route: True` + both hijack entries → `bash.ws` test → **CN=0, all US** (14/13 resolvers, two runs); A records clean, AAAA empty; `test-ipv6.com` → "No IPv6 address detected".
- **NEVER apply `DisableSmartNameResolution=1`** (`HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient`): tried, failed, reverted. After the required reboot the leak persisted, and single-adapter DNS choice sent AAAA via router/CN DNS (`chatgpt.com` AAAA poisoned to `2a03:2880:...`, real AAAA for `api.ip.sb`) → browsers went native IPv6 out China Telecom, bypassing TUN (`ipv6: false` = Clash ignores IPv6, NOT blocks it; VPS had no IPv6 egress). `Dnscache` cannot be stopped online; rollback = delete the value (immediate).
- Residual (needs approval to change): IPv6 default route stays on physical NIC (`curl -6` can exit direct); system resolver returns no AAAA only because mihomo `dns.ipv6: false` — keep it. `MATCH,PROXY`-only subscriptions mean system-proxy-only (TUN off) CN traffic still uses the proxy.

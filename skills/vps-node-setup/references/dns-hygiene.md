# Non-Fake-IP, Unpolluted DNS & Detection-Page Diagnosis

Load when: user requests no fake-ip, reports empty/poisoned DNS, "DNS 未检出" on detection pages, or when switching between proxy nodes/protocols.

## 1. Recommended mihomo DNS block (`redir-host`, unpolluted)

Set in `<CV_DIR>/dns_config.yaml` and set `enable_dns_settings: true` in `verge.yaml` so Clash Verge applies it consistently. Keep `dns:` overrides in **one place** (global DNS settings) — do not stack conflicting `dns:` blocks in per-profile Merge files, which apply unexpectedly across profiles.

```yaml
dns:
  enable: true
  ipv6: false
  enhanced-mode: redir-host
  listen: :53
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
- **Why `respect-rules: true` is mandatory here**: with `MATCH,PROXY` rules, DoH requests to `nameserver` go through `PROXY` and exit from VPS to public resolvers, returning clean unpolluted IPs. Setting `respect-rules: false` while keeping domestic DoH (`doh.pub`, `alidns`) in `nameserver` causes **DNS poisoning** on domains like `chatgpt.com` (resolves to Meta range e.g. `31.13.75.x` instead of Cloudflare `104.18.x.x`).
- **Why protocol switch keeps DNS behavior**: DNS resolution belongs to mihomo's `dns` module, independent of whether `PROXY` selects VLESS TCP or Hysteria2. DoH follows `PROXY` via `respect-rules: true` — switching `PROXY` group also switches which tunnel carries DNS. If Hysteria2 (UDP) is completely blocked on a network, DoH stalls too; switching back to VLESS TCP backup restores both node and DNS together.
- **DNS & detection validation**:
  - Active `<CV_DIR>/clash-verge.yaml` `dns.enhanced-mode` == `redir-host` (no `fake-ip`).
  - PowerShell `Resolve-DnsName chatgpt.com -Type A` returns real public IPs (e.g. `104.18.x.x`, `172.64.x.x`), never `198.18.x.x` (fake-ip) or `31.13.x.x` (poisoned).
  - mihomo pipe `GET /dns/query?name=chatgpt.com&type=A` returns `Answer` type 1 records.

## 2. Diagnosing "DNS 未检出" (e.g. ping0 `/env`) with evidence

Never assert blindly either "your DNS is broken" or "the site is broken" — measure both.

1. **How ping0 `/env` DNS probe works**:
   - Browser issues concurrent `fetch`es to ~10 unique random subdomains `https://r-<random>.d.ping0.cc/probe?...` (random subdomains bypass DNS caches).
   - ping0's backend lists resolver IPs that reached its authoritative DNS; empty list renders `<div class="ed-row-fail-text">未检出</div>`.
   - Card itself still gets green ✓ and overall score `100 / 安全 / 异常 0` unless cross-checks `xc.dns_blackhole` or `xc.dns_ip_country` fail.
2. **Prove site-side vs client-side fault using DoH JSON `Status` codes**:
   - Query `https://1.1.1.1/dns-query?name=d.ping0.cc&type=A` and `https://dns.google/resolve?name=d.ping0.cc&type=A` (and domestic `https://doh.pub/dns-query?name=...&type=A`) with header `accept: application/dns-json` (`-k` or curl HTTP if direct TLS blocked).
   - `Status`: `0` = NOERROR, `2` = SERVFAIL, `3` = NXDOMAIN. Test both direct (`--noproxy '*'`) and via proxy (`-x http://127.0.0.1:7897`), and compare with main `ping0.cc` (`Status=0`). If `d.ping0.cc` returns `Status=2` while main domain and all client domains resolve fine, report evidence plainly (ping0's test DNS fault) and explain it does not affect real connectivity.
3. **Headless browser trap (`browser_exec` uses HeadlessChrome)**:
   - ping0's IPv4/IPv6 cards depend on Cloudflare Turnstile captcha widget which stalls in headless mode → **both IPv4 and DNS cards show `未检出`** while MultiGeo and WebRTC show the real IP and score stays 100.
   - Never use headless `IPv4 未检出` as evidence that connection or system DNS is broken. Also note `TUN` or local mihomo listener makes `nslookup` show `Server: UnKnown Address: 198.18.0.2` (normal when mihomo listens on 53).
4. **Independent ground-truth DNS leak check (`bash.ws`)**:
   - Pick random 13-char `<id>`, resolve `1.<id>.bash.ws` … `6.<id>.bash.ws` (through system DNS or via mihomo `/dns/query?name=...&type=A`), then fetch `https://bash.ws/dnsleak/test/<id>?json` through proxy `7897`.
   - Check the **countries (`country`) of returned resolver `ip` entries**: all `us` (matching VPS country) means no domestic DNS leak. Note `bash.ws`'s generic conclusion string `"DNS may be leaking."` can trigger simply because resolvers span multiple ASNs (Cloudflare + Google + VPS) even when **all are US** — read resolver IPs/countries rather than the single warning label.
5. **Shadowrocket on iPhone**: uses remote resolution by default (no fake-ip unless user explicitly enables Fake-IP in Shadowrocket DNS settings). Tell user to keep Fake-IP off if they want clean real-IP checks.

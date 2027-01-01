# Cross-Border Speed Diagnosis, Benchmark Traps & Hysteria2 Acceleration

Load when: VPS local speed is high (~280 Mbps) but client single-thread speed is slow (~8 Mbps or fluctuating), upload is slow, or user wants higher throughput without changing IP.

## 1. Benchmark methodology — traps that produce fake results

Avoid all of these before trusting any speed number:
1. **TUN nesting trap (biggest)**: when PC Clash TUN is ON, a separate test process (`verge-mihomo` or `curl`/`ssh` to VPS IP) gets captured by main TUN and proxied through main tunnel — producing UDP-over-TCP or proxy-inside-proxy results. Always bypass TUN for native link tests:
   - Bind `curl` to physical LAN IP: `curl --noproxy '*' --interface <LAN_IP> ...`;
   - Or set `interface-name: "<物理网卡名>"` in temp mihomo YAML (resolve adapter name via PowerShell Base64 UTF-8, see `clash-verge-windows.md` §3);
   - Or add `<VPS_IP>/32` to `tun.route-exclude-address` so all traffic to VPS IP bypasses TUN permanently.
2. **Loopback target trap**: do not test `http://127.0.0.1:<port>/` through mihomo HTTP proxy — mihomo handles loopback destinations specially and `CONNECT` can time out or loop. Use real external URLs or VPS non-loopback IP.
3. **CLI payload trap**: never pass MB-sized strings as args (`--data-binary 'xxxx...'`) — Windows fails `WinError 206`. Write payload to temp file and pass `--data-binary @<path>`.
4. **Server/measurement traps**: single-threaded HTTP servers serialize concurrent clients; `curl` `%{speed_upload}` on buffered sockets without server consumption can mislead. Always verify `http_code == 200` and measure real `%{size_download}` over wall time with multiple runs.
5. **Shared `-d` cache lock**: reuse of temp mihomo `-d` dir across runs corrupts results — fresh `-d` per run.

### Reliable external test endpoints (verify HTTP 200 first — many CDN paths 403/404)
- Download: `https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb` (large 200 response; run with `-o NUL -w '%{http_code} %{speed_download}' --max-time 10`).
- Upload: `https://speed.cloudflare.com/__up` with `-X POST -H "Content-Type: application/octet-stream" --data-binary "@<10mb_temp_file>" -o NUL -w '%{http_code} %{speed_upload}'` (HTTP 200; curl defaults POST Content-Type to form-urlencoded unless header is set; use `-o NUL` on Windows, `-o /dev/null` on POSIX).
- Measure **1-flow (3 runs — cross-Pacific loss causes wide variance & occasional 10s timeouts), 4-flow and 8-flow concurrent sums**, for both download and upload.

### Return route diagnosis from VPS back to home WAN
- Get home WAN IP behind TUN via `curl --noproxy '*' --interface <LAN_IP> https://myip.ipip.net` (China endpoint) from PC.
- On VPS run `mtr -4 -r -n -c 10 <HOME_IP>` — check `command -v mtr tracepath` first (`tracepath` from `iputils-tracepath` is often NOT preinstalled on minimal Ubuntu images). If a tool is missing, **do not `apt install` without explicit user approval**: use available `mtr` or `ping -c 10 <HOME_IP>` and note missing optional tools.
- Interpret: `??? 100%` hops are routers filtering ICMP (normal, not loss). Focus on responding backbone border hops and latency jumps (e.g. public transit AS4837 `219.158.x.x` handing off to Telecom 163 `202.97.x.x` with cross-network loss and ~175ms RTT explains single-TCP congestion-window collapse).

## 2. What helps vs what does not (benchmarked, not guesswork)

### Does NOT give real gain (do not waste cycles repeating)
- **TCP buffer bumps** (`rmem_max`/`wmem_max` 4MB→32MB in a dedicated file such as `/etc/sysctl.d/99-bbr-buffers.conf` applied with `sysctl -p /etc/sysctl.d/99-bbr-buffers.conf` — avoid global `sysctl --system` which re-applies every system sysctl file and can overwrite unrelated services' settings; sysctl changes are state-changing actions requiring user approval): single-flow TCP stays governed by RTT and loss, not socket buffer ceiling. Harmless to keep; BBR+fq already enabled by default.
- **Port 443 vs port 8443**: no stable difference — both fluctuate with cross-Pacific congestion; random variation misleads single samples.
- **Enabling `mux` (smux / h2mux multiplexing)** in mihomo: packs flows into one TCP connection → inherits single-flow bottleneck. Keep `mux` OFF.
- **Wi-Fi + Ethernet aggregation on the same home router**: shares one broadband WAN/IP, cannot add cross-Pacific capacity, and packet reordering hurts TCP. Only genuinely separate ISPs (broadband + 5G hotspot) can aggregate — and IP hopping harms AI account safety unless fronted by a fixed relay IP.

### Real gains (verified)
1. **Fix TUN self-capture first** (`tun.route-exclude-address` for VPS `/32`, see `clash-verge-windows.md` §4). Without this, Hysteria2 UDP gets captured into TCP tunnel and performs terribly.
2. **Add Hysteria2 (UDP/QUIC) alongside VLESS TCP on the SAME VPS IP**: bypasses cross-Pacific TCP loss/congestion collapse. On congested China Telecom public-transit route, Hysteria2 lifted 1-flow DL from ~8 Mbps (and TCP collapsing to 1–3 Mbps) to **~73 Mbps single-flow** (**175–187 Mbps** on 4 flows) and UL from ~12–22 Mbps to **~35–38 Mbps**, with IP unchanged and AI access unaffected. Switching back to TCP is one click in group if UDP is restricted.

## 3. Deploying standalone Hysteria2 alongside 3x-ui (non-invasive, IP unchanged)

Keep existing VLESS TCP on 8443 untouched. **2027-01 update — preferred path:** Xray 26.3.27 serves Hysteria2 natively (`protocol: hysteria`, `network: hysteria`, `hysteriaSettings.version: 2`) as a 3x-ui inbound; it is visible in the panel, hot-reloads without killing VLESS, and feeds the native subscription (with `hosts.allowInsecure` for self-signed certs). See `native-hysteria2-and-tun-dns.md` §1–§2. The standalone **official binary** recipe below remains the fallback (older Xray cores / rollback).

### Server setup (Ubuntu, root)
1. Download latest official `apernet/hysteria` release binary `hysteria-linux-amd64` to `/usr/local/hy2-server/hysteria`, `chmod 755`.
2. Generate 10-year self-signed cert with SAN (bare IP has no Let's Encrypt domain; include SAN for modern TLS SNI matching even alongside `skip-cert-verify`): `openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 3650 -subj '/CN=www.bing.com' -addext 'subjectAltName=DNS:www.bing.com'` (`chmod 600 key.pem`, run inside `/usr/local/hy2-server` or adjust paths to match config).
3. Write `/usr/local/hy2-server/config.yaml` (`chmod 600`, random strong `auth_pw` and `obfs_pw`):
```yaml
listen: :8444
tls:
  cert: /usr/local/hy2-server/cert.pem
  key: /usr/local/hy2-server/key.pem
obfs:
  type: salamander
  salamander:
    password: <OBFS_PASSWORD>
auth:
  type: password
  password: <AUTH_PASSWORD>
ignoreClientBandwidth: true
quic:
  initStreamReceiveWindow: 8388608
  maxStreamReceiveWindow: 8388608
  initConnReceiveWindow: 20971520
  maxConnReceiveWindow: 20971520
  maxIdleTimeout: 30s
```
- **Config syntax trap**: for `auth.type: password`, `password` must be a **single scalar string**, NOT a YAML list (`- pw` causes FATAL `'auth.password' expected type 'string'`). Lists/maps belong to other auth modes (`userpass`).
- **Bandwidth & congestion semantics (per official Hysteria 2 docs — do not mix up direction)**:
  - Server `bandwidth.up` is **server uplink (server → client = client download)**, and server `bandwidth.down` is client upload.
  - Server `bandwidth` values only apply to **Brutal** congestion control and **have no effect on BBR/Reno**.
  - `ignoreClientBandwidth: true` makes **both sides ignore client `bandwidth` hints** and use their local non-Brutal congestion controller (`congestion.type`, default `bbr` — BBR runs dynamically with no fixed-rate cap). Because server `bandwidth` only applies to Brutal, omit the `bandwidth` block here rather than leaving dead config.
  - **`quic.keepAlivePeriod` is client-only**: verified in official `app/cmd/server.go` `serverConfigQUIC` struct (only window sizes, `maxIdleTimeout`, `maxIncomingStreams`, `disablePathMTUDiscovery`, `disableStatelessReset` exist). Putting it in server YAML does not error, it is **silently ignored** — never include it in server config.
  - Alternative **Brutal mode** (fixed-rate aggressive pacing): omit `ignoreClientBandwidth` on server, and set `bandwidth: {up: <ul>, down: <dl>}` on client (e.g. `up: 50 mbps, down: 150 mbps`) so negotiation uses `min(client, server)` cap. Warning: setting Brutal bandwidth **above physical cross-Pacific capacity backfires** into self-induced congestion and disconnects — start conservative and step up by measurement.
- Create systemd unit `hy2-server.service` (`ExecStart=/usr/local/hy2-server/hysteria server -c /usr/local/hy2-server/config.yaml`, `Restart=always`, `LimitNOFILE=1048576`), `systemctl daemon-reload && systemctl enable --now hy2-server`. Check `systemctl is-active` and `ss -ulnp` for UDP 8444. Verify UDP 8444 is allowed by provider cloud firewall (test from client).

### Client (mihomo / Clash Verge) proxy entry
```yaml
- name: hy2-node
  type: hysteria2
  server: <VPS_IP>
  port: 8444
  password: <AUTH_PASSWORD>
  sni: www.bing.com
  skip-cert-verify: true
  obfs: salamander
  obfs-password: <OBFS_PASSWORD>
```
Group `PROXY` (`select`): put `hy2-node` first and `vless-tcp-backup` second. Keep VLESS TCP node in group as fallback for UDP-restricted networks. **Never switch the main Clash subscription URL away from native 3x-ui unless delivering this separate bundle** — note (2027-01) a native 3x-ui subscription CAN now include the Hysteria2 node when a native `hysteria` inbound is attached to the client (prefer that, see `native-hysteria2-and-tun-dns.md`).

### Delivering Hysteria2 to Shadowrocket / phones (choice tradeoff)
- If user strictly wants **3x-ui native** subscription links only: with Xray 26.3.27 add a native `hysteria` inbound and attach the client (native sub then carries both nodes, `PROXY` defaults to VLESS so click hy2 once); only on older Xray cores tell the user native backend cannot serve Hysteria2 — do not mix silently.
- If user wants the Hysteria2+TCP bundle in one subscription: a tiny static HTTP service on a separate TCP port (with random unguessable path token, root-only file storage, systemd auto-start) can return:
  - Clash YAML (with both `hy2` and `vless` entries) when `User-Agent` contains `clash`/`mihomo`/`stash`/`verge`;
  - base64 of `hy2_uri(...)` output plus existing `vless://` link for Shadowrocket/other UAs. Build `hy2://` URIs with `urllib.parse.quote(..., safe='')` (NOT `quote_plus` or default `urlencode` — spaces become `+` and raw `+` decodes to space, causing auth timeout on strong random passwords!):

```python
import ipaddress, urllib.parse

def hy2_uri(auth_pw, obfs_pw, host, port=8444, name='hy2-name', sni='www.bing.com', insecure=1):
    try:
        if ipaddress.ip_address(host).version == 6:
            host_part = f'[{host}]'
        else:
            host_part = host
    except ValueError:
        host_part = host
    q = urllib.parse.urlencode(
        {'obfs': 'salamander', 'obfs-password': obfs_pw, 'sni': sni, 'insecure': str(insecure)},
        quote_via=urllib.parse.quote, safe='',
    )
    return f"hy2://{urllib.parse.quote(auth_pw, safe='')}@{host_part}:{int(port)}/?{q}#{urllib.parse.quote(name, safe='')}"
```
  Verify round-trip in Python (`parts = urllib.parse.urlsplit(uri)` → `urllib.parse.unquote(parts.username) == auth_pw` and `urllib.parse.parse_qs(parts.query)['obfs-password'][0] == obfs_pw`) especially when passwords contain `+`, space, `%`, `#`, or `@`.
- On iPhone Shadowrocket: import that subscription URL, select the `hy2` node (`Allow Insecure` must be on — `insecure=1` sets it). Test first on Wi-Fi; cellular 4G/5G carrier UDP policies vary. DNS has no fake-ip issue when client `redir-host` / remote resolution is used.

### Documentation & rollback hygiene
- Record non-secret config locations, service names, ports and benchmark numbers in local handbook (never write real passwords/auth tokens into handbook or skill).
- Remove all benchmark scripts, certs, temp xray/hy2 binaries from `/tmp` and temp test directories from PC after testing. Confirm `ss -tlnp` / `ss -ulnp` only show production listeners.

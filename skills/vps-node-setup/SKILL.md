---
name: vps-node-setup
description: Use for 3x-ui, REALITY, Hysteria2, Clash node setup.
---

# VPS Node Setup, Subscriptions & Speed Engineering

Use for VPS proxy provisioning, 3x-ui administration, VLESS REALITY + Hysteria2, Windows Clash Verge Rev automation, iPhone/Android Shadowrocket & Clash subscriptions, MLKEM handshake failures, DNS issues, and cross-border speed optimization.

## Hard Boundaries & User Preferences

1. **Secrets hygiene**:
   - Never read browser-saved passwords, private key files, or hunt for secrets on disk.
   - Do not print UUIDs, passwords, subscription tokens, panel `webBasePath`, TOTP secrets, or private keys into chat, handbooks, memory, or public repos.
   - When the user **explicitly asks** for their own panel URL/password or subscription link in chat, provide them (user instruction overrides default non-printing), and see `references/3xui-and-subscriptions.md` §5 for avoiding output-redaction mangling.
   - Never use online QR-code generator websites for subscription URLs (would leak secret paths). Generate offline with Python `qrcode` (no new install if absent unless approved).
2. **Never push personal environment data to git / public repos**: replace all real VPS/home IPs, subscription tokens, passwords, usernames, and local username paths with placeholders before publishing.
3. **Prefer native features; do not over-engineer delivery**: when user asks for Clash/Shadowrocket subscription links or QRs, use **3x-ui native subscription URLs** and offline QR codes of those URLs. Do not invent temporary web pages or conversion scripts unless the user explicitly wants non-native composite bundles. (2027-01 update: 3x-ui's Xray 26.3.27 DOES serve Hysteria2 natively through a `hysteria` inbound — prefer that; see `references/native-hysteria2-and-tun-dns.md`. Do not use `externalLinks` for self-signed hy2: it drops `skip-cert-verify`.)
4. **Verify live state before claiming anything**: never assume which Clash profile is active, which node is selected, or whether TUN/system proxy is on. Read `profiles.yaml` `current`, runtime `clash-verge.yaml`, and mihomo pipe API live. Do not flip the user's system-proxy or TUN toggles unless requested.
5. **先验后写（Verify before write / side effects last）**: run config tests and temporary-port trials before touching production binaries/configs. Keep backups before replacing files. Clean up all temporary test services, ports, and secret-bearing temp directories when finished.
6. **Distinguish evidence from page labels**: never blame an external detection site or the user without evidence, and never claim a user's network is broken from a single card label. Cross-check with independent ground truth (DoH `Status` codes, resolver leak tests, exit IP).

## Master Decision Tree

- **User asks for native Clash + Shadowrocket links/QRs** → `references/3xui-and-subscriptions.md` §1 (Clash gets `subClashPath` URL, Shadowrocket gets `subPath` URL; QRs encode the URL string).
- **Phone imports subscription but has no internet** → `references/3xui-and-subscriptions.md` §1 (Traps & phone selection pitfalls; §2 is only Shadowrocket-specific notes) + `references/xray-compatibility.md` §1:
  1. Check subscription body is real Clash YAML (`proxies:`/`rules:`), not base64 (`okhttp` UA trap).
  2. Check group `PROXY` isn't stuck on cached `DIRECT`.
  3. Check server Xray version MLKEM requirement vs phone client support.
- **PC Clash must be switched programmatically on Windows (service mode)** → `references/clash-verge-windows.md` §1–§3.
- **REALITY handshake fails (`REALITY authentication failed`) or need broad phone compatibility** → `references/xray-compatibility.md` (Xray `v26.10+` MLKEM issue; verified dual-mode core swap procedure).
- **DNS shows fake IPs, poisoned results, empty list, or "DNS 未检出"** → `references/dns-hygiene.md`.
- **TUN on but DNS leak test still lists CN resolvers, or IPv6 bypass** → `references/native-hysteria2-and-tun-dns.md` §3 (runtime `tun.strict-route: true` + `dns-hijack: ['any:53','tcp://any:53']` must be set in `<CV_DIR>/config.yaml` — Merge.yaml tun keys get overridden; never `DisableSmartNameResolution`).
- **Wants Hysteria2 inside the 3x-ui panel / a native subscription carrying hy2 + VLESS / Shadowrocket link** → `references/native-hysteria2-and-tun-dns.md` §1–§2.
- **Slow download/upload (VPS local fast, cross-Pacific single stream ~8 Mbps)** → `references/speed-and-hysteria2.md` (check **TUN self-capture loop** first; Hysteria2 companion node delivers large gains without changing IP).
- **Password change / login verification on 3x-ui** → `references/3xui-and-subscriptions.md` §3–§5.

## Golden Quick Checks (Local Bash/Python on Windows)

- **Hermes Python YAML import**: Hermes's bundled Python environment provides `hermes_yaml` (ruamel-based) and **not `import yaml`** (`import yaml` raises `ModuleNotFoundError`). Use `from hermes_yaml import YAML, safe_load, safe_dump` (use `YAML(typ='rt')` with `allow_unicode = True` to preserve comments/formatting when editing existing files).
- Clash config dir convention in docs: `<CV_DIR>` = `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev`.
- Never run `pkill -f <pattern>` where `<pattern>` appears literally in the same `bash -c` command (kills own shell). Use bracket pattern `pkill -f '[x]pattern'` or match `/proc/<pid>/exe` links.
- Never pass multi-MB payloads as command-line arguments on Windows (`WinError 206`); write to a temp file and pass `@<file>`.

# 交接文档 · VPS Hysteria2 原生入站 + Windows TUN DNS 修复（2027-01-01 收口）

脱敏版（占位符 `<VPS_IP>`、`<CV_DIR>`、`<CLIENT_EMAIL>`、`<HOME>`）。非涉密；真实凭据只存本机受限文件。

## 1. 本次会话做了什么

1. **把 Hysteria2 从独立进程迁移为 3x-ui 原生入站**（面板里直接可见、可自助订阅）：
   - 入站 1 `vless` TCP 8443（REALITY，不变）；入站 2 `hysteria` UDP 8444（`protocol: hysteria` + `hysteriaSettings.version: 2`，Xray 26.3.27 热加载，主 Xray PID 不变）。
   - 同一客户端 `<CLIENT_EMAIL>` 通过 `clients/attach` 同时绑定入站 `[1,2]`；其原生 Clash 订阅一条 URL 同时下发 `vless`（备用）+ `hysteria2` 两节点。
   - 自签证书兼容：`hosts` 表为该入站加一行 `allowInsecure: true`（`hosts: ['<VPS_IP>']`, `alpn: ['h3']`），原生 Clash 订阅自动输出 `skip-cert-verify: true`。该行与 `/usr/local/hy2-server/`（证书被引用）不可删。
   - 旧独立 `hy2-server.service` 设为 `inactive + disabled`（二进制/配置/unit 保留作回滚）；旧合并订阅（2097）保持启用且实测仍可用。
   - `externalLinks` 路线弃用（`kind: link`/`kind: subscription` 均丢 `skip-cert-verify`，后者还带 `server: localhost` + 重复 vless），已清空。
2. **面板自助入口与手机端**：
   - 客户端页 `<CLIENT_EMAIL>` 信息区 `CLASH` 徽标行 = Clash 订阅；勾选 →「订阅链接」弹窗「订阅 URL」= 通用订阅；客户端二维码弹窗含订阅 + 各单节点（vless / hysteria2）链接与二维码。
   - 入站页「导出链接」= 单节点分享链接（不是订阅 URL）；「订阅设置」是全局设置页。
   - Shadowrocket 用通用 `subPath` 链接（UA 实测返回 base64 `vless://` + `hysteria2://`，带 `insecure=1`、`obfs=salamander`）；不能给 `CLASH` 行（返回 YAML 解析不了）。
   - 新导入原生 Clash 订阅默认选 VLESS（`PROXY` 组第一位），需手动点 `hysteria2` 节点一次。
3. **本机 Clash Verge DNS 泄漏最终修复**：
   - 根因：`profiles/Merge.yaml` 的 `tun.strict-route` / `dns-hijack` 被 `<CV_DIR>/config.yaml` 的基础 `tun` 覆盖 → 重启后运行时 `strict-route: false`、`dns-hijack: ['any:53']` → 路由器 `192.168.1.1`/`fe80::1` 的 DNS 查询绕过 TUN → 泄漏测试出现 ~13 个 CN 解析器。
   - 修复：备份 `config.yaml` → 设 `tun.strict-route: true`、`tun.dns-hijack: ['any:53', 'tcp://any:53']` → `taskkill /F /IM clash-verge.exe` 后重启 → 运行时确认 `strict-route: True` + 两条 hijack。
   - 复测：bash.ws ×2 → **CN=0 全 US**；A 记录干净（Cloudflare/Google/Anthropic US）；AAAA 全空；浏览器 `api.ip.sb` = `<VPS_IP>`、`chatgpt.com/cdn-cgi/trace` `loc=US`、`test-ipv6.com` 无 IPv6；路由器/百度 HTTP 200。
4. **失败尝试（已回滚，永久禁试）**：`DisableSmartNameResolution=1` 注册表策略（详见 §3）。

## 2. 当前状态（交接事实，2027-01-01）

- VPS：`x-ui` active（Xray 监听 TCP 8443 + UDP 8444）；`hy2-server` inactive+disabled（文件保留）；旧合并订阅服务（TCP 2097）active；回滚备份 `/root/backups/before-cutover-*`。
- 面板：入站 1 VLESS 8443 + 入站 2 hysteria 8444；`hosts` 有 `allowInsecure` 行；`<CLIENT_EMAIL>` 绑 `[1,2]`、externalLinks 0 条。
- 本机：Clash Verge 运行中，`<CV_DIR>/config.yaml` 的 `tun.strict-route: true` + `dns-hijack` 含 `tcp://any:53`；运行时 `clash-verge.yaml` 已确认；`DisableSmartNameResolution` 已删除；系统解析只返回 IPv4。
- 台账：本机 `tasks/vps-hy2-dns-handoff-20270101/`（STATE 七段）；手册 10.9/10.10 节；PITFALLS 4 条 + DECISIONS 2027-01-01 条目。

## 3. 踩过的坑（禁试清单）

1. 不要用 `externalLinks` 给自签 hy2 做订阅（丢 `skip-cert-verify`）。
2. Xray 原生 Hysteria2 协议名是 `hysteria` 不是 `hysteria2`；认证在 `settings.clients[].auth`；`clients/update` 用平铺 JSON（嵌套静默无效）；`hosts/add` 的 `hosts`/`alpn` 是数组、`groupId` 要字符串。
3. `ss -lunp` 进程名 15 字符截断（`xray-linux-amd6`），切 8444 的脚本不要用全名匹配（用 `xray` 前缀并等旧 socket 释放）。
4. 面板「导出链接」不是订阅 URL；「订阅设置」是全局设置页；给 Shadowrocket 的必须是通用 `subPath` 链接。
5. 不要只改 `profiles/Merge.yaml` 的 `tun.strict-route` / `dns-hijack`：会被 `config.yaml` 覆盖；改完必须强杀重启 Clash Verge 并核对运行时 + bash.ws CN=0。
6. 不要用 `DisableSmartNameResolution=1` 注册表法：重启后既没修好泄漏，还让 AAAA 走路由器 CN DNS（污染/真实 v6）→ 浏览器走 IPv6 直连绕过 TUN；且 `Dnscache` 无法在线重启。已删除回滚。
7. 本机未获批不动的遗留：IPv6 直连旁路（`curl -6` 可直连）、仅系统代理(TUN 关)时 `MATCH,PROXY` 下 CN 流量仍走代理。

# 和公司或学校网络放在一起

下文命令都在技能根目录执行。这里不针对某一家单位的产品。单位下发的安全组件保持原样：不关闭，不绕过。

用到这一页时再看。第 1 层已经能用，而这台机器还要连公司或学校 VPN，或者要访问内网。

## 进入前只确认这些

- 哪些域名必须直连。向用户要域名，不要猜，也不要把真实内部域名写进仓库。文档里用 `corp.example.com` 这种占位。
- 是否允许为个别域名写 `/etc/resolver`。这需要管理员权限。不允许就只做 bypass 和 DIRECT。

VPN 客户端和 MDM 保持启用。

## 目标

连上 VPN 后内网仍可用，你点名的 AI 服务仍走 `AI-EXIT`，单位域名不进代理。断开 VPN 之后，内部应用也不要被系统代理带走。

## 步骤

1. 在扩展脚本的 `COMPANY_DOMAINS` 里写上单位域名，并填好 `COMPANY_DNS`。解析地址换成你的网络里真正该用的，例如系统 DNS、单位内网 DNS、`1.1.1.1`、`8.8.8.8` 或 `223.5.5.5`。不要留着 `REPLACE_ME_DNS`，否则脚本拒绝加载。
2. VPN 网关域名也走 `DIRECT`。在系统代理 bypass 里加上这些单位域名。bypass 只在 Clash Verge 界面里改。
3. 先开 Clash，再连 VPN。若连上后特别慢：断开 VPN 再连一次。不要关闭 Clash 的 TUN 来迁就 VPN，也不要关闭 VPN。
4. 断开 VPN 之后如果内部即时通讯打不开，看下一节。
5. `[Agent需确认]` 仅当公网能看见的单位域名被 VPN 推来的 DNS 解析成 SERVFAIL 时，才添加分流解析。先备份 `/etc/resolver`（见诊断文档）。文件名用该域名，内容是一台能解析它的服务器：

```bash
sudo tee "/etc/resolver/corp.example.com" <<'EOF'
nameserver 192.0.2.53
EOF
```

把域名和地址换成你的。`192.0.2.53` 只是文档占位，不能真用。

6. Tailscale 若没安装，跳过。`[Agent需确认]` 已安装且用户同意时，再改设置：不要让它接管系统 DNS，也不要使用 exit node。

```bash
tailscale set --accept-dns=false --exit-node=
tailscale debug prefs
```

只看 `CorpDNS` 是否为 false、ExitNode 是否为空。不要把 `tailscale status` 全文贴到聊天，里面有网络里其他设备的信息。App 版命令可能在 `/Applications/Tailscale.app/Contents/MacOS/Tailscale`。不同安装方式的差异还没逐一写完。

## 断开 VPN 之后

有的机器在断开单位 VPN 后，隧道路由还留着。内部即时通讯如果仍走系统代理，会连不上内部地址。

处理：

1. 向用户要这个应用用到的内部域名。
2. 把这些域名放进系统代理 bypass，并在规则里使用 `DIRECT`。bypass 在客户端界面里改。
3. 完全退出该应用，再重新打开，让它重新读代理设置。
4. 单位的 VPN 客户端、DNS 安全组件和 MDM 保持启用。不要为了这个应用关掉它们，也不要关掉 TUN。

## 验证

- pass：内网站点或内网名字能打开；`./scripts/net-check.sh` 没有新增 FAIL；你点名的单位域名出现在 bypass 列表里。断开 VPN 后，内部即时通讯在重新打开之后能用，单位安全组件仍在。

```bash
networksetup -getproxybypassdomains "这里换成 network_service"
dig corp.example.com
scutil --dns
```

`dig` 有你预期的记录，并且 `scutil --dns` 能看到对应的 resolver 文件，分流解析才算 pass。没写 `/etc/resolver` 时，不要用这一条判定失败。

- fail：内网完全不可用，或 AI 探测没有响应，或为了恢复应用而关闭了单位安全组件。慢，但内网和探测都正常，先按「断开 VPN 再连一次」处理，不要扩大改动。

## 常见坑

- 只改了 `verge.yaml` 里的 bypass，界面没改，系统代理绕过名单不变。
- 改了 bypass 但没有重新打开内部应用，应用还拿着旧的代理。
- 单位的 DNS 安全扩展会拦截系统 DNS，也可能覆盖 `/etc/resolver`。这是策略，不修、不绕。它不影响你已经交给 Clash 的那部分出口。
- `systemextensionsctl list` 里旧实例显示等待重启后卸载，是系统的正常状态，不要手动去删扩展。

## dns-guard 默认关闭

Clash Verge 开着 TUN、enhanced-mode 为 fake-ip，并且 dns-hijack 包含 `any:53` 时，客户端自己会写系统 DNS。`scripts/dns-guard.sh` 也会写同一块网卡的 DNS。两边轮流改，解析会时通时断。

这是第 1 层的标准配法。这种配法下 dns-guard 保持关闭，系统 DNS 不要去改。系统里出现公共解析器（例如 `114.114.114.114`）可以是客户端的占位，见 [05-leak-checks.md](05-leak-checks.md)。

下面的命令只留给一种窄情况：没有开 TUN，单位 VPN 反复改写 DNS，该解析的名字因此失败，并且用户明确同意改回去。它会影响这块网卡上的所有程序，也可能和 VPN、描述文件来回覆盖。单位要求必须用他们的解析器时，不要用。

使用前：

1. `NETWORK_SERVICE` 用 probe 的 `network_service`。先看 `--status`。
2. `[Agent需确认]` 在 DNS 仍正确时先备份，再写入。占位符没替换时脚本拒绝修改。

```bash
NETWORK_SERVICE='无线局域网' ./scripts/dns-guard.sh --status
NETWORK_SERVICE='无线局域网' ./scripts/dns-guard.sh --backup-only
NETWORK_SERVICE='无线局域网' DNS_SERVERS='1.1.1.1 8.8.8.8' ./scripts/dns-guard.sh --apply
```

定时示例是 `templates/com.example.dns-guard.plist`，间隔 300 秒。把 `REPLACE_ME_*` 都换掉，`plutil -lint` 通过后再加载。不要把间隔改成数秒。

```bash
cp templates/com.example.dns-guard.plist ~/Library/LaunchAgents/
# 编辑路径、服务名和 DNS 之后：
plutil -lint ~/Library/LaunchAgents/com.example.dns-guard.plist
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/com.example.dns-guard.plist
```

卸载：

```bash
NETWORK_SERVICE='无线局域网' ./scripts/dns-guard.sh --restore
launchctl bootout "gui/$(id -u)/com.example.dns-guard"
rm ~/Library/LaunchAgents/com.example.dns-guard.plist
```

`net-check` 在它没加载时只打 INFO，不会因此失败。已经加载时会再提醒一句：若同时开着 TUN，应保持关闭。脚本不会自动卸载。

## 回滚

删掉你添加的 `/etc/resolver/<域名>`，或从备份拷回。bypass 和脚本按备份恢复。装了 dns-guard 就按上面的卸载做。VPN 客户端保持安装。

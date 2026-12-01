# 排障

先对上现象，再跑只读命令，最后才改。写入前先得到同意。命令在技能根目录执行。服务名和端口用 `./scripts/probe-env.sh` 的结果，不要写死。

## 紧急全回退

目标：系统代理关闭，TUN 关闭，DNS 和 IPv6 回到备份里的状态。每一步做完就可以停，只要网络已经恢复。

1. 退出 AI 客户端。
2. 在 Clash 里关闭 TUN，关闭系统代理。界面打不开时，才用命令（服务名换成备份里的）：

```bash
networksetup -setwebproxystate "服务名" off
networksetup -setsecurewebproxystate "服务名" off
networksetup -setsocksfirewallproxystate "服务名" off
```

这三行是 `[Agent需确认]`。

3. `[Agent需确认]` 恢复 DNS。备份里的 `networksetup.txt` 若显示没有单独的 DNS 服务器，执行第一行；若当时记着具体地址，把那些地址填进第二行。

```bash
networksetup -setdnsservers "服务名" Empty
networksetup -setdnsservers "服务名" 192.0.2.53
```

`192.0.2.53` 只是占位，必须换成备份里的地址，否则不要执行第二行。装过 dns-guard 时：

```bash
NETWORK_SERVICE='服务名' ./scripts/dns-guard.sh --restore
launchctl bootout "gui/$(id -u)/com.example.dns-guard"
```

4. `[Agent需确认]` 只有以前关闭过 IPv6 时才恢复：

```bash
networksetup -setv6automatic "服务名"
```

5. `[Agent需确认]` 恢复 Clash 文件。把 `~/Library/Application Support/ai-network-setup-backups/<时间戳>/` 里的 `profiles`、`verge.yaml`、`profiles.yaml` 拷回 probe 确认过的 `config_dir`。不要把这些文件贴到聊天。然后重新打开客户端。
6. 手机切回旧配置，或关闭手机上的客户端。

单位的 VPN、DNS 安全组件和 MDM 不要动。

## 决策

| 现象 | 诊断 | 原因 | 处理 |
|---|---|---|---|
| `net-check` 说组不存在 | `GROUP` 的值；扩展脚本是否启用 | 没有 `AI-EXIT`，或名字不一致 | 按第 1 层创建 Fallback 组。不要把这句当成 socket 缺失 |
| 提示未找到 socket | `./scripts/probe-env.sh` 的 `socket` | 客户端没开，或没开外部控制 | 这不是组不存在。先开客户端。脚本不读密钥 |
| 探测无响应 | 端口是否等于 `listen_ports` | 端口猜错，或客户端没运行 | 设置 `PROXY_PORT` 后重跑。不要假设 7897 |
| 没设 `EXPECTED_IP`，地址和昨天不同 | 组的当前成员 | 订阅模式在节点之间切换 | 正常。要地址不变才做第 3 层 |
| 设了 `EXPECTED_IP`，但 trace 不等 | 组的 `now`；规则是否指向 `AI-EXIT` | 组被切走，或规则没命中 | 先看规则。客户端还连着就不要重载 |
| 全部成员延迟失败 | 对照订阅里的当前名字 | 订阅更新后节点改名，`dialer-proxy` 或 Fallback 成员失效 | 改脚本里的名字，退出客户端后再激活。不要随便换一个出口 |
| 两条 trace 地址不同 | TUN 是否开启 | 没开 TUN 时，noproxy 那条是本机网络，第二个地址漏出去了 | 按第 2 层判断。未征得同意不要关 IPv6 |
| 系统 DNS 是 114.114.114.114 或其它公共 DNS | 第 2 层的 dig 步骤 | TUN + fake-ip 下常常是客户端的占位 | 用第 2 层的 pass/fail。不要凭这一个地址下结论 |
| 解析时好时坏 | 是否同时开着 TUN 和 dns-guard | 客户端和 dns-guard 轮流改系统 DNS | 卸掉 dns-guard，系统 DNS 留给客户端。见 04 |
| 页面出现本机公网地址 | WebRTC 测试页 | 浏览器没走代理 | 先问 MDM，再考虑第 2 层的插件 |
| 公司工具证书错误 | `networksetup -getproxybypassdomains` | bypass 缺单位域名，或只改了 yaml | 在 Clash 界面补 bypass，规则里该域名用 DIRECT |
| 连上 VPN 后很慢 | 内网是否仍能打开 | VPN 流量进了虚拟网卡 | 断开 VPN 再连一次。不要关 VPN 客户端 |
| 断开 VPN 后内部即时通讯打不开 | bypass 里有没有这些内部域名 | 隧道路由还留着，应用仍走系统代理 | 内部域名写入 bypass 和 DIRECT，完全退出后重新打开该应用。不要关闭单位安全组件 |
| 单位域名 SERVFAIL | `scutil --dns` | VPN 推来的 DNS 不解析这个名字 | 用户同意后再写 `/etc/resolver`。安全扩展覆盖了也不要去关它 |
| 改了脚本没变化 | 是否重新激活订阅 | 运行时还是旧配置 | 退出 AI 客户端后激活 |
| 客户端提示连接 idle | 重试一次同样的操作 | 长连接在中途被断开 | 重试。反复出现再看延迟。继续用你自己的账号 |
| 导入 Shadowrocket 失败 | `grep REPLACE_ME templates/shadowrocket.conf` | 占位符还在，或用了非法组语法 | 按 03 在界面建组，或替换后再导入 |
| Windows / Linux | `probe-env` 的 `supported` | 没有对应步骤 | 停止 |
| Android | 对照 03 | 只有一台设备上的记录 | 在客户端里对齐规则和 DNS。对不上就停，不要套 macOS 命令 |

## 新设备

- [ ] 只读检查跑过，知道自己停在哪一层
- [ ] 第 1 层：Clash Verge Rev 当前稳定版，能看到 socket，订阅只在界面导入
- [ ] `AI-EXIT` 是 Fallback，成员名抄自订阅
- [ ] 规则模式、TUN、fake-ip，`dns-hijack` 包含 `any:53`，系统代理端口以探测为准
- [ ] dns-guard 保持关闭
- [ ] 需要时，单位域名 DIRECT，并且 bypass 在界面里
- [ ] `./scripts/net-check.sh` 没有 FAIL，且没有设置 `EXPECTED_IP`
- [ ] 第 2 层按需做；IPv6 和浏览器插件都问过
- [ ] 固定出口仅在需要时做第 3 层
- [ ] 手机：iPhone 按 03；Android 只参考那份单机记录
- [ ] 定时复查可选

## 给同事复刻

- [ ] 用自己的订阅和自己的账号，不共用密码，也不共用同一个固定出口账号
- [ ] 替换自己的节点名、单位域名和服务列表
- [ ] 单位安全组件保持原样
- [ ] 第 1 层通过后再看其它层
- [ ] 填好的配置不进 git，不发到群里

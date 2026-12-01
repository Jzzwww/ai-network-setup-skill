# ai-network-setup-skill

给使用 AI 工具的人准备的稳定代理和防泄漏做法。一次能稳住的会话，看两件事。

**IP 稳定。** 出口地址不在会话中途换掉，隔天也不随便跳。

**IP 干净。** 出口不是被大量共用、或已经被滥用的地址。同时没有第二条地址漏出去：DNS、WebRTC、IPv6，或者流量退回到另一个节点。

后面的步骤都是为了这两件事。做完一层就可以停。

只在服务官方支持的地区使用。

## 先看你现在在哪

不改任何设置：

```bash
git clone https://github.com/Jzzwww/ai-network-setup-skill.git
cd ai-network-setup-skill/skills/ai-network-setup
./scripts/probe-env.sh
./scripts/net-check.sh
```

两条都是只读。`probe-env.sh` 不访问外网。`net-check.sh` 会访问通用回显地址，不默认请求某一家 AI 的网站。不要设置 `EXPECTED_IP`。

还没装客户端时，检查失败是正常的。`supported=yes` 之后，只做[第 1 层](skills/ai-network-setup/references/01-path-mac-clash.md)。配完再跑一次 `./scripts/net-check.sh`。没有 FAIL 就可以先用。

已经在用的人，没有 FAIL 就可以停，不必把后面做完。

## 四层

做到任意一层停下，都是可用的好状态。

| 层 | 做什么 | 可以停的时候 |
|---|---|---|
| 1. 最小可用 | 一份订阅，Clash Verge Rev，一个 Fallback 组，TUN + fake-ip | 点名的服务能走这一组。地址仍可能在你选的几个节点之间换 |
| 2. 泄漏检查 | DNS、WebRTC、IPv6 | 没有第二条地址漏出去 |
| 3. 固定出口（可选） | 同一个出口，多条前置，坏一条也不换地址 | 你确实需要地址不变，而且已经有这样的账号 |
| 4. 定时复查（可选） | 每天用同一条只读命令看一眼 | 想隔一段时间再确认 |

和公司或学校 VPN 共存、手机，都是用到再看，不算必做的层。入口在 [SKILL.md](skills/ai-network-setup/SKILL.md)。

## 三种用法

1. **自己做。** 打开 [SKILL.md](skills/ai-network-setup/SKILL.md)，先跑只读检查，再进入对应的层。
2. **交给代理。** 让它阅读 `skills/ai-network-setup/SKILL.md`。它默认只做只读检查，写入前会问你，一次只问这一层需要的事。
3. **只安装技能目录。** 复制或链接 `skills/ai-network-setup/` 到 `~/.claude/skills/ai-network-setup/`（其它工具以各自文档为准）。脚本和模板都在这个目录里。

## 平台

| 平台 | 状态 |
|---|---|
| macOS + Clash Verge Rev 当前稳定版 | 有步骤，需在你的机器上验证 |
| iPhone + Shadowrocket | 有步骤 |
| Android + Clash 兼容客户端（例如 FlClash） | 有一份单机记录，未广泛验证。见 [手机](skills/ai-network-setup/references/03-mobile.md) |
| Windows / Linux | 未覆盖，见 [ROADMAP](docs/ROADMAP.md) |

客户端版本以官方当前稳定版为准，不锁定历史版本号。

## 合规

遵守当地法律、单位安全策略和服务条款，用真实身份注册和付费。不用于规避地区限制、封禁或 KYC。不禁用、不绕过 DNS 安全组件、VPN 或 MDM。订阅链接和密码只填在客户端界面里。`net-check.sh` 与 `probe-env.sh` 只读。`dns-guard.sh` 会改系统 DNS，默认关闭；TUN + fake-ip 时不要启用，它会和客户端抢系统 DNS。

## 更多

步骤、判定标准和紧急回退都在 [references/](skills/ai-network-setup/references/00-diagnose.md)。贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)，计划见 [docs/ROADMAP.md](docs/ROADMAP.md)，许可是 [MIT](LICENSE)。

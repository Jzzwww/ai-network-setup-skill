---
name: ai-network-setup
description: >
  给 AI 客户端准备的稳定代理和防泄漏。一次能用的会话看两件事：IP 稳定（出口地址不在会话中途或隔天乱跳），IP 干净（出口不是被大量共用或滥用的地址，DNS、WebRTC、IPv6 或回退到别的节点也不会漏出第二个地址）。按层做，做完一层就可以停。
  触发：网络不稳, 出口跳变, 掉线, DNS泄漏, WebRTC泄漏, 公司VPN冲突, stable proxy, leak check, Clash TUN, fake-ip。
  服务在当地官方不可用时不要使用。Windows 和 Linux 还没有步骤。Android 只有一份单机记录。
---

# 稳定，并且干净

一次能稳住的 AI 会话（比如 Claude），要紧的是两件事。

**IP 稳定。** 出口地址不在会话中途换掉，隔天也不随便跳。

**IP 干净。** 出口不是被大量共用、或已经被滥用的地址。同时没有第二条地址漏出去：DNS、WebRTC、IPv6，或者流量退回到另一个节点。

后面的每一层，都是为了这两件事，用到再加。做完一层就可以停，那时已经是可用的好状态。

只在服务官方支持的地区使用。用真实身份注册和付费。`scripts/` 和 `templates/` 都相对本文件所在的技能根目录。

## 先看你现在在哪

不改任何设置。在技能根目录执行：

```bash
./scripts/probe-env.sh
./scripts/net-check.sh
```

两条都是只读。`probe-env.sh` 不访问外网，用来看这台机器能不能走 macOS 步骤。`net-check.sh` 会访问通用回显地址，看出口通不通。不要设置 `EXPECTED_IP`。

还没装客户端时，检查失败是正常的，从第 1 层做起。已经在用的人，没有 FAIL 就可以先停，不必把后面做完。

| 你现在的情况 | 打开 |
|---|---|
| `supported` 不是 `yes` | macOS 步骤停。Windows、Linux 还没有步骤。Android 看 [03-mobile.md](references/03-mobile.md)，那是一台设备上的记录 |
| 还没有订阅 | [07-buying.md](references/07-buying.md)，也可以停 |
| 有订阅，想先能用 | 第 1 层 [01-path-mac-clash.md](references/01-path-mac-clash.md) |
| 能用了，想确认没有第二条地址 | 第 2 层 [05-leak-checks.md](references/05-leak-checks.md) |
| 长会话仍被换地址打断，而且已有固定出口账号 | 第 3 层 [02-fixed-exit.md](references/02-fixed-exit.md) |
| 想过几天再看一眼 | 第 4 层 [06-monitoring.md](references/06-monitoring.md) |
| 还要连公司或学校的 VPN、用内网 | [04-company-vpn.md](references/04-company-vpn.md)，可在第 1 层之后做 |
| 手机 | [03-mobile.md](references/03-mobile.md) |
| 已经异常 | [troubleshooting.md](references/troubleshooting.md) |

怎么读只读结果、写入前怎么备份，见 [00-diagnose.md](references/00-diagnose.md)。

## 四层

1. **最小可用。** 一份订阅，Clash Verge Rev，一个 Fallback 组，TUN + fake-ip。
2. **泄漏检查。** DNS、WebRTC、IPv6，确认没有第二条地址。
3. **固定出口（可选）。** 同一个出口，前面挂好几条前置，坏一条也不换地址。
4. **定时复查（可选）。** 每天用同一条只读命令看一眼。

没做第 3 层时，出口地址变化不算失败。第 1 层里，地址可以在你选的几个节点之间换。

## 代理怎么配合

默认只跑上面的只读脚本。一次只问这一层要用的事实，例如有没有订阅、哪些域名要直连。

要写入时先停下来，得到明确同意再做。写入包括改配置、系统 DNS、IPv6、用命令改系统代理、开机任务、浏览器插件。界面上的点击由用户自己完成。

订阅链接和密码只由用户填在客户端界面。不要读取，不要打印，不要打开 `profiles` 里的文件。

改配置前先按诊断文档备份。验证失败，或用户叫停，按 [troubleshooting.md](references/troubleshooting.md) 的「紧急全回退」处理。AI 客户端还连着时不要重载。

文中很少出现标记。看到 `[Agent需确认]`，表示下一动作会写入，必须先得到同意。

## 始终遵守

1. 服务在当地官方不可用，就停止。
2. 单位下发的 DNS 安全组件、VPN、MDM 保持原样。
3. 订阅链接和密码只留在客户端界面。
4. `dns-guard.sh` 保持关闭。TUN + fake-ip + `dns-hijack any:53` 时，系统 DNS 留给客户端。两边一起改，解析会时好时坏。
5. 只有做了固定出口，才额外遵守：约定流量不临时换出口；AI 客户端还连着时不重载。只用订阅的人忽略这两条。

# 第 1 层：最小可用

下文命令都在技能根目录执行。这是默认路径。不需要固定出口账号。做完这里就可以停。

## 这一层解决什么

一份订阅，Clash Verge Rev，一个名叫 `AI-EXIT` 的 Fallback 组，加上 TUN + fake-ip。

你点名的服务走这一组，单位域名直连。流量尽量从这一条路出去，少从系统 DNS 或旁路漏出第二个地址。健康检查失败时，组会换到你选的下一个节点，出口地址可以变。这是这一层的正常结果。地址完全不跳，是第 3 层的事。

## 进入前只确认这些

- `./scripts/probe-env.sh` 的 `supported` 是 `yes`。不是就停止。
- 已经有一份订阅。没有就去 [07-buying.md](07-buying.md)，或者停下来。
- 这台电脑允许安装客户端、打开 TUN 和系统代理。公司电脑先问清楚。不允许就停。

这一层不关闭 IPv6，不安装浏览器插件，也不运行 `dns-guard.sh`。

## 要准备的

- macOS。装 Service 模式需要管理员权限。
- Clash Verge Rev 的当前稳定版，以官方发布页为准。不要为了凑某一个历史版本号去装旧包。
- 一份你有权使用的订阅。
- 本技能目录在本机。

## 步骤

1. 跑 `./scripts/probe-env.sh`。记下 `network_service`、`listen_ports`、`config_dir`、`ai_clients`。
2. 还没装客户端的话，安装 Clash Verge Rev 当前稳定版。
3. 打开 Service 模式（界面可能叫系统服务或 Service Mode）。TUN 通常需要它。再跑一次 probe，确认出现 `socket`。路径因版本而异，以 probe 为准。
4. 在订阅页导入订阅。链接只贴在界面里。代理不要打开 `profiles` 里的文件。
5. 在节点列表里挑 2 到 3 个你平时觉得稳的节点，把显示名原样抄下来，包括空格和符号。
6. `[Agent需确认]` 按 [00-diagnose.md](00-diagnose.md) 做备份。
7. 打开订阅的扩展脚本（Script override），粘贴 `templates/clash-verge-script-override.example.js`。
   - `MODE` 保持 `"subscription"`。
   - 把 `SUB_NODES` 换成第 5 步的名字。
   - 把要用的 `AI_SERVICES` 设为 `enabled: true`，域名改成你实际使用的服务，删掉不用的。示例里的 Claude 域名在 `enabled: false` 时不会生效。
   - 不要填 `ISP`。固定出口才需要它。
   - 保存前确认 `SUB_NODES` 里没有 `REPLACE_ME`。脚本发现占位符或没有任何启用的服务会拒绝加载，这是故意的。
8. 先退出正在用的 AI 客户端，再重新激活订阅。这一步会重载。
9. 模式选规则（Rule）。全局模式不会按你写的规则走。
10. 打开 TUN。stack 优先用界面里的 gVisor；这一版如果没有该项，就用界面推荐的 stack。让 DNS 劫持包含 `any:53`。其它数值先用客户端默认，probe 能读到再记下来。
11. DNS：把 enhanced-mode 设为 fake-ip，让本机少直接解析。网段以客户端显示为准，常见示例是 `198.18.0.1/16`。探测到监听地址之后，再导出 `FAKEIP_SERVER`。名字服务器用你所在网络合适的解析服务，不假设你在哪个国家。可选例子：系统 DNS、`1.1.1.1`、`8.8.8.8`、`223.5.5.5`。
12. 打开系统代理。端口以设置页或 probe 的 `listen_ports` 为准。常见默认里有 7897，但没探测到之前不要写死。
    - bypass 放本机网段、`localhost`，以及你的单位域名。
    - 只在客户端界面里改 bypass。只改磁盘上的 `verge.yaml` 往往不生效。
    - 单位工具报证书错误时，把对应域名加进 bypass，并在规则里对它使用 `DIRECT`。

系统 DNS 留给客户端。不要为了「看起来整齐」再跑 `dns-guard.sh`。它和 TUN 会互相改写 DNS，说明见 [04-company-vpn.md](04-company-vpn.md)。

## 验证

不要设置 `EXPECTED_IP`。

```bash
./scripts/net-check.sh
```

也可以自己看回显（把端口换成探测到的值）：

```bash
curl -sS -m 12 -x "http://127.0.0.1:端口" "https://1.1.1.1/cdn-cgi/trace" | sed -n '/^ip=/p;/^loc=/p;/^colo=/p'
curl -sS -m 12 --noproxy '*' "https://1.1.1.1/cdn-cgi/trace" | sed -n '/^ip=/p;/^loc=/p;/^colo=/p'
```

- pass：没有 FAIL；组 `AI-EXIT` 存在且类型是 Fallback；经混合端口的探测有地址。开了 TUN 时，两条探测的地址一致。
- fail：组不存在、探测无响应，或你明明没做固定出口却因为地址「不是某一个 IP」被判失败。
- warn：要读说明。TUN 没开、系统代理没开、成员延迟高，都是警告，脚本不会替你改配置。

pass 的意思是：点名的流量走 `AI-EXIT`，TUN 接住了这条路。地址仍可能在你选的节点之间变。想确认没有第二条地址，再做[第 2 层](05-leak-checks.md)。

## 常见坑

- 改了脚本但没有重新激活订阅，运行时还是旧的。
- 节点名和订阅显示名差一个空格。订阅更新后名字变了，Fallback 成员会失效。见 [troubleshooting.md](troubleshooting.md)。
- 把 `MODE` 改成 `fixed-exit`，但又没有账号。脚本会拒绝加载。
- 系统 DNS 变成 `114.114.114.114` 或别的公共 DNS。TUN + fake-ip 下，这常常是客户端写的占位，不是泄漏，也不是故障。按 [05-leak-checks.md](05-leak-checks.md) 判断。
- 开着 TUN 又启用 dns-guard，解析时好时坏。卸掉 dns-guard，系统 DNS 不要去改。
- 端口不是你以为的那个。以 probe 为准。

## 回滚

最小回退：关掉 TUN 和系统代理。脚本有问题就用备份里的 profiles 恢复，退出客户端后再激活。整机回退见 [troubleshooting.md](troubleshooting.md) 的「紧急全回退」。

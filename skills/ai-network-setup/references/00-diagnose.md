# 先看一眼

下文命令都在技能根目录执行。仓库里是 `skills/ai-network-setup/`；单独安装后，这个文件夹本身就是根目录。

这一步只看，不改系统。还没看完，不要导入模板。

## 只读检查

```bash
./scripts/probe-env.sh
./scripts/probe-env.sh --json
./scripts/net-check.sh
```

`probe-env.sh` 不访问外网，只看本机进程、端口和本地 socket。`net-check.sh` 会访问通用回显地址。还没配客户端时，它失败是正常的。不要设置 `EXPECTED_IP`。

先看这几项：

| 字段 | 用来决定什么 |
|---|---|
| `supported` | 不是 `yes` 就停止 macOS 步骤 |
| `network_service` | 后面的备份、DNS、IPv6 都用这个名字，不要写死 Wi-Fi |
| `listen_ports` | 混合端口。没有就看客户端设置，不要假设 7897 |
| `socket` / `service_mode` | 有没有外部控制，以及像不像 Service 模式 |
| `tun_enable` / `clash_mode` / `enhanced_mode` | 运行时实际状态。`unknown` 表示还没读到 |
| `ai_clients` | 这些进程开着时，先别重载 |
| `config_dir` | 备份从这里拷。不要把里面的 profile 贴出来 |

没有 FAIL，而且你已经在用：可以停。有具体目标，再进对应的层。层的入口在 [SKILL.md](../SKILL.md)。

## 问问题的时机

不要先凑齐一份问卷。进入哪一层，只问那一层要用的事实。

| 进入 | 只问 |
|---|---|
| 第 1 层 | 是不是 macOS、有没有订阅、这台电脑允不允许装客户端并打开 TUN |
| 第 2 层 | 浏览器是不是单位托管、同不同意关闭某一块网卡的 IPv6 |
| 第 3 层 | 是不是已经有固定出口账号、供应商条款允不允许这样用 |
| 第 4 层 | 同不同意装定时任务、有没有做固定出口 |
| 单位网络 | 哪些域名必须直连、允不允许写 `/etc/resolver` |
| 手机 | iPhone 还是 Android；公司手机的 MDM 允不允许安装客户端 |

Windows、Linux 还没有步骤，停在这里。Android 看 [03-mobile.md](03-mobile.md)，那是一台设备上的记录，不要把 macOS 命令套过去。服务在当地官方不提供，也停在这里。

## 始终遵守

1. 改配置前先备份。路径见下一节。
2. 不打印订阅链接、密码、节点凭据。不打开 profiles 目录里的文件。
3. 不禁用、不绕过单位下发的 DNS 安全组件、VPN 客户端、MDM 或浏览器托管策略。
4. `probe-env.sh` 和 `net-check.sh` 只读。`dns-guard.sh` 默认关闭。TUN + fake-ip + `dns-hijack any:53` 时不要启用它。
5. 只在服务官方支持的地区使用。用真实身份注册和付费。

固定出口才额外遵守的两条（只用订阅的人忽略）：不要把约定流量临时切到别的出口；AI 客户端还连着的时候不要重载或退出 Clash。详见 [02-fixed-exit.md](02-fixed-exit.md)。

重新激活订阅会断开当前连接。动手前先保存正在做的事。

## 代理要停下来的时候

- 要写入配置、系统 DNS、IPv6、开机任务或浏览器插件。
- 操作系统不是 macOS，用户却要做 Mac 步骤。
- 公司电脑，不确定 MDM 允不允许装客户端或改网络。
- 需要订阅链接或密码。这些只由用户在界面里填。
- 用户没有固定出口账号，文档却走到了第 3 层。
- 用户说所在地区官方不支持该服务。

## 备份

`[Agent需确认]` 下面的命令只往备份目录里复制，不改 Clash。`config_dir` 和 `network_service` 用刚才 probe 打出来的值。目录不存在就停下来问，不要猜另一个路径。

```bash
STAMP=$(date +%Y%m%d%H%M%S)
DEST="$HOME/Library/Application Support/ai-network-setup-backups/$STAMP"
mkdir -p "$DEST"
CFG="这里换成 probe 的 config_dir"
cp -R "$CFG/profiles" "$DEST/profiles"
cp "$CFG/verge.yaml" "$DEST/verge.yaml"
cp "$CFG/profiles.yaml" "$DEST/profiles.yaml" 2>/dev/null || true
SVC="这里换成 probe 的 network_service"
{
  echo "service=$SVC"
  networksetup -getinfo "$SVC"
  networksetup -getdnsservers "$SVC"
  networksetup -getwebproxy "$SVC"
  networksetup -getsecurewebproxy "$SVC"
  networksetup -getsocksfirewallproxy "$SVC"
  networksetup -getproxybypassdomains "$SVC"
} > "$DEST/networksetup.txt"
if [ -d /etc/resolver ]; then
  mkdir -p "$DEST/resolver"
  cp -R /etc/resolver/. "$DEST/resolver/" 2>/dev/null || true
fi
printf '备份在 %s\n' "$DEST"
```

记住这个 `$DEST`。紧急回退用它，见 [troubleshooting.md](troubleshooting.md)。

## 验证

- pass：只跑了只读检查，还没改系统，并且知道自己接下来进哪一层，或者已经可以停。
- fail：还不知道系统或有没有订阅，就已经去改 TUN、DNS 或 IPv6。

## 回滚

这一步如果还没改系统，就没有要回滚的东西。已经改过的，走紧急全回退。

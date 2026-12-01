# Roadmap

现状和仓库一致：

- 已有：围绕 IP 稳定和 IP 干净的分层路径（最小可用 → 泄漏检查 → 可选固定出口 → 可选定时复查）、只读 `probe-env.sh` / `net-check.sh`（含 `--json`）、iPhone 示例、公司或学校 VPN 的共存说明（含断开后内部应用走 bypass / DIRECT）。
- 已记录、默认关闭：`dns-guard.sh`。TUN + fake-ip + `dns-hijack any:53` 时不要启用，它会和 Clash Verge 轮流改系统 DNS。
- Android：有一份单机记录（Clash 兼容客户端，例如 FlClash，对齐 Mac 的 AI 规则、走代理的 DNS、单位域名直连）。还没有在更多机型上核对。
- CI：GitHub Actions 对 `skills/ai-network-setup/scripts/*.sh` 运行 `shellcheck -S warning`。还没有 markdownlint，也没有 gitleaks。

## P1

- [ ] Windows 只读诊断脚本，以及 Clash Verge / TUN 在 Windows 上的步骤
- [ ] Linux 上 mihomo 的只读诊断（配置步骤仍单独写）

## P2

- [ ] Linux（mihomo + systemd）配置说明
- [ ] Android 的广泛验证。目前只有一台设备上的记录，不能当成各个机型和客户端都已经覆盖
- [ ] Surge、Stash、sing-box 的等价模板

## P3

- [ ] 路由器 / 旁路由
- [ ] CI 增加 markdownlint 和密钥扫描
- [ ] 英文全文
- [ ] Tailscale 在 App Store、独立安装、Homebrew 下的命令差异

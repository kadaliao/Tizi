# Changelog

本文件记录 Tizi 每个版本的主要变更，格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [Unreleased]

## [1.2.2] - 2026-12-22

### 变更

- macOS 桌面版和命令行程序改用 Developer ID 签名，并经过 Apple 公证。从 Releases 下载 `.dmg` 安装的，第一次打开不用再去「系统设置 → 隐私与安全性」点「仍要打开」。

## [1.2.1] - 2026-11-18

### 修复

- Claude 短链接、MCP、桌面预览和登录域名（`clau.de`、`claudemcpclient.com`、`claudemcpcontent.com`、`claude.app`、`anthropic.auth0.com`）及其子域名现在走「Claude」线路。macOS 也会将这些域名交给 Mihomo 解析。
- Mihomo 为 `apple.com`、`cdn-apple.com` 及其子域名返回真实 IP。Apple 连接仍按分流规则选择出口。

### 新增

- 可以用 Homebrew 安装：Mac 桌面版 `brew install --cask kadaliao/tap/tizi-desktop`，只要终端版和命令行用 `brew install kadaliao/tap/tizi`（Mac 或 Ubuntu）。

### 变更

- 用 Homebrew 装的 tizi 不再自己替换程序：`tizi update` 和终端版的「更新 APP」会提示改用 `brew upgrade tizi`，免得和 Homebrew 记录的版本对不上。

## [1.2.0] - 2026-11-08

### 新增

- 节点测速：桌面版「策略」页有「测速」按钮，每个节点旁边显示延迟（绿色快、橙色一般、红色慢或测不通），可以按延迟排序；菜单栏的节点列表也显示延迟。终端版在「策略」页按 `t` 测速。连接后不用手动测，Mihomo 自己的定时测速结果也会显示出来。
- 选了「自动选择」时，策略页写出它此刻用的是哪个节点，例如「外网代理 → 自动选择 → 日本 02」。
- 诊断新增「外网连通」：经「外网代理」实际访问一次 www.gstatic.com，写出流量走的节点和延迟。此前诊断只检查设置和进程，节点坏了也显示正常。

### 修复

- 「自动选择」可能一直停在已经坏掉的节点上，网页打不开，手动换节点却正常。中转节点后端断开时 TCP 仍能连上，Mihomo 不当作失败，只能等下一次定时测速（订阅节点原来 10 分钟一次）。现在切到「自动选择」时马上重新测速挑节点，定时测速改为 5 分钟一次。
- 「自动选择」不再包含订阅里的说明条目（剩余流量、套餐到期、官网地址等）。所有节点都测不通时 Mihomo 会退回列表第一项，原来常常落到这些条目上。
- 海外网站的 http:// 地址打不开：生成的规则里有一条「80 端口一律直连」，http 流量绕过了代理，关闭「国内直连」时也一样。现在 http 和 https 按同样的规则分流。

### 变更

- 桌面版简洁模式的「遇到问题 → 网页打不开」改为先重新测速、换掉打不开的节点，通了就不用重新连接；还是不通才重新连接（这时要输入登录密码）。

## [1.1.0] - 2026-11-08

### 新增

- 桌面版可以设置局域网代理的用户名和密码：在「配置 → 网络」打开「要求用户名和密码」，密码自动生成，可以显示、复制或重新生成。此前只有终端版和命令行能设置。
- 终端版补齐桌面版已有的功能：「状态」页可以重载 Mihomo、刷新微信直连、检测 Claude 线路、恢复上次遗留的系统 DNS，并显示实时网速、本地代理、国内流量、Tailscale、Claude 出口 IP 和监测结论；「配置」页可以用 `$EDITOR` 编辑 `claude-proxy.yaml`；「规则」页保存规则后可以直接重载。
- 文档拆分到 `docs/`，README 精简为概览；新增贡献指南、安全策略、行为准则、Issue / PR 模板和 GitHub Actions CI。
- README 加入 44 秒的产品演示视频。

### 变更

- 桌面版界面重新设计：新的梯子图标和标志（连接中横档逐级点亮）；外网代理、直连、内网、Claude、Tailscale 各有固定颜色，状态、策略、连接、规则各页统一使用；状态页显示当前流量的路线分布，信息分成线路、Claude、本机三块；策略组改为节点卡片；日志按级别着色并可筛选；诊断页先给结论。
- 终端版的提示从「重启 Mihomo 后生效」统一为「重载 Mihomo 后生效」。

### 修复

- 桌面版在局域网代理已经设置了密码时，仍提示「没有密码保护」。

## [1.0.0] - 2026-11-07

第一个公开版本。

### 新增

- 线路：机场订阅（Clash / Mihomo 格式或 Base64 分享链接，由 Mihomo 下载并每天更新）和节点文件 `proxies.yaml`（分享链接或 Mihomo 节点格式），节点进「自动选择」和「外网代理」。
- 内网（可选）：导入 OpenVPN `.ovpn`，内网域名、网段、DNS 默认从 `.ovpn` 的 `route`、`dhcp-option` 读取，也可以自己填写；内网 DNS 经隧道查询；可以把内网里的 HTTP 出口作为「外网代理」的选项；支持 `tls-crypt`、`tls-crypt-v2`、`tls-auth`。
- Tailscale（可选）：使用 Mihomo 内置的 Tailscale 节点加入 tailnet，`100.64.0.0/10` 和 MagicDNS（`*.ts.net`）走 Tailscale；支持 Headscale 和出口节点。
- Claude：固定走没有直连选项的「Claude」线路；住宅节点可以经「前置代理」链式连接；线路检测、置顶报警和 macOS 直连保护。
- 系统：TUN 接管、DNS 接管与恢复、连接期间关闭公网 IPv6、隧道自动恢复、微信图片直连修复、诊断。
- 界面：macOS 桌面版（简洁模式和高级模式、菜单栏）、终端版、命令行；一键更新；Clash Mi 扫码导入；TraceScope 网络可视化看板。

[Unreleased]: https://github.com/kadaliao/Tizi/compare/v1.2.2...HEAD
[1.2.2]: https://github.com/kadaliao/Tizi/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/kadaliao/Tizi/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/kadaliao/Tizi/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/kadaliao/Tizi/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/kadaliao/Tizi/releases/tag/v1.0.0

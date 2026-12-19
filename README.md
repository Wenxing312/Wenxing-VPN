# Wenxing VPN

<p align="center">
  <img src="docs/images/promo-cover.png" width="100%" alt="Wenxing VPN 品牌封面" />
</p>

<p align="center">
  <strong>轻液态玻璃 · 星速引擎 · 自动挖节点 · 星速模式</strong><br/>
  Windows 桌面端 + Android 手机端 · 高度可自定义的代理隧道客户端
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20%7C%20Android-3b82f6" />
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.0-06b6d4" />
  <img alt="Core" src="https://img.shields.io/badge/core-mihomo%201.19.35-8b5cf6" />
  <img alt="License" src="https://img.shields.io/badge/license-Closed--Source-64748b" />
  <img alt="Downloads" src="https://img.shields.io/badge/downloads-Releases-0ea5e9" />
</p>

> 开发者：**文星是德灵 Wenxing 工作室**（Wenxing Studio）  
> 联合开发：**周书逸（独立开发者）**

Wenxing VPN 是一款面向 Windows 与 Android 的现代代理客户端。桌面端采用原创的「轻液态玻璃」视觉语言，界面干净克制；手机端与桌面端保持同一套设计，通过 Android `VpnService` 提供系统级隧道。项目强调**简洁的界面、真实可用的网络能力，以及面向重度用户的全参数调校**。

> **本仓库为官方发布页仓库**：仅用于发布安装包、版本说明、使用文档与界面预览，**不包含软件源代码**。Wenxing VPN 是闭源软件，请从本仓库 Releases 下载官方原版。

---

## 界面预览

> 以下截图来自真实运行界面（演示节点位于本地测试环境，仅用于展示）。

<p align="center">
  <img src="docs/images/home.png" width="49%" alt="首页 · 已连接" />
  <img src="docs/images/mine-modal.png" width="49%" alt="自动挖节点" />
</p>
<p align="center">
  <img src="docs/images/nodes.png" width="49%" alt="节点列表与自动挖掘分组" />
  <img src="docs/images/star-boost.png" width="49%" alt="星速模式" />
</p>
<p align="center">
  <img src="docs/images/settings.png" width="49%" alt="设置 · 外观与质感" />
  <img src="docs/images/dark.png" width="49%" alt="深色主题首页" />
</p>
<p align="center">
  <img src="docs/images/settings-about.png" width="49%" alt="关于与作者信息" />
  <img src="docs/images/promo-cover.png" width="49%" alt="品牌宣传片封面" />
</p>

<p align="center">
  <a href="../../releases/latest"><strong>观看 34 秒品牌宣传片（1080p · H.264 · 原创配乐）→</strong></a>
</p>

---

## 功能特性

### 电脑端（Windows 10 / 11 x64）

- **轻液态玻璃界面**：浅色 / 深色主题、5 套强调色（星云蓝、薄荷青、暮光紫、珊瑚粉、琥珀金）、玻璃浓度（30–100%）、圆角（14–40 px）、动效开关与紧凑模式。
- **星速引擎**：内置 mihomo 1.19.35 网络内核，提供混合代理端口（默认 `7890`）、本机 REST 控制与实时流量；端口冲突时自动探测空闲端口。
- **多来源节点**：
  - 订阅链接（Clash / mihomo YAML、Base64 节点列表、明文节点链接）；
  - 节点链接：`vmess://`、`vless://`、`trojan://`、`ss://`、`hysteria2://` / `hy2://`、`tuic://`；
  - 手动粘贴或选择本地文件导入（`.yaml` / `.yml` / `.txt` / `.conf`，上限 8 MB）；
  - WireGuard `.conf` 配置；
  - **自动挖节点**（见下文）。
- **智能选路**：自动生成「星速优选（延迟优先）」「手动选择」「故障转移」分组；支持规则、全局、直连三种路由模式。
- **并发测速**：一键对全部节点并发测速，默认并发 64、星速模式最高 512；支持自定义测速地址与超时。
- **两种接管方式**：
  - **系统代理**：自动写入 Windows 系统代理并在断开、正常退出或异常退出后恢复原设置；
  - **TUN 全局**：基于 Wintun 创建虚拟网卡接管所有应用流量（需要管理员权限，界面会引导提权重启）。
- **星速模式**：五档预设（均衡 / 极速 / 稳定 / 硬核 / 自定义），可调整合测速、mux 连接复用、DNS 与域名嗅探、TUN 参数与原始配置覆写。
- **状态可视化**：星环连接键、当前线路与协议徽标、握手延迟、60 秒实时吞吐曲线、会话流量与连接时长。
- **桌面体验**：无边框窗口、托盘图标与右键快捷连接 / 断开、单实例、关闭到托盘、开机自启、启动后自动连接、静默启动、订阅定时更新。
- **诊断工具**：一键打开数据目录、导出诊断日志、查看内核版本与运行权限。

### 手机端（Android 8.0+）

- 原生 Android 应用 + WebView 界面，与桌面端同一套轻液态玻璃视觉（浅 / 深色主题、强调色、玻璃浓度、圆角、动效）。
- **隧道**：Android `VpnService` + WireGuard-Go 内核，系统级 UDP 隧道。
- **节点导入**：粘贴或选择 WireGuard `.conf` 文件，可一次识别多份。
- **连接体验**：节点选择、实时上下行速率与累计流量、握手耗时、断线最多自动重连 3 次；连接中修改参数会提示「立即应用」。
- **手机版星速模式**：总开关、MTU（1280–1500）、保活（0–120 秒）、全流量接管、IPv6、自定义 AllowedIPs、自动重连。
- 支持 **arm64-v8a / armeabi-v7a / x86 / x86_64** 四种 ABI，Android 8.0 及以上。

> 说明：受 Android `VpnService` 与所集成内核限制，**手机版当前仅支持 WireGuard 协议节点**；VMess / VLESS / Trojan / Shadowsocks 等协议由电脑端支持。

### 闭源与发布保护

- 本软件为闭源专有软件，源代码不公开；本仓库仅提供官方构建的安装包与文档。
- 发布版安装包经过代码保护与完整性校验，手机版启用签名校验；使用非官方修改、二次打包或重新签名的安装包可能出现功能受限或无法连接，且存在安全风险。
- 请仅从本仓库 **Releases** 下载，并通过 `SHA256SUMS.txt` 校验文件完整性。

---

## 下载与安装

前往 **[Releases](../../releases/latest)** 下载最新版本（安装包较大，包含运行时与内置内核）：

| 文件 | 平台 | 大小 | 说明 |
| --- | --- | --- | --- |
| `Wenxing-VPN-Setup-1.0.0.exe` | Windows 10/11 x64 | ≈ 135 MB | NSIS 安装版：可选安装目录、创建桌面与开始菜单快捷方式、支持管理员提权 |
| `Wenxing-VPN-Portable-1.0.0.exe` | Windows 10/11 x64 | ≈ 123 MB | 便携版：无需安装，双击运行（首次启动需解压，等待时间略长） |
| `Wenxing-VPN-Android-1.0.0.apk` | Android 8.0+ | ≈ 13 MB | 手机版，包含四种 ABI |
| `Wenxing-VPN-品牌宣传片-1080p.mp4` | — | ≈ 19 MB | 34 秒品牌宣传片（1080p / 30 fps / H.264 / AAC） |
| `SHA256SUMS.txt` | — | — | 上述文件的 SHA-256 校验值 |

### 安装须知

1. 当前安装包**未使用商业代码签名证书**，Windows SmartScreen 或 Android 可能提示「未知发布者 / 未受信任的应用」，请核对来源与校验值后选择继续安装。
2. TUN 全局模式需要管理员权限；系统代理模式不需要。
3. 下载后建议核对 SHA-256：
   ```powershell
   Get-FileHash .\Wenxing-VPN-Setup-1.0.0.exe -Algorithm SHA256
   ```

---

## 快速上手

### 电脑端

1. 启动 Wenxing VPN，进入左侧 **节点** 页面。
2. 添加节点：点击 **导入节点**（订阅链接 / Clash YAML / 节点链接 / WireGuard 配置），或点击 **自动挖节点** 一键发现并测速。
3. 选择某个节点，或选择 **星速优选**（自动挑选延迟最低的可用线路）。
4. 回到 **首页**，点击中央星环按钮连接；连接成功后系统代理自动生效（默认 `127.0.0.1:7890`）。
5. 需要接管不支持系统代理的应用时，可切换到 **TUN 全局**，按提示以管理员身份重启。
6. 需要深度调校时进入 **星速模式**；连接中修改会显示「立即应用」提示条。

### 手机端

1. 安装 APK 并打开，进入 **节点** 页面，粘贴或选择 WireGuard `.conf` 配置。
2. 返回 **首页** 点击连接，首次会弹出系统 VPN 授权请求，选择允许。
3. 在 **星速** 与 **设置** 页面可调整 MTU、保活、自动重连、主题等选项。

---

## 自动挖节点（电脑版）

一键从多个公开免费节点源发现节点，自动完成解析、清洗、去重、测速并加入节点库。

- **扫描**：同时请求 5 条公开节点源，每条源配置直连与多个镜像地址，失败自动回退；单源超时 12 秒。
- **解析**：兼容 Base64 节点列表、明文节点链接与 Clash / mihomo YAML，识别 VMess、VLESS、Trojan、Shadowsocks、Hysteria2、TUIC 等常见协议。
- **清洗与去重**：清理异常字符与超长名称，校验协议、主机与端口，剔除本机回环 / 未指定地址，按协议、服务器、端口与凭据去重，单次最多 160 个节点。
- **入库**：统一归入「自动挖掘 · 公共节点」分组，重复挖掘时原地更新；未连接时自动并发测速并标出可用线路，正在连接时提示重启引擎后再测速。

内置公开节点源：

| 名称 | 上游仓库 |
| --- | --- |
| v2rayfree 公共节点池 | `aiboboxx/v2rayfree` |
| Free-servers 每日节点 | `Pawdroid/Free-servers` |
| freenode 免费节点 | `ripaojiedian/freenode` |
| v2ray 节点集合 | `mfuu/v2ray` |
| get_subscribe 免费订阅 | `ermaozi/get_subscribe` |

> **风险提示**：公共免费节点来自第三方公开渠道，未经审核，可能存在高延迟、随时失效、流量被监听或注入等风险。请**不要**用于登录网银、邮箱、社交账号等敏感服务，也不要传输重要数据。自动挖节点仅在本地完成抓取、解析与测速，不上传任何数据。

---

## 星速模式

星速模式（Star Boost）面向重度用户，把内核的常用调校项集中开放。

### 预设

| 预设 | 定位 | 并发 | 测速超时 | TCP 并发 | 统一延迟 | TFO |
| --- | --- | --- | --- | --- | --- | --- |
| 均衡（日常推荐） | 日常使用 | 128 | 3000 ms | 开 | 开 | 开 |
| 极速（速度优先） | 追求低延迟 | 256 | 2500 ms | 开 | 开 | 开 |
| 稳定（弱网优选） | 弱网 / 稳定优先 | 64 | 5000 ms | 关 | 开 | 开 |
| 硬核（512 并发） | 激进调校 | 512 | 2000 ms | 开 | 开 | 开 |

选择预设后仍可继续修改单项参数（自动变为「自定义」）。

### 可调项目

- **并发与测速**：测速并发（8–512）、测速超时（1000–10000 ms）、测速 URL、`tcp-concurrent`、`unified-delay`、`tfo`、进程优先级、`geodata-loader`、`find-process-mode`。
- **传输与连接复用**：mux 总开关、协议（smux / yamux / h2mux）、最大连接数（1–32）、最大流（0–100）、padding、统计、仅 TCP；TCP 保活空闲时间（0–1800 秒）、保活间隔（0–120 秒）、禁用保活。
- **DNS 与域名嗅探**：fake-ip / redir-host、主 / 备 DoH 地址、域名嗅探、强制 DNS 映射、纯 IP 解析。
- **TUN 与内核加速**：TUN 栈（mixed / system / gvisor）、MTU（1280–9000）、严格路由。
- **原始配置覆写**：直接编辑附加 YAML 片段，合并后程序会重新写入受管字段（端口、模式、控制接口、节点、策略组、规则、TUN 等），避免配置失控；语法错误会给出中文提示。

> 修改星速参数后，连接中点击「立即应用」即可重启内核生效。过于激进的参数可能增加资源占用或影响特定网络环境下的稳定性，建议先使用预设。

---

## 安全与隐私

- **无遥测**：应用不包含统计、埋点或崩溃上报；订阅抓取、节点测速与挖节点抓取均由本机直接发起。
- **本地存储**：设置、节点与订阅仅保存在本机。桌面端数据目录默认为 `%APPDATA%\Wenxing VPN`（可在设置页一键打开），手机端保存在应用私有存储中。
- **系统代理可恢复**：写入系统代理前会备份原设置，断开或退出时恢复；异常退出后下次启动会自动恢复。
- **最小权限**：仅 TUN 模式需要管理员权限；手机端仅申请 VPN、网络状态、前台服务与通知权限。
- **日志**：诊断日志需手动导出，可能包含节点服务器地址，分享前请自行脱敏。
- **本地控制接口**：内核控制接口仅监听 `127.0.0.1` 随机端口，并使用每次启动生成的随机密钥。

---

## 常见问题 FAQ

**Q：为什么在仓库里找不到源代码？**  
A：Wenxing VPN 是闭源软件，本仓库仅用于发布官方安装包与文档，不提供源代码，也不接受源码相关请求。使用问题与 Bug 反馈欢迎提交 Issue。

**Q：TUN 模式提示需要管理员权限？**  
A：TUN 依赖 Wintun 创建虚拟网卡，必须由管理员权限进程加载。按界面提示点击「以管理员身份重启」即可；系统代理模式不需要管理员权限。

**Q：Windows 提示「未知发布者」或被 SmartScreen 拦截？**  
A：发布包未购买商业代码签名证书。请核对下载来源与 `SHA256SUMS.txt` 后选择「仍要运行」。使用自签名证书同样无法消除该提示。

**Q：连接后无法上网？**  
A：先断开连接，检查节点是否可用、测速是否超时；TUN 模式请确认以管理员身份运行且未被其他 VPN 占用虚拟网卡。可在星速模式中恢复「均衡」预设并清空原始覆写；仍无法解决时导出诊断日志排查。

**Q：异常退出后系统代理没有恢复？**  
A：程序会在下次启动时自动恢复上次残留的代理设置；也可在系统「代理」设置中手动关闭。若仍异常，请提交 Issue 并说明系统版本与复现步骤。

**Q：端口 7890 被占用怎么办？**  
A：程序会自动探测空闲高位端口，也可在设置中修改混合端口（1024–65535）。

**Q：自动挖节点有时节点少或全部超时？**  
A：公开免费节点源波动较大，可能临时失效、限流或受网络环境影响。程序已配置镜像回退与超时保护，可稍后重试或改用稳定的个人订阅。

**Q：自动挖到的节点安全吗？**  
A：公共免费节点由第三方维护，稳定性、隐私性与合法性无法保证，请勿用于敏感账号或重要数据；需要长期稳定使用时建议自建节点或使用可信订阅源。

**Q：手机版为什么只支持 WireGuard？**  
A：手机版基于 Android 系统 `VpnService` 与 WireGuard-Go 内核，不运行桌面端的内核，因此只支持 WireGuard `.conf`；其他协议请在电脑端使用。

**Q：真的比同类工具快 100 倍吗？**  
A：我们没有做过也无法证明「100 倍」的跨产品基准测试。软件实际实现的提速设计包括：并发延迟测试、mux 连接复用、TCP 并发、TCP Fast Open、统一延迟、可调保活与进程优先级等；实际速度主要取决于线路质量、运营商网络与设备环境。

**Q：支持 macOS / Linux / iOS 吗？**  
A：当前仅提供 Windows 桌面端与 Android 手机版。

---

## 合规声明

- 本软件仅供学习、网络技术交流与个人合法合规的网络管理用途。
- 请遵守所在国家或地区的法律法规、网络服务条款及监管要求，不得用于任何违法用途。
- 本软件不提供、不托管、不运营任何代理服务器；订阅链接、节点配置与公共免费节点均由用户自行提供或来自第三方公开渠道，开发者不对其可用性、安全性、合法性作任何保证。
- 软件按「现状」提供，不附带任何明示或暗示的担保；因使用或滥用本软件造成的任何直接或间接损失，开发者不承担责任。
- 请仅从本仓库下载官方原版；使用第三方修改版、破解版或重新签名版本产生的一切后果与开发者无关。

---

## 问题反馈

- 欢迎通过仓库 **Issues** 反馈 Bug 与建议，请附上：系统版本、应用版本、复现步骤、预期结果与实际结果。
- 涉及界面的问题建议附截图；涉及连接的问题可附脱敏后的诊断日志。
- 请勿在 Issue 中粘贴真实订阅链接、账号密码或未脱敏的节点信息。
- 安全漏洞请通过私密方式联系开发者，勿直接公开细节。

---

## 许可证与第三方组件

Wenxing VPN 为**闭源专有软件**。原创代码、界面设计、图标、文档与品牌名称版权归 **文星是德灵 Wenxing 工作室 · 周书逸(独立开发者)** 所有，保留所有权利。未经书面许可，不得复制、修改、反编译、反汇编、二次打包、重新签名或分发本软件及其衍生作品。完整条款见 [LICENSE](LICENSE)。

本软件在运行或分发时包含以下第三方组件，它们遵循各自的许可证，不受本软件专有许可影响：

| 组件 | 用途 | 许可证 / 说明 |
| --- | --- | --- |
| [mihomo (Clash.Meta)](https://github.com/MetaCubeX/mihomo) 1.19.35 | 电脑端网络内核（独立进程调用，未修改） | GPL-3.0；对应源码见上游仓库 |
| [Wintun](https://www.wintun.net/) 0.14.1 | Windows TUN 驱动（`wintun.dll`） | 预编译签名版遵循 Wintun Prebuilt Binaries License；源码为 GPL-2.0 |
| [WireGuard for Android](https://git.zx2c4.com/wireguard-android/) tunnel 1.0.20260102 | 手机版 WireGuard-Go 隧道库 | Apache-2.0 |
| [Electron](https://www.electronjs.org/) 45.8.2 | 电脑端运行时 | MIT（含 Chromium / Node.js 等组件声明） |
| [React](https://react.dev/) 19、[Vite](https://vite.dev/) 8 | 界面与构建工具 | MIT |
| [ws](https://github.com/websockets/ws)、[yaml](https://github.com/eemeli/yaml) | 网络与数据解析依赖 | MIT / ISC |
| [meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) | `geoip.metadb` 地理数据库 | 遵循上游仓库许可 |

详细组件来源、许可证链接与说明见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

---

## 致谢

感谢 [mihomo](https://github.com/MetaCubeX/mihomo)、[WireGuard](https://www.wireguard.com/)、[Wintun](https://www.wintun.net/)、[Electron](https://www.electronjs.org/)、[React](https://react.dev/)、[Vite](https://vite.dev/) 以及所有开源社区与公开节点源维护者。

<p align="center">
  <sub>© 2026 文星是德灵 Wenxing 工作室 · 周书逸（独立开发者）· 保留所有权利</sub>
</p>

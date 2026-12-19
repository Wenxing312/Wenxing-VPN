# 第三方组件声明 / Third-Party Notices

Wenxing VPN 为闭源专有软件，但在运行或分发时包含、调用或引用了以下第三方组件。
各组件版权归其各自作者所有，并遵循其各自许可证；本清单不修改、亦不替代各组件自身的许可证条款。
如需完整许可证文本，请查阅对应上游仓库或官方发布页。

| 组件 | 版本 | 使用方式 | 许可证 | 上游 / 源码 |
| --- | --- | --- | --- | --- |
| mihomo (Clash.Meta) | 1.19.35 | 电脑端网络内核，以独立进程方式调用，未修改内核二进制 | GPL-3.0 | <https://github.com/MetaCubeX/mihomo> |
| Wintun | 0.14.1 | Windows TUN 驱动（`wintun.dll` 预编译签名二进制，原样分发） | 预编译二进制：Wintun Prebuilt Binaries License；源码：GPL-2.0 | <https://www.wintun.net/> · <https://git.zx2c4.com/wintun> |
| WireGuard for Android (tunnel) | 1.0.20260102 | Android 手机版 WireGuard-Go 隧道库与各 ABI 原生库（构建时对字节码元数据做了兼容性处理，未修改协议逻辑） | Apache-2.0 | <https://git.zx2c4.com/wireguard-android/> |
| Electron | 45.8.2 | 电脑端应用运行时（内置 Chromium、Node.js 等，其许可声明随 Electron 分发） | MIT 及其他随附开源许可 | <https://www.electronjs.org/> |
| React / React DOM | 19.3.1 | 电脑端界面框架 | MIT | <https://react.dev/> |
| Vite | 8.4.4 | 电脑端前端构建工具 | MIT | <https://vite.dev/> |
| ws | 8.x | WebSocket 客户端 | MIT | <https://github.com/websockets/ws> |
| yaml | 2.x | YAML 解析 | ISC | <https://github.com/eemeli/yaml> |
| meta-rules-dat（geoip.metadb） | — | 地理数据库 | 遵循上游仓库许可 | <https://github.com/MetaCubeX/meta-rules-dat> |

## 关于 GPL-3.0 组件（mihomo）

- Wenxing VPN 以独立进程方式调用未修改的 mihomo 内核二进制，并通过本机回环接口与其通信。
- mihomo 的对应源码可从上游仓库获取：<https://github.com/MetaCubeX/mihomo>（版本标签 v1.19.35）。
- 如你基于本软件再分发包含 mihomo 的安装包，请自行遵守 GPL-3.0 关于随附许可证与源码提供的要求。

## 关于 Wintun

- `wintun.dll` 使用 WireGuard LLC 通过 <https://www.wintun.net/> 发布的官方预编译签名二进制，按其 Prebuilt Binaries License 原样分发，未做逆向、修改或去除标识。

## 关于 WireGuard for Android

- 手机版使用 `com.wireguard.android:tunnel` 库（Apache-2.0）。原库文件中的许可与版权信息归 WireGuard LLC 所有；构建脚本仅对字节码附加属性做兼容性剥离以通过 DEX 工具链，未更改隧道协议实现。

## 关于 Electron / Chromium

- Electron 安装包内置 Chromium 与 Node.js 等组件，相关版权与许可文本随 Electron 发行物提供，并可在 Electron 官方仓库查阅：<https://github.com/electron/electron>。

---

最后更新：2026-12-19（Wenxing VPN 1.0.0）

# 🌐 免费代理订阅 · 自动采集 / 实测筛选 / 按地区订阅

<p align="center">
  <a href="https://github.com/yizhidahaozi/dingyue/actions/workflows/update.yml"><img src="https://github.com/yizhidahaozi/dingyue/actions/workflows/update.yml/badge.svg?branch=main" alt="自动更新工作流"></a>
  <img src="https://img.shields.io/badge/更新频率-每6小时-2563eb" alt="每6小时更新">
  <img src="https://img.shields.io/badge/客户端-v2rayNG%20%7C%20Clash%20%7C%20sing--box-0f766e" alt="支持的订阅格式">
</p>

**公开来源采集 · 节点去重 · TCP 初筛 · 真实 HTTPS 代理请求检测**

[v2rayNG 快速订阅](#-v2rayng-快速开始) · [最近更新状态](#-最近一次更新状态) · [自动更新记录](https://github.com/yizhidahaozi/dingyue/actions) · [问题反馈](https://github.com/yizhidahaozi/free-vpn-subscriptions/issues)

> 本项目只整理公开分享的第三方代理配置，不运营代理服务器。节点可能随时失效；检测通过只代表测试时刻的连通性，**不代表匿名、安全、隐私保护或长期稳定**。

## ⚡ v2rayNG 快速开始

**Android 用户优先使用下面的 Base64 订阅地址：**

```text
https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/v2ray-base64.txt
```

复制地址，在 v2rayNG 的「订阅设置」中添加 URL，保存后返回主界面更新订阅。若该地址暂时无法访问，可尝试 [all.txt 兼容地址](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/all.txt)。

> `v2ray-base64.txt` 与 `all.txt` 是相同内容的 Base64 节点 URI 订阅；不要把它们当作 Clash YAML 或 sing-box JSON 配置文件导入。

## 📊 最近一次更新状态

<!-- AUTO-STATS-START -->
> **最近成功更新：** 2026-12-28 23:51:02（北京时间，UTC+8）
> **本轮采集：** 21,194 条受支持 URI · **TCP 可达：** 6,274 个
> **实际代理测试：** 400 个 · **实测可用并已发布：** 176 个
> **历史稳定订阅：** [59 个节点](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/stable.txt)
> **延迟分级订阅：** [低延迟 21](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-latency/v2ray/low.txt) · [中延迟 109](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-latency/v2ray/medium.txt) · [高延迟 46](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-latency/v2ray/high.txt)
> **地区覆盖：** 37 个国家 / 地区 · **成功获取来源端点：** 51 个
> **协议分布：** SS 54 · TROJAN 0 · VLESS 32 · VMESS 90
<!-- AUTO-STATS-END -->

统计口径说明：
- **采集 URI**：从公开来源获取并识别出的受支持节点链接数量，去重前。
- **解析配置数**（`parsed_proxy_config_count`）：成功解析为受支持代理配置的数量，尚未去重。
- **去重配置数**（`unique_proxy_config_count`）：按规范化后的完整已解析配置字段去重；节点名称不参与身份判断。
- **重复配置数**（`duplicate_proxy_config_count`）：解析成功的配置数减去去重后的配置数。
- **不同服务器端点数**（`unique_server_endpoint_count`）：不同服务器地址与端口组合的数量。同一端点可以承载多种不同代理配置，不能仅凭 IP 和端口合并。
- **多配置端点数**（`server_endpoints_with_multiple_configs_count`）：对应两个或更多不同代理配置的服务器端点数量。
- **TCP 可达数**（`unique_tcp_reachable_count`）：去重配置中服务器端口可建立 TCP 连接的数量；不代表代理协议可用。
- **实际代理测试数**（`proxy_tested_count`）：本轮通过 sing-box + 本地 SOCKS5 + HTTPS 请求进行实际验证的配置数量；每轮采用轮换抽样，不覆盖全部候选。
- **实测可用数**（`proxy_usable_count`）：实际代理请求验证通过并进入发布订阅的数量。
- 去重依据是解析器当前识别的完整配置字段（排除显示名称）；若要支持新的 URI 参数，仍需同步扩展 URI 解析及 sing-box 配置映射，不能把尚未解析的参数视为已纳入身份判断。
- **TCP 可达**：服务器端口能建立 TCP 连接的去重节点数；这不代表代理协议可用。
- **实测可用**：通过 sing-box 出站 + 本地 SOCKS5 入站 + HTTPS 请求的节点数，是订阅实际收录数。
- **地区数**：按节点出口 IP 的 GeoIP 国家/地区信息分类；GeoIP 结果可能存在误差。
- 更新时间显示北京时间（UTC+8）；订阅每 6 小时自动检查一次，手动触发也会更新。

## 🚀 订阅链接总表

**复制链接 → 在客户端选择“从 URL 导入 / 添加订阅” → 粘贴 → 更新订阅。**

### 直连订阅（GitHub Raw）

适合 GitHub Raw 访问正常的网络。以下为完整订阅地址：

| 客户端 / 格式 | 说明 | 直连订阅地址 |
|---|---|---|
| **v2rayNG / v2rayN** | Base64 节点 URI；Android v2rayNG 首选 | [v2ray-base64.txt](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/v2ray-base64.txt) |
| v2rayNG / v2rayN（兼容文件名） | 与 v2ray-base64.txt 内容完全一致 | [all.txt](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/all.txt) |
| **Clash / Mihomo / Clash Verge** | Clash YAML 配置 | [clash.yaml](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/clash.yaml) |
| **sing-box** | sing-box JSON 配置 | [singbox.json](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/singbox.json) |

### 国内网络加速订阅（第三方 GitHub 代理）

如果 GitHub Raw 直连较慢或无法访问，可尝试以下加速地址。加速服务由第三方提供，稳定性和可用性不由本项目保证。

| 客户端 / 格式 | 加速订阅地址 |
|---|---|
| **v2rayNG / v2rayN** | [all.txt（国内加速）](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/all.txt) |
| v2rayNG / v2rayN（兼容别名） | [v2ray-base64.txt（国内加速）](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/v2ray-base64.txt) |
| **Clash / Mihomo / Clash Verge** | [clash.yaml（国内加速）](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/clash.yaml) |
| **sing-box** | [singbox.json（国内加速）](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/singbox.json) |

备用加速入口：[ghproxy.net](https://ghproxy.net/)（如需使用，可将上面的 Raw 完整 URL 拼接在其域名后；第三方服务可能限流或调整规则）。

### 按国家 / 地区订阅（v2rayNG Base64）

每个地区一个独立订阅文件，只包含该地区 GeoIP 出口节点。下表由最近一次成功运行的 manifest 自动生成：

<!-- AUTO-COUNTRIES-START -->
| 国家 / 地区 | 可用节点 | 直连订阅 | 国内加速订阅 |
|---|---:|---|---|
| 日本 (JP) | 69 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/JP.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/JP.txt) |
| 美国 (US) | 30 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/US.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/US.txt) |
| 德国 (DE) | 8 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/DE.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/DE.txt) |
| 英国 (GB) | 8 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/GB.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/GB.txt) |
| 法国 (FR) | 5 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/FR.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/FR.txt) |
| 西班牙 (ES) | 4 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/ES.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/ES.txt) |
| 意大利 (IT) | 4 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/IT.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/IT.txt) |
| 瑞典 (SE) | 4 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/SE.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/SE.txt) |
| 新加坡 (SG) | 4 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/SG.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/SG.txt) |
| 瑞士 (CH) | 3 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/CH.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/CH.txt) |
| 荷兰 (NL) | 3 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/NL.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/NL.txt) |
| 奥地利 (AT) | 2 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/AT.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/AT.txt) |
| 比利时 (BE) | 2 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/BE.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/BE.txt) |
| HU (HU) | 2 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/HU.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/HU.txt) |
| 挪威 (NO) | 2 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/NO.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/NO.txt) |
| 波兰 (PL) | 2 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/PL.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/PL.txt) |
| 罗马尼亚 (RO) | 2 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/RO.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/RO.txt) |
| 土耳其 (TR) | 2 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/TR.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/TR.txt) |
| 南非 (ZA) | 2 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/ZA.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/ZA.txt) |
| 阿联酋 (AE) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/AE.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/AE.txt) |
| AL (AL) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/AL.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/AL.txt) |
| CN (CN) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/CN.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/CN.txt) |
| DK (DK) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/DK.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/DK.txt) |
| 埃及 (EG) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/EG.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/EG.txt) |
| 芬兰 (FI) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/FI.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/FI.txt) |
| GR (GR) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/GR.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/GR.txt) |
| 中国香港 (HK) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/HK.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/HK.txt) |
| 印度尼西亚 (ID) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/ID.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/ID.txt) |
| 爱尔兰 (IE) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/IE.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/IE.txt) |
| 韩国 (KR) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/KR.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/KR.txt) |
| 哈萨克斯坦 (KZ) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/KZ.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/KZ.txt) |
| 摩尔多瓦 (MD) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/MD.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/MD.txt) |
| 秘鲁 (PE) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/PE.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/PE.txt) |
| 俄罗斯 (RU) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/RU.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/RU.txt) |
| 泰国 (TH) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/TH.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/TH.txt) |
| TM (TM) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/TM.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/TM.txt) |
| 越南 (VN) | 1 | [直连](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/VN.txt) | [加速](https://gh-proxy.com/https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/by-country/v2ray/VN.txt) |

国内加速链接由第三方 GitHub 代理转发；如不可用，请切换直连或稍后重试。
<!-- AUTO-COUNTRIES-END -->

**地区订阅说明：** 文件名使用 ISO 国家/地区代码，例如 `JP.txt`、`US.txt`。每个文件均为 Base64 编码的原始 V2Ray URI 列表，可在 v2rayNG 中作为订阅 URL 添加。

### 状态与数据文件

| 文件 | 用途 |
|---|---|
| [manifest.json](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/manifest.json) | 更新时间、来源、采集量、测试量、地区分布、节点延迟等详细统计 |
| [status.json](https://raw.githubusercontent.com/yizhidahaozi/free-vpn-subscriptions/main/output/status.json) | 最近一次成功更新的简明状态和节点数量 |
| [全部订阅文件目录](https://github.com/yizhidahaozi/free-vpn-subscriptions/tree/main/output) | 查看当前发布的全部文件 |
| [地区订阅目录](https://github.com/yizhidahaozi/free-vpn-subscriptions/tree/main/output/by-country/v2ray) | 查看所有国家 / 地区的 v2rayNG 订阅 |

## 📱 客户端导入说明

### Android：v2rayNG（推荐使用 v2ray-base64.txt）

1. 复制上方 **v2ray-base64.txt 直连地址**；如果直连无法获取，再尝试 all.txt 兼容地址或“国内网络加速”地址。
2. 打开 v2rayNG，进入侧边栏的订阅分组 / 订阅设置（不同版本名称略有差异）。
3. 添加订阅，备注可填写“免费节点合集”，将 URL 粘贴到地址栏并保存。
4. 返回主界面，点击更新订阅；节点列表出现后选择节点并连接。
5. 如果总订阅节点太多，可改用 `JP.txt`、`US.txt` 等地区订阅。

### Clash / Mihomo

将 `clash.yaml` URL 作为远程配置 / 订阅添加，然后更新配置并选择代理策略组。

### sing-box

将 `singbox.json` 下载为配置文件后导入 sing-box。注意：这是 sing-box 原生 JSON，不是 v2rayNG 的 Base64 订阅格式。

**格式区别：** `all.txt` 和 `v2ray-base64.txt` 是内容一致的 Base64 编码 V2Ray URI 订阅；`clash.yaml` 是 Clash / Mihomo 配置；`singbox.json` 是 sing-box 原生配置。不要把不同格式当作同一种配置导入。

## 🧭 常见问题

**订阅更新失败或一直获取不到内容？**
- 先检查设备能否访问 GitHub Raw；如果不行，尝试上方第三方加速地址。
- 加速地址由第三方提供，可能限流、失效或改变规则；不要向加速服务提交私人订阅或敏感信息。
- 也可以稍后重试，公开节点源和网络状况可能临时波动。

**导入后没有节点或节点无法连接？**
- 确认导入的是与客户端匹配的格式：v2rayNG 使用 Base64 URI 订阅，Clash 使用 YAML，sing-box 使用 JSON。
- 更新订阅后重新选择节点；节点可能在发布后失效，换用地区订阅或稍后更新。
- sing-box 测试通过不等于每个客户端、每种网络环境都能连接。

**为什么候选数量远大于最终节点数量？**
- 候选数量包含重复及未通过测试的 URI；TCP 可达也不等于代理可用。
- 每轮只轮换抽样测试有限数量的节点，最终只发布真实 HTTPS 代理请求测试通过的节点。

## 🧪 节点如何筛选

1. 从多个公开订阅源获取内容，尝试解码 Base64，并只保留当前支持的 VMess、VLESS、Trojan、Shadowsocks URI。
2. 解析节点、去重，并检测服务器 TCP 端口。
3. 从 TCP 可达池中轮换抽样，生成 sing-box outbound 配置。
4. 启动本地 SOCKS5 入站，通过节点请求 HTTPS 测试地址。
5. 日本候选节点有额外的 DNS / 地区优先筛选和独立复测；最终只发布通过测试的原始 URI。
6. 按真实 HTTPS 请求耗时排序，并按出口 GeoIP 国家 / 地区生成分组订阅。

**重要限制：** 每轮只抽样测试一部分 TCP 可达节点，不代表每个候选节点都在本轮测试过。sing-box 测试通过不等于所有客户端、网络环境都能连接；节点也可能在发布后失效。延迟是 HTTPS 请求耗时，不是带宽或下载速度测试。

## 🔄 自动更新机制

- GitHub Actions 每 **6 小时**自动运行一次，也支持手动触发。
- 自动化仓库：[yizhidahaozi/dingyue](https://github.com/yizhidahaozi/dingyue)
- 运行记录：[GitHub Actions](https://github.com/yizhidahaozi/dingyue/actions)
- 订阅发布仓库：[yizhidahaozi/free-vpn-subscriptions](https://github.com/yizhidahaozi/free-vpn-subscriptions)
- 如果本轮没有生成有效可用节点，脚本会阻止发布，避免空订阅覆盖上一版结果。

## 🧰 常用客户端与官方项目

以下列出常见代理客户端的项目主页或官方发布页。请优先从项目官方渠道下载，并根据设备系统选择版本；应用商店上架情况可能因国家 / 地区而不同。

| 客户端 | 支持系统 | 官方地址 |
|---|---|---|
| **sing-box** | macOS / Linux / Android / iOS | [官方客户端文档](https://sing-box.sagernet.org/clients/) |
| **FlClash** | macOS / Linux / Windows / Android | [GitHub 项目](https://github.com/chen08209/FlClash) |
| **Clash Verge Rev** | Windows / macOS / Linux | [GitHub 项目](https://github.com/clash-verge-rev/clash-verge-rev) |
| **Clash Meta for Android** | Android | [GitHub 项目](https://github.com/MetaCubeX/ClashMetaForAndroid) |
| **ClashX Meta** | macOS | [GitHub 项目](https://github.com/MetaCubeX/ClashX.Meta) |
| **v2rayN** | Windows | [GitHub 项目](https://github.com/2dust/v2rayN) |
| **v2rayNG** | Android | [GitHub 项目](https://github.com/2dust/v2rayNG) |
| **V2rayU** | macOS | [GitHub 项目](https://github.com/yanue/V2rayU) |

**怎么选：** Android 用户可优先尝试 v2rayNG；需要 Clash 配置的用户可选择 FlClash、Clash Meta for Android 或 Clash Verge Rev；跨平台用户可查看 sing-box 的官方客户端说明。不同客户端支持的协议和配置字段并不完全相同。

## 📣 社区与每日更新

- Telegram 频道：[v2ray 免费节点每日更新](https://t.me/lsmoo)
- 自动更新记录：[GitHub Actions](https://github.com/yizhidahaozi/dingyue/actions)
- 本项目只整理公开发布的节点链接并进行自动化检测；节点来源、运营者及安全性无法保证。请勿用于违法活动，也不要通过不可信节点传输敏感信息。

## 🔐 安全提醒

这些节点来自互不相关的第三方，无法审计其运营者、日志策略或实际行为。HTTPS 能保护浏览器与目标网站之间的内容传输，但不能让不可信代理变得可信。

- 不要通过免费节点登录银行、支付、邮箱或其他重要账户。
- 不要传输密码、个人身份信息、公司机密或其他敏感内容。
- 不要安装节点来源要求的未知证书、应用或可执行文件。
- 请自行评估风险，并遵守所在地法律法规。

## 📄 免责声明

本项目只整理公开发布的代理配置并提供自动化检测工具，不运营代理服务器，不保证节点的可用性、速度、稳定性、安全性或合法性。节点测试结果仅代表检测时刻和检测环境下的表现。使用者需自行承担使用风险。

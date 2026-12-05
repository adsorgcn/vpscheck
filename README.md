# VPS 流媒体解锁与 AI 检测脚本 · vpscheck (IP 纯净度 / 五网回程 / 跑分)

<div align="center">

[![GitHub Stars](https://img.shields.io/github/stars/adsorgcn/vpscheck?style=flat-square&logo=github)](https://github.com/adsorgcn/vpscheck/stargazers)
[![Latest Release](https://img.shields.io/github/v/release/adsorgcn/vpscheck?style=flat-square&color=blue)](https://github.com/adsorgcn/vpscheck/releases)
[![CI Status](https://img.shields.io/github/actions/workflow/status/adsorgcn/vpscheck/auto-release.yml?branch=main&style=flat-square&label=CI)](https://github.com/adsorgcn/vpscheck/actions)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](https://github.com/adsorgcn/vpscheck)
[![Platform](https://img.shields.io/badge/Linux-Debian%20|%20Ubuntu%20|%20Rocky%20|%20AlmaLinux%20|%20Alpine-orange?style=flat-square)](#检测模块全景表)

**零误报检测 ChatGPT / Claude Code / Cursor / Grok / Netflix · IP 家宽与风险鉴定 · 五网回程路由 · `--json` 输出**

**中文文档** · **[English Documentation](./README_EN.md)**

</div>

<p align="center">
  <img src="./assets/terminal-preview.png" alt="vpscheck v4.0.0 AI Unlock, IP Purity and China Route Preview" width="880" />
</p>

---

## 一键验机命令

**交互式全功能菜单（默认推荐）：**

```bash
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh)
```

备用 `wget` 命令：

```bash
wget -O vpscheck.sh https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh && bash vpscheck.sh
```

**高频极速直跑命令（老手与自动化巡检常用）：**

```bash
# 3 秒极速验明全部 15 项 AI 大模型与 Claude Code / Cursor 可用性（跳过回程路由等待）
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh) -r 5 --skip-route

# 输出纯净 JSON 结构化报告（供运维脚本或 AI Agent 直接解析，无颜色乱码）
curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh | bash -s -- -r 5 --json

# 一键跑完全部流媒体 + AI + IP 纯净度 + 五网回程并导出纯文本报告
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh) -r 1 -o /tmp/vps_report.txt

# 挂本地 SOCKS5 / HTTP 代理测试节点出口解锁质量
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh) -P socks5://127.0.0.1:1080 -r 5 --skip-route
```

---

## 为什么很多老检测脚本在 2026 年测不准了？

不少传统流媒体与 AI 检测脚本直接用 `curl` 硬抓网页首页，一旦撞上 Cloudflare Turnstile 终端指纹盾收到 `HTTP 403`，就把干净的北美原生 IP 冤枉成「地区不支持」。`vpscheck v4.0` 从探测机理上重做了整套探针：

| 对比维度 | 传统 VPS 检测脚本 | `adsorgcn/vpscheck` v4.0 |
|---------|-------------------|--------------------------|
| **Claude / Sora / Perplexity 准确度** | 直接抓网页吃 Cloudflare `403` 盾，美加原生家宽也全报红叉屏蔽 | 联合 `cdn-cgi/trace` 边缘出口与官方 API 探针（`api.anthropic.com` 等），**零假 `403` 误报** |
| **AI 编程生产力覆盖** | 仅测网页版 ChatGPT，不测开发接口 | 完整覆盖 **Claude Code**、**Cursor Agent (`api2.cursor.sh`)**、**Google AI Studio API**、**OpenAI API**、**Grok (`api.x.ai`)**、**DeepSeek**、**Kimi** |
| **IP 纯净度与家宽鉴定** | 爬 AbuseIPDB 网页被拦后静默当成 `0` 举报，脏 IP 永远显示假绿 | 接入免密钥 `ipapi.is` 反向解析（**PTR/rDNS 家宽与机房特征**）+ `ip-api` + `Scamalytics` 欺诈分三重交叉评估 |
| **国内回程线路追踪** | 需单独再下载第二个回程脚本 | 内置电信（`CN2 GIA AS4809 / 163`）、联通（`AS9929 / 4837`）、移动（`CMI AS58453`）、教育网、广电五网并行追踪与绕路告警 |
| **AI Agent 与自动化** | 纯彩色文本糊满终端，程序无法解析 | 原生支持 `--json` 输出完整结构化 JSON 报告，支持 `-P` 代理与 `-I` 指定网卡 |

---

## 检测模块全景表

| `-r` 编号 | 模块名称 | 检测范围明细 |
|-----------|----------|--------------|
| `1` | **全部解锁检测** | 一次跑通全球流媒体 + 亚太流媒体 + 音乐短视频 + AI 服务 + 体育工具 |
| `2` | **全球流媒体** | Netflix（自制剧/非自制剧 + 解锁区号）· Disney+ · HBO Max · Hulu · Prime Video · Apple TV+ · Paramount+ · Peacock |
| `3` | **亚太流媒体** | HotStar · Bahamut（巴哈姆特动画疯）· AbemaTV · NicoNico · TVBAnywhere+ |
| `4` | **音乐与短视频** | Spotify 注册区 · YouTube Premium · YouTube CDN 节点归属 · TikTok 区号 |
| `5` | **AI 与编程工具** | ChatGPT Web · OpenAI API · Gemini · Google AI Studio API · **Claude / Claude Code** · **Cursor Agent** · Grok (xAI) · Perplexity · Sora · Mistral · Poe · Copilot · DeepSeek · Kimi |
| `6-7` | **体育英国与游戏** | DAZN · F1 TV · BBC iPlayer · Steam 商店结算货币区 |
| `8-9` | **延迟与 IPv6** | Google / Cloudflare / Netflix / OpenAI 等核心节点握手延迟 · IPv6 连通与解锁 |
| `10-15` | **硬件与三网测速** | CPU/内存/虚拟化识别 · SSD/NVMe 顺序与 4K 随机读写 · 三网全节点/快速测速 · 官方源 UnixBench 跑分 |
| `16` | **五网回程路由** | 中国电信 / 联通 / 移动 / 教育网 / 广电 逐跳 ASN、地理位置与美欧绕路检测 |

---

## 常见问题（FAQ）

<details>
<summary><b>1. 为什么用别的脚本测美国 VPS 显示 Claude 不支持，用 vpscheck 显示正常解锁？</b></summary>

因为 `claude.ai`、`perplexity.ai`、`sora.com` 网页前端开启了严格的 Cloudflare TLS 指纹校验，普通终端 `curl` 访问网页会直接返回 `403` 验证页。旧脚本把所有 `403` 当作地区封锁就会误报；`vpscheck v4.0` 通过 Cloudflare 边缘 `trace` 出口国家与 `api.anthropic.com` 真实接口状态码（解锁区返回 `401` 鉴权提示，封锁区返回 `403` 拒绝）双重核验，结果与真实浏览器和 Claude Code 终端一致。
</details>

<details>
<summary><b>2. 怎么判断买到的 VPS 是真原生家宽（ISP）还是机房广播 IP？</b></summary>

看脚本顶部「IP 节点分析报告」里的三项指标：`IP 类型` 是否为 `🏠 家庭宽带 IP (Residential)`、`rDNS 主机特征` 是否带有宽带运营商反向域名（而非 `vps / cloud / host` 或无 PTR），以及 `Scamalytics` 欺诈风险分是否低于 `25` 分。三项全绿即为高质量家宽节点。
</details>

<details>
<summary><b>3. 怎么在代理节点（如本地 xray / sing-box / clash 端口）上直接测出口解锁？</b></summary>

无需上远端机器，直接通过 `-P` 参数传入代理地址即可：`bash vpscheck.sh -P socks5://127.0.0.1:1080 -r 5 --skip-route`，3 秒就能测出该代理出口对全部 AI 与流媒体的支持情况。
</details>

---

## 新购 VPS 开荒黄金搭档

验完机确认 IP 纯净度与线路达标后，顺手一行命令开启 BBR / BBRv3 跑满跨国带宽：

* **[adsorgcn/bbr-script](https://github.com/adsorgcn/bbr-script)**：Linux 原生 BBR 与官方 **XanMod BBRv3** 一键加速脚本，支持按物理内存自动分级调优 TCP 缓冲区与国内外软件源智能分流。
* **[ilang-ai/autocode](https://github.com/ilang-ai/autocode)**：基于确定性判断层的一站式自动编程与安全部署开源套件。

---

## Star 增长趋势

[![Star History Chart](https://api.star-history.com/svg?repos=adsorgcn/vpscheck&type=Date)](https://star-history.com/#adsorgcn/vpscheck&Date)

## 开源协议

本项目基于 MIT License 开源发布。如果帮你挑到了好机器或排掉了烂 IP，欢迎点一颗 **Star** 支持。

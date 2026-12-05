# VPS 全能检测脚本 · vpscheck

<div align="center">

![Version](https://img.shields.io/badge/version-4.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![System](https://img.shields.io/badge/system-Debian%20|%20Ubuntu%20|%20Rocky%20|%20AlmaLinux%20|%20Alpine-orange.svg)

**AI 与编程 Agent 连通性 · 全球流媒体解锁 · IP 纯净度与 rDNS 鉴定 · 五网回程路由 · 性能基准**

中文说明 · [English Documentation](./README_EN.md)

</div>

---

## v4.0.0 核心升级亮点

- **根治 Cloudflare 盾导致的 AI 假屏蔽误报**：全面改用边缘 `cdn-cgi/trace` 与官方 API 探针（`chatgpt.com` + iOS 状态源、`api.anthropic.com`、Google AI Studio 前置地域校验、`api.x.ai`、`kimi.com`），彻底消除旧版因 `curl` 触发网页盾 `403` 把北美/欧洲干净 IP 误判为「地区不支持」的问题。
- **新增 AI 编程生产力工具检测**：覆盖 **Claude / Claude Code**、**Cursor Agent API (`api2.cursor.sh`)**、**Google AI Studio API**、**OpenAI API**、**Grok (xAI)**、**DeepSeek** 与 **Kimi**。
- **修复 IP 纯净度与风险评分**：替换已对终端封禁的旧抓取源，接入免密钥 `ipapi.is` 反向解析（PTR/rDNS 原生宽带与机房托管特征识别）+ `ip-api` + `Scamalytics` 欺诈分三重交叉验证。
- **修复命令行子 Shell 丢参问题并支持 `--json` 输出**：修复 `-P` 代理、`-I` 网卡、`-o` 导出文件与 `-h` 帮助参数在子进程丢失的问题；新增 `--json` 机器可读报告输出与 `--skip-route` 极速单模块模式，AI Agent 巡检机器一行命令直读 JSON。
- **清理失效镜像源**：切换 UnixBench 至官方 `kdlucas/byte-unixbench` 上游归档源，移除已失效的第三方中转死链。

---

## 快速开始

### 1. 交互式全功能菜单

```bash
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh)
```

### 2. 高频命令行直跑示例

```bash
# 3 秒极速检测全部 AI 大模型与 Claude Code / Cursor 可用性（跳过回程路由等待）
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh) -r 5 --skip-route

# 输出结构化 JSON 检测报告供脚本或 AI Agent 直接读取
curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh | bash -s -- -r 5 --json

# 运行全部 16 项流媒体与 AI 解锁检测并保存纯文本报告
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh) -r 1 -o /tmp/vps_report.txt

# 通过指定 SOCKS5 / HTTP 代理检测出口节点质量
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh) -P socks5://127.0.0.1:1080 -r 5 --skip-route
```

---

## 检测模块一览

| 编号 | 模块 | 覆盖内容 |
|------|------|----------|
| `1` | 全部解锁检测 | 全球流媒体 + 亚太流媒体 + 音乐短视频 + AI 服务 + 体育与工具 |
| `2` | 全球流媒体 | Netflix · Disney+ · HBO Max · Hulu · Prime Video · Apple TV+ · Paramount+ · Peacock |
| `3` | 亚太流媒体 | HotStar · Bahamut 动画疯 · AbemaTV · NicoNico · TVBAnywhere+ |
| `4` | 音乐与短视频 | Spotify · YouTube Premium · YouTube CDN · TikTok |
| `5` | AI 与编程工具 | ChatGPT · OpenAI API · Gemini · Google AI Studio · Claude / Claude Code · Cursor · Grok · Perplexity · Sora · DeepSeek · Kimi · Mistral · Poe · Copilot |
| `8-9` | 延迟与 IPv6 | 全球主流 CDN 握手延迟 · IPv6 连通与流媒体解锁 |
| `10-15` | 硬件与带宽基准 | 系统配置 · SSD/NVMe 读写 I/O · 三网全节点/快速测速 · UnixBench 跑分 |
| `16` | 五网回程路由 | 电信 (`CN2 GIA/163`) · 联通 (`AS9929/4837`) · 移动 (`CMI`) · 教育网 · 广电 逐跳追踪与绕路告警 |

---

## 开源协议

MIT License · [adsorgcn/vpscheck](https://github.com/adsorgcn/vpscheck)

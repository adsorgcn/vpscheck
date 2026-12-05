# vpscheck · Linux VPS Benchmark, AI Agent & Streaming Unlock Script

<div align="center">

[![GitHub Stars](https://img.shields.io/github/stars/adsorgcn/vpscheck?style=flat-square&logo=github)](https://github.com/adsorgcn/vpscheck/stargazers)
[![Latest Release](https://img.shields.io/github/v/release/adsorgcn/vpscheck?style=flat-square&color=blue)](https://github.com/adsorgcn/vpscheck/releases)
[![CI Status](https://img.shields.io/github/actions/workflow/status/adsorgcn/vpscheck/auto-release.yml?branch=main&style=flat-square&label=CI)](https://github.com/adsorgcn/vpscheck/actions)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](https://github.com/adsorgcn/vpscheck)

**Zero-False-403 AI & Coding Agent Checks · Global Streaming Unlock · IP Purity & rDNS Risk · 5-ISP Route · JSON CLI**

**[中文文档](./README.md)** · **English Documentation**

</div>

<p align="center">
  <img src="./assets/terminal-preview.png" alt="vpscheck v4.0.0 preview" width="880" />
</p>

---

## Quick Start

```bash
# Interactive menu
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh) --en

# 3-second check for 15 AI services & coding agents (ChatGPT, Claude Code, Cursor, Gemini, Grok, Sora)
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh) -r 5 --skip-route

# Structured JSON output for automated server fleets & AI DevOps agents
curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh | bash -s -- -r 5 --json

# Test outbound quality through a local SOCKS5 or HTTP proxy
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh) -P socks5://127.0.0.1:1080 -r 5 --skip-route
```

---

## Why `vpscheck` v4.0?

| Capability | Typical VPS Benchmark / Unlock Scripts | `adsorgcn/vpscheck` v4.0 |
|------------|----------------------------------------|--------------------------|
| **AI Geo-Unlock Accuracy** | Naive `curl` hits Cloudflare Turnstile `403` on `claude.ai` & `sora.com`, causing false failures on clean US/EU IPs | Combines Cloudflare `cdn-cgi/trace` + official API probes (`api.anthropic.com`, OpenAI status, Google AI Studio) with **zero false `403`s** |
| **Developer Coding Stack** | Checks consumer web chat only | Verifies **Claude Code**, **Cursor Agent (`api2.cursor.sh`)**, **Google AI Studio API**, **OpenAI API**, **xAI Grok**, **DeepSeek**, and **Mistral** |
| **IP Purity & Residential Check** | Blocked HTML scrapes silently report `0` abuse | Cross-checks `ipapi.is` PTR/rDNS host signatures, `ip-api` hosting/proxy flags, and `Scamalytics` fraud score |
| **China Return Routing** | Requires separate traceroute tools | Built-in parallel 5-ISP return trace (`CN2 GIA AS4809`, `CU AS9929`, `CMI AS58453`, `CERNET2`, `CBN`) |
| **Agent & CI Automation** | ANSI-colored text only | Clean `--json` telemetry output for scripts and AI infrastructure agents |

---

## Companion Toolkits

* **[adsorgcn/bbr-script](https://github.com/adsorgcn/bbr-script)**: One-command Linux BBR and official XanMod `BBRv3` optimizer with RAM-adaptive TCP buffer scaling.
* **[ilang-ai/autocode](https://github.com/ilang-ai/autocode)**: Spec-driven autonomous coding and deployment suite powered by deterministic iLang v5.0 judgment.

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=adsorgcn/vpscheck&type=Date)](https://star-history.com/#adsorgcn/vpscheck&Date)

## License

MIT License · [adsorgcn/vpscheck](https://github.com/adsorgcn/vpscheck)

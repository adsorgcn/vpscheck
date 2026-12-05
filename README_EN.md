# vpscheck · All-in-One Linux VPS, AI Agent & Streaming Inspector

<div align="center">

![Version](https://img.shields.io/badge/version-4.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Platform](https://img.shields.io/badge/platform-Linux%20Bash%204.0+-orange.svg)

**AI & Coding Agent Unlock · Global Streaming · IP Purity & rDNS Risk · 5-ISP Route Trace · Benchmarks**

[中文文档](./README.md) · English Documentation

</div>

---

## What's New in v4.0.0

- **Zero False-403 AI Probes**: Uses `cdn-cgi/trace` + official API status probes (`chatgpt.com`, `api.anthropic.com`, Google AI Studio geo-probe, `api2.cursor.sh`, `api.x.ai`, `kimi.com`) instead of naive web-page `curl` checks that previously triggered Cloudflare Turnstile false negatives.
- **AI Coding Stack Readiness**: Verifies direct connectivity for **Claude Code**, **Cursor Agent**, **Google AI Studio**, **OpenAI API**, **xAI Grok**, **DeepSeek**, and **Mistral**.
- **Accurate IP Purity & rDNS Scoring**: Combines `ipapi.is` PTR/rDNS residential-vs-hosting classification, `ip-api`, and `Scamalytics` fraud scoring.
- **Agent-Ready `--json` Mode**: Emits clean, structured JSON telemetry for automated server auditing and AI DevOps agents.

---

## Quick Start

```bash
# Interactive menu
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh) --en

# Fast 3-second AI & Coding Agent unlock check
bash <(curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh) -r 5 --skip-route

# Structured JSON output for scripts and AI Agents
curl -sL https://raw.githubusercontent.com/adsorgcn/vpscheck/main/vpscheck.sh | bash -s -- -r 5 --json
```

---

## License

MIT License · [adsorgcn/vpscheck](https://github.com/adsorgcn/vpscheck)

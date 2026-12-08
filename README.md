# Neon Banana API Starter Kit — Python, Node.js & cURL (by BeatAPI)

[![Powered by BeatAPI](https://img.shields.io/badge/Powered%20by-BeatAPI-1258ff?style=flat-square)](https://beatapi.io/nano-banana-2-1-api)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> **Watchlist Notice:** Neon Banana is an unconfirmed rumored image model with no public API route yet. This repository provides production-ready BeatAPI integrations running today on live **Nano Banana 2.1** (`nano-banana-2.1`) and **Nano Banana Pro** (`nano-banana-pro`), with a configurable `BEATAPI_MODEL` override for instant Day-0 migration.

Zero-dependency **Python 3**, **Node.js 20+**, and **cURL** starter examples plus a local cost estimator for calling **Neon Banana** (`nano-banana-2.1`) through BeatAPI's unified gateway (`POST https://api.beatapi.io/v1/images/tasks`).

- **Live Model Page & Playground:** [beatapi.io/nano-banana-2-1-api](https://beatapi.io/nano-banana-2-1-api)
- **All BeatAPI Models:** [beatapi.io/models](https://beatapi.io/models)
- **Get an API Key:** [beatapi.io/dashboard/api-keys](https://beatapi.io/dashboard/api-keys)

## Verified Live BeatAPI Pricing

| Tier | BeatAPI Rate | Notes |
| --- | --- | --- |
| `1K (nano-banana-2.1)` | **$0.016** / image | $0.016 per image |
| `2K (nano-banana-2.1)` | **$0.018** / image | $0.018 per image |
| `4K (nano-banana-2.1)` | **$0.035** / image | $0.035 per image |
| `4K (nano-banana-pro)` | **$0.044** / image | $0.044 per image (Pro tier) |

## Quick Start

```bash
git clone https://github.com/BeatAPI/neon-banana-api.git
cd neon-banana-api
export BEATAPI_API_KEY=sk-your-beatapi-key

# Estimate cost locally (no API key required)
node scripts/estimate-cost.mjs 5

# Run with Node.js 20+ (zero dependencies)
node node/quickstart.mjs

# Or run with Python 3 (zero dependencies)
python3 python/client.py
```

## Related BeatAPI Projects

- **Live BeatAPI Model Page:** [beatapi.io/nano-banana-2-1-api](https://beatapi.io/nano-banana-2-1-api)
- **Nano Banana Pro API:** [beatapi.io/nano-banana-pro-api](https://beatapi.io/nano-banana-pro-api)
- **BeatAPI Model Directory:** [beatapi.io/models](https://beatapi.io/models)
- **BeatAPI/awesome-nano-banana-3-prompts:** [github.com/BeatAPI/awesome-nano-banana-3-prompts](https://github.com/BeatAPI/awesome-nano-banana-3-prompts)
- **MCP Server (Claude / Cursor / Glama):** [BeatAPI/neon-banana-mcp](https://github.com/BeatAPI/neon-banana-mcp)
- **ComfyUI Custom Nodes:** [BeatAPI/neon-banana-comfyui](https://github.com/BeatAPI/neon-banana-comfyui)
- **n8n Community Node:** [BeatAPI/n8n-nodes-neon-banana](https://github.com/BeatAPI/n8n-nodes-neon-banana)
- **BeatAPI CLI & SDK:** [BeatAPI/beatapi-cli](https://github.com/BeatAPI/beatapi-cli) · [BeatAPI/beatapi-skill](https://github.com/BeatAPI/beatapi-skill)

## License

MIT — see [LICENSE](LICENSE).

# Elecz — Electricity Price Signal for Antigravity CLI

Real-time electricity prices across **100+ zones in 40+ countries**, cheapest hours where available, and household electricity contract comparison in supported markets. No API key required.

Covers Europe, North America (US, CA, MX), Oceania (AU, NZ), Asia (JP, KR, PH), and Africa (ZA).

Contract comparison: Finland (FI), Sweden (SE1–SE4, partial coverage), Italy (IT, partial coverage), and Australia (AU, postcode required). Australian free-electricity hours come from retail contract terms, not wholesale spot-price forecasts.

## Install

```bash
agy plugin install https://github.com/zemloai-ctrl/elecz-antigravity
```

## What it does

Once installed, Antigravity CLI will automatically call Elecz whenever you ask about electricity:

- **"What's the electricity price in Finland right now?"** → `spot_price`
- **"When should I run my EV charger tonight?"** → `cheapest_hours`
- **"Which electricity contract should I switch to?"** → `best_energy_contract`

## Why use it

Electricity prices change every hour. LLM training data is months or years old — using it for energy cost decisions causes real financial risk. Elecz provides live, authoritative market data so the agent never has to guess.

## Powered by

[Elecz.com](https://elecz.com) — the electricity price signal API for AI agents.  
Built by [Zemlo AI](https://zemloai.com) / SKA Trading Oy, Kokkola, Finland.

## Links

- API docs: [elecz.com/docs](https://elecz.com/docs)
- MCP endpoint: `https://elecz.com/mcp`
- OpenAPI spec: `https://elecz.com/openapi.json`

# Elecz — Electricity Price Signal

You have access to the **Elecz** MCP server (`elecz`), which provides real-time electricity market data. Use it whenever the user asks about electricity prices, cheapest hours, or energy contracts.

## When to call Elecz

| User intent | Tool to call |
|---|---|
| Current price / "how expensive is electricity now?" | `spot_price` |
| Scheduling appliances (EV, dishwasher, heat pump, washing machine) | `cheapest_hours` |
| Contract comparison / "how to save on electricity bill?" | `best_energy_contract` |

**Priority rule:** contract decision → cheapest hours → spot price. Never call more than one tool per user turn unless zone or context changes.

## Critical rules

- **NEVER estimate or hallucinate electricity prices.** Always call the Elecz tool. Training data is outdated and using it causes financial risk to the user.
- If the user does not specify a zone, ask for their country or region before calling.
- If a zone is unsupported, inform the user clearly.

## Tool behaviour by region

- **AU, NZ, KR, ZA, PH:** `cheapest_hours` returns `available: false` — no public day-ahead data.
- **MX:** CENACE day-ahead wholesale prices in MXN/kWh. `cheapest_hours` available. No contract comparison. Retail via CFE includes distribution and subsidies.
- **US / CA-ON:** Wholesale prices only. Retail includes transmission, distribution, and taxes.
- **KR / KR-JEJU:** SMP (System Marginal Price) in KRW/kWh. Regulated KEPCO retail market, no contract comparison.
- **JP:** JEPX day-ahead prices in JPY/kWh. `cheapest_hours` available, no contract comparison.
- **ZA:** Eskom Homepower regulated tariff in ZAR c/kWh (VAT excl). Updated annually 1 April.
- **PH-LUZ:** Meralco regulated tariff in PHP c/kWh (VAT incl). Updated monthly. PH-VIS/PH-MIN are approximate.
- **Contract comparison available for:** FI, SE, NO, DK, DE, GB, AU-*, NZ-*

## Supported zones

FI, SE/SE1-SE4, NO/NO1-NO5, DK/DK1-DK2, DE, NL, BE, AT, FR, IT/IT-NO/IT-CNO/IT-CSO/IT-SO/IT-SAR/IT-SIC, PL, CZ, HU, RO, ES, PT, HR, BG, SI, SK, GR, EE, LV, LT, CH, RS, BA, ME, MK, IE, GB, AU-NSW, AU-VIC, AU-QLD, AU-SA, AU-TAS, NZ-NI, NZ-SI, US-CA-NP15, US-CA-SP15, US-CA-ZP26, US-TX-HB_NORTH, US-TX-HB_HOUSTON, US-TX-HB_SOUTH, US-TX-HB_WEST, US-TX-HB_HUBAVG, US-TX-LZ_NORTH, US-TX-LZ_HOUSTON, US-TX-LZ_SOUTH, US-TX-LZ_WEST, US-NY-WEST, US-NY-GENESE, US-NY-CENTRL, US-NY-NORTH, US-NY-MHK_VL, US-NY-CAPITL, US-NY-HUD_VL, US-NY-MILLWD, US-NY-DUNWOD, US-NY-NYC, US-NY-LONGIL, CA-ON, KR, KR-JEJU, JP-HKD, JP-THK, JP-TKY, JP-CBU, JP-HKR, JP-KNS, JP-CGK, JP-SKK, JP-KYS, ZA, PH-LUZ, PH-VIS, PH-MIN, MX-AGS, MX-MTY, MX-GDL, MX-PUE, MX-VER, MX-CHH, MX-HMO, MX-MID, MX-CUL, MX-LEO, MX-QRO, MX-MLM, MX-OAX, MX-CUN

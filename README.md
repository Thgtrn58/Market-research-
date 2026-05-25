# Market Size Calculator

A venture capital market sizing tool that computes TAM/SAM/SOM using both top-down and bottom-up methods.

## Project Structure

```
market-size/
├── SKILL.md              # Agent skill definition (for Claude Code)
├── README.md             # This file
├── scripts/
│   ├── tam_calculator.py    # Computes TAM/SAM/SOM from inputs
│   └── market_formatter.py  # Formats output into readable report
└── output/
    ├── market_inputs.json   # Your market data inputs
    └── market_output.json   # Calculated results
```

## How It Works

This tool follows a 6-step pipeline:

1. **Define Market** - Input company info, target customer, geography, business model
2. **Web Search** - Gather market data from industry reports (Statista, Grand View, etc.)
3. **Prepare Inputs** - Save data to `market_inputs.json`
4. **Compute TAM/SAM/SOM** - Run `tam_calculator.py`
5. **Tech Stack Analysis** - Analyze competitor technology choices
6. **Format Report** - Run `market_formatter.py` for final output

## Quick Start

### 1. Prepare Your Data

Edit `output/market_inputs.json` with your market data:

```json
{
  "company": "Your Company Name",
  "market_category": "AI Photo Culling",
  "geography": "Global",
  "target_customer": "Professional Photographers",
  "business_model": "B2B SaaS",
  "price_per_customer_annual": 48,
  "top_down": {
    "total_market_size_usd": 38000000000,
    "addressable_fraction": 0.019,
    "obtainable_fraction": 0.001,
    "cagr_pct": 12.5,
    "source": "Industry report"
  },
  "bottom_up": {
    "total_potential_customers": 340000,
    "addressable_customers": 170000,
    "obtainable_customers": 10000,
    "arpu_annual": 48
  },
  "competitors": [
    {
      "name": "Competitor Name",
      "funding_total_usd": 5000000,
      "estimated_arr_usd": 3000000,
      "founded_year": 2020,
      "differentiation": "Key differentiator"
    }
  ]
}
```

### 2. Run the Calculator

```bash
python scripts/tam_calculator.py
```

### 3. Generate the Report

```bash
python scripts/market_formatter.py
```

## Understanding the Output

### TAM/SAM/SOM

| Metric | Description |
|--------|-------------|
| **TAM** | Total Addressable Market - entire market demand |
| **SAM** | Serviceable Addressable Market - portion you can reach |
| **SOM** | Serviceable Obtainable Market - realistic capture in 1-3 years |

### VC Rule Checks

| Status | Meaning |
|--------|---------|
| TAM > $1B | Venture-scale opportunity |
| TAM $500M-$1B | Tight for top-tier VC |
| TAM < $500M | Too small for institutional VC |
| CAGR > 15% | Strong market tailwind |
| CAGR 5-15% | Moderate growth |
| CAGR < 5% | Headwind risk |

## Methods Explained

### Top-Down Approach
Starts from the total market size and applies fractions:
- SAM = TAM × addressable fraction (typically 10-30%)
- SOM = SAM × obtainable fraction (typically 1-10%)

### Bottom-Up Approach
Starts from customer count and ARPU:
- TAM = Total Customers × ARPU
- SAM = Addressable Customers × ARPU
- SOM = Obtainable Customers × ARPU

## Example Output

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
MARKET SIZE  ·  KinetIQ AI  ·  AI Photo Culling
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

MARKET SIZING — CONSENSUS
  TAM   $16.3M – $38.0B
  SAM   $8.2M – $722.0M
  SOM   $480.0K – $722.0K

TOP-DOWN METHOD
  TAM   $38.0B
  SAM   $722.0M  (2% of TAM)
  SOM   $722.0K
  CAGR  12.5%  →  TAM in 5yr: $68.5B

BOTTOM-UP METHOD
  Total Potential Customers   340,000
  Addressable Customers       170,000
  Obtainable Customers (3yr)  10,000
  ARPU (annual)               $48
  TAM   $16.3M
  SAM   $8.2M
  SOM   $480.0K

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
VC RULE CHECKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ✅  TAM $38.0B > $1B — venture-scale opportunity
  ⚠️   CAGR 12% — moderate growth

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMPETITIVE LANDSCAPE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Aftershoot             Founded 2020  Funding $0  Est ARR $5M
                         100% local AI, $15/month - too expensive for SEA market
  FilterPixel            Founded 2019  Funding $0  Est ARR $3M
                         100% cloud AI, requires stable internet - unsuitable for SEA

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Requirements

- Python 3.x
- JSON input file (`market_inputs.json`)

## Files Reference

| File | Purpose |
|------|---------|
| `tam_calculator.py` | Reads inputs, computes all metrics, writes output |
| `market_formatter.py` | Reads output, prints formatted report |
| `market_inputs.json` | Your market sizing inputs |
| `market_output.json` | Calculated results (generated) |

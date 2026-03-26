# Nifty Options Analysis — Claude Code Skill

A comprehensive **Nifty 50 intraday options analysis** framework built as a [Claude Code](https://claude.ai/claude-code) skill. Performs daily pre-market analysis for directional option buying on the NSE (National Stock Exchange of India).

## What It Does

Two-phase analysis system for Nifty options traders:

### Phase 1: N-1 Day EOD Analysis (Post Market Close)
- **Technical Analysis** — Price action, support/resistance, chart patterns, EMA alignment
- **Option Chain Analysis** — OI buildup, PCR ratio, max pain levels, OI migration
- **FII/DII Data** — Institutional flow analysis (cash + F&O segments, futures premium/discount)
- **India VIX & IV Environment** — Volatility regime classification
- **Macro-Fundamental** — RBI policy, CPI, GDP, credit growth, monsoon impact
- **Sector & Heavyweight** — Top-10 stock weights, sector rotation, earnings calendar
- **Global Cues & Intermarket** — US markets, crude oil, DXY, USD/INR, US 10Y, gold
- **Market Breadth** — A/D ratio, stocks above DMA, delivery percentage

### Phase 2: Morning Pre-Market (8:45–9:15 AM IST)
- **Gift Nifty / SGX Nifty** gap analysis
- **Asian market** sentiment scan
- **Overnight global developments** structured assessment
- **Pre-open session** order imbalance and heavyweight gaps
- **Bias adjustment** with macro-adjusted overrides

## Output

| Component | Description |
|-----------|-------------|
| **Directional Bias** | Bullish / Bearish / Neutral |
| **Conviction Level** | High / Moderate / Low / None with reasoning |
| **Macro Regime** | Expansionary / Goldilocks / Tightening / Stagflationary |
| **Weighted Scorecard** | 12-factor analysis with conflict resolution |
| **Key Levels** | Support, resistance, CPR, max pain |
| **Conflicts & Watchouts** | Cross-layer contradictions flagged explicitly |

This skill provides **analysis only** — directional bias, conviction, and market state. It does not suggest specific trades, strategies, or instruments.

## Key Features

- **Open Interest (OI) Interpretation** — Long buildup, short buildup, short covering, long unwinding
- **PCR Analysis** — Put-Call Ratio with contrarian thresholds
- **Greeks Awareness** — Delta, theta, vega, gamma impact on premium behavior
- **IV Percentile Awareness** — Volatility regime classification
- **Intermarket Analysis** — DXY, crude oil, US bond yields, FII flows, gold
- **Macro-Fundamental Integration** — RBI policy, inflation, GDP, fiscal data
- **Earnings & Event Handling** — IV behavior around events, heavyweight impact scoring
- **Rollover Analysis** — Monthly expiry roll data interpretation
- **Sector Rotation Impact** — Bank Nifty, IT, Pharma weight effects on Nifty
- **Market Breadth** — A/D ratio, DMA distribution, delivery percentage

## Triggers

Ask Claude any of these:
- "Analyze Nifty for tomorrow"
- "What's the setup for Nifty?"
- "Pre-market analysis"
- "Option chain analysis for Nifty"
- "What's the macro outlook for Nifty?"
- "Interpret this FII/DII data"
- Or provide raw market data (OI tables, FII/DII numbers, VIX) and ask for interpretation

## Installation

This is a Claude Code skill file. To use it:

```bash
# Clone and reference
git clone https://github.com/sunnywilson93/nifty-options-analysis.git

# Or install directly as a skill
claude skill install ./nifty-options-analysis/SKILL.md
```

## Topics Covered

`nifty` `nifty50` `options-trading` `intraday-trading` `indian-stock-market` `nse` `option-chain` `pcr` `open-interest` `greeks` `fii-dii` `trading-strategy` `pre-market-analysis` `india-vix` `directional-trading` `ai-trading` `claude-code-skill`

## Disclaimer

This is an analysis framework, not financial advice. Always do your own research and manage risk appropriately. Past patterns do not guarantee future results.

---

**Read-only repository.** No external contributions accepted.

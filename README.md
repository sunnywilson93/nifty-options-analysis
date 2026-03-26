# Nifty Options Analysis — Claude Code Skill

A comprehensive **Nifty 50 intraday options analysis** framework built as a [Claude Code](https://claude.ai/claude-code) skill. Performs daily pre-market analysis for directional option buying on the NSE (National Stock Exchange of India).

## What It Does

Two-phase analysis system for Nifty options traders:

### Phase 1: N-1 Day EOD Analysis (Post Market Close)
- **Technical Analysis** — Price action, support/resistance, chart patterns
- **Option Chain Analysis** — OI buildup, PCR ratio, max pain levels
- **FII/DII Data** — Institutional flow analysis (cash + F&O segments)
- **India VIX & IV Environment** — Volatility regime classification
- **Global Cues** — US markets, SGX Nifty, crude oil, DXY correlation

### Phase 2: Morning Pre-Market (8:45–9:15 AM IST)
- **Gift Nifty / SGX Nifty** gap analysis
- **Asian market** sentiment scan
- **Pre-open OI shifts** and overnight changes
- **Strategy Selection Engine** — Greeks-based strike selection with actual instrument legs

## Output

| Component | Description |
|-----------|-------------|
| **Directional Bias** | Bullish / Bearish / Neutral |
| **Conviction Level** | High / Medium / Low with reasoning |
| **Strategy** | Specific multi-leg strategy (not just "BUY CE") |
| **Instrument Legs** | Actual Nifty strike prices and expiry dates |
| **Risk Plan** | Stop-loss, position sizing, max loss per trade |

## Key Features

- **Open Interest (OI) Interpretation** — Long buildup, short buildup, short covering, long unwinding
- **PCR Analysis** — Put-Call Ratio with contrarian thresholds
- **Greeks-Based Selection** — Delta, theta, vega, gamma for optimal strike picking
- **IV Percentile Awareness** — Adjusts strategy based on volatility regime
- **Intermarket Analysis** — DXY, crude oil, US bond yields, FII flows
- **Earnings & Event Handling** — IV crush avoidance, event-based positioning
- **Rollover Analysis** — Monthly expiry roll data interpretation
- **Sector Rotation Impact** — Bank Nifty, IT, Pharma weight effects on Nifty

## Triggers

Ask Claude any of these:
- "Analyze Nifty for tomorrow"
- "What's the setup for Nifty?"
- "Should I buy calls or puts?"
- "Pre-market analysis"
- "Option chain analysis for Nifty"
- "Which options strategy for tomorrow?"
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

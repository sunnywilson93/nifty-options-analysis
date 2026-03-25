# Nifty Options Analysis

Daily pre-market analysis framework for Nifty intraday directional option buying.

Performs two-phase analysis:
1. **N-1 Day EOD** (previous evening after market close)
2. **Morning Pre-Market** (8:45-9:15 AM IST)

Outputs a directional bias (bullish/bearish/neutral), conviction level, specific strategy with actual instrument legs, and risk plan.

## Usage

This is a Claude Code skill file (`SKILL.md`). Install it via:

```bash
claude skill install /path/to/SKILL.md
```

Or reference it directly in your Claude Code configuration.

## License

This repository is read-only. No external contributions are accepted.

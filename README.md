# Chart Library Agent Template

A ready-to-go [Claude Code](https://claude.ai/claude-code) template that turns Claude into a financial pattern analyst. Powered by [Chart Library](https://chartlibrary.io) — a historical chart pattern search engine with 24M+ patterns across 15K+ symbols and 10 years of data.

## What This Does

When you run Claude Code in this directory, it automatically:

- Connects to Chart Library's MCP server (19 tools for pattern analysis)
- Loads a CLAUDE.md that configures Claude as a financial pattern analyst
- Gives Claude access to historical pattern matching, forward returns, regime analysis, and more

## Quick Start

### 1. Install the MCP server

```bash
pip install chartlibrary-mcp
```

### 2. Clone this template

```bash
git clone https://github.com/grahammccain/chart-library-agent-template.git
cd chart-library-agent-template
```

### 3. Set your API key (optional — sandbox tier works without one)

```bash
export CHART_LIBRARY_API_KEY=your_key_here
```

Get a free API key at [chartlibrary.io/developers](https://chartlibrary.io/developers).

### 4. Launch Claude Code

```bash
claude
```

### 5. Ask a question

```
Analyze NVDA's chart pattern and tell me what happened historically after similar setups
```

## Available Tools

The Chart Library MCP server provides 19 tools:

### Core Search
- `analyze_pattern` — Complete analysis (search + returns + AI summary)
- `search_pattern` — Find similar historical patterns
- `get_forward_returns` — 1/3/5/10-day forward returns from matches
- `search_by_image` — Search using a chart screenshot

### Market Intelligence
- `detect_anomaly` — Pattern anomaly detection
- `get_volume_profile` — Intraday volume vs historical average
- `get_sector_rotation` — Sector ETF rankings by relative strength
- `get_crowding` — Signal crowding indicator
- `get_earnings_reaction` — Historical gap reactions around earnings
- `get_correlation_shift` — Stocks decorrelating from SPY
- `run_scenario` — Conditional forward returns ("what if SPY drops 3%?")

### Trading Intelligence
- `get_regime_win_rates` — Win rates filtered by current market regime
- `get_pattern_degradation` — Are signals losing accuracy recently?
- `get_exit_signal` — Pattern-based exit recommendations
- `get_risk_adjusted_picks` — Sharpe-like scoring per pick

### Utility
- `get_health` — API health check

## API Tiers

| Tier | Price | Daily Limit |
|------|-------|-------------|
| Sandbox | Free | 200 requests |
| Builder | $29/mo | 5,000 requests |
| Scale | $99/mo | 25,000 requests |
| Enterprise | Custom | Unlimited |

The sandbox tier requires no API key and is sufficient for personal use.

## Example Prompts

See [EXAMPLE_PROMPTS.md](EXAMPLE_PROMPTS.md) for 12 ready-to-use prompts covering:
- Basic pattern analysis
- Portfolio screening
- Market regime analysis
- Scenario planning
- Anomaly detection

## Customization

Edit `CLAUDE.md` to customize the agent's behavior. For example:
- Add your watchlist so Claude checks it by default
- Set a preferred analysis style (brief vs. detailed)
- Add specific trading rules or risk parameters
- Focus on specific timeframes or asset classes

## Learn More

- [Chart Library](https://chartlibrary.io) — The app
- [Developer Docs](https://chartlibrary.io/developers) — API documentation
- [MCP Server on PyPI](https://pypi.org/project/chartlibrary-mcp/) — Package details
- [Chart Library MCP repo](https://github.com/grahammccain/chart-library-mcp) — MCP server source

## License

MIT

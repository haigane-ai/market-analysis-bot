# ICT Market Analysis Bot

Automated daily pre-market analysis bot using ICT (Inner Circle Trader) methodology. Analyzes WTI crude oil prices and geopolitical news to provide BULLISH/BEARISH/NEUTRAL bias before the 9:30 AM market open.

**Built with:** n8n, Claude Sonnet 4, NewsAPI, EIA (Energy Information Administration)

---

## Features

✅ **Automated Daily Analysis** - Runs Monday-Friday at 7:30 AM ET  
✅ **ICT Methodology** - Inner Circle Trader framework and terminology  
✅ **Fundamental Context** - WTI oil prices + geopolitical/Fed news  
✅ **Telegram Delivery** - Analysis sent directly to your phone  
✅ **Trade Plan** - Specific setups to look for based on bias  
✅ **Risk Management** - What to avoid given current conditions  

---

## What You Get Each Morning

```
📊 DAILY MARKET BRIEF - Monday, April 21, 2026

🎯 BIAS: BULLISH
Oil continues decline (WTI $80, down from $92), 
Iran ceasefire holding, risk-on sentiment intact.

📈 KEY CATALYSTS:
- Oil: Down 13% on supply normalization
- Geopolitical: Peace talks progressing
- Sentiment: Risk-on environment

✅ TRADE PLAN:
IF BULLISH: Look for London open pullbacks, 
target new highs. Key level: ES 7,100 support.

🚫 AVOID: Shorting into strength without 
structural break. This is a regime shift.
```

---

## Architecture

```
Schedule Trigger (7:30 AM ET)
    ↓
Fetch News (NewsAPI) + Fetch WTI Oil (EIA)
    ↓
Build Request (Code Node)
    ↓
Call Claude API (Anthropic)
    ↓
Extract Analysis (Code Node)
    ↓
Send to Telegram
```

---

## Prerequisites

- **n8n** (self-hosted or cloud)
- **Railway/Render/DigitalOcean** (for hosting n8n)
- **API Keys** (all free tiers available):
  - Anthropic API (Claude)
  - NewsAPI
  - EIA (Energy Information Administration)
  - Telegram Bot Token

---

## Setup Instructions

### 1. Get API Keys

#### Anthropic (Claude API)
1. Go to: https://console.anthropic.com
2. Sign up and add $20 credit
3. Create API key
4. Copy: `sk-ant-api03-...`

#### NewsAPI
1. Go to: https://newsapi.org/register
2. Sign up (free tier: 100 requests/day)
3. Copy your API key

#### EIA (Energy Information Administration)
1. Go to: https://www.eia.gov/opendata/register.php
2. Register (free, unlimited)
3. Check email for API key

#### Telegram Bot
1. Open Telegram, search for `@BotFather`
2. Send `/newbot` and follow prompts
3. Copy the bot token: `123456:ABC...`
4. Send a message to your bot (any message)
5. Get your Chat ID:
   - Visit: `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates`
   - Find `"chat":{"id":123456789}`
   - Copy that number

---

### 2. Deploy n8n

**Option A: Railway (Recommended)**
1. Go to: https://railway.app
2. Create new project → Deploy n8n
3. Wait for deployment
4. Click the URL to open n8n

**Option B: Self-Hosted**
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

---

### 3. Import Workflow

1. Download `market-analysis-bot.json` from this repo
2. Open your n8n instance
3. Click menu (three dots) → Import from File
4. Upload the JSON file
5. Click Import

---

### 4. Configure API Keys

**In each node, replace the placeholders:**

**Fetch News node:**
- Replace `YOUR_NEWSAPI_KEY` with your NewsAPI key

**Fetch WTI Oil node:**
- Replace `YOUR_EIA_KEY` with your EIA key

**Call Claude API node:**
- Replace `YOUR_ANTHROPIC_API_KEY` with your Anthropic key

**Send to Telegram node:**
- Replace `YOUR_TELEGRAM_BOT_TOKEN` with your bot token
- Replace `YOUR_TELEGRAM_CHAT_ID` with your chat ID

---

### 5. Test the Workflow

1. Click "Execute Workflow" button
2. Watch nodes turn green
3. Check Telegram - you should receive analysis!

---

### 6. Activate Scheduled Run

1. Toggle workflow to "Active" (top right)
2. Save the workflow
3. **Done!** You'll now get analysis every weekday at 7:30 AM ET

---

## Data Sources

### WTI Crude Oil Price
- **Source:** EIA (Energy Information Administration)
- **Update Frequency:** Daily (1-2 day lag)
- **Why:** Leading indicator for risk-on/risk-off sentiment

### News Headlines
- **Source:** NewsAPI
- **Topics:** Iran, oil, inflation, Federal Reserve
- **Why:** Geopolitical risk and monetary policy context

### Analysis
- **Source:** Claude Sonnet 4 (Anthropic)
- **Framework:** ICT (Inner Circle Trader) methodology
- **Focus:** Bias, trade setups, risk management

---

## Customization

### Change Schedule Time
Edit the cron expression in Schedule node:
```
30 11 * * 1-5  → 7:30 AM ET (11:30 UTC)
30 12 * * 1-5  → 8:30 AM ET
0 13 * * 1-5   → 9:00 AM ET
```

### Modify News Topics
Edit the Fetch News URL:
```
q=Iran OR oil OR inflation OR Federal Reserve
```
Change to your preferred topics.

### Adjust Analysis Style
Edit the prompt in "Build Request" Code node to change:
- Analysis depth
- Trade plan specificity
- Risk management focus

---

## Troubleshooting

### "No output data" in HTTP Request
- Check API keys are correct
- Verify no extra spaces in keys
- Test APIs individually with curl

### Telegram not receiving messages
- Verify bot token is correct
- Check you sent a message to the bot first
- Confirm chat ID matches your Telegram user

### Oil price shows "N/A"
- EIA API may be down
- Check URL is correct
- Data has 1-2 day lag (normal)

---

## Cost Breakdown

| Service | Cost | Usage |
|---------|------|-------|
| Anthropic API | ~$0.50/month | ~20 requests × $0.025 |
| NewsAPI | Free | 100/day limit |
| EIA | Free | Unlimited |
| Telegram | Free | Unlimited |
| n8n (Railway) | $5/month | Hobby plan |
| **Total** | **~$5.50/month** | |

---

## Use Case

This bot was built to solve a specific trading problem:

**Problem:** Fighting fundamentals by shorting into bullish catalysts (oil crash, geopolitical de-escalation)

**Solution:** Get automated pre-market context BEFORE trading to align with macro trends

**Result:** Avoid revenge trading against fundamental direction

---

## Tech Stack

- **n8n** - Workflow automation
- **Claude Sonnet 4** - AI analysis (Anthropic API)
- **NewsAPI** - News aggregation
- **EIA API** - Energy data
- **Telegram Bot API** - Message delivery
- **Railway** - Hosting (optional)

---

## License

MIT License - Feel free to fork, modify, and use for your own trading!

---

## Author

Built by Yassine - AI Forward Deployed Engineer & ICT trader

**GitHub:** [haigane-ai](https://github.com/haigane-ai)  
**Portfolio:** [yassine-automations.com](https://yassine-automations.com)

---

## Disclaimer

⚠️ **This is NOT financial advice.** This bot provides informational analysis based on ICT methodology. Always do your own research and manage your risk. Past performance does not guarantee future results.

---

## Contributing

Pull requests welcome! Especially for:
- Additional data sources (DXY, VIX, economic calendar)
- Enhanced ICT-specific analysis
- Multi-timeframe structure mapping
- Backtesting framework

---

## Roadmap

- [ ] Add DXY (US Dollar Index) data
- [ ] Include VIX (volatility) readings
- [ ] Economic calendar integration
- [ ] Multi-asset correlation analysis
- [ ] Trade journal integration
- [ ] Backtesting historical accuracy

---

**Questions?** Open an issue or reach out!

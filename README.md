[Ca Lotto Draw Games](https://apify.com/syntellect_ai/ca-lotto-draw-games?fpr=data)

# 🎰 CA Lottery Recon Scout (Ultimate Edition)

The most comprehensive data engine for the California State Lottery [2026 Updated]. This Actor isn't just a scraper; it’s a profitability engine that cross-references Draw Games and "Lucky Retailer" locations to give you a statistical edge.

## 🚀 Why Use This Actor?

Unlike basic scrapers, the Omniscient Scout intercepts hidden API calls used by the official CA Lottery React frontend. This means you get faster results, cleaner JSON, and access to data points that aren't easily visible on the website.

### Key 2026 Data Points:

- **Draw Intelligence**: Instant winning number extraction for Powerball, Mega Millions, and SuperLotto Plus, complete with official PDF reports.
- **Lucky Retailer Geo-Pulse**: Maps stores with "Lucky" status directly from the Where to Play maps API.
- **Lucky Number Historicals**: Direct extraction of the Lucky Numbers tool.

The CA Lottery Recon Scout operates on a Freemium model.

🆓 FREE TIER:

By default, the Actor gives you the last 5 draw results and limits map data to city-level only. Precise store addresses, coordinates, and Official CA Lottery PDF reports are obfuscated.

💎 PRO TIER ($2.50 / 1,000 results):

Unlocks the full capability of the Recon engine.

- Unlimited Historical API Draw Results
- Extraction of Official winning PDF reports
- Exact latitude/longitude and street addresses for "Lucky Retailers"
- The built-in Profitability Score Analyzer

## 🛠️ How It Works

**Input:** Enter the target Zip Code, and toggle whether you want to extract PDFs. Add your PRO license key for unlimited access!

**Scout:** The Actor hits the CA Lottery internal endpoints (bypassing slow HTML rendering).

**Output:** You receive a structured JSON ready for analysis.

### Example Output (Pro)

```
{
  "meta": {
    "scout_time": "2026-03-02T06:36:44.218Z",
    "is_pro_tier": true
  },
  "drawGames": [
    {
      "gameName": "POWERBALL",
      "gameId": 12,
      "pastDraws": [
        {
          "drawNumber": 1582,
          "drawDate": "2026-02-28",
          "winningNumbers": [
            { "number": "6", "isSpecial": false },
            { "number": "20", "isSpecial": false },
            { "number": "10", "isSpecial": true }
          ],
          "jackpotAmount": null
        }
      ]
    }
  ],
  "luckyNumbersTool": {
    "game": "Any",
    "status": "The Lucky Numbers tool requires manual number input to check historical data.",
    "availableGames": ["Mega Millions", "SuperLotto Plus", "Powerball"]
  },
  "retailersMapData": {
    "zip": "90210",
    "retailers": [
      {
        "name": "LUCKY STORE #1",
        "retailer_address": "123 MAIN ST",
        "map_coordinates": "34.0901, -118.4065"
      }
    ],
    "total": 1
  }
}
```

## 🔒 Getting a Pro Key

To unlock the full database, Map coordinates, PDFs, and the Profitability Score engine:

1. Subscribe via the Apify Store Monetization tier.
2. Or if you have a direct license key, enter your key into the `licenseKey` field in the Actor input.
3. Run the Actor with unlimited results.

## ⚠️ Disclaimer

This tool is for educational and analytical purposes only. Lottery games involve risk; use this data to make informed decisions, but remember that winning is never guaranteed.

---

*Maintained by: syntellect_ai / CA Lotto Recon*
*Last Updated: March 2026*
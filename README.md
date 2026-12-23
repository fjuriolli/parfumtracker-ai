# ParfumTracker for Claude

Compare current perfume and cologne prices across vetted US online fragrance stores from Claude.
The plugin connects Claude to the public ParfumTracker MCP server and adds a skill that explains
how to find the exact release, compare the same bottle size and judge a price with its history.

## Install

In Claude Code:

```
/plugin marketplace add fjuriolli/parfumtracker-ai
/plugin install parfumtracker@parfumtracker
```

You can also connect the server directly. In Claude, open Settings, then Connectors, choose
Add custom connector and paste `https://mcp.parfumtracker.app/mcp`. In Claude Code, run:

```
claude mcp add --transport http parfumtracker https://mcp.parfumtracker.app/mcp
```

No account or API key is needed.

## Tools

| Tool                | What it does                                                          |
| ------------------- | --------------------------------------------------------------------- |
| `search_fragrances` | Search by name, brand, gender, notes, accords, season, size or budget |
| `get_fragrance`     | Every vetted store's current price, by bottle size and packaging      |
| `get_price_history` | Daily lowest price for up to 180 days, for the release or one bottle  |
| `list_deals`        | Fragrances below their usual price, and record-low bottles            |
| `list_price_drops`  | Bottles at least 15% and $10 below their usual price                  |
| `list_stores`       | The vetted US stores and how often each has the lowest price          |
| `compare_stores`    | How often one store is cheaper than another on shared fragrances      |

All tools are read-only. Prices are in USD from US online stores.

## Links

- Documentation: https://parfumtracker.app/mcp
- Privacy: https://parfumtracker.app/privacy
- Support: support@parfumtracker.app

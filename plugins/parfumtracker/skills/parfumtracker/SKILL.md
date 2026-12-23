---
name: parfumtracker
description: Compare current perfume and cologne prices across vetted US online fragrance stores with the ParfumTracker tools. Use when the user asks where to buy a fragrance, what a perfume or cologne costs, which store is cheapest, whether a price is good, how a price changed over time, which fragrances dropped in price, or which fragrances match notes, accords, a season or a budget.
---

# ParfumTracker fragrance prices

ParfumTracker compares perfume and cologne prices across vetted US online stores.
The tools read published prices only. They cannot buy, reserve or create alerts.

## Choose a tool

| The user wants                                    | Call                                              |
| ------------------------------------------------- | ------------------------------------------------- |
| A fragrance by name or brand                      | `search_fragrances` with `query`                  |
| Ideas by notes, accords, season, gender or budget | `search_fragrances` with filters                  |
| Every store's price for one fragrance             | `search_fragrances`, then `get_fragrance` (slug)  |
| Whether a price is good, or how it changed        | `get_price_history` (slug, optional bottleId)     |
| Current good prices and record-low bottles        | `list_deals`                                      |
| Bottles well below their usual price              | `list_price_drops`                                |
| Which stores are covered                          | `list_stores`                                     |
| Whether one store is usually cheaper than another | `compare_stores` (two store IDs from list_stores) |

## Work method

1. Find the exact release first. Names often have several releases, such as Eau de Toilette,
   Eau de Parfum, Parfum and Elixir. Each result shows its concentration. If the user did not
   say which one, name the options and ask, or compare the most likely release and say so.
2. Use the slug from `search_fragrances` for `get_fragrance` and `get_price_history`. Do not guess slugs.
3. Compare the same bottle size and packaging. A tester is a separate packaging. A larger bottle
   can cost more in total and less per ml; give both when the user compares sizes.
4. To judge a price, use `get_price_history`: compare the current price with the 30-day median
   and the lowest price in the window. For one size, pass that bottle's `bottleId` from
   `get_fragrance` and use its own history. If the history has few observed days, say so.
5. Keep requests small. Default limits are enough for most answers. Use `nextCursor` only when the
   user asks for more results.

## Answer format

- Give the price in USD with the store, the bottle size and the packaging, for example
  "$129.99 for 100 ml at Jomashop".
- Say when the price was checked if it matters, and that the store's checkout total is final.
- Include the ParfumTracker link from the tool result so the user can see every store.
- Do not invent prices, stores, discounts or coupon codes. If a tool returns no result, say so.

## Coverage

- Only US online stores, prices in USD, before tax and shipping.
- Out-of-stock offers are excluded unless the user asks to include them.
- If a tool returns an error, repeat the call once if it says to try again; otherwise explain the
  error in plain words.

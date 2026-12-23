---
name: this-weeks-deals
description: Find this week's grocery flyer deals in the Greater Toronto Area with Loonie Pinchers, optionally for one item or the user's saved list. Use when the user asks what is on sale.
---

# This week's deals

1. For deals on the user's saved list, call `deals_on_my_list`. For everything on sale, or one item, call `deals`.
2. Give the product, store, price, unit price when shown, and the date range.
3. Group buys: call `group_buys` when the user asks about bulk or shared purchases.
4. Each store sets its own price-match and rain-check rules. If asked, call `price_match_check` and report what it returns.

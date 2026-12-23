---
name: is-this-a-good-price
description: Check whether a grocery price is good using Loonie Pinchers price history and unit prices. Use when the user asks if a price is good, whether to buy now, or how a price has changed.
---

# Is this a good price?

1. Call `find_products` to get the product, then `size_history` for its price history and `unit_prices` to compare per-unit prices across sizes and stores.
2. State the current price, the lowest and typical recent prices with their dates, and the best unit price. Say plainly when there is too little history.
3. To follow a price, offer `price_target` (alert at a chosen price). To stop one, `stop_price_target`, after the user agrees.

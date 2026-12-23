---
name: is-this-a-good-price
description: Check whether a grocery price is good using Loonie Pinchers price history, sale timeline and unit prices. Use when the user asks if a price is good, whether to buy now, or how a price has changed.
---

# Is this a good price?

1. Call `find_products` to get the product, then `price_history` for the week-by-week price at each store and `deal_timeline` for past and coming sales.
2. Call `unit_prices` to compare price per unit across sizes and stores. Call `size_history` if the user suspects the pack got smaller.
3. State the current price, the lowest and usual recent prices with their dates, and the best unit price. Say plainly when there is too little history. A predicted next sale is a pattern, never a promise.
4. To follow a price, offer `price_target`. To stop one, call `stop_price_target` after the user agrees.

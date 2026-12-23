---
name: price-my-list
description: Price a grocery list or recipe across Greater Toronto Area stores with Loonie Pinchers and report the cheapest store and total. Use when the user gives a shopping list, a recipe, or asks where to buy their list cheapest.
---

# Price a list

1. If the user gave a list or recipe in the message, call `shop_recipe` with the items. If they mean the list saved in their app, call `price_my_list`. For a one-off list near a postal area, call `basket_near`.
2. Report each store's total, the items with no current price, and the date each price was seen. Prices are never estimated: say when an item has none.
3. If `open_app`, `paused` or `limit_reached` comes back, tell the user what it means in plain words (open the app once, switch the connector on in the app, or the allowance resets at the time `my_usage` shows).
4. For an allergy or diet, call `allergen_check` and say the package label is the authority.

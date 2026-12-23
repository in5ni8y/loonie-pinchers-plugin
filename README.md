# Loonie Pinchers for Claude

Loonie Pinchers is a free, volunteer-run grocery price service for the Greater Toronto Area. It is not tied to any store. Its prices come from store websites, weekly flyers, and shelf and receipt prices that shoppers report, and every price shows the date it was seen.

This plugin connects Claude to the Loonie Pinchers connector (https://mcp.looniepincher.ca/) and adds three skills that explain how to use it well:

- **price-my-list**: price a shopping list or recipe across stores and see which store is cheapest.
- **this-weeks-deals**: find current flyer deals, filtered by the shopper's stores and list.
- **is-this-a-good-price**: check a product's price history and unit price before buying.

## Setup

1. Install the Loonie Pinchers app on your phone and sign in with your mobile number.
2. Add this plugin, then connect the Loonie Pinchers connector and sign in with the same mobile number.
3. Ask a question, for example: "Price my list at the stores near me", "What are this week's deals on coffee?" or "Show me the price history of Simply orange juice".

If the connector says the shopper needs to open the app, open the Loonie Pinchers app once and try again. The connector pauses when its switch is off in the app (Settings, Muska).

## Data and privacy

The connector keeps the shopper's account, list, saved stores and usage counts. It does not keep conversation text. See the privacy policy at https://looniepincher.ca/privacy.html (page). Questions: hello@looniepinchers.ca.

## License

MIT, see LICENSE. Prices are informational; the shelf price and the package label are the authority.

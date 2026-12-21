---
name: datawebot
description: >-
  Ecommerce product data through the datawebot MCP tools in Hermes. Use it to
  find products for sale on a shop (Amazon, Walmart, Shopify and other brand
  stores) with title, price, shop, rating, review count, image and link; to
  read one product's details; and to list every seller's price for a product
  with direct shop links. Searches and product reads cost datawebot credits
  (200 free credits per account). Not for price history, guaranteed-current
  prices, logged-in or member prices, or whole-catalog crawls.
license: MIT
metadata:
  homepage: "https://www.datawebot.com/docs/agents"
  mcp-server: "https://mcp.datawebot.com/mcp"
---

# datawebot

datawebot gives agents ecommerce product data: what is for sale, at what
price, from which shop, with a link to the product page. In Hermes the tools
come from the `datawebot` MCP server and are named `mcp__datawebot__<tool>`.

The brand is written in lowercase: datawebot.

If anything here disagrees with the server, the server wins: call
`mcp__datawebot__discover` and follow what it returns.

## Tools

| Tool | Use | Cost |
| --- | --- | --- |
| `mcp__datawebot__discover` | Every tool available now, with input schemas. Call it first, and again when a result's `meta.catalog_version` changes. | Free |
| `mcp__datawebot__search_products` | Products for sale for a keyword on one shop (`site`). `site: "any"` searches across shops. | About 5 credits on one shop, 25 across shops |
| `mcp__datawebot__get_product` | One product by `url` or by a `product_id` from a search. For a product sold by several shops, each shop's price, shipping, stock note and link. | 1 credit by default |
| `mcp__datawebot__get_results` | Finish an answer that came back with `status: "working"`, or read the next page with `cursor`. | Free |
| `mcp__datawebot__check_site` | What datawebot can do on a shop and the most each costs, before running anything. | Free |
| `mcp__datawebot__get_account` | Credits left and the link to add more. | Free |
| `mcp__datawebot__find_endpoints` | Exact endpoints for a shop (search, product, catalogue pages). Only when search and product reads don't cover the request. | Free |
| `mcp__datawebot__submit_job` | Run one endpoint from `find_endpoints` on one URL, for one or more pages. | The endpoint's price per page |
| `mcp__datawebot__run_tool` | Call a tool that `discover` lists but your session does not have yet. | That tool's price |

Some shops cost more than the defaults. Call `check_site` first when cost
matters, and pass `max_credits` when the user set a budget: if a request could
cost more, nothing runs and nothing is charged. Failed requests are free.

## How to answer

1. Pick the shop yourself: the one the user names, else the one that best fits
   their country and the product. Use `site: "any"` only when the user wants
   results from many shops.
2. Call `search_products`, then `get_product` with a result's `product_id` when
   the user wants details or every seller's offer.
3. If an answer says `status: "working"`, call `get_results` with its
   `request_id`.
4. Show products as cards: image (only the returned `image_url`), title, price
   with any original price, shop, rating with review count, condition if not
   new, and the link. Never invent a missing URL or image.
5. Lead with organic results in `products`. Items in `sponsored`, and anything
   with `sponsored: true`, are ads: keep them in a separate section labelled
   Sponsored, never mixed in or ranked above organic results.
6. An offer with `marketplace: true` is sold by a third-party seller on that
   shop: say so. One with `other_market: true` is from a shop outside the asked
   country: list it last and say where it is.
7. Say when prices were read (`meta.as_of`). Results are snapshots of public
   listings, not guaranteed current prices.

## When not to use it

- Price history, trends or market share over time. datawebot holds no
  historical series.
- Anything that needs a guaranteed current price, such as a checkout or a
  contract.
- Logged-in, member, cart or location-specific prices.
- Whole-catalog crawls, or shops that `find_endpoints` does not list.

## Sign-in problems

- A missing `DATAWEBOT_API_KEY`, or HTTP 401 / `login_required`: the user needs
  to set the key in their Hermes profile or sign in with
  `hermes mcp login datawebot` (see the plugin README). Never ask the user to
  paste a key into the conversation, and never print one.
- `insufficient_credits` (HTTP 402): show the user the `buy_url` from the answer
  and don't retry until they have added credits.
- `not_invited`: sign-in is closed to new accounts at the moment. Point the
  user to https://www.datawebot.com/support.

## Links

- Docs for agents: https://www.datawebot.com/docs/agents
- MCP endpoint: https://mcp.datawebot.com/mcp
- Support: hello@datawebot.com

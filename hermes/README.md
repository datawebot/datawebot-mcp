# datawebot for Hermes Agent

Ecommerce product data for Hermes: search products for sale on the shop you
choose (Amazon, Walmart, Shopify and other brand stores), read one product's
details, and list every seller's price with a direct link to the product page.
It connects Hermes to [datawebot's hosted MCP server](https://www.datawebot.com/docs/agents)
and adds a datawebot skill that tells the agent how to use it.

Requires **Hermes Agent 0.22.3 or later** with its MCP support installed. There
is no local server, Node.js or extra Python dependency to install.

## What you get

| Hermes tool | Use |
| --- | --- |
| `mcp__datawebot__discover` | Every datawebot tool available now. Free. |
| `mcp__datawebot__search_products` | Products for sale for a keyword on one shop, or across shops. |
| `mcp__datawebot__get_product` | One product's details, and every shop's offer for it. |
| `mcp__datawebot__get_results` | Finish a slow answer or read the next page. Free. |
| `mcp__datawebot__check_site` | What datawebot can do on a shop and what it costs. Free. |
| `mcp__datawebot__get_account` | Credits left. Free. |
| `mcp__datawebot__find_endpoints` | Exact endpoints for a shop's search, product and catalogue pages. Free. |
| `mcp__datawebot__submit_job` | Run one of those endpoints on a URL. |
| `mcp__datawebot__run_tool` | Call a tool added to the server after your session started. |

| Skill | Use |
| --- | --- |
| [datawebot](skills/datawebot/SKILL.md) | Picks the shop, keeps ads apart from organic results, labels marketplace sellers and says when prices were read. |

Hermes names the skill after the plugin; find it with `skills_list`.

## Install

```bash
hermes plugins install datawebot --no-enable
```

Then connect with **one** of the two methods below, and enable the plugin:

```bash
hermes plugins enable datawebot
```

Start a fresh session and try:

> Find wireless earbuds under $50 on amazon.com and show the top five as cards.

### API key (default)

1. Sign in at [datawebot.com/dashboard](https://www.datawebot.com/dashboard)
   by email (no password, no card) and open **API keys**. Create a key; keys
   last 30 days, 90 days or 1 year.
2. Set `DATAWEBOT_API_KEY` through Hermes's API-key settings for the active
   profile. Keep the key out of chat, URLs and this repository.

The packaged `mcp.json` sends it as `Authorization: Bearer ${DATAWEBOT_API_KEY}`.
If the variable is not set, Hermes refuses to connect and names the missing
variable instead of sending an empty header.

### OAuth (sign in by email, no key)

Merge [this connection](examples/oauth.yaml) into your active profile's
`config.yaml`. It replaces the packaged API-key connection; keep your other
`mcp_servers` entries.

```yaml
mcp_servers:
  datawebot:
    url: https://mcp.datawebot.com/mcp
    auth: oauth
    strict_redirect_headers: true
```

Then sign in from a terminal:

```bash
hermes mcp login datawebot
```

Enter your email, open the datawebot email, check the code matches and click
Approve. Hermes stores and refreshes the tokens; the plugin never sees them.
Unattended runs (cron, the messaging gateway) cannot complete a browser
sign-in, so sign in once from a terminal first. To go back to the API key, use
[the API-key connection](examples/api-key.yaml).

The portable plugin format cannot declare OAuth, which is why this method is a
configuration step. The plugin never rewrites your profile or handles tokens.

## Credits and the spend limit

Every account starts with 200 free credits. A search on one shop costs about
5 credits, a search across shops 25, and a product read 1; some shops cost
more, and `check_site` shows the price before anything runs. Failed requests
are free. Endpoint runs (`submit_job`) cost the endpoint's price per page,
which `find_endpoints` lists.

The plugin declares these costs to Hermes, so approval prompts name them, and
sets a spend limit of 100 credits per chat: a call that would take a chat past
it asks you first. Set `spend_limit` in your own `mcp_servers.datawebot` entry
to change it, or `0` to turn it off. The agent can also pass `max_credits` on
any paid tool so nothing runs above a budget.

## What it sends where (disclosure)

- Connects to datawebot's hosted MCP server at `mcp.datawebot.com` over HTTPS
  and sends it the search keywords, shop names, product URLs and endpoint
  requests the agent makes, authenticated with `DATAWEBOT_API_KEY` or a
  Hermes-managed OAuth sign-in.
- Paid tools spend credits on your datawebot account, within the spend limit
  above.
- No local files are read or written, no shell commands run, no background
  processes start, and no telemetry is sent. The plugin is configuration and a
  skill; it ships no code.

See the [privacy policy](https://www.datawebot.com/privacy).

## Limits

Results are best-effort snapshots of public listings, labelled with when they
were read. They are not a price history, not every seller, and not logged-in,
member or cart prices.

## Support

Email [hello@datawebot.com](mailto:hello@datawebot.com) or open an issue in
[datawebot/datawebot-mcp](https://github.com/datawebot/datawebot-mcp/issues).

## License

MIT, see [LICENSE](https://github.com/datawebot/datawebot-mcp/blob/main/LICENSE).

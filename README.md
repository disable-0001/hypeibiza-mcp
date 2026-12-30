# HYPEIBIZA MCP server: sneaker prices, sizes and stock in Europe

[HYPEIBIZA](https://hypeibiza.com/en) compares sneaker prices across shops in Europe and links to the shop.
This page documents its free public [MCP](https://modelcontextprotocol.io) server.
Claude, ChatGPT, Cursor and other AI clients use it to answer questions such as:

- "Which shops have the adidas Samba OG in size 42, and which is the cheapest of them?"
- "Show today's price drops on New Balance 530."
- "I wear a US 9.5 in Nike. What is that in EU?"

| | |
|---|---|
| Endpoint | `https://hypeibiza.com/mcp` |
| Transport | Streamable HTTP, JSON answers, no session |
| Sign-in | None. No key, no account, no payment |
| Tools | 4, all read-only |
| Registry name | `com.hypeibiza/offers` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=hypeibiza) |
| Page with pictures and a video | https://hypeibiza.com/en/mcp |

HYPEIBIZA hosts the server. You do not install or run code. This repository holds the documentation, the `server.json` of the registry entry, a plugin for Claude Code, an extension for Gemini CLI and the skill [`sneaker-price-check`](skills/sneaker-price-check/SKILL.md).

## Add the server

**Claude (web and desktop).** Open the [HYPEIBIZA listing](https://claude.ai/directory/hypeibiza) and press Connect.
Or open Settings, Connectors, "Add custom connector" and paste `https://hypeibiza.com/mcp`.

**Claude Code**

```sh
claude mcp add --transport http hypeibiza https://hypeibiza.com/mcp
```

Or install the plugin of this repository. It adds the server and a skill that tells Claude how to compare shops for one size:

```sh
/plugin install hypeibiza --marketplace disable-0001/hypeibiza-mcp
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/disable-0001/hypeibiza-mcp
```

**The skill alone**, for other agents that read `SKILL.md` files:

```sh
npx skills add disable-0001/hypeibiza-mcp
```

**ChatGPT.** Open the [HYPEIBIZA listing](https://chatgpt.com/plugins/plugin_asdk_app_6ae874c2084481919a1364a8315add86) and add it.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "hypeibiza": { "url": "https://hypeibiza.com/mcp" } } }
```

**VS Code**

```sh
code --add-mcp "{\"name\":\"hypeibiza\",\"type\":\"http\",\"url\":\"https://hypeibiza.com/mcp\"}"
```

**Other clients.** Add `https://hypeibiza.com/mcp` as a remote server of type HTTP (Streamable HTTP).
A client that starts only local servers can use the bridge: `npx -y mcp-remote https://hypeibiza.com/mcp`.

## Tools

The answers below come from real calls. Some are shortened. Prices and stock change through the day, so call the server for the current ones.

### search_sneakers

Finds products by name, model, brand or style code. Each product has its lowest shop price and the number of offers.

| Input | Meaning |
|---|---|
| `query` | 1 to 80 characters, for example `jordan 1 low` or `DD1391-100` |
| `size` (optional) | Only products that a shop has in stock in this size. The price is then the lowest price in that size |
| `limit` (optional) | 1 to 10, default 5 |

```json
{ "query": "adidas samba og", "size": "42", "limit": 1 }
```

```json
[
  {
    "slug": "adidas-samba-og-la2431",
    "name": "adidas Samba OG",
    "brand": "adidas",
    "colourway": "Burgundy/White/Beige",
    "url": "https://hypeibiza.com/p/adidas-samba-og-la2431",
    "price": 119.9,
    "currency": "EUR",
    "offers": 8
  }
]
```

### get_offers

Lists up to 25 shops for one product: price, old price, stock and the link that opens the shop.

| Input | Meaning |
|---|---|
| `slug` | The `slug` from `search_sneakers` or `get_deals` |
| `size` (optional) | Adds the status of this size in each shop: `in`, `low` or `out` |

```json
{ "slug": "adidas-samba-og-la2431", "size": "42" }
```

```json
{
  "slug": "adidas-samba-og-la2431",
  "name": "adidas Samba OG",
  "size": "42",
  "offers": [
    { "shop": "ABOUT YOU ES", "price": 119.9, "currency": "EUR", "stock": "in", "size_status": "in", "url": "https://hypeibiza.com/go/..." },
    { "shop": "El Corte Inglés", "price": 119.99, "currency": "EUR", "stock": "in", "size_status": "in", "url": "https://hypeibiza.com/go/..." },
    { "shop": "adidas", "price": 120, "currency": "EUR", "stock": "in", "size_status": "in", "url": "https://hypeibiza.com/go/..." }
  ]
}
```

### get_deals

Lists today's price drops at the shops that HYPEIBIZA compares.

| Input | Meaning |
|---|---|
| `brand` (optional) | For example `adidas` |
| `model` (optional) | Words of a model name, for example `dunk low` |
| `limit` (optional) | 1 to 10, default 5 |

Each row is a product as in `search_sneakers`, with the old price in `was` and the `shop`.

### convert_size

Converts one size between EU, US and UK with the size chart of the brand.

```json
{ "brand": "nike", "from_system": "us", "to_system": "eu", "value": "9.5" }
```

```json
{ "brand": "Nike", "from": "us", "to": "eu", "value": "9.5", "men": "43", "women": "41" }
```

## Try it in a terminal

```sh
curl -s https://hypeibiza.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"convert_size","arguments":{"brand":"nike","from_system":"us","to_system":"eu","value":"9.5"}}}'
```

Python, with no package to install:

```python
import json, urllib.request

def call(tool, **arguments):
    body = {"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {"name": tool, "arguments": arguments}}
    request = urllib.request.Request("https://hypeibiza.com/mcp", json.dumps(body).encode(), {
        "Content-Type": "application/json",
        "Accept": "application/json, text/event-stream",
        "User-Agent": "my-sneaker-script/1.0",
    })
    result = json.load(urllib.request.urlopen(request))["result"]
    text = result["content"][0]["text"]
    if result.get("isError"):
        raise RuntimeError(text)
    return json.loads(text)

for product in call("search_sneakers", query="new balance 530", size="42"):
    print(product["price"], product["currency"], product["name"], product["url"])
```

## Limits and what an answer leaves out

- 60 calls a minute and 3,000 calls a day for each network. Past that, the server answers 429.
- A search returns at most 10 products. An offer list has at most 25 shops.
- A shop opens through a HYPEIBIZA link. Some of these links pay HYPEIBIZA a commission when you buy. Your price stays the same. See [how we earn money](https://hypeibiza.com/en/how-we-earn).
- A price can change between the last read of a shop page and your visit. Shipping costs are not part of the price.
- The server records the tool name, the network of the caller and the response time. It does not record the question or the answer. See the [privacy policy](https://hypeibiza.com/en/privacy).

## Related

- [Today's price drops](https://hypeibiza.com/deals)
- [Chrome extension](https://hypeibiza.com/en/extension): the same comparison on the page of a shop
- [Open CSV data on sneaker prices in Europe](https://github.com/disable-0001/sneaker-price-data) (CC BY 4.0)
- [Sneaker size charts of 15 brands](https://github.com/disable-0001/sneaker-size-charts) as CSV and JSON (CC BY 4.0)
- [sneaker-price-drop-alert](https://github.com/disable-0001/sneaker-price-drop-alert): a GitHub Action that uses this server and tells you when a pair in your size gets cheaper
- Questions: hello@hypeibiza.com

## License

The documentation and `server.json` use the [MIT License](LICENSE). The data that the server returns belongs to HYPEIBIZA and to the shops.

# ScreenFire

ScreenFire runs the screens in a business. It takes the items a business sells, lays them out as boards, and keeps each television up to date.

This connector lets a business owner's AI assistant look at their screens and items, and add a picture to a screen.

This repository is the public home of the connector's listing. The server's code is not published here.

- Registry name: `ai.screenfire/screenfire`
- Address: `https://console.screenfire.ai/mcp`
- Transport: streamable HTTP
- Sign-in: OAuth, on ScreenFire's own page
- Website: https://screenfire.ai
- Contact: hello@screenfire.ai

## Who can use it

You need a ScreenFire account with a business on the Pro or Business plan.

Each connection reaches one business. You choose it when you sign in. To reach a second business, connect again and choose that one.

## What it can do

| Tool | What it does |
|---|---|
| `get_overview` | The business at a glance: its screens and whether each is online, its item categories with counts, and whether a source system is connected. |
| `get_screen` | One screen in detail: what its board is showing right now, how many items are on it, and whether the television is online. |
| `read_menu` | The business's items by category: name, price, description, dietary tags and badges, and whether each item is in stock and available now. |
| `put_screen_image` | Adds a picture to a media screen's slideshow, from a public `https` link to a JPG, PNG or WebP under 5 MB. |
| `whoami` | Says which business this connection is for. |

`put_screen_image` is the only tool that changes anything. The first call shows what would happen and changes nothing. The picture is added only after you confirm.

## What it cannot do

- Change items, prices, layouts or settings.
- Add a picture to a live board. A live board draws itself from the business's items.
- Reach a business other than the one you chose.
- Use administrator powers, whoever signed in.
- Read or return the credentials of a connected source system.

Changes are rate limited, and each one is recorded for the business.

## Connecting

When an assistant connects, ScreenFire asks you to sign in, choose one business and approve what the assistant may do. Adding pictures to screens is its own tick box. Untick it for a connection that can only read.

- **Claude:** in ScreenFire, open Settings, then Connected Assistants, and press Connect Claude.
- **ChatGPT:** in ScreenFire, open Settings, then Connected Assistants, and press Connect ChatGPT. It shows the steps.
- **Other assistants:** give the assistant the address above. It must support hosted MCP servers with OAuth sign-in.

## Disconnecting

In ScreenFire, open Settings, then Connected Assistants, and press Disconnect. The assistant's next request is refused.

## Privacy and terms

- Privacy: https://screenfire.ai/privacy/
- Terms: https://screenfire.ai/terms/

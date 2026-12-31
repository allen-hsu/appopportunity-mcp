# AppOpportunity MCP server

App Store data for people who build an iPhone app on their own. Ask your assistant whether an idea still has room, which popular apps nobody maintains, or what users of an app complain about.

Free, no sign-in, read-only. Five App Stores: United States, United Kingdom, Japan, Taiwan, Germany.

```text
https://appopportunity.com/mcp
```

## Add it

**Claude Code**

```bash
claude mcp add --transport http --scope user appopportunity https://appopportunity.com/mcp
```

**Cursor**, in `~/.cursor/mcp.json`

```json
{ "mcpServers": { "appopportunity": { "url": "https://appopportunity.com/mcp" } } }
```

**VS Code**

```bash
code --add-mcp '{"name":"appopportunity","type":"http","url":"https://appopportunity.com/mcp"}'
```

Claude and ChatGPT: [appopportunity.com/connect](https://appopportunity.com/connect)

### Or as a Claude Code plugin

The same server, plus a skill that looks up the numbers when you ask what app to build. Use the plugin or the line above, not both.

```text
/plugin marketplace add allen-hsu/appopportunity-mcp
/plugin install appopportunity@appopportunity
```

## What you can ask

| Ask | Tool |
|---|---|
| Is there room for a darts scorer app? | `check_app_idea` |
| Which popular apps have been abandoned? | `find_opportunities` |
| What do users of this app complain about? | `get_opportunity` |
| Which apps in Japan stopped being updated lately? | `get_weekly_issue` |
| Which app is worth building? | `find_build_plans` |
| Show me the plan for the bowling score tracker. | `get_build_plan` |

In Claude Code, `/mcp__appopportunity__build_app bowling-score-tracker` hands a whole plan to your assistant and starts building. With the plugin, the command is `/mcp__plugin_appopportunity_appopportunity__build_app`.

## An answer

> Is there room for a darts scorer app?

```text
“darts scorer” in the App Store of the United States: open.
5 of the first 25 apps have 1,000+ ratings.
Not updated for 12 months: 4 of 25. Median rating: 4.8 stars.

Strongest apps whose name fits, by number of ratings:
- Simple Darts Scoreboard: 4.8 stars, 8,748 ratings, updated 7 September 2020
- Darts Scoreboard: Scorekeeper: 4.8 stars, 2,879 ratings, updated 17 December 2026
- Score Darts: Scorekeeper: 4.8 stars, 1,061 ratings, updated 19 December 2026

Also in the results:
- Pro Darts 2027: 4.6 stars, 5,276 ratings, updated 27 November 2026
- DartCounter: 4.8 stars, 2,126 ratings, updated 25 December 2026

This does not show demand. Apple does not publish search volume, and an open niche can also mean that nobody wants it.
App Store data from 31 December 2026.
```

Every answer has the day of its data and a link to the same facts on the website.

## Free and paid

Every tool works without an account. You get the first rows of each list and the first half of most build plans. The rest is for subscribers on [appopportunity.com](https://appopportunity.com/pricing).

## Privacy

The server gets the words your assistant sends, such as an app idea, and does not store them. For an idea we have not measured, it asks Apple's App Store search with those words. We count which tool was used, by which program, and for which country or plan. [Privacy page](https://appopportunity.com/privacy)

## Help

support@appopportunity.com

This repository has the setup, the plugin and the registry entry. The code of the server is not here. The files are under the [MIT License](LICENSE), which does not cover the website, its data or its plans.

AppOpportunity is not connected to Apple, Anthropic or the makers of the apps named here.

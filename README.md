# AppOpportunity MCP server

App Store data for people who build an iPhone app on their own. Ask your assistant whether an idea still has room, which new apps by indie developers already sell, or what users of an app complain about.

Free, no sign-in, read-only. Checks an idea in nine App Stores: United States, United Kingdom, Canada, Australia, India, Germany, Japan, South Korea, Taiwan.

```text
https://appopportunity.com/mcp
```

## Add it

**Claude Code**

```bash
claude mcp add --transport http --scope user appopportunity https://appopportunity.com/mcp
```

**Codex**

```bash
codex mcp add appopportunity --url https://appopportunity.com/mcp
```

**Cursor**, in `~/.cursor/mcp.json`

```json
{ "mcpServers": { "appopportunity": { "url": "https://appopportunity.com/mcp" } } }
```

**Antigravity**

```bash
agy mcp add appopportunity https://appopportunity.com/mcp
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

### Or only the skill

For Claude Code, Codex, Cursor, Antigravity and others. It asks the server by itself, nothing else to set up.

```bash
npx skills add allen-hsu/appopportunity-mcp
```

## What you can ask

| Ask | Tool |
|---|---|
| Is there room for an aquarium log app? | `check_app_idea` |
| What do the other apps charge? | `check_app_idea` |
| Which new apps by indie developers already sell? | `find_opportunities` |
| Which popular apps have been abandoned? | `find_opportunities` |
| What do users of this app complain about? | `get_opportunity` |
| Which app is worth building? | `find_build_plans` |
| Show me the plan for the cross stitch tracker. | `get_build_plan` |

In Claude Code, `/mcp__appopportunity__build_app cross-stitch-tracker` hands a whole plan to your assistant and starts building. With the plugin, the command is `/mcp__plugin_appopportunity_appopportunity__build_app`.

## An answer

> Is there room for an aquarium log app?

```text
“aquarium log” in the App Store of the United States: few big rivals.
Well-rated apps charge money
Apps with 1,000+ ratings: 2 of the top 25
New in the last 6 months: 7 of 25. Not updated for 12 months: 2 of 25. Median rating: 4.4 stars.
Our build plan for it: “Aquarium log”

The app with the most ratings whose name fits:
- Fishi: Aquarium Manager: 4.6 stars, 601 ratings, updated 23 November 2026. Price: From $4.99 a month or $19.99 a year

Also in the results:
- Aquarium Guide Fish Identifier: 4.2 stars, 13,844 ratings, updated 12 December 2026. Price: Free, extras from $0.99
- Paradise - Fish Aquarium: 4.6 stars, 3,570 ratings, updated 16 July 2026
- Aquarimate: 4.4 stars, 626 ratings, updated 13 November 2026
```

Every answer has the day of its data and a link to the same facts on the website.

## Then build it

[build-ios-app](https://github.com/allen-hsu/build-ios-app) is our free skill for that. It turns a plan into a tested Xcode project.

```bash
npx skills add allen-hsu/build-ios-app
```

## Free and paid

Every tool works without an account. You get the first rows of each list, three build plans in full and the first half of the others. $19 opens all of it for 30 days on [appopportunity.com](https://appopportunity.com/pricing).

## Privacy

The server gets the words your assistant sends, such as an app idea, and does not store them. For an idea we have not measured, it asks Apple's App Store search with those words. We count which tool was used, by which program, and for which country or plan. [Privacy page](https://appopportunity.com/privacy)

## Help

support@appopportunity.com

The setup, the plugin and the skill in this repository are under the [MIT License](LICENSE).

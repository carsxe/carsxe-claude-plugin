# CarsXE Plugin for Claude Code

## What This Is

Markdown-based Claude Code plugin. No build step. Files are command/skill definitions consumed directly by the Claude Code harness.

## Structure

```
.claude-plugin/marketplace.json   # Marketplace metadata
carsxe/
  .claude-plugin/plugin.json      # Plugin manifest, with the API key option
  .claude-plugin/icon.png         # Plugin icon
  .mcp.json                       # CarsXE MCP server
  commands/                       # 22 explicit slash commands (*.md)
  skills/                         # 21 auto-invoked skills (*/SKILL.md)
  unreleased/                     # Not loaded by Claude Code, so users do not see it
```

## Adding a Command

1. Create `carsxe/commands/<name>.md` with a `description` in the YAML frontmatter
2. Follow existing command pattern: params, the MCP tool to call, response format, error handling
3. Write the tool name as "the CarsXE `<tool_name>` tool". CI uses this text to find it

## Adding a Skill

1. Create `carsxe/skills/<name>/SKILL.md`
2. Add YAML frontmatter with `name` and `description` (description drives auto-invocation trigger)
3. Follow existing skill pattern, and name the tool in the same way

## API

All requests go through the CarsXE MCP server, `https://mcp.carsxe.com/mcp` (`carsxe/.mcp.json`). Its source is `integrations/mcp-server` in the mono repo. Never tell Claude to call the REST API directly.

**Auth:** the user saves the key in the `api_key` option (`userConfig` in `plugin.json`, `sensitive: true`). `.mcp.json` sends it as the `X-API-Key` header. Never read the key from the environment or a file, and never ask for it in chat. Anthropic's plugin directory refuses plugins that do.

`plugin.json` must only have fields from the [plugins reference](https://code.claude.com/docs/en/plugins-reference). Marketplace fields, such as `category`, go in `marketplace.json`.

| Command | MCP tools |
|---------|-----------|
| auth | `get_recalls_batch_status` |
| specs | `get_vehicle_specs` |
| plate | `decode_license_plate` |
| value | `get_market_value` |
| history | `get_vehicle_history` |
| images | `get_vehicle_images` |
| recalls | `get_vehicle_recalls` |
| recalls-ymm | `get_recalls_by_ymm` |
| recalls-batch | `submit_recalls_batch`, `get_recalls_batch_status`, `get_recalls_batch_results`, `download_recalls_batch` |
| intvin | `decode_international_vin` |
| ocr | `extract_vin_from_image` |
| lien | `check_lien_and_theft` |
| plateocr | `read_license_plate_from_image` |
| ymm | `get_year_make_model` |
| ymm-options | `get_ymm_options` |
| obd | `decode_obd_code` |
| tco | `get_vehicle_tco` |
| dimensions | `get_vehicle_dimensions` |
| classify | `classify_vehicle_from_image` |
| recalls-campaigns | `get_recall_campaign`, `get_recall_campaigns_bulk` |
| collateral-score | `get_collateral_score` |
| collateral-score-batch | `submit_collateral_score_batch`, `get_collateral_score_batch` |

## Unreleased

`carsxe/unreleased/` has the VIN Watchlist command and skill. Watchlist is off in production, so its MCP tools are hidden. Claude Code only loads `commands/` and `skills/`, so users do not see these files.

To test them before the release, move them in a local copy and load it with `claude --plugin-dir <copy>/carsxe`.

To release them when Watchlist is on in production:
1. Move `unreleased/commands/watchlist.md` to `commands/` and `unreleased/skills/vin-watchlist/` to `skills/`
2. Remove the "Not released" comment from both files
3. Add the command to `README.md` and to the tables in this file
4. Remove the `gated` entries from `integrations/claude-plugin-endpoint-exceptions.json` in the mono repo

Keep the confirmation step for `unregister`. It is destructive.

## Versioning

Version lives in two places — keep in sync:
- `carsxe/.claude-plugin/plugin.json` → `version`
- `.claude-plugin/marketplace.json` → `version`

## Testing

In the mono repo, CI checks that every API endpoint has a command and a skill, that every MCP tool they name exists, and that no file reads the API key or calls the REST API directly. No tests call the API. Validate manually:
1. Install plugin locally via marketplace
2. Save a key with `/plugin configure carsxe@carsxe`, then run `/carsxe:auth`
3. Test affected commands with real API calls

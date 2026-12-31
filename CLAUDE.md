# CarsXE Plugin for Claude Code

## What This Is

Markdown-based Claude Code plugin. No build step. Files are command/skill definitions consumed directly by the Claude Code harness.

## Structure

```
.claude-plugin/marketplace.json   # Marketplace metadata
carsxe/
  .claude-plugin/plugin.json      # Plugin manifest
  commands/                       # 22 explicit slash commands (*.md)
  skills/                         # 21 auto-invoked skills (*/SKILL.md)
  unreleased/                     # Not loaded by Claude Code, so users do not see it
```

## Adding a Command

1. Create `carsxe/commands/<name>.md`
2. Follow existing command pattern: API URL, method, params, response format, error handling
3. Always include `key=$CARSXE_API_KEY&source=claude_plugin` in query params

## Adding a Skill

1. Create `carsxe/skills/<name>/SKILL.md`
2. Add YAML frontmatter with `name` and `description` (description drives auto-invocation trigger)
3. Follow existing skill pattern

## API

**Base URL:** `https://api.carsxe.com`

**Auth:** `CARSXE_API_KEY` env var — set via `/carsxe:auth <KEY>`, session-scoped, not persisted

**Required params on every request:** `key=<CARSXE_API_KEY>&source=claude_plugin`

| Command | Endpoint | Method |
|---------|----------|--------|
| auth | `/v1/auth/validate` | GET |
| specs | `/specs` | GET |
| plate | `/v2/platedecoder` | GET |
| value | `/v2/marketvalue` | GET |
| history | `/history` | GET |
| images | `/images` | GET |
| recalls | `/v1/recalls` | GET |
| recalls-ymm | `/v1/recalls-ymm` | GET |
| recalls-batch | `/v1/recalls-batch/submit` | POST (JSON body) |
| recalls-batch | `/v1/recalls-batch/status\|results\|download` | GET |
| intvin | `/v1/international-vin-decoder` | GET |
| ocr | `/v1/vinocr` | POST (JSON body) |
| lien | `/v1/lien-theft` | GET |
| plateocr | `/platerecognition` | POST (JSON body) |
| ymm | `/v1/ymm` | GET |
| ymm-options | `/v1/ymm-options` | GET |
| obd | `/obdcodesdecoder` | GET |
| tco | `/v1/vehicle/tco` | GET |
| dimensions | `/v1/vehicle/dimensions` | GET |
| classify | `/v1/vehicle/classify` | POST (JSON body) |
| recalls-campaigns | `/v1/recalls-campaigns` | GET |
| recalls-campaigns | `/v1/recalls-campaigns/bulk` | POST (JSON body) |
| collateral-score | `/v1/vehicle/collateral-score` | POST (JSON body) |
| collateral-score-batch | `/v1/vehicle/collateral-score/batch` | POST (JSON body), GET |

## Unreleased

`carsxe/unreleased/` has the VIN Watchlist command and skill. Watchlist is off in production, so its endpoints return 404. Claude Code only loads `commands/` and `skills/`, so users do not see these files.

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

In the mono repo, CI checks that every API endpoint has a command and a skill, and that every request has `key` and `source=claude_plugin`. No tests call the API. Validate manually:
1. Install plugin locally via marketplace
2. Run `/carsxe:auth <KEY>` to authenticate
3. Test affected commands with real API calls

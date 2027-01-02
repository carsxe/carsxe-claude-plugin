[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-blue)](https://claude.com/plugins)

# CarsXE Plugin for Claude Code

Access the full suite of [CarsXE](https://carsxe.com) vehicle data APIs directly from Claude Code — decode VINs, look up license plates, get market values, check history, recalls (VIN, YMM, or batch), recall campaigns, YMM options, liens, OBD codes, total cost of ownership, dimensions, collateral scores, and more.

## Features

| Command                                    | Description                               |
| ------------------------------------------ | ----------------------------------------- |
| `/carsxe:auth`                             | Check that your saved API key works       |
| `/carsxe:specs <VIN>`                      | Decode a VIN — full vehicle specs ([Vehicle Specifications](https://carsxe.com/vehicle-specifications)) |
| `/carsxe:plate <PLATE> <COUNTRY> [STATE]`  | Look up vehicle from license plate ([Vehicle Plate Decoder](https://carsxe.com/vehicle-plate-decoder)) |
| `/carsxe:value <VIN> [STATE] [MILEAGE] [CONDITION]` | Get current market value ([Vehicle Market Value](https://carsxe.com/vehicle-market-value)) |
| `/carsxe:history <VIN>`                    | Full vehicle history report ([Vehicle History](https://carsxe.com/vehicle-history)) |
| `/carsxe:images <MAKE> <MODEL> [YEAR]`     | Fetch vehicle photos ([Vehicle Images](https://carsxe.com/vehicle-images)) |
| `/carsxe:recalls <VIN>`                    | Check for open safety recalls ([Vehicle Recalls](https://carsxe.com/vehicle-recalls)) |
| `/carsxe:recalls-ymm <YEAR> <MAKE> <MODEL>` | Check recalls by year/make/model (no VIN) ([Vehicle Recalls](https://carsxe.com/vehicle-recalls)) |
| `/carsxe:recalls-batch <ACTION> ...`       | Bulk recalls: submit / status / results / download ([Vehicle Recalls](https://carsxe.com/vehicle-recalls)) |
| `/carsxe:intvin <VIN>`                     | Decode international (non-US) VINs ([International VIN Decoder](https://carsxe.com/international-vin-decoder)) |
| `/carsxe:ocr <IMAGE_URL>`                  | Extract VIN from a photo (POST)           |
| `/carsxe:lien <VIN>`                       | Check for liens and theft records         |
| `/carsxe:plateocr <IMAGE_URL>`             | Extract license plate from a photo (POST) ([Vehicle Plate Decoder](https://carsxe.com/vehicle-plate-decoder)) |
| `/carsxe:ymm <YEAR> <MAKE> <MODEL> [TRIM]` | Look up vehicle by Year/Make/Model        |
| `/carsxe:ymm-options [YEAR] [MAKE] [MODEL]` | List year/make/model/trim/variant options |
| `/carsxe:obd <CODE>`                       | Decode an OBD diagnostic trouble code     |
| `/carsxe:tco <VIN> <ZIP> <ANNUAL_MILES> [YEARS]` | Project the total cost of ownership (25 credits) ([Vehicle TCO](https://carsxe.com/vehicle-tco)) |
| `/carsxe:dimensions <VIN>`                 | Get measurements, parking category, and weight class. Also takes `<PLATE> <STATE>` or `<YEAR> <MAKE> <MODEL> <TRIM>` (2 credits for a VIN, 7 for a plate) |
| `/carsxe:classify <IMAGE_URL>`             | Get the same data from a photo of a US plate (POST) (9 credits) |
| `/carsxe:recalls-campaigns <MAKE> <CODE> [CODE...]` | Look up manufacturer recall campaign codes (5 credits, or 5 per matched code in bulk) |
| `/carsxe:collateral-score <VIN> <MILEAGE> <ZIP> [LOAN_TERM_MONTHS]` | Assess a vehicle as loan collateral (POST) |
| `/carsxe:collateral-score-batch <ACTION> ...` | Score up to 500 vehicles: submit / status |

All commands also have corresponding **skills** that Claude auto-invokes based on context — no need to type a command, just describe what you need naturally.

## Installation

**Step 1: Add the CarsXE marketplace**

```bash
/plugin marketplace add carsxe/carsxe-claude-plugin
```

**Step 2: Install the plugin**

```bash
/plugin install carsxe@carsxe
```

In Claude Code 2.1.275 or later, you can do both steps at once:

```bash
/plugin install carsxe --marketplace carsxe/carsxe-claude-plugin
```

## Setup

### 1. Get your CarsXE API key

Sign up at [carsxe.com](https://carsxe.com) and get your API key from the [dashboard](https://api.carsxe.com/dashboard/developer).

### 2. Save your API key

Claude Code asks for the key when you enable the plugin. To add or change it later, run this command and fill in the **CarsXE API key** field:

```
/plugin configure carsxe@carsxe
```

Do not paste your key in the chat. Then check that it works:

```
/carsxe:auth
```

### How your key and data are used

The plugin connects to the CarsXE MCP server at `https://mcp.carsxe.com/mcp`. Claude Code keeps your key as a sensitive setting and sends it only to that server, in the `X-API-Key` header. The server also gets the details of each lookup, such as a VIN, a license plate, or an image URL. The plugin does not read environment variables or files to find your key.

Privacy: [Privacy Policy](https://carsxe.com/privacy-policy)

### Updating from 2.1.0 or earlier

Older versions got the key from `/carsxe:auth <key>` or your shell. Those ways no longer work. Save your key once with `/plugin configure carsxe@carsxe`.

## Usage Examples

**Decode a VIN:**

```
/carsxe:specs WBAFR7C57CC811956
```

**Look up a California plate:**

```
/carsxe:plate 7XER187 US CA
```

**Check market value:**

```
/carsxe:value WBAFR7C57CC811956 CA 45000 clean
```

Optional params: state (e.g. `CA`), mileage, condition (`excellent` | `clean` | `average` | `rough`)

**Get vehicle history:**

```
/carsxe:history WBAFR7C57CC811956
```

**Find vehicle images:**

```
/carsxe:images BMW X5 2019
```

**Check recalls:**

```
/carsxe:recalls WBAFR7C57CC811956
```

**Check recalls by year/make/model (no VIN):**

```
/carsxe:recalls-ymm 2023 Toyota Camry
```

**Bulk recall check:**

```
/carsxe:recalls-batch submit 1HGBH41JXMN109186 5YJSA1E26HF000001
/carsxe:recalls-batch status brb_mnablbn7_wvbaqv
/carsxe:recalls-batch results brb_mnablbn7_wvbaqv
```

**Decode an international VIN:**

```
/carsxe:intvin WF0MXXGBWM8R43240
```

**Extract VIN from a photo:**

```
/carsxe:ocr https://example.com/vin-photo.jpg
```

**Check liens and theft:**

```
/carsxe:lien WBAFR7C57CC811956
```

**Extract plate from a photo:**

```
/carsxe:plateocr https://example.com/plate-photo.jpg
```

**Look up by Year/Make/Model:**

```
/carsxe:ymm 2020 Toyota Camry LE
```

**List available years, makes, models, or variants:**

```
/carsxe:ymm-options
/carsxe:ymm-options 2023 Toyota
/carsxe:ymm-options dimension=variants year=2025 make=Lexus
```

**Decode an OBD code:**

```
/carsxe:obd P0300
```

**Project the total cost of ownership:**

```
/carsxe:tco 4T1BF1FK6HU280187 20878 12000 5
```

**Get vehicle dimensions:**

```
/carsxe:dimensions 3TMKB5FNXRM012539
/carsxe:dimensions 7XER187 CA
/carsxe:dimensions 2024 Toyota Tacoma SR5
```

**Classify a vehicle from a plate photo:**

```
/carsxe:classify https://example.com/us-plate.jpg
```

**Look up recall campaign codes:**

```
/carsxe:recalls-campaigns volkswagen 37M2
/carsxe:recalls-campaigns volkswagen 24TT 37M2
```

**Score loan collateral** (available on request):

```
/carsxe:collateral-score 3TMKB5FNXRM012539 42000 20878 48
/carsxe:collateral-score-batch submit 3TMKB5FNXRM012539,42000,20878,48 4T1BF1FK6HU280187,60000,02139
/carsxe:collateral-score-batch status 8k2Yw1QeR4tTnVb7XcZa
```

## Skills (Auto-invoked)

Skills are automatically triggered by Claude based on the conversation context. For example:

- _"What are the specs of VIN WBAFR7C57CC811956?"_ → triggers `vehicle-specs`
- _"Does this car have any recalls?"_ → triggers `vehicle-recalls`
- _"Any recalls on a 2023 Toyota Camry?"_ → triggers `recalls-ymm`
- _"Check recalls for this list of VINs"_ → triggers `recalls-batch`
- _"What Toyota models were sold in 2023?"_ → triggers `ymm-options`
- _"What does the check engine code P0300 mean?"_ → triggers `obd-decoder`
- _"What will this car cost me to own for 5 years?"_ → triggers `vehicle-tco`
- _"Will a 2024 Toyota Tacoma SR5 fit in my garage?"_ → triggers `vehicle-dimensions`
- _"What is Volkswagen recall 37M2?"_ → triggers `recalls-campaigns`
- _"Is this truck good collateral for a 48-month loan?"_ → triggers `collateral-score`

## API Documentation

Full CarsXE API docs: [docs.carsxe.com](https://docs.carsxe.com)

### Products

- [Vehicle History](https://carsxe.com/vehicle-history)
- [Vehicle Plate Decoder](https://carsxe.com/vehicle-plate-decoder)
- [Vehicle Specifications](https://carsxe.com/vehicle-specifications)
- [International VIN Decoder](https://carsxe.com/international-vin-decoder)
- [Vehicle Images](https://carsxe.com/vehicle-images)
- [Vehicle Recalls](https://carsxe.com/vehicle-recalls)
- [Vehicle Market Value](https://carsxe.com/vehicle-market-value)

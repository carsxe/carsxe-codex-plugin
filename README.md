[![Codex Plugin](https://img.shields.io/badge/OpenAI%20Codex-Plugin-10a37f)](https://www.codex-marketplace.com/)

# CarsXE Plugin for OpenAI Codex

Access the full suite of [CarsXE](https://carsxe.com) vehicle data APIs directly from OpenAI Codex — decode VINs, look up license plates, get market values, check history, recalls (VIN, YMM, batch, or campaign code), dimensions, cost of ownership, collateral scores, YMM options, liens, OBD codes, and more.

Codex auto-invokes the right skill based on what you ask. No slash commands to memorize — just describe what you need.

## Skills

| Skill                     | What it does                                       |
| ------------------------- | -------------------------------------------------- |
| `vehicle-specs`           | Decode a VIN — full vehicle specifications ([Vehicle Specifications](https://carsxe.com/vehicle-specifications)) |
| `plate-decoder`           | Look up a vehicle from a license plate ([Vehicle Plate Decoder](https://carsxe.com/vehicle-plate-decoder)) |
| `market-value`            | Estimate a vehicle's current market value ([Vehicle Market Value](https://carsxe.com/vehicle-market-value)) |
| `vehicle-history`         | Full vehicle history report ([Vehicle History](https://carsxe.com/vehicle-history)) |
| `vehicle-images`          | Fetch vehicle photos by make/model/year ([Vehicle Images](https://carsxe.com/vehicle-images)) |
| `vehicle-recalls`         | Check for open safety recalls by VIN ([Vehicle Recalls](https://carsxe.com/vehicle-recalls)) |
| `recalls-ymm`             | Check recalls by year/make/model (no VIN) ([Vehicle Recalls](https://carsxe.com/vehicle-recalls)) |
| `recalls-batch`           | Bulk recalls: submit / status / results / download ([Vehicle Recalls](https://carsxe.com/vehicle-recalls)) |
| `recalls-campaigns`       | Look up manufacturer recall campaign codes, one or up to 100 — 5 credits per matched code ([Recall Campaign](https://carsxe.com/recalls-campaigns)) |
| `international-vin`       | Decode international (non-US) VINs ([International VIN Decoder](https://carsxe.com/international-vin-decoder)) |
| `vin-ocr`                 | Extract a VIN from a photo                          |
| `lien-theft`              | Check for liens and theft records                  |
| `plate-image-recognition` | Extract a license plate number from a photo ([Vehicle Plate Decoder](https://carsxe.com/vehicle-plate-decoder)) |
| `year-make-model`         | Look up a vehicle by Year/Make/Model               |
| `ymm-options`             | List year/make/model/trim/variant options          |
| `obd-decoder`             | Decode an OBD-II diagnostic trouble code           |
| `vehicle-dimensions`      | Measurements, parking category, and weight class — 2 credits for a VIN, 7 for a US plate |
| `vehicle-classify`        | The same data from a photo of a US plate — 9 credits |
| `vehicle-tco`             | Project total cost of ownership — 25 credits. Available on request ([Vehicle TCO](https://carsxe.com/vehicle-tco)) |
| `collateral-score`        | Score a vehicle as loan collateral. Available on request |
| `collateral-score-batch`  | Score up to 500 vehicles: submit / status and results. Available on request |

## Installation

Install from the Codex Plugin Marketplace:

```bash
npx codex-marketplace add carsxe/carsxe-codex-plugin --plugin --project
```

Or browse and install interactively from within Codex:

```
/plugins
```

## Setup

### 1. Get your CarsXE API key

Sign up at [carsxe.com](https://carsxe.com) and grab your key from the [developer dashboard](https://api.carsxe.com/dashboard/developer).

### 2. Set the `CARSXE_API_KEY` environment variable

Codex skills read your key from `CARSXE_API_KEY`. Set it before launching Codex:

```bash
# macOS / Linux
export CARSXE_API_KEY="YOUR_API_KEY_HERE"
```

```powershell
# Windows (PowerShell)
$env:CARSXE_API_KEY="YOUR_API_KEY_HERE"
```

Add it to your shell profile to persist it across sessions.

## Usage Examples

Just ask Codex naturally — the matching skill is invoked automatically:

- _"Decode VIN WBAFR7C57CC811956"_ → `vehicle-specs`
- _"Look up California plate 7XER187"_ → `plate-decoder`
- _"What's this car worth? VIN WBAFR7C57CC811956, 45k miles, clean condition"_ → `market-value`
- _"Get the history report for WBAFR7C57CC811956"_ → `vehicle-history`
- _"Does 1C4JJXR64PW696340 have any open recalls?"_ → `vehicle-recalls`
- _"Any recalls on a 2023 Toyota Camry?"_ → `recalls-ymm`
- _"Check recalls for this list of VINs"_ → `recalls-batch`
- _"What is Volkswagen recall campaign 37M2?"_ → `recalls-campaigns`
- _"Is this VIN stolen or have a lien? WBAFR7C57CC811956"_ → `lien-theft`
- _"Decode this international VIN: WF0MXXGBWM8R43240"_ → `international-vin`
- _"Look up a 2020 Toyota Camry LE"_ → `year-make-model`
- _"What Toyota models were sold in 2023?"_ → `ymm-options`
- _"What does check engine code P0300 mean?"_ → `obd-decoder`
- _"Extract the VIN from this photo: https://example.com/vin.jpg"_ → `vin-ocr`
- _"Read the plate in this image: https://example.com/plate.jpg"_ → `plate-image-recognition`
- _"Show me photos of a 2019 BMW X5"_ → `vehicle-images`
- _"Will WBAFR7C57CC811956 fit in a 16-foot garage?"_ → `vehicle-dimensions`
- _"What weight class is the truck in this plate photo? https://example.com/plate.jpg"_ → `vehicle-classify`
- _"What does it cost to own WBAFR7C57CC811956 for 5 years? ZIP 20878, 12k miles a year"_ → `vehicle-tco`
- _"What's the collateral risk of WBAFR7C57CC811956? 42k miles, ZIP 20878, 48-month loan"_ → `collateral-score`
- _"Score every vehicle in this loan portfolio"_ → `collateral-score-batch`

You can also call a skill explicitly by name with the `@` prefix, e.g. `@vehicle-specs`.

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
- [Recall Campaign](https://carsxe.com/recalls-campaigns)
- [Vehicle TCO](https://carsxe.com/vehicle-tco)

## License

MIT © CarsXE

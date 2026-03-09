# UK Carbon Intensity for Home Assistant

A Home Assistant custom integration providing real-time UK grid carbon intensity data from the [National Grid ESO Carbon Intensity API](https://carbonintensity.org.uk/).

## Features

- Regional carbon intensity forecast (gCO2eq/kWh) based on your postcode
- National carbon intensity for comparison
- 48-hour regional forecast with optimal low-carbon windows
- Generation mix breakdown (wind, solar, gas, nuclear, etc.)
- Low-carbon and fossil fuel percentage aggregates
- Regional comparison across all 14 UK DNO regions
- Custom Lovelace cards for intensity gauge, forecast timeline, and regional comparison

## Installation

### HACS (recommended)

1. Add this repository as a custom repository in HACS
2. Search for "UK Carbon Intensity" and install
3. Restart Home Assistant
4. Add the integration via Settings > Devices & Services

### Manual

1. Copy `custom_components/uk_carbon_intensity/` to your HA `config/custom_components/` directory
2. Restart Home Assistant
3. Add the integration via Settings > Devices & Services

## Configuration

Enter your UK outward postcode (e.g. DE45, SW1, RG41) during setup. The integration will fetch regional carbon intensity data for your area.

Update interval can be configured in the integration options (default: 30 minutes).

## Sensors

| Sensor | Description |
|--------|-------------|
| Regional carbon intensity | Current forecast for your region (gCO2eq/kWh) |
| Regional carbon index | Intensity band (very low / low / moderate / high / very high) |
| National carbon intensity | UK-wide carbon intensity |
| Lowest forecast intensity | Best window in the 48h forecast |
| Low carbon percentage | Combined wind + solar + nuclear + hydro share |
| Fossil fuel percentage | Combined gas + coal share |
| Wind/Solar/Gas/Nuclear generation | Individual fuel type percentages |
| Regional comparison | Lowest intensity across all UK regions |

## Custom Cards

The integration registers two custom Lovelace cards automatically:

- **UK Carbon Intensity Card** — gauge with 48h forecast timeline and generation mix donut
- **UK Carbon Comparison Card** — sortable table of all 14 UK regions

## Requirements

- [aioukcarbon](https://pypi.org/project/aioukcarbon/) library (installed automatically)

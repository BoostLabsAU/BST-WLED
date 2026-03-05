# BoostLabs WLED (Firmware)

This repository is a BoostLabs-maintained fork of **WLED** tailored for our packaged **car underglow** controllers (ESP32-based, AP-first setup).

## About BoostLabs

BoostLabs builds custom lighting solutions and companion apps in Australia.

- Website: https://boostlabs.au/
- Support / quick links: https://qr.boostlabs.au/

## What this fork is for

- **AP-first onboarding** and product-friendly wording/UI tweaks for a one-device-per-car setup
- Target hardware includes ESP32 controllers commonly used in our kits (e.g. QuinLED Dig Quad)
- Keeps the core WLED feature set and compatibility wherever possible

## Building

This is a PlatformIO-based firmware project. Web UI assets in `wled00/data/` are embedded into firmware via:

- `npm ci`
- `npm run build`

Firmware builds are done via PlatformIO environments in `platformio.ini` (use `platformio_override.ini` for local overrides).

## Acknowledgements & Attribution

This project is based on **WLED**, originally created by **Christian Schwinne (Aircoookie)** and maintained by the WLED community:

- Upstream: https://github.com/wled/WLED
- Contributors: https://kno.wled.ge/about/contributors/

WLED is licensed under the **EUPL v1.2 (or later)**. See `LICENSE` in this repository.


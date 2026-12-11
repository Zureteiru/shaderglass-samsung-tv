# Cheap Samsung TV shadow mask — ShaderGlass profile

A [ShaderGlass](https://github.com/mausimus/ShaderGlass) profile that makes PC games look like a cheap consumer CRT TV with a shadow mask.

Tuned for a 27" 1440p QD-OLED. It should also work on other 1440p screens.

## What it does
- **Shader:** `crt-guest-advanced-hd` (by guest.r).
- **Mask:** RGBX (mask 10) with `mshift = 1`. This moves every second row of the mask, so the stripes become a shadow-mask dot pattern. Each dot is about 4 px wide at 1440p. The dots line up with whole pixels, so the profile does not give magenta/green fringes on QD-OLED.
- **TV look:** glow, halation and bloom, a slight screen curve, rounded corners and a vignette.
- **Interlace off** (`interm = 0`), so 600-line PC games do not flicker.

## Use
1. In ShaderGlass, select **File > Load profile** and open `samsung-tv-shadowmask.sgp`.
2. Select the game window to capture.
3. ShaderGlass outputs SDR, and the mask makes the image darker. Increase the monitor brightness while you play.

## Tweaks
| Want | Change |
|---|---|
| Weaker or brighter mask | `maskstr` 0.4–0.5 |
| Coarser dots (4K screens) | `masksize` 2 |
| Flat screen | `warpX` / `warpY` 0 |

## Credits
The shader is crt-guest-advanced by guest.r, from the libretro slang-shaders collection. This repo contains only a parameter profile, not shader code.

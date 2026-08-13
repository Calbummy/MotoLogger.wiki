# Known Issues

Track hardware, firmware, and documentation problems discovered during development.

## Open Issues

| Issue | Area | Severity | Notes |
|---|---|---|---|
| USB-C Not Anchoring | Hardware | High | USB-C port is inop until REV B with better receptacle and footprint (Needs to accommodate thicker PCB) |
|GPIO46 is populated and prevents boot mode switching for ESP32 | Hardware | Medium | GPIO46 is an unused LED indicator path, so removing that function to allow for proper boot mode switching is a non-issue; however, it needs to be corrected for REV B |

## Fixed Issues

| Issue | Area | Fixed In | Notes |
|---|---|---|---|
| TBD | TBD | TBD | TBD |

## Design Notes for Rev B

- Switch to a four-layer board from two layers to ensure proper power and signal integrity
- Switch to an alternate USB-C footprint that won't have connection and anchoring issues, or switch to a UART connection style
- Add enable reset switch to remove need for jumper wire to GND
- Add backup pins for UART in case USB-C is inop
- Remove or increase size of Common Mode Choke footprint for easier jumper use
- Add indicator LEDs for Enable, Boot, and active ESP32 mode
- Remove header item attached to GPIO46 to prevent boot mode switching issues
- Label Test Points on silkscreen
- Switch all test pads to test pins for easier scope access
- Add screw header connection option for alternate 12V input
- Flip microSD port to correct side and replace with a microSD port that is easier to hand-solder
- Consolidate passive parts to one or two brands for easier acquisition
Cheesy Arena has the ability to integrate with DMX lighting hardware like what's used at official FRC events.

## Sourcing

The 2026 FRC field used the following hardware.
* 1x [CHAUVET DJ DMX-AN2](https://www.chauvetdj.com/products/dmx-an2/) Art-Net/sACN Node
* 8x [OPPSK LED Pixel Light Bar (OK-062-224WL)](https://oppsk.com/products/224-led-rgb-led-pixel-light-bar) fixtures

## Configuration

### DMX sACN Node
Set Protocol to _sACN_

Set Frame Rate to _30HZ_

Cheesy Arena supports both two universe and single universe configurations, this can be changed within the Cheesy Arena settings.

If using two universes, set Port A to Universe 1 and Port B to Universe 2.

If using a single universe, set Port A and B to Universe 1.

### Lighting Fixtures
DMX Addresses:
If using two universes, use the DMX addresses defined in the [2026 FRC Field Manual](https://firstfrc.blob.core.windows.net/frc2026/FieldAssets/field-manual.pdf).

If using a single universe, use the following DMX addresses.

### Red Hub

Facing Driver Stations: 001

Facing Scoring Table: 049

Facing Field Center: 097

Facing Audience: 145

### Blue Hub

Facing Driver Stations: 193

Facing Scoring Table: 337 

Facing Field Center: 289

Facing Audience: 241
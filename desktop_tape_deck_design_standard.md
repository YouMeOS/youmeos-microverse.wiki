# Desktop Tape Deck Transport Design Standard

## Design Philosophy & Directives
The desktop control panel features a mechanical tape deck transport bar at the bottom chassis. This design reflects retro-futuristic hi-fi audio decks (Nakamichi, Akai, Studer) integrated with cyberpunk glassmorphism.

## Transport Button Specifications

### 1. Glyph Geometry & Prominence
* **Prominent Transport Glyphs**: Transport icons (Play, Stop, Cycle/Restart) must remain bold, crisp, and prominent (15px to 16px glyph size within 24x24 viewBox).
* **Solid Shapes**:
  * **Start / Play**: Solid filled triangle (`<polygon points="6 4 20 12 6 20 6 4" />`).
  * **Stop**: Solid filled rounded square (`<rect x="4.5" y="4.5" width="15" height="15" rx="2" ry="2" />`).
  * **Restart / Cycle**: Bold circular rewind/cycle path with `stroke-width="2.5"` and round caps/joins.
* **No Tiny Web Buttons**: Never shrink transport buttons or icons into tiny generic web widgets.
* **No Redundant Sub-LED Dots**: Never place small LED indicator dots directly beside the primary transport icon inside the button face. The glyph and the button keycap itself provide state feedback.

### 2. Tactile Mechanical Keycap Styling
* **Keycap Elevation & Bevel**: Buttons must use top chamfer highlights (`inset 0 1px 0 rgba(255, 255, 255, 0.16)`) and subtle drop shadows (`0 2px 4px rgba(0, 0, 0, 0.4)`).
* **Engaged / Latched State**: When a transport state is active (e.g. running or stopped):
  * Apply `transform: translateY(1px);` to reflect physical mechanical depression.
  * Apply recessed inner shadow (`inset 0 2px 4px rgba(0, 0, 0, 0.5)`) and neon status glow (`box-shadow: 0 0 12px <color>`).
* **Typography**: Transport button labels must use uppercase bold typography (`font-weight: 700; letter-spacing: 0.04em; text-transform: uppercase;`).

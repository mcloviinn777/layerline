# Changelog

## 1.0.0-beta.2 — 2026-12-18

- New: plugins for **Blender** (tested on 5.0), **Cinema 4D**, **Maya**, **3ds Max** and **Fusion 360**. Check your model inside your 3D program, then open it in Layerline with one click, in the right units.
- Removed the price and client quote parts, to keep Layerline focused on printing.

## 1.0.0-beta.1 — 2026-12-18
First public beta.

- Works fully offline: one HTML file, nothing to install.
- Model checks: holes, broken edges, flipped faces, wall thickness, grip on the bed, fit on the printer, and a smarter overhang check that knows bridges and short ledges print fine.
- Repairs, auto-orient, resize with locked proportions, unit fixes (Cinema 4D cm, inches, metres).
- Built-in slicer: supports (everywhere or from the bed only), brim, bridge detection with full fan, thin-wall fill, slowdown on small layers, Z-hop, lines or grid infill, time estimate that accounts for acceleration.
- Automatic pause when the spool is too short.
- Cut big models with alignment pegs (adjustable fit), hollow models for resin with drain holes.
- Test boat and first-layer test prints.
- Material and print time.
- Printer dashboard for OctoPrint, Klipper/Moonraker, PrusaLink and Duet with alerts on the PC.
- Spool tracking with humidity-based drying reminders.
- Feedback button, data backup and restore.
- English, French and Arabic.

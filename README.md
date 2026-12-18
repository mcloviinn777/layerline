<p align="center">
  <img src="assets/logo-horizontal.png" alt="Layerline by HFT" width="520">
</p>

<p align="center"><b>Check, fix, slice and send your 3D models to any printer — all on your own computer.</b><br>
English · Français · العربية · <b>Beta v1.0.0-beta.1</b></p>

<p align="center">
  <a href="https://mcloviinn777.github.io/layerline/"><b>▶ Try it online</b></a> ·
  <a href="https://github.com/mcloviinn777/layerline/raw/main/Layerline.html"><b>⬇ Download Layerline</b></a>
</p>

![Layerline checking a model](assets/screen-check.png)

## What it does

Layerline takes a 3D model from **any 3D program** (Blender, Cinema 4D, 3ds Max, Maya, ZBrush, SketchUp, Fusion…) and gets it onto the printer without surprises.

| | |
|---|---|
| **Check** | A green / amber / red verdict: holes, broken edges, flipped faces, overhangs, wall thickness, grip on the bed, fits the printer. |
| **Fix** | Closes holes, turns faces the right way, removes broken faces — only after you approve. Auto-orient for fewer supports. |
| **Resize** | Proportions always locked, so the real shape never changes. Fit to bed, and one-click unit fixes (Cinema 4D cm, inches, metres). |
| **Cut & hollow** | Split big models into parts with built-in alignment pegs. Hollow models for resin with drain holes. |
| **Slice** | Turns the model into G-code for Marlin (Creality, Anycubic, Elegoo…), Klipper, Prusa and Duet printers, with supports, brim and a layer preview. |
| **Never run out of filament** | Checks the spool before printing, and pauses at the right layer so you can change it when it's too short. |
| **Material & price** | Exact grams, metres and time, cost in MAD, and a client quote you can print or save as PDF. |
| **My printers** | One dashboard for OctoPrint, Klipper / Moonraker, PrusaLink and Duet printers: status, camera, pause / stop, best free printer. |
| **Alerts on your PC** | A notification and a sound when a print finishes, fails or pauses — and when a spool needs drying. |
| **Spools & drying** | Tracks every spool, reads the humidity where you live and tells you when, how hot and how long to dry. |

![Slicing with layer preview](assets/screen-slice.png)

## How to use

1. **Download `Layerline.html`** and open it in Chrome or Edge. It is one file and works **fully offline**.
2. Drop an STL, OBJ or 3MF file on it — or click **Try the test boat** (a small boat with overhangs, bridges and a hollow chimney — the classic first print to test a new machine).
3. To send jobs to a printer, add it in **Printers** (the app shows the one setting to turn on for each printer type).

> The online version can check, cut, slice and quote. Browsers don't let a website reach the printers on your Wi-Fi, so use the downloaded file to send jobs.

![Cutting a model with alignment pegs](assets/screen-cut.png)

## Beta testers wanted

Print the **test boat** or the **first-layer test** on your machine and tell me how it went with the **💬 Feedback** button in the app (it can open a GitHub issue or copy the report so you can send it by message). Photos of your prints are very welcome.

> ⚠️ Beta: watch the first layer of your first print and keep a hand near the power switch. Paste your printer's own start G-code in *Slice › Advanced* if you have one.

## Privacy

No account, no cloud. Your models and G-code never leave your computer except to go to your own printer.

## Printers

| Connection | Printers |
|---|---|
| OctoPrint | Any printer running OctoPrint |
| Klipper / Moonraker | Creality K1 / K1 Max, Ender-3 V3, Elegoo Neptune 4, Voron, Mainsail / Fluidd setups |
| PrusaLink | Prusa MK4 / MK4S, Core One, Mini, XL |
| Duet | RepRapFirmware boards |
| Bambu Lab | Download the checked 3MF and open it in Bambu Studio / OrcaSlicer |
| USB / SD card | Download the G-code |

![Client quote](assets/screen-quote.png)

---

<p align="center"><img src="assets/icon.png" width="64"><br><b>Layerline</b> · created by <b>HFT</b> (Elhassan Ftouhi) · Casablanca, Morocco<br>
© 2026 HFT. All rights reserved — see <a href="LICENSE">LICENSE</a>.</p>

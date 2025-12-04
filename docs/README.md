# Drawbot G-Code Generator

Simple static page that converts images into G-code for pen plotters / laser engravers / CNC mills. Designed to be served from the `docs/` folder via GitHub Pages.

Usage:
1. Open the page, choose or drag an image.
2. Select Mode: Vector Trace (line-art) or Raster Hatch (scanline engraving).
3. Adjust Scale (mm/pixel), threshold and machine parameters.
4. Click Generate and download the .gcode and preview PNG.

Notes:
- Output uses G21 (mm) and G90 (absolute). Pen control uses Z moves by default.
- Test G-code in a simulator before running on real hardware. Adjust Z/commands for your machine (GRBL/Marlin/etc.).
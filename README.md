# UV Color Island Texture Generator

Generate high-resolution `.png` texture maps composed of square color blocks ("islands") for UV unwrapping and low-poly/stylized 3D texturing in Blender.

## Features

- **Canvas resolutions**: 1024×1024, 2048×2048, 4096×4096
- **Adjustable grid**: 4×4, 8×8, 16×16 square color islands
- **Black line-art borders** (1–3px adjustable width) on every island
- **Plus sign crosshairs** edge-to-edge through each square (1–100px thickness)
- **Transparent gaps** between islands (1–50px slider)
- **7 color schemes**: Monochromatic, Analogous, Complementary, Split-Complementary, Triadic, Tetradic, Random Chaos
- **Segmented sliding pill control** for scheme selection with auto-generate
- **Draggable color wheel overlay** — resize and rotate palette dots to shift hues
- **Hex color code list** — click to copy any color for Blender shader nodes
- **Image adjustments**: Saturation, Brightness, Contrast, Gamma, Glow, Bloom, Emission
- **25-step Undo system** with snapshot restore
- **Zoom & pan** (scroll wheel + middle-click drag) on live preview
- **Color theory reference** at the bottom of the page

## How to Download & Run

### Option 1: Clone with Git
```powershell
git clone https://github.com/motdub/COLOR-SCHEME-UV-Color-Island-IMAGE-TEXTURE-GENERATOR.git
cd COLOR-SCHEME-UV-Color-Island-IMAGE-TEXTURE-GENERATOR
```

### Option 2: Download ZIP
Download the ZIP from GitHub, extract it, and note the folder location.

### Running the Generator

**Method A — Double-click** the `launch-browser-GUI.bat` file. It will open in your default browser.

**Method B — PowerShell (Admin):**
1. Rename this folder if desired (e.g., `COLOR-SCHEME-GEN`).
2. Open **PowerShell as Administrator**.
3. Navigate to the folder:
   ```powershell
   cd "C:\path\to\COLOR-SCHEME-UV-Color-Island-IMAGE-TEXTURE-GENERATOR"
   ```
4. Run the launcher:
   ```powershell
   .\launch-browser-GUI.bat
   ```
5. If you renamed the folder, update any hardcoded paths inside `launch-command.txt` accordingly.

### Browser
The tool will open in your Chrome-based (or any modern) web browser. No server or installation required — it's a single standalone HTML file.

---

---

## License

**All Rights Reserved.** Copyright © 2026 motdub.

You may download and use this tool for personal and professional UV texture generation. You may **not** sell, redistribute, or modify this code without explicit written permission from the author.
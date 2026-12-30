# skyplot-studio

Public static site (GitHub Pages) showing Skyplot Studio's layout samples and the clickable 3D tower demo. Linked from builder outreach emails.

## Stack
- Plain HTML/CSS/JS, no build step. Google Fonts (Manrope) only.

## Run / test
- Open `index.html` locally, or `python3 -m http.server -b 127.0.0.1 8765`.

## Architecture
- `index.html`: landing page. `tower-3d/`: CSS-3D tower viewer (`plate.svg` floor plan).
- `samples/`: PNG sheets + PDF, generated in `~/projects/builder-layout/samples` (render.sh) and copied here.

## Constraints & notes
- PUBLIC repo: never commit lead lists, contacts, logs, keys or anything from builder-layout except the rendered samples.

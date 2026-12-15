# VR Flower Gallery — Full Asset Project

This project follows the folder-based structure of the supplied Superhero Art Gallery.

## Included assets
- `images/` — 8 individual flower photographs (JPG).
- `sounds/` — 8 spoken flower-name audio clips (MP3).
- `models/` — 8 individual flower 3D models (GLB).
- `index.html` — A-Frame VR gallery and interaction logic.

## Flowers
Rose, Sunflower, Tulip, Daisy, Orchid, Lily, Lavender and Hibiscus.

## Run
1. Extract the ZIP.
2. Open the extracted folder in VS Code.
3. Start `index.html` with Live Server (or another local HTTP server).
4. Use the mouse to click flower pictures. Use W/A/S/D to move.
5. For VR, open in a WebXR-compatible headset browser and press Enter VR. Aim either controller laser at a flower and press the trigger.

Selecting a flower displays its name, shows its 3D model on the display stage, and plays its local MP3 announcement.

The A-Frame library is loaded from a CDN, so an internet connection is needed to start the scene. The images, audio and GLB models are included locally in this ZIP.

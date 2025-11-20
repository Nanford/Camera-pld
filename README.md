# Retro Camera (Polaroid Desk)

An in-browser, retro-themed Polaroid camera toy: capture from your webcam, watch photos eject and develop, drag them around a desk, download the collage, or share to a public pinboard.

## Features
- Live webcam feed rendered in the camera lens; mirrored for a selfie view.
- Shutter animation, flash effect, and camera sound when taking a photo.
- Polaroids with handwritten-style captions and date stamps, plus a slow reveal/developing effect.
- Drag-and-drop desk: arrange shots freely; demo photos spawn on load and clear after the first capture.
- Download the whole desk as a high-res PNG via `html2canvas`.
- Optional upload to a public pinboard (POST to `https://retro-cam-app-uploader.vercel.app/api/upload` with image + caption).
- Reset button to restore the demo state.

## Project Structure
- `retro-camera.html` – single-page experience (HTML/CSS/JS inline).
- `Camera.jpg` – preview asset you can use in the README/GitHub listing.

## Local Development
Browser camera access typically requires `https:` or `http://localhost`. Opening the HTML file directly may block `getUserMedia`. Run a tiny server if needed:

```bash
# Option 1: Python
python -m http.server 8000
# Option 2: Node (if installed)
npx serve .
```

Then open `http://localhost:8000/retro-camera.html` in Chrome, Edge, or another modern browser. Allow camera permissions when prompted.

## Deploying to GitHub Pages
1) Push this repository to GitHub.  
2) In your repo settings, enable GitHub Pages for the main branch (root).  
3) After Pages builds, visit the published URL like `https://<your-username>.github.io/Camera-pld/retro-camera.html`.  
4) Test that camera permissions work over HTTPS.

## Usage Notes
- Captions: editable on each Polaroid, limited to 30 characters; Enter key is blocked to avoid new lines.
- Upload button: visible after you move a Polaroid; first upload shows a confirmation modal. Upload includes the image and caption text.
- Download: hides the UI while capturing, then restores it automatically.
- External dependencies: `html2canvas` via CDN; demo cat photos and camera sound from bubbbly.com; pinboard upload endpoint on Vercel.

## Privacy
- Camera access stays in your browser unless you click “Add to Public Pinboard”, which uploads the image (and caption) to the Vercel endpoint above.  
- If you do not use the upload button, nothing is sent off-device.

## How to Contribute
- Keep assets under `assets/` or external CDNs (current page references remote assets).
- Prefer modern browsers; no build step is required.

## License
License not specified by the original author. Add one if you intend to publish.

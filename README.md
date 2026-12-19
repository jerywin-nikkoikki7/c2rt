# c2rt Packs — GitHub Pages

A static, responsive Bloxd.io texture-pack landing page.

## Publish on GitHub Pages
1. Create a GitHub repository (for example `c2rt-packs`).
2. Upload `index.html`, `style.css`, `script.js`, and the `assets` folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then Save.

## Add your real pack downloads
The two Download links are placeholders because the actual pack files/URLs have not been supplied. Put the pack files in a folder named `downloads/`, then change the corresponding `href="#"` values in `index.html`, for example:
- Cosmic Rift: `href="downloads/cosmic-rift.zip"`
- Default 2 Edit: `href="downloads/default-2-edit.zip"`

The current pack art is custom CSS artwork. The previous screenshot preview is included in `assets/pack-previews.png` if it was available during packaging.

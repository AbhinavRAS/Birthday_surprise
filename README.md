# Romantic Birthday Surprise Website

An interactive, multi-scene 3D birthday surprise web experience built with HTML, Tailwind CSS, Three.js, GSAP, and Web Audio.

## Structure

- `index.html` — Root entry point that redirects to `birthday_invitation/code.html` for seamless static hosting.
- `birthday_invitation/code.html` — Main interactive experience (introductory floral card, 3D nostalgic room, scrapbook photo & video gallery, 3D relationship journey, aged-parchment envelope & letter, and candle-blowing celebration).
- `uploads/` — All local photos, `.mp4` video clips, corner floral illustrations, parchment paper texture, and wax seal assets.
- `birthday_surprise_design_system.md` — Design system tokens and visual guidelines.

## Run Locally

Start a static HTTP server from this folder:

```bash
python -m http.server 8080
```

Then open **http://localhost:8080/** in your browser.

## Deploy

This is a 100% static site with no build step required.

### GitHub Pages
1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select the `main` branch and `/ (root)` folder, then click **Save**.

### Netlify / Vercel / Cloudflare Pages
- Connect this repository (or drag-and-drop the folder) with **no build command** and **publish directory** set to `.` (root).

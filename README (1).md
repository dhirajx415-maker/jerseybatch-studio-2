# JerseyBatch Studio

An original browser-based bulk jersey personalization and RGB export starter. It is inspired by the general production workflow described in the supplied Teedex guide, but uses an independent implementation and interface. It is not affiliated with Teedex.

## Included
- Upload a master jersey image (PNG, JPG, SVG)
- Overlay dynamic player name and number fields
- Typography controls: font, size, colour, outline, shadow, rotation, placement, and long-name auto-fit
- Import XLSX, XLS, and CSV player rosters (columns: Name, Number, Size, Sleeve)
- Add/edit/remove players and search the roster
- Configure output canvas dimensions
- Export a ZIP of player-specific PNG, JPG, or PDF files
- RGB-only rendering; 72, 150, and 300 DPI output scaling
- No 3D preview or 3D export

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To build for deployment:

```bash
npm run build
```

## Deploy / publish to GitHub
1. Create a new empty GitHub repository.
2. Upload the contents of this folder (not the ZIP wrapper folder if you prefer a root-level app).
3. In the repository settings, configure your deployment platform (Vercel or Netlify) to use `npm run build` and output directory `dist`.

## Notes / current MVP scope
- Artwork is treated as a single full-canvas background. This starter overlays dynamic name and number fields; it is not a full vector layer editor.
- The uploaded artwork and roster are processed in the browser. No account system, cloud storage, OCR, multi-user collaboration, or server-side rendering is included.
- DPI is implemented by scaling the output pixel dimensions relative to the selected 72-DPI canvas dimensions.
- RGB is the only supported export colour mode. Browser canvas output is RGB/sRGB; colour-managed print proofing should be validated with your production RIP.
- PDF export uses raster artwork at the selected output resolution.

# TriPylon website

Static, responsive website for TriPylon Touch and business offerings. Each HTML page includes its own styles; no build step or package manager is needed.

## Files

- `index.html` — TriPylon Touch landing page
- `touch.html` — TriPylon Touch product details
- `hsm-lite.html` — TriPylon HSM Lite product page, specifications and integrations
- `business.html` — business HSM and SDK page
- `whitelabel.html` — White Label hardware wallet page
- `nucleo.html` — Nucleo OS architecture page
- `fursuit-eyes.html` — unlisted, noindex visual concept page (intentionally absent from the sitemap)
- `site.webmanifest` and `favicon.ico` — browser metadata
- `robots.txt` and `sitemap.xml` — search crawler guidance
- `assets/brand/` — current TriPylon logo variants
- `assets/icons/` — browser and device icons
- `assets/images/` — optimized page imagery

## Preview

Serve this directory with any static HTTP server, then open `index.html` at the server URL. For example, `python -m http.server 8765` serves it at `http://localhost:8765/`.

## Publishing

Deploy the repository root as a static site. There is no build command and no output directory. The production URL in the page metadata is `https://tripylon.io/`.

## HSM Lite product photo

The HSM Lite page uses `assets/images/hsm-lite.webp` and a 640-pixel WebP variant for smaller screens. If you replace them, update the image dimensions and `srcset` in `hsm-lite.html`. The full-size image also appears in social previews.

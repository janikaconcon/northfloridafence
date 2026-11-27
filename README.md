# North Florida Fence INC. — Website

Static marketing website for **North Florida Fence INC. Co**, a fence contractor in Lake City, Florida, serving North Florida since 1961.

## Pages

| File | Description |
|---|---|
| `index.html` | Homepage — hero, six fence systems, material comparison, process, reviews, service area, FAQ, contact |
| `gallery.html` | Project gallery — 16 photos with material filters and a keyboard-accessible lightbox |

## Structure

```
.
├── index.html          # Homepage (self-contained CSS + JS)
├── gallery.html        # Gallery page (self-contained CSS + JS)
├── images/
│   ├── hero-vinyl.jpg  # Hero background
│   ├── vinyl.jpg       # Service card — vinyl privacy
│   ├── wood.jpg        # Service card — wood privacy
│   ├── chainlink.jpg   # Service card — chain link
│   ├── ornamental.jpg  # Service card — aluminum ornamental
│   ├── field.jpg       # Service card — field & agricultural
│   ├── gate.jpg        # Service card — custom gates
│   ├── crew.jpg        # Why Us section
│   └── gallery/
│       ├── g01.jpg … g16.jpg        # Full-size gallery photos (1600px)
│       └── thumb/g01.jpg … g16.jpg  # Grid thumbnails (900px)
└── README.md
```

## Running locally

No build step and no dependencies. Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

The site is plain static HTML/CSS/JS with relative asset paths, so it can be hosted anywhere — GitHub Pages, Netlify, Cloudflare Pages, or any web server. To enable GitHub Pages for this repository:

**Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)`**

The site will then be available at `https://janikaconcon.github.io/northfloridafence/`.

## Business details

- **Address:** 3488 NE Washington St, Lake City, FL 32055
- **Phone:** (386) 752-1360
- **Hours:** Mon–Fri 8:00 AM – 5:00 PM, closed weekends
- **Rating:** 4.8★ from 26 Google reviews
- **Serving North Florida since 1961**

## Notes

- The estimate form on the homepage has **no backend**. It validates the visitor's input and then produces a pre-filled text message or call link. It does not submit anything to a server, and the page states this on screen.
- The FAQ covers general Florida and Columbia County permit guidance. Rules are set by the county and by individual HOAs, so the page tells visitors to confirm before ordering material.
- Gallery photos are captioned from what is visible in each image (material and features), not from job records.
- Fonts (Bitter, Karla) load from Google Fonts. The service-area map is a Google Maps embed. Both require an internet connection.

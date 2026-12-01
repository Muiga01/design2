# Milango fiti — Fire-rated Doors & Biometric Access Control

Production-ready marketing website for **Milango fiti**, a manufacturer of UL 10C fire-rated steel doors with integrated biometric, keypad, and RFID access control.

**Live:** https://Muiga01.github.io/design2/
**Locks page:** https://Muiga01.github.io/design2/biometric-locks.html

---

## What This Is

A static, scrollable marketing site built to the **design-taste-frontend** skill standard (figma.com / x.ai quality bar). Every screen says what is sold, shows the real product, and looks made for this client — not from a template.

**Kind:** `product` (hardware/tech)  
**Site-kind:** `tech`  
**Page-type:** `product`  
**Primary action:** Request Specifications

---

## Pages

| Page | Purpose |
|------|---------|
| `index.html` | Fire doors — hero, three variants (Obsidian/Titanium/Carbon), lock technology, specs table, applications moment, certifications moment |
| `biometric-locks.html` | Lock modules — three modalities (Biometric/Keypad/RFID), architecture diagram, comparison table |

---

## Features

- **Product hero** — 3D door model (widest view, shown whole), cursor tilt, entrance animation
- **Variant cards** — Three finishes, swatch changes picture, each door shown whole, different view per card
- **Lock technology** — Three modality cards + **architecture diagram** (hub with three animated lanes)
- **Specs table** — No fact repeated from variant cards
- **Applications moment** — Photo-led, 4 context photographs, hover zoom 1.03x
- **Certifications moment** — Type-led, 9 badge cards
- **Video background** — Full-screen hills.mp4 with theme-color overlay (opacity 0.55), prefers-reduced-motion respected
- **Micro-interactions** — Button press/step, card lift 2px, photo zoom 1.03x, diagram pulse, particle drift
- **Accessible** — Skip link, focus rings, alt text, heading order, lang/meta tags, reduced-motion support
- **Contact compliance** — District-only addresses, `.example` email/tel, no phone format, no VAT/registration numbers

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Structure | Single HTML file per page (vanilla) |
| Styles | CSS custom properties, fluid `clamp()` type, CSS Grid/Flexbox |
| Animation | GSAP 3.12 (CDN) + IntersectionObserver scroll reveal |
| 3D | Google `<model-viewer>` (WebGL, CDN) |
| Fonts | Space Grotesk (headings), Inter (body), JetBrains Mono (data) — Google Fonts |
| Icons | Inline SVG (real, full-color) |
| Video | `<video autoplay muted loop>` with poster |
| Deploy | GitHub Pages (static) |
| Assets | 3D models hosted on GitHub Pages (`aegis-assets` repo) |

---

## Project Structure

```
WEB DESIGN 2/
├── index.html                 # Fire doors page
├── biometric-locks.html       # Lock modules page
├── hills.mp4                  # Video background (stand-in)
├── hills.jpg                  # Video poster
├── logo.svg                   # Your logo here
├── MILANGO_FITI_COPY.md       # Fact sheet, voice card, page shape
├── names.json                 # Coined name search record
└── README.md                  # This file
```

---

## Assets (3D Models)

Hosted on separate GitHub Pages repo: **`aegis-assets`**

| Model | URL |
|-------|-----|
| `flash-door-obsidian.glb` | Door variant — matte blackened steel |
| `flash-door-titanium.glb` | Door variant — brushed titanium |
| `flash-door-carbon.glb` | Door variant — forged carbon composite |
| `lock-biometric.glb` | Capacitive fingerprint module |
| `lock-keypad.glb` | Capacitive touch keypad module |
| `lock-card.glb` | RFID/NFC proximity reader module |
| `geo-frame.glb` | Structural frame element (hero background) |

---

## Local Development

No build step. Open directly in browser:

```bash
# Option 1: Double-click index.html
# Option 2: Serve locally (avoids CORS issues with <model-viewer>)
npx serve .
# or
python -m http.server 8000
```

Then open `http://localhost:3000` (or 8000).

---

## Deploy to GitHub Pages

```bash
# From project root
git add .
git commit -m "Update site"
git push origin main
```

Then enable Pages in repo settings: **Source → Deploy from branch → main → /(root)**

---

## Customization

### Logo
Place your `logo.svg` in project root and update both HTML files:

```html
<a href="index.html" class="logo" aria-label="Milango fiti home">
  <img src="logo.svg" alt="Milango fiti" class="logo-img" width="160" height="40">
  <!-- or keep text: <span>Milango fiti</span> -->
</a>
```

### Colors (CSS custom properties in `:root`)
```css
:root {
  --accent-color: #d4a85c;      /* warm gold */
  --accent-glow: rgba(212,168,92,0.4);
  --bg-inner: #0d1218;
  --bg-mid: #060a0e;
  --bg-outer: #020304;
}
```

### Video Background
Replace `hills.mp4` and `hills.jpg` with your own. Keep same filenames or update `<source>` and `poster` attributes.

---

## Quality Checklist (design-taste-frontend)

- [x] First screen: says what is sold, for whom, one hard fact
- [x] One section per screen at 1440×900
- [x] Equal left/right content edges
- [x] Hover micro-animations (lift 2px, zoom 1.02–1.03, press, underline draw)
- [x] Hero enters once on load (`data-enter`)
- [x] Two dealt moments (photo-led Applications, type-led Certifications)
- [x] No captions under images; credits in one footer line
- [x] Real photographs where they fit; no stock passed as product
- [x] Real full-color icons (inline SVG)
- [x] Shader effects only where trade is technical (tech site-kind)
- [x] Contacts: district only, `.example` email/tel, no phone format
- [x] Scrollable page; hero = 1 screen; sections stack vertically
- [x] Reduced motion: everything rests, nothing hidden

---

## Browser Support

- Chrome 90+, Edge 90+, Firefox 88+, Safari 15+
- `<model-viewer>` requires WebGL2
- `prefers-reduced-motion` respected

---

## License

Proprietary — Milango fiti brand assets, 3D models, and copy.  
Code structure: MIT (feel free to study the pattern).

---

## Contact

**Technical questions:** specs@milangofiti.example  
**District:** Nairobi, Kenya (example)
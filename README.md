# Nature Whispers / Murmures de la Nature

A bilingual (EN + FR) ultra-light, eco-designed web application for the **NUMÉRIQUE ESSENTIEL** challenge: "Le web qui trace, sans traces".

## Project Overview

This minimal website presents text-based observations of natural elements (wind, rain, forest) while strictly adhering to eco-design principles. Inspired by the Gemini Protocol, it demonstrates that meaningful content can exist without tracking, external dependencies, or unnecessary complexity.

## Challenge Compliance

### 1. Une seule requête par page ✓

**Requirement**: No external resources, no external fonts, no auto-loaded media, no tracking requests.

**Implementation**:
- Each HTML page is completely self-contained with inline CSS (no external resources)
- No external fonts — uses system fonts only (`system-ui, -apple-system, sans-serif`)
- No external JavaScript libraries or CDN resources
- No tracking pixels, analytics scripts, or third-party services
- No external images, fonts, or media files loaded automatically
- All pages are self-contained with semantic HTML5 and internal styles

**Verification**: Each page makes **0 external HTTP requests**. All CSS is embedded inline. Media files are linked but never auto-loaded.

---

### 2. Chargement optionnel des contenus media ✓

**Requirement**: Media (audio, image, etc.) must never load automatically. Only show manual text links such as "Download media (X KB)".

**Implementation**:
- All media links are presented as plain text download links
- Example: `<a href="wind-audio.mp3">Download wind sound (128 KB)</a>`
- No `<img>`, `<audio>`, `<video>`, or `<iframe>` tags with `src` attributes
- Media files are never referenced in a way that triggers automatic loading
- Users must explicitly click to download media files

**Verification**: No media elements auto-load. All media is behind explicit download links.

---

### 3. Contenus textes prioritaires, respect du temps du visiteur ✓

**Requirement**: Pages must be text-first, clear, and fast. NO unnecessary scripts or animations.

**Implementation**:
- Text content is the primary focus — all pages start with readable text
- No JavaScript animations or transitions
- No unnecessary scripts — zero JavaScript files
- Clean, semantic HTML structure with proper headings (h1, h2, h3)
- Fast rendering — minimal CSS, no layout shifts
- Clear navigation and content hierarchy

**Verification**: All pages are text-first, load instantly, and contain no animations or unnecessary scripts.

---

### 4. Poids des pages < 50KB ✓

**Requirement**: All HTML + CSS + JS combined must remain below 50KB per page.

**Implementation**:
- Minimal HTML structure — only essential elements
- Inline CSS: ~1.1KB (minified, well under 5KB limit)
- No JavaScript files
- Total page weight: approximately 2.5-3.5KB per page
- ASCII art instead of images for visual elements
- Efficient markup with no redundant code

**Verification**: 
- Inline CSS: ~1.1KB (minified)
- Average HTML page: ~1.5-2.5KB
- **Total per page: ~2.5-3.5KB** (well under 50KB limit)

---

### 5. Accessibilité ✓

**Requirement**: Semantic HTML, correct headings, keyboard navigation (Tab), high-contrast colors.

**Implementation**:
- **Semantic HTML**: Uses `<header>`, `<nav>`, `<main>`, `<article>`, `<footer>`
- **Headings hierarchy**: Proper h1 → h2 → h3 structure
- **Keyboard navigation**: All links are keyboard-accessible (Tab key)
- **Focus indicators**: Links have visible focus states (`outline: 2px solid #000`)
- **High contrast**: Black text (#000) on white background (#fff)
- **Screen reader friendly**: Proper `lang` attributes, descriptive link text
- **Responsive**: Works on all screen sizes

**Verification**: Pages are fully accessible via keyboard, screen readers, and high-contrast mode.

---

### 6. Navigation via le terminal (w3m, links, lynx) ✓

**Requirement**: Pages must display perfectly in terminal browsers. No layout that breaks in text mode.

**Implementation**:
- Simple, linear layout — no complex CSS Grid or Flexbox that breaks in text mode
- Text-based navigation — all links are plain text
- ASCII art instead of images — renders perfectly in terminals
- No JavaScript dependencies — works in pure text browsers
- Semantic HTML structure — terminal browsers can parse and display correctly
- High contrast colors — readable in monochrome terminals

**Verification**: Pages render correctly in `w3m`, `links`, and `lynx` terminal browsers.

---

### 7. Utilisation raisonnée des frameworks ✓

**Requirement**: No frameworks unless absolutely necessary. Prefer hand-written minimal HTML/CSS, no heavy dependencies.

**Implementation**:
- **Zero frameworks** — no React, Vue, Angular, Bootstrap, etc.
- **Hand-written HTML** — clean, semantic markup
- **Minimal inline CSS** — embedded styles (~1.1KB minified), no CSS frameworks
- **No build tools** — static HTML files, no compilation needed
- **No dependencies** — works with any web server or file system
- **System fonts only** — no external font libraries

**Verification**: The entire project uses only hand-written HTML and CSS with zero framework dependencies.

---

## File Structure

```
defi-num/
├── index-en.html          # English homepage
├── index-fr.html          # French homepage
├── contents-en.html       # English contents list
├── contents-fr.html       # French contents list
├── wind-en.html           # Wind (English)
├── wind-fr.html           # Vent (French)
├── rain-en.html           # Rain (English)
├── rain-fr.html           # Pluie (French)
├── forest-en.html         # Forest (English)
├── forest-fr.html         # Forêt (French)
└── README.md              # This file
```

## How to Run

### Method 1: Direct File Opening (Simplest)

Simply open the HTML files directly in your browser:

```bash
# Open the English homepage
xdg-open index-en.html    # Linux
open index-en.html        # macOS
start index-en.html       # Windows

# Or open the French homepage
xdg-open index-fr.html
```

**Note**: This works perfectly since the site has no server-side requirements.

### Method 2: Python HTTP Server (Recommended for Testing)

If you want to test with a local web server:

```bash
# Python 3
python3 -m http.server 8000

# Python 2 (if needed)
python -m SimpleHTTPServer 8000
```

Then open in your browser:
- English: http://localhost:8000/index-en.html
- French: http://localhost:8000/index-fr.html

### Method 3: Other Simple Servers

**Node.js (if installed):**
```bash
npx http-server -p 8000
```

**PHP (if installed):**
```bash
php -S localhost:8000
```

**Ruby (if installed):**
```bash
ruby -run -e httpd . -p 8000
```

### Method 4: Terminal Browsers (Challenge Requirement)

Test terminal compatibility with:

```bash
# Using w3m
w3m index-en.html

# Using links
links index-en.html

# Using lynx
lynx index-en.html
```

Navigate with arrow keys, Tab, and Enter.

## Usage

1. Start at `index-en.html` or `index-fr.html`
2. Navigate through contents and individual pages
3. All pages work offline and in terminal browsers
4. No installation or build process required

## Technical Details

- **HTML5** semantic markup
- **Inline CSS3** with system fonts and high contrast (minified, embedded)
- **No JavaScript** — pure HTML/CSS
- **No external resources** — completely self-contained pages
- **UTF-8** encoding for bilingual support
- **Responsive** design (works on all devices)
- **Terminal-compatible** (w3m, links, lynx)

## Theme: Éco-conception & Expérimentation

This project embodies eco-design principles:
- **Simplicity**: Minimal code, clear structure
- **Privacy**: No tracking, no external requests
- **Efficiency**: Ultra-light pages, fast loading
- **Accessibility**: Works everywhere, for everyone
- **Sustainability**: Low resource consumption, long-term maintainability

Inspired by the Gemini Protocol's philosophy of calm, minimal, and respectful web experiences.

---

**Nature Whispers / Murmures de la Nature**  
*Le web qui trace, sans traces.*


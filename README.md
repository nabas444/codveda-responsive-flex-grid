# Blog Page — Responsive Layout (Flexbox + Grid)

## Project structure
```
blog-project/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   └── images/   ← put your images here
└── README.md
```

## How the layout rules are applied

**Flexbox — used for page layout & alignment:**
- Header bar (logo / nav / actions)
- Nav links row
- Hero content (centered column)
- Subscribe form (input + button)
- Tag pill rows
- Pagination bar
- Newsletter CTA row
- Footer top row (brand + link columns) and footer bottom row (copyright + social icons)
- Mobile nav menu (stacked column)

**CSS Grid — used to organize sections:**
- Recent posts section (`.recent-grid`): featured post + 3-post side list
- Small post cards (`.post-small`): image column + text column
- All blog posts gallery (`.posts-grid`): responsive 3-column grid
- Footer link columns (`.footer-links`): 5-column grid

## Responsive breakpoints
- **Desktop** (default): full multi-column grid (3-col post gallery, 2-col recent posts, 5-col footer)
- **Tablet** (≤1024px): 2-col post gallery, recent posts stack to 1 column, footer links become 3 columns
- **Mobile** (≤768px): hamburger nav menu, 1-col post gallery, stacked subscribe form, 2-col footer links
- **Small mobile** (≤480px): small post thumbnails switch from side-by-side to stacked, footer links 2 columns

## Notes
- No external CSS frameworks used — pure hand-written CSS with Flexbox + Grid as required.
- Nav includes a working hamburger toggle (vanilla JS) for mobile.
- All images use `aspect-ratio` + `object-fit: cover` so they won't break the grid regardless of the source image dimensions.

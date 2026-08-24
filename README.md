# Blog Page — Responsive Layout (Flexbox + Grid)

## How to add your images
Drop your image files into `assets/images/` using these exact filenames
(or edit the `src` paths in `index.html` if you'd rather use your own names):

| Filename              | Used for                                              |
|------------------------|--------------------------------------------------------|
| avatar.jpg             | Header user avatar (small, square)                     |
| post-featured.jpg      | Large featured post — "Conversations with London Makr" |
| post-1.jpg             | "A Relentless Pursuit of Perfection..."                 |
| post-2.jpg            | "How to Run a Successful Business..."                   |
| post-3.jpg             | "Why Food Matters..."                                    |
| post-4.jpg             | "A Continually Unfolding History..."                     |
| post-5.jpg             | "Cognitive Dissonance Theory..."                         |
| post-6.jpg             | "How Remote Work Drastically Improved..."                |
| post-7.jpg             | "Exclusive Interview with Designer, Jasmin Chew"         |
| post-8.jpg             | "Improve Your UI Design Skills..."                       |
| post-9.jpg             | "The Design Dilemma..."                                  |

Recomm ended sizes: featured image ~ 900x650px, small square thumbnails ~300x300px,
grid post images ~ 600x450px. The CSS uses `aspect-ratio` + `object-fit: cover`,
so any image will crop cleanly regardless of exact size.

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

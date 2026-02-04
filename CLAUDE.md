# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

Personal portfolio website for Caleb Vergene showcasing TikTok business growth work and web development freelancing.

## Tech Stack

- **Vanilla HTML5, CSS3, and JavaScript** - No frameworks or build tools
- **Font Awesome** (CDN) - Icon library
- **Static site** - No server-side rendering or package dependencies

## Project Structure

```
personal-website/
├── index.html      # Main page structure and content
├── index.js        # Scroll-based animation logic
├── styles.css      # All styling (dark theme, animations)
└── images/         # Photos, screenshots, and PDF assets
```

## Development

No build step required. To run locally:

```bash
# Option 1: Python
python -m http.server 8000

# Option 2: Node.js
npx http-server

# Option 3: Open index.html directly in browser
```

## Key Patterns

### Scroll Animations
- Four animation timers with staggered delays (40ms, 60ms, 80ms)
- CSS classes: `.move-up`, `.move-up1`, `.move-up2`, `.move-up3`
- Triggers at 80% viewport height with opacity + translateY transitions
- Scroll handlers use debouncing via `setTimeout`

### Styling Conventions
- Dark theme: backgrounds (#35383A, #3E4244, #3F4243)
- Accent color: teal/cyan (#288e8f, #5097A4)
- Typography: Poppins font family
- Floating animations on contact icons
- Color cycling animation on headings (`.color-change`)

### Page Sections
1. Header - Full viewport hero with navigation
2. Projects - Portfolio items (TikTok business, web dev)
3. About - Profile image and bio
4. Contact - Social links (LinkedIn, Email, GitHub)
5. Footer - Copyright

## Important Notes

- No testing framework configured - manual testing only
- No package.json or npm dependencies
- External dependency: Font Awesome kit via CDN
- Images directory contains large assets (~2.5 MB)

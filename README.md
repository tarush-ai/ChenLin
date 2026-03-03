# Chen Lin Scholar Program

Static website for the Chen Lin Scholar Program at The Harker School, established through the Chen-Lin Family Endowment to Support AI for Humanity.

## Quick Start

Open `index.html` in any browser — no build tools or server required.

For local development with live reload:

```bash
# Python 3
python3 -m http.server 8000

# Node.js (npx)
npx serve .
```

Then visit `http://localhost:8000`.

## Deployment

This is a static site (HTML/CSS/JS only). Deploy to any hosting provider:

- **GitHub Pages**: Push to a repo, enable Pages in Settings
- **Netlify**: Drag and drop the folder, or connect a Git repo
- **Vercel**: `npx vercel` from the project directory

## Structure

```
index.html    — Page markup (all sections)
styles.css    — Design system and responsive layout
script.js     — Scroll animations and navigation
```

## Customization

- **Portrait**: Replace the placeholder in the Scholar section with an `<img>` tag
- **Links**: Update LinkedIn and email URLs in the Connect section
- **Press**: Add new timeline entries in the Press section as milestones occur
- **Colors**: All design tokens are CSS custom properties in `:root` at the top of `styles.css`

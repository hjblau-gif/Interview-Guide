# Interview Panel Guide Builder

A free, open-source, single-file tool for building structured interview panel briefs.

## Features
- Matrix-driven panel composition based on job level
- Competency question bank with BBI question format
- Duplicate question prevention across panel members
- Generates a branded PDF-ready brief per interviewer
- Pre-populated email draft for sharing with panel
- No installation, no backend, no dependencies — single HTML file

## Quick Start
1. Download `index.html`
2. Open in a text editor and find the `CONFIG` section (search for "CUSTOMISATION")
3. Update with your company name, colours, and job levels
4. Open in a browser — it works immediately

## Customisation
All customisation is in the CONFIG, MATRIX, QB, and COMP_GUIDE sections at the top of the JavaScript. Each section has comments explaining what to change.

## Deployment
Host anywhere that serves static files:
- **GitHub Pages** — free, just upload index.html and enable Pages in repository settings
- **Netlify Drop** — drag and drop at netlify.com/drop
- **SharePoint** — embed via the Embed web part (requires external hosting URL)
- **Any web server** — copy the file to your server

## License
MIT — free to use, modify, and distribute.

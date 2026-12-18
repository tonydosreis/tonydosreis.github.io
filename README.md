# Tony Reis — Personal Portfolio

A responsive, static personal portfolio built with HTML, CSS, and a small amount of JavaScript. The site is published with GitHub Pages and does not require a build step or package manager.

**Live site:** https://tonydosreis.github.io/

## Pages

- **Home** — introduction, about, experience, selected projects, interests, photography feature, and contact.
- **Photography** — a separate gallery page for bird photographs.

## Repository structure

```
.
├── index.html
├── photography.html
├── README.md
└── assets/
    ├── style.css
    ├── script.js
    └── birds/
        └── DSCN5281.webp
```

The bird image shown above is the gallery's current image file. Add it at `assets/birds/DSCN5281.webp` for the gallery images to load. The gallery currently repeats that same image in several cards as a temporary layout placeholder.

## Updating the photography gallery

1. Add optimized image files to `assets/birds/`.
2. Open `photography.html`.
3. For each gallery card, update both the image's `src` and the link's `href` to the desired image path.
4. Update the image `alt` text and caption with the species and, if known, the location or date.
5. Replace the repeated placeholder cards with distinct photographs as you add them.

For example, if you add `assets/birds/blue-heron.webp`, use that path in the card's image and link:

```html
<a href="assets/birds/blue-heron.webp" target="_blank" rel="noopener noreferrer">
  <img src="assets/birds/blue-heron.webp"
       alt="Great blue heron standing by the water">
</a>
```

Resize and compress photographs before committing them so the gallery loads quickly and the repository stays reasonably small. Keep original RAW files backed up separately.

## Local preview

No dependencies or build commands are needed. Clone or download the repository, then open `index.html` in a browser. For the full site, keep the `assets/` directory and `photography.html` alongside `index.html`.

## Publishing with GitHub Pages

The site is configured as a static website. To publish updates:

1. Commit and push changes to the `main` branch.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`.
5. Save. GitHub Pages will publish the site at https://tonydosreis.github.io/.

Updates may take a few minutes to appear. A hard refresh (`Ctrl + Shift + R` on Windows) can help if the browser is showing a cached version.

## Before sharing

- Add the preferred contact email to the `mailto:` links in `index.html`.
- Add the bird image at the path above, then replace the duplicate gallery placeholders with distinct photographs.
- Review project and experience descriptions for accuracy and update them as needed.

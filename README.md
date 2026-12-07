# AstroLife website

Static site: landing page (`index.html`), privacy policy (`privacy/`), support (`index.html#support`).
No build step. Preview with `python3 -m http.server -d site 8765`.

- Store buttons say "Coming soon" until a listing is live; the comment above them in `index.html` says how to switch each one.
- `privacy/index.html` has the same wording as `docs/store/privacy-policy.html` and the published Google Doc. Change all three together.
- Screenshots are `docs/store/assets/screenshots/*.png` resized to 540 px WebP (`cwebp -q 82 -resize 540 0`).
- Live at https://cdar5539.github.io/astrolife-site/ (public repo Cdar5539/astrolife-site holds a copy of this folder; copy changes there and push).

# Océane Le Quément — Gallery website

This is the complete static site, ready for GitHub Pages. No FTP access, installation or build step is required.

## Publish publicly on GitHub Pages

1. Extract this ZIP on your computer.
2. Create a new public GitHub repository, for example `oceane-gallery`.
3. Upload the extracted contents, including `assets/`, with `index.html` at the repository root. Upload the contents, not the ZIP itself.
4. Open repository Settings > Pages.
5. Select Deploy from a branch, then main and /(root), and Save.
6. GitHub displays the public URL when deployment is ready, normally https://YOUR-USERNAME.github.io/oceane-gallery/.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

For local preview, run `python -m http.server 8000` in the extracted folder and visit http://localhost:8000. Opening index.html directly as a file may block catalog.json loading.

## Contact and Instagram

Instagram: https://www.instagram.com/oceanelequement/
Email: oceane.lequement@free.fr
The Instagram image card uses recovered artwork and links to the account; it is not a live feed. The artwork viewer has a prefilled email enquiry with a stable reference and image link. Prices, availability, payment and shipping are agreed directly with the artist. No payment is processed on the site.

## Recovery

The site includes recovered image copies and their archive source URLs in catalog.json. Image quality is limited by the legacy site. Artwork captions identify collections; they do not invent titles or dates. The old Free site is unchanged. Two linked legacy images were unavailable during recovery; unlinked files may require FTP access.

To edit links or page text, update index.html and app.js. To update styling, edit style.css.

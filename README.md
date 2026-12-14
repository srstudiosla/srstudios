# SR Studios

Static site. Upload everything in this folder to the root of the repo (GitHub Pages: Settings > Pages > deploy from branch).

- `index.html` is the home page, gallery and page router.
- `pages.html` holds the About, Services, Webinars, Contact, Privacy and Terms pages. It is loaded by `index.html`, so keep both in the same folder.
- Pages use hash links (`#about`, `#services`, `#gallery`, and so on), so no server setup is needed.
- Serve over http (GitHub Pages or `python3 -m http.server`); opening the file directly may block loading `pages.html`.

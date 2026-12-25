# Rabbitsearch

Privacy-conscious static search page for GitHub Pages. Search queries are submitted directly to Startpage; Rabbitsearch does not proxy or store them.

## Privacy

The page contains no analytics, third-party scripts, or cookies. Submitting a search sends the query and the visitor's IP address to Startpage. The request uses a no-referrer policy so the Rabbitsearch page URL is not sent as the referrer. Because the search uses a GET request, the query may remain in the browser's address bar and history. Startpage's own data handling is governed by its privacy policy.

## Deploy

The existing GitHub Actions workflow builds and deploys this page to GitHub Pages when changes are pushed to `main`. In the repository settings, enable GitHub Pages with GitHub Actions as the build and deployment source.

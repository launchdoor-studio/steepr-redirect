# Steepr legacy domain redirect

GitHub Pages site for `steepr.maskedsyntax.com`, forwarding visitors to
`https://steepr.launchdoor.studio` with the same path, query string, and fragment.

The home, privacy, and support pages have explicit redirect pages. A custom
`404.html` handles other paths. These are browser redirects using
`location.replace`, because GitHub Pages does not provide HTTP redirect rules.
The custom 404 initially returns HTTP 404 before JavaScript redirects the browser.

Without JavaScript, meta refresh and a visible link reach the corresponding known
page; unknown paths fall back to the new home page.

Publish the `main` branch from `/` with GitHub Pages. Keep the `CNAME` file and
HTTPS enforcement enabled once GitHub issues the domain certificate.

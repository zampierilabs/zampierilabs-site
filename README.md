# zampierilabs-site

Source of the Zampieri Labs website, [zampierilabs.com](https://zampierilabs.com).
The former domain paudexlabs.com redirects here (Cloudflare redirect rule).

The site is plain static HTML and CSS (`index.html`, `style.css`): no JavaScript, no build step,
no external requests. It is served by GitHub Pages straight from the root of the `main` branch,
so every push to `main` publishes the site.

- `CNAME`: the custom domain for GitHub Pages.
- `.nojekyll`: tells GitHub Pages to serve the files as they are, without Jekyll.

Because GitHub Pages cannot set HTTP headers, the Content Security Policy is set with a
`<meta http-equiv>` tag in `index.html`. Keep the page free of inline styles and scripts.

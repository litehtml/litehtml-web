# litehtml website

Static website for [litehtml](https://github.com/litehtml/litehtml) — the fast and
lightweight HTML/CSS rendering engine.

The site is hand-written HTML and CSS with **no JavaScript and no build step**.
Fitting, for a rendering engine that asks for nothing else either.

## Files

| File | Page |
| --- | --- |
| `index.html` | Home — what litehtml is, features, quick example, related projects |
| `getting-started.html` | Get started — requirements, build, integration guide |
| `css-support.html` | CSS support — what is supported, partial, or missing |
| `containers.html` | Containers & optional libraries |
| `projects.html` | Projects using litehtml, with project cards |
| `donate.html` | Donate — crypto addresses and QR code |
| `styles.css` | Shared stylesheet |
| `images/litehtml-logo.svg` | Project logo / favicon |
| `projects/truelaunchbar-logo.png` | True Launch Bar project logo |
| `images/qr_btc_litehtml.png` | Bitcoin donation QR code |
| `images/qr_usdt_erc20.png` | USDT (ERC20) donation QR code |
| `images/qr_usdt_trc20.png` | USDT (TRC20) donation QR code |
| `images/qr_eth.png` | ETH donation QR code |

## Running locally

Any static file server works, for example:

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

## Publishing with GitHub Pages

1. Push these files to the default branch of the site repository
   (for a user/organization site, name it `<user>.github.io`).
2. In the repository: **Settings → Pages → Build and deployment**, choose
   *Deploy from a branch*, then select the branch and the `/ (root)` folder.
3. The site is served at `https://<user>.github.io/<repo>/`.

All links between pages are relative, so the site works from any base path —
no configuration needed.

### Custom domain (e.g. www.litehtml.com)

1. Add a `CNAME` file to the repository root containing the domain name.
2. Under **Settings → Pages → Custom domain**, enter the same domain and
   enable **Enforce HTTPS** once the certificate is issued.
3. Point the domain's DNS at GitHub Pages as described in the
   [GitHub Pages docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Updating content

The engine moves faster than any website. When updating, check these sources
in the main repository and keep the wording consistent with them:

- `README.md` — requirements, build, CMake options, optional libraries, links
- `doc/css_support.md` — supported CSS properties and selectors
- `doc/using.md`, `doc/document_container.md` — integration guides

## License

The website text and code are part of the litehtml project and distributed under
the same [New BSD License](https://github.com/litehtml/litehtml/blob/master/LICENSE)
as the library.

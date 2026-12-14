# openvoxproject.org

The [OpenVox](https://openvoxproject.org) website — a static marketing site built with
[Jekyll](https://jekyllrb.com/) for page templates/content and [Vite](https://vite.dev/) for JS/CSS bundling,
on top of the [`@openvoxproject/voxblocks`](https://www.npmjs.com/package/@openvoxproject/voxblocks) web
component library.

## Local development

Prerequisites: Node.js 26+ and Ruby 3.4+ with Bundler.

```console
npm install
bundle install
npm run dev
```

`npm run dev` runs Vite in watch mode and `jekyll serve --livereload` concurrently; the site is served at
<http://localhost:4000>.

## Building

Vite must run before Jekyll — it bundles `src/` into `assets/` and writes `_data/manifest.json`, which the
default layout uses to look up hashed asset filenames:

```console
npm run build
bundle exec jekyll build
```

The finished site lands in `_site/`.

## Project layout

- `index.html`, `products.html`, etc. — Jekyll pages using the `default` layout
- `_products/` — one Markdown file per product, rendered as cards and pages from its front matter plus its
  Markdown body (the body becomes the card text and the product page's hero description). To add a product,
  copy an entire existing file (e.g. `_products/openvox.md`) to a new `_products/*.md` and edit both the
  front matter and the body; no template changes needed.
- `src/` — JS and CSS bundled by Vite (`main.js` imports voxblocks components as a side effect)
- `_layouts/`, `_includes/` — Jekyll templates

## Adding a support provider

The commercial support providers on [Get Support](https://openvoxproject.org/get-support.html) are listed by
hand in `get-support.html`. This is the only list: the one on voxpupuli.org was removed when that page became
a redirect to this site. To add a company, open a pull request here that:

- adds its logo to `images/support/` as a PNG that reads well on white, since the logo sits on a white plate
  in both themes. Most of the existing logos are 320×170 pixels.
- adds a `<vox-card class="support-card">` to the second grid in `get-support.html`, copied from an existing
  card, with the company name, a link to its OpenVox or Puppet services, and one or two sentences on what it
  offers. Set the image's `width` and `height` to the logo's size and leave `alt` empty, because the card's
  heading already names the company.
- keeps that grid in alphabetical order.

The two larger cards at the top of the page were the "premier" tier on the old site. New providers go in the
second grid.

## Deployment

Pushes to `main` deploy to GitHub Pages via [deploy.yml](.github/workflows/deploy.yml).

## License

The site's source and content are released under the [Apache License 2.0](LICENSE), the same license as the
OpenVox software.

The logos in `images/support/` belong to the companies they represent and are not covered by that license.

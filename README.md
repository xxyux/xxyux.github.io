# xxyux.github.io

Personal homepage of Xiangrui Yu. Plain HTML and CSS, no build step.

## Deploy on GitHub Pages

1. Create a public repository named `xxyux.github.io` under the `xxyux` account.
2. Push the contents of this directory to its `main` branch.
3. In the repository, open Settings → Pages and set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site is served at https://xxyux.github.io a minute or two later.

`.nojekyll` tells GitHub Pages to serve the files as they are, without Jekyll.

## Edit

- Content: `index.html`. Each publication is one `<div class="pub">` block.
- Photo: put it at `assets/photo.jpg` and change the `<img src>` in the header.
- Style: `assets/style.css`. Dark mode follows the system setting.

Preview locally with `python3 -m http.server` in this directory, then open http://localhost:8000.

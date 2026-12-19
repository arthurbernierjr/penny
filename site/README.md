# Penny handbook

This is the MambaScript and Kofu site for `penny.codecomeup.com`. Start at the home page, choose a guide, or open `/examples/#compare` to compare a one-token gift across all ten coins. The site builds its previews offline. There is no wallet connection or transaction submission in the browser.

## Preview a checkout

Use Node.js 24 and npm. Keep `docs/`, `examples/` and `site/` together. From the repository root run

```sh
cd site
npm ci --ignore-scripts
npm run build
npm start
```

Open [the handbook](http://127.0.0.1:8011/). The server reads the build into memory at startup. Restart after rebuilding. The site lockfile pins the published Penny beta and the compiler. You can build without installing anything at the repository root.

## Edit a guide

Read the corresponding Markdown in `../docs/`. The public qualification criteria live in `criteria.md`. Set the reading order, diagram text and illustration choices in `chapters.mamba`. Follow the links from a new reader’s first question to something they can check for themselves. Use trusted Markdown only. The build accepts HTML from the maintainers.

`build.mamba` validates the ten pinned projects, renders HTML and compiles the browser code. `pages.mamba` owns the Kofu layouts. `orbits.mamba` draws the cover artwork. `lab.mamba` asks the SDK to preview and review each gift. `client.mamba` switches between those results and handles search, copying, navigation and zoom. The example receipts are simulations. Each coin has its own example path for metadata. The documentation host does not serve an issuer file at the root.

## Check the illustrations and links

From this directory, run `npm ci --ignore-scripts` to include development dependencies. If Chromium is missing, run `npx playwright install chromium`. Then run

```sh
npm run screens
npm test
node_modules/.bin/mamba --strict inspect.mamba
```

`capture.mamba` refreshes the PNGs in `media/` using the published CLI output and locally rendered examples. Review changed images before committing. `check.mamba` opens all routes at five widths, follows internal references and exercises the controls. `inspect.mamba` prints the temporary directory containing desktop and phone previews. Check the images for legibility and the placement of each caption.

## Serve the built site

For a static deployment, copy the **contents** of `site/dist/` including the nested hidden directories to a dedicated document root. Serve directory indexes and return 404 for missing files. Keep the source tree outside the document root.

For a loopback server behind NGINX, run these commands from `site/` on the host. Port 8011 is the default. Change it in both places if that port is occupied.

```sh
npm ci --ignore-scripts --omit=dev
npm run build
PORT=8011 pm2 start npm --name penny-docs -- start
curl -fsSI http://127.0.0.1:8011/examples/
pm2 save
```

Proxy the hostname to `http://127.0.0.1:8011`. Check the home page and an example receipt over HTTPS. For updates, build first, then run `pm2 restart penny-docs` and repeat the checks. No project key, Stellar secret or private rehearsal folder is needed.

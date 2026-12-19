# Give a coin a home

Imagine someone gets a screenshot of your coin in a group chat. They see a name and a potato. A second account could use the same two things. How would they know which SPUD you meant?

On Stellar, compare **the code and the full public issuer address together**. Start on the site, open the metadata and look for that pair. Then check what domain the issuer itself points to. A website can name any issuer. A matching home domain gives you the other half of the link. Neither check proves a supply cap.

## See Emotional Support Potatoes

From the Penny checkout with Node 24 or newer, install the locked dependencies and run a local preview.

```sh
npm ci --ignore-scripts
npm run preview
```

Open [the Sunny preview](http://127.0.0.1:4384/). You should see a smiling medallion, the testnet draft badge and a story about debugging. Choose **Asset details**. Look for 104 SPUD, Goat Cafe treasury and the full **example** issuer. Open the artwork and the TOML separately. Stop with Ctrl-C. To compare the second layout, run `PORT=4385 npm run preview -- examples/spud ink` and visit [Ink](http://127.0.0.1:4385/).

The preview listens only on loopback and uses an example issuer. It makes no testnet requests. Never fund the example address. The example domain `spud.example` is reserved for documentation. It will not pass a public domain check.

## Make your own page

1. Open your project with `penny .` and save a name, asset code, initial issue, issuance plan, allocation and lowercase domain. The Stellar home domain field fits 32 bytes. Use a hostname without a scheme, port, path or trailing dot.
2. Point the logo field at your own square, non-interlaced PNG with a transparent background. Use 32–1600 pixels per side and at most 2 MiB. Penny re-encodes the pixels and drops embedded metadata. The repository includes the original SPUD SVG. `npm run art` uses Playwright Chromium to reproduce its PNG.
3. Set the story field to a project-relative Markdown file such as `story.md`. Start with `# ` and the exact project name. Leave a blank line, write an introduction of at most 480 characters, then another blank line and the story. Use paragraphs and optional `## ` headings. Raw markup is displayed as text. The introduction also appears in the wallet description. Keep the whole file within 16 KiB.
4. Run `penny site .` or select **Prepare or check a website** in a saved draft. Pick **Sunny**, **Ink** or **Existing site**. Enter just a public testnet G address, or press Enter for an example. No private key belongs in your site, project or prompt.
5. Read the proposed home domain and issuer on the screen. Compare them to the issuing wallet. Each build creates a fresh `.penny/site-…` directory in your project. Inspect its contents, including the hidden `.well-known` folder. Only the designated public files belong on the host. Keep `.penny/` ignored in Git.

The site is a static snapshot. After changing any project field, artwork, story or selected issuer, rebuild and compare again. Review your own prose for stale numbers. The website issuer is a proposed identity. It does not change the deliberately expired payment preview or bind a signing wallet.

## Stage the reviewed files

For a new site, copy the **contents** of the chosen export to a staging document root on a domain you control. Include the HTML, both fonts, license text, CSS, PNG and hidden metadata directory. Serve the site at the root of the domain over HTTPS. The supplied Node handler can also serve the build behind a TLS proxy.

For an existing site, run `penny site . --existing`. This exports only the two paths below. Keep your current homepage. If you already have a TOML file, merge the generated `[[CURRENCIES]]` entry, preserving unrelated entries and organization information. Keep a single record for this exact code and issuer. Reserve the image path for this project. If it is taken by another coin, use a separate subdomain.

| Path | Expected response |
| --- | --- |
| `/.well-known/stellar.toml` | HTTP 200, `Content-Type: text/plain`, `Access-Control-Allow-Origin: *` |
| `/penny/coin.png` | HTTP 200, `Content-Type: image/png`, identical bytes to the staged PNG |

Check both URLs directly. A common cause of a failure is an app routing every request to its homepage. Serve the files before the app fallback. Exclude the PNG from automatic image conversion. The [SEP-1 specification](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0001.md) describes the discovery path, cross-origin header, short name and artwork. SPUD uses the ticker as the short name because its full name exceeds 20 characters. Penny marks the currency as `test` and makes no claim of fixed supply.

## Check the link in both directions

Run `penny site . --verify`. Confirm the exact hostname you control and enter the same public testnet issuer. This contacts the specified host and Stellar testnet Horizon. It never uploads files or edits an account.

- Exit 0 means the staged currency entry, PNG and issuer’s observed home domain agree. A successful local build also exits 0, without any network verification.
- Exit 3 means the website files match but the issuer does not point back. Check account activation and the domain with the issuer’s operator. Leave any permanent lock on hold.
- Exit 1 indicates an invalid project, transport error or verification failure. Exit 2 indicates incorrect arguments. Use `/cancel` at a prompt for exit 130.

Only run checks on trusted projects and hosts you intend to contact. Do not expose this CLI as an unrestricted web service. A domain match does not verify a real-world identity, confirm an issuance, approve a payment or grant authority to lock an issuer.

## Reproduce the checks

`npm run acceptance` exercises SPUD with a temporary certificate for the example hostname, a loopback HTTPS server and simulated Stellar responses. It requires OpenSSL. The test client verifies the certificate without changing system trust. For the two browser layouts, install Playwright Chromium if needed and run `npm run test:browser`. Browser checks are separate from the 100% compiled-module coverage gate.

## Let a visitor make a choice

End the story with an optional play section. Leave a blank line before the marker and between choices. Each choice has a heading and a single line of text directly beneath it.

```md
## Which cable do you follow?

:::play circuit

### The long white cord
The room goes dark. That was the lamp.

### The braided cable
The phone lights up. You found the good charger.
```

Choose two to eight answers. Available styles are `terminal`, `tabs`, `file`, `calendar`, `kitchen`, `circuit`, `chat`, `clock` and `picnic`. Kofu renders the choices as a radio group. CSS shows the selected answer. There is no script, network vote or stored response. Visitors can switch answers with the arrow keys. Launch the [offline collection](series.md) to try all nine styles.

# OpenKit

**Useful tools, in one place.** OpenKit is a free, open-source collection of small utilities for developers and creators. It is a static website: most tools run directly in your browser and do not require an account or an application backend.

## Tools

| Category | Tools |
|---|---|
| Developer | HTML Playground, Code Formatter, JS Obfuscator, JS Decoder |
| Image | Image to Text (OCR), Image Converter |
| Text & Data | JSON Formatter, Base64 & URL Encoder, Regex Tester |
| Utilities | Color Studio, Text Utilities, QR Code Generator |

## Run locally

No build step is required.

1. Clone this repository.
2. Open `index.html` in a browser, or serve the folder with any static web server.
3. For OCR and QR generation, allow the external CDN scripts to load.

## Deploy with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Set the source to **GitHub Actions**.
3. Push to `main`. The included workflow publishes the static site.

## Privacy

OpenKit does not have an application server. Tool inputs are handled in the browser. Some optional libraries are loaded from public CDNs; OCR also downloads its language model when first used. Avoid entering sensitive information into third-party hosted scripts unless you have reviewed them.

## Important notes

- The JavaScript obfuscator is a basic Base64 wrapper for casual source hiding, not cryptographic protection.
- The decoder only handles Base64 and the matching simple wrapper; it cannot reverse arbitrary obfuscation.
- The HTML playground uses a sandboxed iframe, but you should still only run code you trust.

## Contributing

Bug reports, accessibility improvements, new tools and documentation are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
